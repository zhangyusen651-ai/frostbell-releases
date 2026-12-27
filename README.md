# 霜铃 · Frostbell

一只住在 Mac 屏幕角落的白龙娘。她会眨眼、散步、飞行，也可以抱着笔记本陪你专注 25 分钟。

**[下载霜铃 2.0.0 · Mac 通用版（DMG，约 12 MB）](https://github.com/zhangyusen651-ai/frostbell-releases/releases/download/v2.0.0/Frostbell-2.0.0-macOS-universal.dmg)**　·　[校验文件](https://github.com/zhangyusen651-ai/frostbell-releases/releases/download/v2.0.0/Frostbell-2.0.0-macOS-universal.dmg.sha256)　·　[所有版本](https://github.com/zhangyusen651-ai/frostbell-releases/releases)

适用于 **macOS 13 或更高版本**，Apple 芯片和 Intel Mac 使用同一个安装包。无需登录 GitHub，无需编译。基础互动和专注计时可以离线使用。

## 三步安装

1. 双击下载好的 `Frostbell-2.0.0-macOS-universal.dmg`。若已安装旧版，先从菜单栏的星光图标选择「退出霜铃」。
2. 在打开的窗口中，把「霜铃」拖到旁边的 **Applications（应用程序）** 文件夹。
3. 等复制完成，在访达中推出磁盘映像。从「应用程序」双击「霜铃」，首次启动时她会出现在屏幕右下角。

> 本版使用本地临时签名，未经 Apple 公证。若 macOS 无法验证开发者，请先确认来源并核对下方的 SHA-256，再参考 [Apple 的首次打开说明](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)。来源不明、校验不符或系统报告恶意软件时，请勿运行。

## 和霜铃互动

| 想做什么 | 怎么操作 |
| --- | --- |
| 打个招呼 | 单击头、身体或尾巴，看看她的反应 |
| 换个位置 | 按住拖动。拖到屏幕两侧，她会探头看你 |
| 点播动作 | 右键选择「互动动作」，试试挥手、跳舞或吃点心 |
| 陪你学习 | 右键选择「一起专注」，设置 5、25 或 45 分钟 |
| 找回或退出 | 点击菜单栏的星光图标，选择「显示霜铃」「移回右下角」或「退出霜铃」 |

霜铃独立运行，打开 ChatGPT 不会自动启动她。以后可以按 `⌘ 空格`，输入「霜铃」并回车。

### 可选的聊天和用量查询

使用这两项功能需要在本机安装并登录兼容的 ChatGPT 桌面版或 Codex CLI。双击角色可查看用量，右键选择「和霜铃聊天」可提问。发送问题会使用自己的 Codex 额度，并附带当前对话最近两轮已完成的问答。请勿输入密码、令牌等敏感信息。

### 核对安装包

霜铃 2.0.0 的 DMG 文件 SHA-256 为

```text
20f88ce3c467969ba85c86616e7207c0dafa69668d1282e738be3a6ad4e6e37f
```

也可以同时下载 DMG 和 [校验文件](https://github.com/zhangyusen651-ai/frostbell-releases/releases/download/v2.0.0/Frostbell-2.0.0-macOS-universal.dmg.sha256)，保留原文件名，在这两个文件所在的目录打开终端，运行以下命令。显示 `OK` 表示文件与校验值一致。

```sh
shasum -a 256 -c Frostbell-2.0.0-macOS-universal.dmg.sha256
```

---

本仓库用于发布安装包和使用说明。GitHub 自动生成的 `Source code` 压缩包仅包含本页说明。安装霜铃请选择 `.dmg` 文件。
