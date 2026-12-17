# 截图修复助手 · Mac 微信

用 **Shift + Command + 4** 或 **Snipaste** 截图，保存的图片里其他应用都在，唯独微信聊天主窗口消失？这个独立工具可以检查窗口状态，并在你确认后备份、移开两份全局配置，让微信尝试重新生成它们。

**v1.1.0 Beta** · macOS 14 及以上 · Apple 芯片与 Intel · 官方微信 4.x

> **测试前请读**　应用只有本地签名，未经 Apple 公证，本次 Gatekeeper 分发检查未通过。系统若阻止打开，请停止测试，保留原有安全设置。工具与腾讯无隶属关系。请遵守设备和内容的使用限制。

[**下载 Mac 版 ZIP**](https://github.com/Jack-yiyi/wechat-shot-repair-mac/releases/download/v1.1.0-beta/ShotRepair-v1.1.0-beta-macOS.zip)　·　[版本说明](https://github.com/Jack-yiyi/wechat-shot-repair-mac/releases/tag/v1.1.0-beta)　·　[SHA-256 校验值](https://github.com/Jack-yiyi/wechat-shot-repair-mac/releases/download/v1.1.0-beta/SHA256.txt)

## 下载与自检

1. 打开 [v1.1.0-beta 发布页](https://github.com/Jack-yiyi/wechat-shot-repair-mac/releases/tag/v1.1.0-beta)，在 Assets 中下载 `ShotRepair-v1.1.0-beta-macOS.zip` 和 `SHA256.txt`。本仓库只提供使用说明和预编译应用。GitHub 自动生成的 Source code 压缩包仅含说明。
2. 在“终端”输入 `shasum -a 256 `，保留末尾空格，拖入下载的 ZIP 并回车。对照发布页上的完整校验值。
3. 解压，先看《先读我.txt》。打开「截图修复助手 Beta」，点左下角的 **安全自检**。自检只用模拟文件，不退出微信。自检失败或平时截图正常，请到此为止。

## 确认是否适用

- 在不含隐私信息的窗口测试。若所有应用都截不到，或只有一种截图软件失败，请先排查截图软件。
- 使用安装在 `/Applications/WeChat.app` 的官方微信。已有手动测试版本为 4.2.1.35。其他版本的效果待验证。
- 如果 Skydive 正在运行，请先退出再复测。尚未证实它是问题的根因。无需安装 Skydive。
- 自动检测需要可选的录屏权限，只读取窗口属性。也可使用手动确认模式。以实际保存的截图为准。

## 备份、修复和撤销

请先**另行备份重要聊天记录**，确认手机可扫码登录，结束通话和传输。当前 Mac 用户下的多个微信账号可能需要重新登录，部分偏好可能重置。

1. 只保留微信聊天主窗口。确认异常仍存在，再选择「手动修复…」或「备份并修复」。
2. 助手会请求正常退出微信，在本机备份并校验 `global_config` 和 `global_config.crc`，移开这两个文件，再打开微信。处理中请勿强制退出、启动或更新微信。
3. 登录后在同一窗口复测。如果没有恢复，请勿反复重置。需要撤销时点「还原配置」，选择修复前、与当前微信版本一致的备份。出现中断时保持微信关闭，按提示还原。

「查看备份」可打开 `~/Library/Application Support/ShotRepair-Beta.noindex/`。备份只包含配置，无法还原聊天记录。配置可能含有敏感信息，没有额外加密，不会自动删除。请勿上传或转发备份。

## 反馈与隐私

工具不主动上传数据。点「反馈摘要」预览并自行复制，只提供经过检查的文字。请勿在 Issues 上传聊天图片、微信号、二维码、系统日志、配置文件或备份。

模拟文件测试已通过。Apple 芯片原生自检、Intel 版通过 Rosetta 运行的自检均已通过。实体 Intel Mac、其他 macOS 版本以及实际恢复效果仍待测试。
