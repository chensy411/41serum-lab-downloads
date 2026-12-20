# 41serum lab · Mac 与 Windows 1.9.14

**41serum lab 可以从音频采样中提取音色特征，在 Serum 2 中重建相近的音色，并导出可编辑的预置。**

拖入一段采样，就能生成 Serum 2 预置和配套 MIDI。你可以试听不同版本、比较相似度，再用自己的旋律演奏这个音色。

[免登录下载页](https://github.com/chensy411/41serum-lab-downloads/releases/tag/v1.9.14) · 展开 Assets，选择对应 ZIP。Source code 仅为本下载页资料。

## Windows · Cubase 离线工具

[下载 Windows 中文试用包](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.14/41serum-lab-1.9.14-Windows-Cubase.zip)

1. 右键 ZIP → 全部解压，用 Edge 或 Chrome 打开 41serum-lab.html，点「一键试用 Bass」。
2. 在 5 组结果中下载同一行的预置和 MIDI。也可以拖入自己的 WAV。
3. 在 Cubase 添加 Serum 2 VST3 乐器轨，加载预置并拖入 MIDI。练习音用 120 BPM。
4. 把演奏结果导出为 WAV，回到网页「成品复查」评分。包内 00-Start.txt 有完整说明。

Windows 版在浏览器本地运行，暂不提供 Windows 原生 VST3。已通过 Mac 上的 Chrome 网页测试，尚未在 Windows Cubase 实机验证。

## Mac · 原生插件

- **Cubase** 用 [Mac VST3 Beta](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.14/41serum-lab-1.9.14-Mac-VST3-Beta.zip)。已通过 Cubase 12、14 自带扫描器检查，尚未完成完整工程测试。支持拖入文件，暂不支持直接录轨。
- **Logic Pro、Ableton Live** 用 [Mac AU](https://github.com/chensy411/41serum-lab-downloads/releases/download/v1.9.14/41serum-lab-1.9.14-Mac-AU.zip)。已通过本机 AU 验证。

需要 Apple 芯片、macOS 14 或更高版本、原生模式宿主和已授权的 Serum 2 AU。Cubase 演奏还需要 Serum 2 VST3。两个版本均为本地签名测试包，未经过 Apple 公证，若系统阻止安装请停止操作。

1. 保存工程并退出宿主，完整解压，先读包内 00-Start 手册，双击 Install.command。
2. 重新打开宿主，在立体声音频轨的 Inserts 或 Audio FX 中搜索 41serum lab（StudioLab）。
3. 拖入 Example 中的 WAV，选「Bass 短音 · 纯波表」，保存同组预置与 MIDI。
4. 新建 Serum 2 乐器轨，加载预置并拖入 MIDI，练习音使用 120 BPM。

仅提供插件试用下载。请使用自己有权使用的音频。
