# MuseCanvas 无限画布 · Windows 本地部署版

把 Muse 接入无限画布：一张画布上做图、做视频、合成成片，再交给 Agent 一句话全自动完成。

- **Muse 接入无限画布**：账号流量池，多个账号并行出图、出视频，任务自动分流；可选老接口（浏览器）或新接口（直连，不开浏览器）。
- **画布里直接做图、做视频**：脚本、分镜、提示词、参考图、视频自动连线排布，选段合成，导出成片。
- **参考图复刻风格**：上传参考图，复刻画面风格。
- **Agent 全自动**：一句话全自动生成，批量生成分镜和视频，可以一直续写、一直生成内容。
- **本地运行**：装在自己的电脑上，作品和数据都在本机。

QQ 技术交流群：**1137838298**（进群备注「AI时代」）

[ai.fylmlgsb.xyz](https://ai.fylmlgsb.xyz)

**Windows 最新版 0.24.1（12 月 18 日）**：[下载安装包](https://github.com/fangrui202575/muse-canvas-deploy/releases/download/v0.24.1/MuseCanvas-0.24.1-Setup.exe)，下载后双击就能装。也可以下载 [ZIP 版](https://github.com/fangrui202575/muse-canvas-deploy/releases/download/v0.24.1/MuseCanvas-0.24.1.zip)，解压后双击里面的 `MuseCanvasSetup.exe`。两个内容一样，下一个就行。

**Mac 最新版 0.24.1（M 芯片）**：[下载](https://github.com/fangrui202575/muse-canvas-deploy/releases/download/v0.24.1-mac-arm64/MuseCanvas-0.24.1-mac-arm64.zip)，解压后双击 `双击安装.command`。

全新安装和覆盖升级用同一个包，不需要先装旧版，画布、账号和素材都会保留。更新内容见 [Windows 说明](https://github.com/fangrui202575/muse-canvas-deploy/releases/tag/v0.24.1) 和 [Mac 说明](https://github.com/fangrui202575/muse-canvas-deploy/releases/tag/v0.24.1-mac-arm64)。

**升级前：** 等正在跑的任务做完，关掉画布网页，从右下角托盘退出软件，再双击安装。安装失败时，先卸载旧版（选保留数据），再安装。

**下载或安装被拦时：** 360 等杀毒软件可能会误拦。请选「允许」，或把 MuseCanvas 加入信任；还不行就先退出杀毒软件，装完再打开。

以前各版本的更新记录见 [历史版本记录](%E5%8E%86%E5%8F%B2%E7%89%88%E6%9C%AC.md)，旧版本已停止下载。

已做自动化测试、安装和升级测试。真实 Muse、豆包账号上的生成仍须使用者本人验收；不能把“已连接”当成全部功能可用的证据。

## 复制给 AI 的安装指令

```text
请读取 https://github.com/fangrui202575/muse-canvas-deploy 的 DEPLOY.md 和 manifest.json，在我的 Windows 电脑上安装对应的 MuseCanvas Windows 基础发布包。先确认程序目录、数据目录和实际使用的 Windows 账号；未经我同意不要默认占用 C 盘、停止其他程序、删除旧数据或发起消耗额度的模型/生成测试。下载后核对 SHA-256，严格按说明安装；账号登录由我本人完成。最后分别报告通过、未通过、未测试的项目，不要只凭“已连接”宣布成功。
```

## 千问声音复刻（可选）

需要本机配音时，打开画布的配音面板，软件会告诉你这台电脑用哪个版本：

- N 卡版：RTX 20～50 系显卡。
- 通用版：A 卡、Intel 显卡或没有独立显卡。

从面板里的网盘按钮下载对应版本的全部分卷，再在面板里选中这些文件，就会自动安装。不装千问也能用在线配音。麦克风语音转文字已包含在安装包里。

## 手动安装

1. 从本仓库 [Releases](https://github.com/fangrui202575/muse-canvas-deploy/releases) 下载 `MuseCanvas-<版本>.zip`，核对 manifest 的大小和 SHA-256，解压到任意位置（压缩包里只有一个 `MuseCanvas-<版本>` 文件夹，解压到哪都不会散落文件）。
2. 最简单的方式：打开解压出来的 `MuseCanvas-<版本>` 文件夹，双击 `MuseCanvasSetup.exe`，它会自己判断是新装还是升级；全新安装时会列出磁盘让你选（推荐剩余空间最大的非系统盘），确认后装好并启动。

   想指定安装位置时，在解压目录运行，路径和账号按实际情况修改：

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install.ps1 -Destination 'D:\Apps\MuseCanvas' -DataDirectory 'D:\MuseCanvasData' -ForUser $env:USERNAME
   ```

3. 实际使用者在自己的 Windows 桌面会话双击 MuseCanvas 快捷方式。不要从 SSH 或会话 0 启动日常服务。
4. 用自己的 Muse 账号接入生成池；用自己的 Codex / Claude 账号或 API Key 接入 Agent。

升级时 `-Destination` 指向旧安装，省略 `-DataDirectory` 即继承旧数据目录。不要先删旧安装、数据或浏览器资料。详见 [DEPLOY.md](DEPLOY.md)。

## 联网说明

- 软件每 6 小时向 `https://license.fylmlgsb.xyz` 检查一次软件状态、公告和是否有新版本，询问新版本时会带上软件版本和一个匿名安装编号。这个编号由设备信息单向计算得出，无法反推设备，也不和任何账号信息关联，只用来统计大约有多少台电脑在用；不含账号、作品或提示词。服务器和所有网站一样，能看到请求来源的 IP 地址。
- 本软件是独立的第三方工具，与 Meta、Muse、豆包及其他 AI 平台没有关联，也未获它们授权。软件通过自动操作网页使用你自己的账号，**平台的服务条款可能不允许这种方式，平台有权限制或关闭账号，风险由使用者自行承担**；建议使用单独注册的账号。

## 功能与前提

| 功能 | 需要什么 |
| --- | --- |
| 画布、视频预览、选段合成、导出 | 包内环境与已有素材 |
| 生图、生视频 | 自己的 Muse 账号、额度和可达网络；老接口、新接口用同一批账号 |
| Codex Agent | 包内 Codex 运行时及自己的账号/额度 |
| Claude 会员 Agent | 在 Agent 模型页一键安装官方 Claude Code，再用自己的会员登录 |
| Agnes / 其他 API Agent | Claude Code（同上一键安装）、自己的 Key、正确协议和模型 ID |
| 豆包生图、生视频（可选） | 在流量池页面登录自己的豆包（免费版最多 5 个账号）；豆包弹出人机验证时需要你本人在窗口里完成；图片带豆包水印，视频时长和比例以当前账号在豆包视频专用页显示的选项为准。豆包《用户协议》不允许把生成内容用于商业用途，请自行判断 |
| 本地语音转文字 | 已包含 faster-whisper-small 模型，开箱可用（本地转写） |

Agnes 选 **OpenAI 兼容格式**，无需 CC Switch。其他供应商按实际文档选择 OpenAI 或 Anthropic 格式。程序传递所选模型 ID，不自动切换其他模型；供应商的最终映射和计费以其返回及账单为准。

Windows 10/11 x64，安装盘至少 5 GB 空间及后续素材和备份空间，Chrome 或 Edge。Node、Python 环境和 FFmpeg 已包含；Claude Code 是 Anthropic 的软件，不能随包分发，模型页提供一键安装（约 160 MB，校验官方签名）。

## 再次发布同一条视频

需要把同一条视频重新发到同一账号时，在画布再次点击发布，也可以请许愿池 Agent 再发一次。之前的结果和本次结果会分别记录，可在「发布账号」页查看。「待核对」表示平台还没有确认那一条。网络重传同一次提交会返回原任务，各账号的平台规则和发布间隔仍然适用。

## 数据和隐私

`instance.json` 记录数据目录；该目录保存本机凭证、设置及作品相关数据。不要公开运行数据。发布包不含账号、密钥、Cookie、作品或浏览器登录态。

服务监听本机回环地址。云端功能会把指令、上下文和选用素材发送给选中的供应商。OpenAI 协议适配器临时运行于回环地址，任务结束后关闭；其输入 token 计数是估算，不能用作账单核对。

第三方组件按各自许可分发，见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
