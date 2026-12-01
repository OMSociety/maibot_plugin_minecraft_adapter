<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/maibot_plugin_minecraft_adapter/main/logo.png" width="192" alt="Minecraft 聊天适配器 Logo"><br>Minecraft 聊天适配器</h1>

**连接 Minecraft 服务器与 MaiBot** —— 游戏内 AI 聊天 · 跨平台消息互通 · 服务器远程管理

[![Version](https://img.shields.io/github/v/tag/OMSociety/maibot_plugin_minecraft_adapter?label=version&color=blue)](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/releases)
[![MaiBot](https://img.shields.io/badge/MaiBot-%E2%89%A51.0-green.svg)](https://github.com/Mai-with-u/MaiBot)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/maibot_plugin_minecraft_adapter)](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/maibot_plugin_minecraft_adapter)](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/issues)

[功能概览](#功能概览) • [快速开始](#快速开始) • [配置项说明](#配置项说明) • [命令](#命令) • [更新日志](CHANGELOG.md)

</div>

> 本项目由 AstrBot 插件 [railgun19457/astrbot_plugin_minecraft_adapter](https://github.com/railgun19457/astrbot_plugin_minecraft_adapter) 迁移而来，改为 MaiBot 插件。
>
> **孪生项目（MC 服务端模组）**：[AstrBotAdapter_NeoForge](https://github.com/OMSociety/AstrBotAdapter_NeoForge)（NeoForge 26.2，推荐）· [AstrBotAdapter_Forge](https://github.com/OMSociety/AstrBotAdapter_Forge)（旧版，仅 Forge 1.20.1）

---

## 功能概览

### 游戏内 AI 聊天
玩家在 MC 游戏里说话，`CHAT_REQUEST` 经 WebSocket 送达插件，插件直连 `ctx.llm.generate` 生成回复并回传游戏内。自动读取 MaiBot 全局人格，语气与日常聊天一致。

### 跨平台消息互通
- **MC → 外部**：MC 玩家聊天 / 进出提示按 `forward_chat_format` 格式化后转发到目标会话。
- **外部 → MC**：目标会话里带 `auto_forward_prefix` 前缀的消息转发到 MC。

> **两条线独立**：`enable_ai_chat`（游戏内 AI 聊天）和 `forward_chat_to_astrbot`（互通到外部会话）是**两条不同消息线**、可同时开。想让玩家聊天显示到外部会话，必须让聊天走**转发线**（`MESSAGE_FORWARD`）；若被当 AI 聊天，回复发生在游戏内、不进外部会话。目标会话的填法见[配置项说明](#配置项说明)。

### 服务器远程管理
`/mc status` / `/mc list` / `/mc player` 查询服务器状态、在线玩家、玩家详情，默认渲染为精美图片卡片；`/mc cmd` 远程执行指令（白名单 + 操作员级双重校验）。

### 指令安全
远程指令默认白名单（`["say","list","weather","time"]`），`/mc cmd` **和自定义指令**均为操作员级命令，只有配置了 operator 权限的用户能执行。

### 群友绑定（白名单自助）
群成员在目标会话里自助绑定，服务端把游戏 ID 写进白名单，省去手动 `whitelist add`：

- `/mc bind <游戏ID>` —— 绑定 Java 版游戏 ID 并加入白名单
- `/mc geyserbind <基岩版ID>` —— 绑定基岩版 ID（需服务端开启 Floodgate 与 `bind_geyser_enabled`）
- `/mc mybind` —— 查看自己的绑定状态（Java 版与基岩版各一条，同时显示）
- `/mc unbind` —— 解除**全部**绑定并尝试移出白名单
- `/mc geyserunbind` —— 只解除基岩版绑定，保留 Java 版

绑定按「平台 + 用户 ID + 绑定类型」记账，任何人只能操作自己的绑定；回复里不会出现他人 QQ 号。
**同一个群友可以同时绑定 Java 版与基岩版各一条**，两条白名单条目并存，可分别更换或解除。

> **双版本兼容**：绑定功能依赖服务端模组的能力声明（`binding.v1`），**需要 AstrBotAdapter_NeoForge v1.2.0+**。插件在每次连接建立时自动探测能力，不依赖版本号：
> - 旧版 **AstrBotAdapter_Forge（v1.0.0）** 没有该能力 → 绑定命令会明确提示需要升级模组，`/mc help` 也不会列出绑定命令，**其余功能（AI 聊天、消息互通、状态查询、远程指令）完全不受影响**；
> - 能力探测失败（服务不可达/响应异常）时按「不支持」处理，同样只是拒绝绑定，不会影响连接与其它命令。
> - 「Java 版与基岩版双绑定」由 AstrBotAdapter_NeoForge 提供；连接能力更少、不支持双绑定的旧服务端模组时，`/mc mybind` 会回退为单条展示，其余绑定功能仍可用。

---

## 快速开始

### 第一步：准备 MC 服务端插件

1. 在 MC 服务器上安装 **AstrBotAdapter_NeoForge**（推荐，支持绑定白名单）；旧的 AstrBotAdapter_Forge v1.0.0 也能连，只是没有绑定功能
2. 在 MC 端配置服务器端口（默认 8765）与认证 Token

### 第二步：在 MaiBot 安装

MaiBot WebUI → 插件市场 → 搜索 `minecraft_adapter`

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

> **提示**：外部消息进入游戏需同时满足：`forward_chat_to_astrbot` 开启、`target_sessions` 填入目标会话的 Session ID、消息带 `auto_forward_prefix` 前缀（默认 `*`，留空则全部转发）。
>
> `text2image` 开启时，首次渲染会从第三方镜像下载字体并访问 Mojang API 与头像 CDN 获取玩家头像，之后走本地缓存；字体与渲染缓存存放在插件 `runtime_dir`。

### 远程指令

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `cmd_enabled` | bool | `true` | 远程指令总开关 |
| `cmd_white_black_list` | string | `"white"` | white/black/none |
| `cmd_list` | list | `["say","list","weather","time"]` | 指令名单 |
| `custom_cmd_list` | list | `[]` | 自定义指令映射（实际指令名需在白名单内；仅操作员可触发） |

### 群友绑定

| 配置项 | 类型 | 默认值 | 说明 |
|:------|:-----|:-------|:-----|
| `bind_enabled` | bool | `true` | 群友绑定总开关（需模组 `binding.v1` 能力） |
| `bind_geyser_enabled` | bool | `true` | 基岩版绑定开关（`/mc geyserbind`） |
| `bind_unbind_enabled` | bool | `true` | 解绑开关（`/mc unbind`） |

> **`/mc cmd` 为操作员级命令**：需在 MaiBot 的 `[plugin].permission` 配置操作员列表（如 `qq:123456789`）后才能执行。
>
> **目标会话用 Session ID**：`target_sessions` 填的是 MaiBot 给每个群/私聊分配的唯一 **Session ID**（重启不变，在 MaiBot WebUI「**聊天管理**」点开会话详情查看），**不是用户 ID、也不是 AstrBot 的 UMO**。
>
> **自定义指令为操作员级**：`custom_cmd_list` 与 `/mc cmd` 一样**仅操作员可触发**（需在 `[plugin].permission` 配置操作员，格式 `平台:裸ID`）。映射出的实际指令名（如 `tp`/`give`）须同时加入 `cmd_list` 白名单；**黑白名单只约束命令名（第一个词），不约束参数**——`say`/`execute` 这类"参数即效果"的指令要靠操作员鉴权兜底。
>
> **绑定写入白名单的前提**：服务端 `server.properties` 需开启 `white-list` 与 `enforce-whitelist`，未开启时模组无法把游戏 ID 写入白名单。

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

> **多服务器选择**：当前会话关联多个服务器时，需要区分目标的指令会显示服务器列表，发送编号选择目标。编号仅发起者可回复，且回复时会重新校验操作员身份（`[plugin].permission`）：两者任一不符则不执行，发起者可在 60 秒内重新回复有效编号。

> **绑定命令与模组版本**：绑定类命令仅在服务端模组声明 `binding.v1` 能力时可用（AstrBotAdapter_NeoForge v1.2.0+）；连接旧版 AstrBotAdapter_Forge 时命令会提示升级模组，`/mc help` 中也不会列出这几条命令。

---

## 支持与致谢

如果这个插件对你有帮助，欢迎点亮 Star，有问题和建议请提交 [Issue](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/issues) 或 [Pull Request](https://github.com/OMSociety/maibot_plugin_minecraft_adapter/pulls)。

- [MaiBot](https://github.com/Mai-with-u/MaiBot) 开源聊天机器人框架
- [railgun19457/astrbot_plugin_minecraft_adapter](https://github.com/railgun19457/astrbot_plugin_minecraft_adapter) 上游 AstrBot 插件
- [AstrBotAdapter](https://github.com/railgun19457/AstrBotAdapter) MC 服务端插件

## 许可证与作者

本项目采用 **AGPL-3.0** 开源协议。

[@OMSociety](https://github.com/OMSociety)
