# COROS MCP 接入指南（Hermes 版）

> 让 Hermes（而非 Claude）直接读取高驰 COROS 手表数据，用于跑步教练等场景。
> 适用环境：Hermes 运行在 WSL，通过 COROS API 直接拉取数据。

---

## 方案对比

| 方案 | 说明 | 推荐度 |
|------|------|--------|
| **A. 直接调 COROS API（本指南）** | Hermes 在 WSL 中用 Python 脚本直连 COROS Training Hub API | ⭐⭐⭐ 当前方案 |
| **B. OpenClaw + coros-mcp** | 在 Windows 端 OpenClaw 注册 MCP server，Hermes 通过 gateway 调用 | ⭐⭐ 需要额外配置 |
| **C. OAuth 授权码流** | 标准 OAuth 浏览器回调鉴权 | ⭐ WSL 回调困难 |

**方案 A** 最轻量：无需额外服务，Hermes 在 WSL 直接调用 COROS API。
**方案 B** 的好处是 OpenClaw 的 coros-mcp 自带缓存，但 Hermes（WSL）调用 Windows MCP 进程有跨平台问题。

---

## 前置条件

- Hermes 运行在 WSL（Linux）环境
- 有高驰 COROS 账号（Training Hub 可登录）
- Python 3.11+
- 网络能访问 `https://teamcnapi.coros.com`（根据区域不同，欧洲用 teameuapi，北美用 teamapi）

---

## 第一步：安装 COROS API 包装脚本

脚本放在 skill 目录下：`scripts/coros_api.py`

```bash
# 已通过 skill_manage 创建，路径：
# ~/.hermes/skills/productivity/running-coach/scripts/coros_api.py
```

### 核心 API 能力

```python
from coros_api import login, get_daily_metrics, get_activities

# 1. 登录（MD5 哈希密码后发送）
await login("your_email", "your_password", "asia")

# 2. 获取日常指标（HRV、静息心率、训练负荷、VO2max、LTHR）
data = await get_daily_metrics(weeks=6)

# 3. 获取活动记录（跑步/骑行等）
data = await get_activities("20260401", "20260513")
```

### 返回数据字段

**get_daily_metrics** 返回（关键字段）：

| 字段 | 含义 |
|------|------|
| `happenDay` | 日期（YYYYMMDD） |
| `vo2max` | VO2max 值（VDOT 等效） |
| `lthr` | 乳酸阈值心率（bpm） |
| `ltsp` | 乳酸阈值配速（s/km） |
| `avgSleepHrv` | 夜间 HRV 均值（RMSSD, ms） |
| `rhr` | 静息心率（bpm） |
| `trainingLoad` | 日训练负荷 |
| `trainingLoadRatio` | 急性/慢性负荷比（ATL/CTL） |
| `tiredRate` | 疲劳指数 |
| `distance` | 日总距离（米） |
| `duration` | 日总时长（秒） |
| `staminaLevel` | 体能水平 |
| `staminaLevel7d` | 7 天体能趋势 |

**get_activities** 返回（每项活动关键字段）：

| 字段 | 含义 |
|------|------|
| `date` | 活动日期（YYYYMMDD） |
| `sportName` | 运动类型名称 |
| `distance` | 距离（米） |
| `duration` | 时长（秒） |
| `adjustedPace` | 配速（秒/km） |
| `avgHr` | 平均心率（bpm） |
| `avgCadence` | 平均步频 |
| `calorie` | 消耗（卡路里，需 /1000 转 kcal） |
| `device` | 设备型号 |

---

## 第二步：OAuth 问题与解法

### 遇到的问题

#### 1. OAuth 授权码流不适用于 WSL

COROS MCP 端点 `https://mcpcn.coros.com/mcp` 是标准的 OAuth 保护资源。

**Well-Known 端点返回：**

```json
{
  "authorization_endpoint": "https://mcpcn.coros.com/oauth2/authorize",
  "token_endpoint": "https://mcpcn.coros.com/oauth2/token",
  "grant_types_supported": ["authorization_code", "client_credentials", "refresh_token", "device_code"],
  "scopes_supported": ["openid", "mcp.tools", "offline_access"]
}
```

**尝试过的方案：**

| 方案 | 问题 |
|------|------|
| **Device Code Grant**（设备码）| 不支持匿名客户端注册；注册后仍 401 |
| **Authorization Code + 本地回调服务器** | WSL 的 localhost 在 Windows 浏览器回调时端口映射不稳定 |

**结论**：直接用 COROS Training Hub API（email + MD5 密码）更可靠，无需处理 OAuth。

#### 2. API 使用 GET 而非 POST

COROS API 的 `analyse/dayDetail/query` 和 `activity/query` 端点使用 **HTTP GET** + query parameters，而非 POST + JSON body。

```python
# 正确（GET + params）：
resp = await client.get("/analyse/dayDetail/query", params={"startDay": "20260101", "endDay": "20260513"})

# 错误（POST + JSON body）：
resp = await client.post("/analyse/dayDetail/query", json={"startDay": "20260101", ...})  # ❌ Service exceptions
```

#### 3. 响应字段格式

- 日常指标响应格式：`data.dayList[]`
- 活动列表响应格式：`data.dataList[]`
- 成功标志：`result == "0000"`
- 错误时返回 `result == "1001"` 或带 `message` 字段
- 活动中的 `calorie` 单位是卡路里（需 /1000 转千卡）

#### 4. COROS 区域端点

| 区域 | API 地址 |
|------|---------|
| 中国大陆（asia）| `https://teamcnapi.coros.com` |
| 欧洲（eu）| `https://teameuapi.coros.com` |
| 北美（us）| `https://teamapi.coros.com` |

⚠️ Token 与区域绑定，不能用 eu 的 token 调 cn 的 API。

---

## 第三步：创建 Hermes Skill

### Skill 结构

```
~/.hermes/skills/productivity/running-coach/
├── SKILL.md              # 技能行为定义（触发语义、工作流、调整规则）
├── scripts/
│   └── coros_api.py      # COROS API 包装脚本
└── references/
    └── coros-mcp-setup.md # 本指南
```

### Skill 核心逻辑

SKILL.md 定义了以下工作流：

1. **初始化**（用户说"制定训练计划"）
   - 收集目标（比赛距离、目标时间、每周天数）
   - 调 COROS API 拉取近 6 周数据
   - 自动推算 VDOT 和配速区间
   - 基于丹尼尔斯 × 汉森 × 80/20 生成课表

2. **每周更新**（用户说"更新本周数据"）
   - 拉取本周跑步记录
   - 自动匹配课表训练类型（日期弹性）
   - 三档判断调整：紧急保护 → 周调整 → 周期重评

3. **随时复盘**（用户说"复盘"）
   - 单次/本周/滚动 三种粒度
   - 分析配速、心率、HRV、训练负荷

### 硬性规则

```yaml
# 不可绕过
周跑量增幅 > 10%            → 截断至 10%
训练负荷比 > 1.5            → 强制恢复日
SOS 连续三天                → 第三天强制 E 跑
E 跑心率超上限              → 降配速不降距
每 4 周恢复周              → 减量 20-25%
赛前 2-3 周 Taper          → 逐步减量
```

---

## 测试验证

### 1. 验证 API 连通性

```python
import asyncio
from coros_api import login, get_daily_metrics

async def test():
    result = await login("email", "password", "asia")
    assert result.get("authenticated"), "Login failed"
    
    data = await get_daily_metrics(4)
    assert data.get("count", 0) > 0, "No data"
    print(f"Found {data['count']} daily records")
    print(f"VO2max: {data['records'][0].get('vo2max', 'N/A')}")

asyncio.run(test())
```

### 2. 查看跑步记录

```python
import asyncio
from coros_api import get_activities

data = asyncio.run(get_activities("20260401", "20260513"))
for a in data.get("dataList", []):
    dist = a.get("distance", 0) / 1000
    pace = a.get("adjustedPace", 0)
    print(f'{a["date"]} | {dist:.1f}km | {pace//60}:{pace%60:02d}/km | HR {a.get("avgHr","?")}')
```

---

## 故障排除

| 问题 | 原因 | 解决 |
|------|------|------|
| `Service exceptions` | API 参数格式错误 | 确认用 GET + query params，日期格式 YYYYMMDD |
| `Not authenticated` | Token 过期或未登录 | 重新调 `login()` |
| 空活动列表 | 日期范围无数据 或 sportType 过滤错误 | 扩大日期范围，检查 sportType 值 |
| `result != 0000` | 多种原因 | 看 `message` 字段定位 |
| Token 失效 | 24h 有效 | 重新 login 或实现 refresh 逻辑 |

---

## 参考资源

- [cygnusb/coros-mcp](https://github.com/cygnusb/coros-mcp) — COROS Training Hub 非官方 API 客户端
- [xiaolouJB/ai-running-coach](https://github.com/xiaolouJB/ai-running-coach) — Claude 版 AI 跑步教练 Skill
- COROS Training Hub Web: `https://traininghub.coros.com/`
