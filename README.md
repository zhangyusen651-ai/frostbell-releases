# 霜铃 · Frostbell

一只住在 Mac 屏幕角落的白龙娘。她会眨眼、散步、飞行，也可以抱着笔记本陪你专注 25 分钟。

**[下载霜铃 2.1.0 · Mac 通用版（DMG，约 12 MB）](https://github.com/zhangyusen651-ai/frostbell-releases/releases/download/v2.1.0/Frostbell-2.1.0-macOS-universal.dmg)**　·　[校验文件](https://github.com/zhangyusen651-ai/frostbell-releases/releases/download/v2.1.0/Frostbell-2.1.0-macOS-universal.dmg.sha256)　·　[所有版本](https://github.com/zhangyusen651-ai/frostbell-releases/releases)

适用于 **macOS 13 或更高版本**，Apple 芯片和 Intel Mac 使用同一个安装包。无需登录 GitHub，无需编译。基础互动和专注计时可以离线使用。

## 三步安装

1. 双击下载好的 `Frostbell-2.1.0-macOS-universal.dmg`。若已安装旧版，先从菜单栏的星光图标选择「退出霜铃」。
2. 在打开的窗口中，把「霜铃」拖到旁边的 **Applications（应用程序）** 文件夹。
3. 等复制完成，在访达中推出磁盘映像。从「应用程序」双击「霜铃」，选择跟随方式。

> 本版使用本地临时签名，未经 Apple 公证。若 macOS 无法验证开发者，请先确认来源并核对下方的 SHA-256，再参考 [Apple 的首次打开说明](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)。来源不明、校验不符或系统报告恶意软件时，请勿运行。

## 选择跟随方式

第一次打开霜铃时，选好跟随方式后点「保存并开始」。从 2.0 升级也会询问一次，保留原有大小和位置。

- **全局跟随**　霜铃独立显示，不需要打开 ChatGPT。
- **跟随 ChatGPT**　桌面版已运行时霜铃立即出现，否则会在菜单栏等候。切换窗口、最小化或只关闭聊天窗口时，她仍会陪着你。完全退出 ChatGPT（⌘Q）后，她会隐藏，重新打开时再出现。此功能不检测网页版。

随时右键点击霜铃，或点击菜单栏的星光图标，在「跟随方式」里切换。手动隐藏或开启全屏自动隐藏时，会优先尊重这些设置。隐藏期间专注计时继续。跟随功能只判断桌面应用是否运行，不读取聊天内容。

请让霜铃保留在菜单栏。若选择「退出霜铃」或重启 Mac，需重新打开霜铃才能继续跟随。这项设置不会自动添加登录项。

## 和霜铃互动

| 想做什么 | 怎么操作 |
| --- | --- |
| 打个招呼 | 单击头、身体或尾巴，看看她的反应 |
| 换个位置 | 按住拖动。拖到屏幕两侧，她会探头看你 |
| 点播动作 | 右键选择「互动动作」，试试挥手、跳舞或吃点心 |
| 陪你学习 | 右键选择「一起专注」，设置 5、25 或 45 分钟 |
| 找回或退出 | 点击菜单栏的星光图标，选择「显示霜铃」「移回右下角」或「退出霜铃」 |

安装到「应用程序」后，可以按 `⌘ 空格`，输入「霜铃」并回车。

### 可选的聊天和用量查询

使用这两项功能需要在本机安装并登录兼容的 ChatGPT 桌面版或 Codex CLI。双击角色可查看用量，右键选择「和霜铃聊天」可提问。发送问题会使用自己的 Codex 额度，并附带当前对话最近两轮已完成的问答。请勿输入密码、令牌等敏感信息。

### 核对安装包

霜铃 2.1.0 的 DMG 文件 SHA-256 为

```text
5b26f7d1f8bfef9546d83b24ef3c9f4aacc933bbb05d15b9e5e2eaf634bbb147
```

也可以同时下载 DMG 和 [校验文件](https://github.com/zhangyusen651-ai/frostbell-releases/releases/download/v2.1.0/Frostbell-2.1.0-macOS-universal.dmg.sha256)，保留原文件名，在这两个文件所在的目录打开终端，运行以下命令。显示 `OK` 表示文件与校验值一致。

```sh
shasum -a 256 -c Frostbell-2.1.0-macOS-universal.dmg.sha256
```

---

本仓库用于发布安装包和使用说明。GitHub 自动生成的 `Source code` 压缩包仅包含本页说明。安装霜铃请选择 `.dmg` 文件。
