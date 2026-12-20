# 41serum lab · Mac 1.9.26 · Windows 1.9.27

**41serum lab 可以从音频采样中提取音色特征，在 Serum 2 中重建相近的音色，并导出可编辑的预置。**

拖入一段采样，就能生成 Serum 2 预置和配套 MIDI。你可以试听不同版本、比较相似度，再用自己的旋律演奏这个音色。

[Mac 免登录下载页](https://github.com/chensy411/41serum-lab-downloads/releases/tag/v1.9.26) · 展开 Assets，选择对应 ZIP。Source code 仅为本下载页资料。

[下载 Mac 安装与使用手册](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.26/41serum-lab-1.9.26-Guide-ZH.txt)

## Windows · Cubase 原生插件

[Windows 中文安装手册](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.27/41serum-lab-1.9.27-Windows-Guide-ZH.txt)

[下载 Windows x64 VST3 Beta 11](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.27/41serum-lab-1.9.27-Windows-x64-VST3-Beta11.zip)

1. 先确认 Serum 2 VST3 已在 Cubase 授权并能发声。保存工程后退出 Cubase，完整解压 ZIP，查看 00-Start.txt。
2. 可双击 Check-Render.cmd 检查独立渲染。PASS 只表示渲染成功，音色相似度需在插件内查看。
3. 将整个 SerumLabWin.vst3 文件夹复制到 `C:\Program Files\Common Files\VST3`。运行解压目录中的 Check-Install.cmd 核对安装文件。打开 Cubase，在立体声音频轨的 Inserts 搜索 41serum lab。
4. 选择 Example/Bass_120.wav，点击「Bass 短音 · 纯波表」。长单音选「快速生成 · 持续音」。自动渲染会显示总进度、轮次与预计剩余时间。关闭窗口前保存预置和 MIDI。

已通过 Steinberg 的 47 项验证，尚未在 Windows Cubase 工程中实测。若系统拦截，请停止安装。

## Windows · 旧版网页工具

[下载 Windows 中文试用包](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.14/41serum-lab-1.9.14-Windows-Cubase.zip)

1. 右键 ZIP → 全部解压，用 Edge 或 Chrome 打开 41serum-lab.html，点「一键试用 Bass」。
2. 在 5 组结果中下载同一行的预置和 MIDI。也可以拖入自己的 WAV。
3. 在 Cubase 添加 Serum 2 VST3 乐器轨，加载预置并拖入 MIDI。练习音用 120 BPM。
4. 把演奏结果导出为 WAV，回到网页「成品复查」评分。包内 00-Start.txt 有完整说明。

网页版在浏览器本地运行，需要手动导出音频进行评分。

## Mac · 原生插件

- **Cubase** 用 [Mac VST3 Beta](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.26/41serum-lab-1.9.26-Mac-VST3.zip)。已通过 Cubase 12、14 自带扫描器检查，尚未完成完整工程测试。支持拖入文件，暂不支持直接录轨。
- **Logic Pro、Ableton Live** 用 [Mac AU](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.26/41serum-lab-1.9.26-Mac-AU.zip)。

需要 Apple 芯片、macOS 14 或更高版本、原生模式宿主和已授权的 Serum 2 AU。Cubase 演奏还需要 Serum 2 VST3。两个版本均为本地签名测试包，未经过 Apple 公证，若系统阻止安装请停止操作。

1. 保存工程并退出宿主，完整解压，先读包内 00-Start 手册，双击 Install.command。
2. 重新打开宿主，在立体声音频轨的 Inserts 或 Audio FX 中搜索 41serum lab（StudioLab）。
3. 拖入 Example 中的 WAV，选「Bass 短音 · 纯波表」，保存同组预置与 MIDI。
4. 新建 Serum 2 乐器轨，加载预置并拖入 MIDI，练习音使用 120 BPM。

仅提供插件试用下载。请使用自己有权使用的音频。
