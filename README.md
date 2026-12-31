# 一笔直达 · 手写一键发给AI

公式、特殊符号、函数图不好打？手机或平板上直接写，点一次「上传」，多页手稿发到电脑上选好的 Codex 对话。原名随写板，沿用原安装包名和应用标识。

[查看演示和使用说明](https://dcvyn.github.io/suixie-board-releases/) · [下载完整包与校验清单](https://github.com/dcvyn/suixie-board-releases/releases/latest)

[![一笔直达 · 手机和平板手写演示](https://dcvyn.github.io/suixie-board-releases/preview.png)](https://dcvyn.github.io/suixie-board-releases/)

支持在同一可信网络配对。只想保存到电脑时不选对话。其他支持图片的 AI 可通过复制或导出手动转交。

**[下载最新版本](https://github.com/dcvyn/suixie-board-releases/releases/latest)**

| 设备 | 使用方式 |
| --- | --- |
| Android 手机、平板 | [下载安卓版 APK 0.4.8](https://github.com/dcvyn/suixie-board-releases/releases/download/v0.4.8/SuixieBoard.apk)。需要 Android 8.0 或更高版本及现代系统 WebView。支持安装 APK 的鸿蒙设备可尝试使用 |
| iPhone、iPad 和其他带现代浏览器的手机、平板 | 用系统相机扫描电脑配对码，在浏览器打开，无需安装。没有独立 iOS 安装包 |
| Windows x64 | [下载 Windows 完整包](https://github.com/dcvyn/suixie-board-releases/releases/download/v0.4.8/SuixieBoard-Windows-x64.zip)，完整解压后双击 start.cmd。需要 Chrome 或 Edge。直发需要本机已登录的相应客户端 |

### 从图库上传截图

在平板或手机点「清屏」左边的「图库」，可从系统选择器添加 1 至 8 张 PNG、JPEG 或 WebP。检查缩略图，按需移除，点「上传」才发送。

- 默认只发图片。勾选「同时上传手稿」后，图片与所有非空页一同发送，图片在前，手稿在后。原有直发设置继续生效。
- 单张源文件上限 20 MB。大图会等比缩小，整份过大时请分批上传。
- 电脑确认收到后清空待传列表，保留图库原件和手稿。断网后不会自动重传图片。截图内可见的个人信息请先遮挡。

### 新版书写体验

- 首次打开是深色、白笔、横向 A4、空白无底纹。横向指纸张方向，手机无需旋转。手动选过的纸色和底纹继续保留。
- 在纸面双指轻点撤销，三指轻点恢复。收起工具栏也能用，可在「…」中关闭。翻页时底栏显示图库图片是否和手稿一起发。
- 电脑分别显示手写端最近响应和闲置倒计时。平板断网后可点「立即重连」，不会重复发送内容。

### 持续书写自动续期，闲置 48 小时后断开

先逐页保存手稿。Windows 和 APK 请一起更新到 0.4.8，浏览器用户在电脑端更新后重新扫码即可。

- 配对码最多有效 30 分钟。新版设备连上后旧码立即失效，继续书写、翻页等操作会自动续期。连续闲置 48 小时后自动断开，电脑端显示剩余时间。在线检查和网络自行恢复不会延长闲置时间。需要立即断开时点「停止配对」。
- 断网保留原页面，恢复同一可信网络后会自动重连。电脑地址变化、手写页刷新或接收端重启后请重新配对。
- 只重试连接。未确认送达时请先核对电脑预览和目标对话，避免重复提交。

### 电脑端 0.4.8 选哪个 AI

- **Codex** 选好已有对话，点一次「上传」直发全部非空页。
- **多账号搜索**　勾选搜索框上方的「包含本机其他账号的对话」，可从当前系统用户的本地记录查找其他 Codex 账号的对话，按标题、ID 或链接搜索。切换范围后请重新选择目标。新安装默认只显示当前账号，电脑端会记住你的选择。不会切换账号或授予权限，送达以 Codex 回执为准。
- **DeepSeek Harness、Claude Code（测试版）**　Windows 检测到兼容客户端后，选择对应服务即可自动加载可恢复的会话。按标题或 ID 搜索后选中已有对话，或点「＋ 新建对话，后续在此继续」。直发模式下，选定会话会提交当前待发手稿。后续上传沿用同一对话，在电脑预览下方看回答。恢复失败不自动另开、不改投其他服务。
- **使用前**　请先停止原窗口里的操作，避免同时写入。恢复后历史上下文可能随图片交给本机客户端所配置的服务，原窗口可能需要重开才能看到更新。只使用自己信任的账号和客户端。
- 验证环境为 DSH VSCode 内置 server 0.1.5-rc.1 和 npm 安装的 Claude Code 2.1.351。前者支持 deepseek-flash 读图会话，后者使用本机配置的模型和服务。两者均通过本地模拟服务测试。实际使用需要账号支持图片，可能产生费用、保留会话和附件。若等待较久，请先看电脑结果，避免重复计费。

### 手机和平板 0.4.8 手写小技巧

- 底纹在 **A4** 菜单里，可选空白、点阵、横线和方格。月亮菜单选择纸色。扫码版在电脑记忆偏好，安卓版保存在设备上。

- 笔尖越过纸边再回来，不沿边缘拉线。系统取消的触点不留墨点。同一页可分步撤销最近几次清屏。使用支持的笔尾橡皮时，抬笔后恢复原画笔。
- 写了好几页，点纸张下方的页码看缩略图，直接跳到需要修改的那一页。
- 再点一下当前画笔或橡皮，调节粗细或擦除范围。「下一笔画直线」适合画坐标轴，抬笔后自动恢复手写。
- 上传时可以继续写。补写的笔迹留到下次上传，当前这一份保持点「上传」时的样子。

### 第一次使用

1. 将手机或平板和电脑接入自己的可信 Wi-Fi 或个人热点。打开 Windows 接收端，选择对应网卡并生成配对码。
2. 网页版直接扫码打开。APK 也可离线写，需要传稿时用系统扫码复制完整链接，进入「… → 连接 / 更换电脑」粘贴。
3. 只需接收图片时，不要选择对话。默认开启直发，选定 Codex 对话会提交等待中的手稿及后续新上传的内容。希望逐份确认时先取消勾选。
4. 手机用手指写，横滑工具栏找更多工具。点底部「＋」新建一页。手写笔模式下可用手指在页底上滑续页。右端「清屏」只清本页，误触可撤销。「上传」会提交全部非空页。
5. 查看纸张下方的状态。电脑收到和 Codex 入队是两个阶段。回执未确认时，先检查电脑预览和目标对话，避免重复提交。

### 隐私与使用须知

- 仅在可信网络中使用。首次加载网页使用 HTTP，无法防止网络中的主动篡改。请勿做公网端口映射。配对码含临时密钥，请勿转发或截图公开，用完停止配对。
- 默认深色。网页纸色和电脑夜间模式由接收端分别记忆，APK 的纸色在本机保存。手稿仅保留在页面内存，刷新、退出或切换设备前请逐页保存。
- 发送给 Codex 会将手稿交由所选对话处理，可能消耗额度。直发依赖实验性接口。也可以选择复制或导出图片手动使用。
- APK 使用开发者自签名。APK 和 Windows 完整包均可用同版本 SHA256SUMS.txt 核对。若系统安全软件拦截，请先停止安装并核对来源，无需关闭安全防护。

本仓库仅用于分发应用和使用说明。请从 Releases 的 Assets 下载对应文件。GitHub 自动生成的 Source code 压缩包只含下载说明。

## English

**Yibi** turns your phone or tablet into a handwriting pad for Windows. Write formulas, draw graphs and send multiple A4 pages to a selected Codex conversation in one tap. Android APK or a modern mobile browser, including Safari on iPad. Free download, closed-source application. DeepSeek Harness and Claude Code session picker available in beta. The Windows receiver can optionally search local Codex history across accounts. AI usage may incur charges. Use only a trusted local network.
