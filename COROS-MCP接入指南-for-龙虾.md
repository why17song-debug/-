# 高驰 COROS MCP 接入指南 🏃

> 让 AI 直接读取你的 COROS 手表数据——跑步记录、训练负荷、HRV、睡眠，甚至自动生成课表。

---

## 这是什么？

COROS MCP 是一个中间层，让 AI（Claude、DeepSeek 等）能直接读取你的 COROS 手表数据。装好后，你可以直接问 AI：

- "我上周跑了多少？"
- "最近 HRV 趋势怎么样？"
- "帮我生成下周的训练计划"

---

## 准备工作

你需要：

- **Python 3.11+**（没有的话用 winget 装：`winget install Python.Python.3.13`）
- **Git**（用于克隆项目）
- **一个 COROS 账号**（Training Hub 能登录就行）
- **OpenClaw**（已安装并运行 gateway）

---

## 安装步骤

### 1. 克隆项目

```powershell
cd ~\.openclaw\workspace
git clone https://github.com/cygnusb/coros-mcp.git
```

### 2. 创建虚拟环境 & 安装依赖

```powershell
cd coros-mcp
python -m venv .venv          # 确保用的是 Python 3.11+
.\.venv\Scripts\pip install -e .
```

> 💡 如果系统默认 Python 版本太低，用完整路径指定，例如 `C:\Users\你的用户名\AppData\Local\Programs\Python\Python313\python.exe`

### 3. 创建 .env 配置文件

在 `coros-mcp\.env` 里写入：

```
COROS_EMAIL=你的COROS账号
COROS_PASSWORD=你的COROS密码
COROS_REGION=你的区域
```

**区域说明：**
| 区域 | Region 值 | 说明 |
|:--|:--|:--|
| 中国大陆 | `asia` | Training Hub 地址：teamcnapi.coros.com |
| 欧洲 | `eu` | Training Hub 地址：teameuapi.coros.com |
| 北美 | `us` | Training Hub 地址：teamapi.coros.com |

> 🔒 .env 文件包含明文密码，**不要分享或上传到 Git**。

### 4. 注册到 OpenClaw

编辑 `~\.openclaw\openclaw.json`，找到 `"tools"` 块，在其后添加：

```json
"mcp": {
  "servers": {
    "coros": {
      "command": "你的coros-mcp完整路径\\.venv\\Scripts\\coros-mcp.exe",
      "args": ["serve"],
      "env": {
        "COROS_EMAIL": "你的COROS账号",
        "COROS_PASSWORD": "你的COROS密码",
        "COROS_REGION": "你的区域"
      },
      "enabled": true
    }
  }
}
```

> 💡 command 写完整路径，例如：
> `C:\Users\你的用户名\.openclaw\workspace\coros-mcp\.venv\Scripts\coros-mcp.exe`

### 5. 重启 OpenClaw Gateway

让配置生效，MCP server 会自动启动。

---

## 验证是否装好

让 AI 依次调用以下工具：

| 步骤 | 做什么 | 预期结果 |
|:--|:--|:--|
| ① | `authenticate_coros(邮箱, 密码, region)` | ✅ 返回 authenticated=true |
| ② | `check_coros_auth()` | ✅ 显示 token 有效期 |
| ③ | `sync_coros_data()` | ✅ 数据写入本地缓存 |
| ④ | `get_daily_metrics(weeks=2)` | ✅ 看到最近数据 |

---

## 首次数据同步

把历史数据拉到本地缓存，加速后续查询：

```powershell
cd ~\.openclaw\workspace\coros-mcp
.\.venv\Scripts\coros-mcp sync --from 20260101
```

如果数据跨度大，也可以用 AI 分段同步（避免超时）：

```
sync_coros_data(start_day="20260101", end_day="20260630")
sync_coros_data(start_day="20260701", end_day="20261231")
```

---

## 能拿到什么数据？

装好后，AI 能调用的工具有：

| 类别 | 工具 | 能做什么 |
|:--|:--|:--|
| **认证** | `authenticate_coros` | 首次登录 |
| | `authenticate_coros_mobile` | 可选，获取睡眠数据需要 |
| | `check_coros_auth` | 检查 token 状态 |
| **体能指标** | `get_daily_metrics` | HRV、静息心率、训练负荷、VO₂max、乳酸阈值 |
| **睡眠** | `get_sleep_data` | 深睡/浅睡/REM/清醒时间、睡眠心率 |
| **活动** | `list_activities` | 跑步/骑行等活动列表 |
| | `get_activity_detail` | 单次活动详细数据（心率区间、功率等） |
| **训练计划** | `list_workouts` | 查看已保存的训练课表 |
| | `list_planned_activities` | 查看训练日历 |
| | `schedule_workout` | 把课表排到某天 |
| | `remove_scheduled_workout` | 移除已排的课表 |
| **创建课表** | `create_workout` | 创建跑步/骑行结构化训练 |
| | `create_strength_workout` | 创建力量训练 |
| **其他** | `list_exercises` | 查看 COROS 动作库 |
| | `sync_coros_data` | 同步数据到缓存 |
| | `get_cache_status` | 查看缓存覆盖范围 |
| | `delete_workout` | 删除训练计划 |

---

## 排障

### 启动报错？

确保 Python 版本 ≥ 3.11，检查 `.venv` 是否成功创建。

### Token 过期？

```powershell
cd ~\.openclaw\workspace\coros-mcp
.\.venv\Scripts\coros-mcp auth-clear
# 然后让 AI 重新调用 authenticate_coros
```

配置了 .env 的话，server 会自动用环境变量刷新，通常不需要手动处理。

### 睡眠数据拿不到？

COROS 的睡眠数据走独立的移动端 API（apicn.coros.com / apieu.coros.com），和 Web 端认证系统分离。如果 `authenticate_coros_mobile` 报"账号未注册"：

1. 确认你在 COROS APP 上登录过
2. 尝试在 APP 上登录一次再重试
3. 如果还是不行，可以试试换 region 参数

目前已知中国区（asia）部分账号在移动端和 Web 端的用户系统不同步，不影响除睡眠外的所有功能。

### 完全重装

```powershell
# 删旧项目
rm -r ~\.openclaw\workspace\coros-mcp

# 重新克隆
cd ~\.openclaw\workspace
git clone https://github.com/cygnusb/coros-mcp.git

# 重建
cd coros-mcp
python -m venv .venv
.\.venv\Scripts\pip install -e .

# 然后重新配 .env 和 openclaw.json，重启 gateway
```

---

## 进阶玩法

装好这个之后，还可以搭配跑步教练 skill 实现自动生成训练计划：

- [ai-running-coach](https://github.com/xiaolouJB/ai-running-coach.git) — 基于丹尼尔斯 VDOT 理论，自动分析你的跑步数据并生成训练课表

---

> **项目来源：** [cygnusb/coros-mcp](https://github.com/cygnusb/coros-mcp)
