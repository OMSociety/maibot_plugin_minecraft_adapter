<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/maibot_plugin_minecraft_adapter/main/logo.png" width="192" alt="Minecraft 聊天适配器 Logo"><br>Minecraft 聊天适配器</h1>

**连接 Minecraft 服务器与 MaiBot** —— 游戏内 AI 聊天 · 跨平台消息互通 · 服务器远程管理

[![Version](https://img.shields.io/github/v/tag/OMSociety/maibot_plugin_minecraft_adapter?label=version&color=blue)](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/releases)
[![MaiBot](https://img.shields.io/badge/MaiBot-1.5.0%E2%80%931.5.99-green.svg)](https://github.com/Mai-with-u/MaiBot)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/maibot_plugin_minecraft_adapter)](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/maibot_plugin_minecraft_adapter)](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/issues)

[功能概览](#功能概览) • [快速开始](#快速开始) • [配置项说明](#配置项说明) • [命令](#命令) • [更新日志](CHANGELOG.md)

</div>

> **孪生项目（MC 服务端模组）**：[AstrBotAdapter_NeoForge](https://github.com/OMSociety/AstrBotAdapter_NeoForge)（NeoForge 26.2，推荐）· [AstrBotAdapter_Forge](https://github.com/OMSociety/AstrBotAdapter_Forge)（旧版，仅 Forge 1.20.1）

---

## 功能概览

- **游戏聊天**：玩家可以在游戏里和麦麦对话。AI 聊天与跨平台转发可分别开启。
- **消息互通**：将玩家聊天和进出提示转到指定会话，也可从会话向游戏发消息。
- **服务器管理**：查询状态、在线玩家和玩家详情。只有操作员可以执行远程指令和自定义指令。
- **自助白名单**：群成员可绑定自己的 Java 版和基岩版账号。需要 AstrBotAdapter_NeoForge v1.2.0 或更高版本，基岩版还需启用 Floodgate。

---

## 快速开始

### 第一步：准备 MC 服务端插件

1. 在 MC 服务器上安装 AstrBotAdapter_NeoForge，或为 Forge 1.20.1 安装不含绑定功能的 AstrBotAdapter_Forge。
2. 在 MC 端配置服务器端口（默认 8765）与认证 Token

### 第二步：在 MaiBot 安装

兼容范围：MaiBot `1.5.0–1.5.99`，`maibot-plugin-sdk` `2.24.0–2.24.99`。

MaiBot WebUI → 插件市场 → 搜索 `Minecraft 聊天适配器`

### 第三步：配置

1. 在插件配置里添加一个 MC 服务器，填 `server_id` / `host` / `port` / `token`
2. 在 MaiBot WebUI「**聊天管理**」里查看目标会话的 **Session ID**，填入 `target_sessions`
3. 按需调整消息转发 / 远程指令相关设置

### 第四步：使用

- 在目标会话发 `/mc status` 验证连通
- 发 `/mc cmd say 你好` 远程执行指令（需操作员）
- 在 MC 游戏内直接和 bot 聊天

---

## 配置项说明

### 服务器连接

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `server_id` | string | `"my_server"` | 服务器唯一标识 |
| `host` | string | `"localhost"` | MC 服务端插件地址 |
| `port` | int | `8765` | MC 服务端端口 |
| `token` | string | `""` | 认证 Token |

### 消息转发

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `enable_ai_chat` | bool | `true` | 游戏内 AI 聊天开关 |
| `text2image` | bool | `true` | 服务器信息渲染为图片 |
| `forward_chat_to_astrbot` | bool | `true` | 转发 MC 聊天到目标会话 |
| `forward_chat_format` | string | `"<{player}> {message}"` | 转发格式 |
| `forward_join_leave_to_astrbot` | bool | `false` | 转发玩家进出提示 |
| `target_sessions` | list | `[]` | 目标会话的 Session ID 列表（WebUI「聊天管理」查看） |
| `auto_forward_prefix` | string | `"*"` | 转发前缀（留空转发全部） |
| `mark_option` | string | `"text"` | 转发成功提醒（text/none） |

> **提示**：`target_sessions` 填 Session ID，不是用户 ID。开启转发后，在目标会话发送 `*你好` 即可向游戏发消息。
>
> 图片卡片会从第三方镜像下载字体，并访问 Mojang API 和头像 CDN 获取头像。

### 远程指令

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `cmd_enabled` | bool | `true` | 远程指令总开关 |
| `cmd_white_black_list` | string | `"white"` | white/black/none |
| `cmd_list` | list | `["say","list","weather","time"]` | 指令名单 |
| `custom_cmd_list` | list | `[]` | 自定义指令映射（实际指令名需在白名单内；仅操作员可触发） |

> **权限**：在麦麦的 `[plugin].permission` 中配置操作员，如 `qq:123456789`。使用白名单时，自定义指令对应的实际命令也要加入 `cmd_list`。名单只限制命令名，不限制参数。

### 群友绑定

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `bind_enabled` | bool | `true` | 群友绑定总开关（需模组 `binding.v1` 能力） |
| `bind_geyser_enabled` | bool | `true` | 基岩版绑定开关（`/mc geyserbind`） |
| `bind_unbind_enabled` | bool | `true` | 解绑开关（`/mc unbind`） |

在服务端 `server.properties` 中开启 `white-list` 和 `enforce-whitelist`，才能通过绑定写入白名单。

**快速配置模板（单个服务器）**：

```json
{
  "enabled": true,
  "server_id": "my_server",
  "host": "localhost",
  "port": 8765,
  "token": "",
  "enable_ai_chat": true,
  "text2image": true,
  "forward_chat_to_astrbot": true,
  "forward_chat_format": "<{player}> {message}",
  "forward_join_leave_to_astrbot": false,
  "target_sessions": [],
  "auto_forward_prefix": "*",
  "mark_option": "text",
  "cmd_enabled": true,
  "cmd_white_black_list": "white",
  "cmd_list": ["say", "list", "weather", "time"],
  "custom_cmd_list": [],
  "bind_enabled": true,
  "bind_geyser_enabled": true,
  "bind_unbind_enabled": true
}
```

---

## 命令

| 命令 | 说明 | 权限 |
|:-----|:-----|:-----|
| `/mc help` | 显示帮助与自定义指令列表 | 公开 |
| `/mc status` | 查看服务器状态 | 公开 |
| `/mc list` | 查看在线玩家列表 | 公开 |
| `/mc player <玩家ID>` | 查看玩家详细信息 | 公开 |
| `/mc cmd <指令>` | 远程执行服务器指令 | **操作员** |
| `/mc bind <游戏ID>` | 绑定 Java 版游戏 ID 并加入白名单 | 公开 |
| `/mc geyserbind <基岩版ID>` | 绑定基岩版 ID（Floodgate） | 公开 |
| `/mc mybind` | 查看自己的绑定（Java 版与基岩版各一条） | 公开 |
| `/mc unbind` | 解除全部绑定并移出白名单 | 公开 |
| `/mc geyserunbind` | 只解除基岩版绑定，保留 Java 版 | 公开 |

> **多服务器选择**：会话关联多台服务器时，由命令发起人在 60 秒内回复编号选择目标。

## 支持

如果这个插件对你有帮助，欢迎点亮 Star，有问题和建议请提交 [Issue](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/issues) 或 [Pull Request](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/pulls)。

## 许可证与致谢

本项目由 [OMSociety](https://github.com/OMSociety) 维护，采用 [AGPL-3.0](LICENSE) 许可。第三方内容按各自许可使用。详见[来源与致谢](NOTICE.md)。
