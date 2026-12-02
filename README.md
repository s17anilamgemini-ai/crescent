# CRESCENT · 弦月

**S17AG · Windows x64 VST3 · 0.1.9**

**一个主旋钮，给不同的歌不同的处理。** 弦月适合想快速把一份混音推进到交付状态的人。Moonlight 决定处理强度；内部根据输入的动态和频谱判断哪里该动，不把每首歌推向同一条曲线。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/crescent/releases/download/v0.1.9/CRESCENT-0.1.9-Windows-x64.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/crescent/releases/download/v0.1.9/CRESCENT-0.1.9-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/crescent/releases/tag/v0.1.9)

![Moonlight 与输入输出、等响监听](ui-preview.png)

*Moonlight 与输入输出、等响监听*

## 主要功能

- **六区自适应 EQ**：会随输入移动处理重点，持续堆积与一闪而过的瞬态不会被同样对待。
- **六段动态、染色和立体声**：一起工作，不需要逐个调；已有足够动态或过重低频时，不硬加同样的处理量。
- **收尾**：动态共振清理、削峰与真峰限制配合，目标是响起来时仍保留鼓头和段落落差。
- **试听**：Input 独立可调。A/B 可以等响比较；按住 **D** 听等响差值，**Shift+D** 听原始差值。差值监听不进导出。

## 安装

关闭 DAW，解压插件 ZIP，把完整的 `CRESCENT.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3`。在宿主的插件管理器里重新扫描。不要单独复制文件夹里的二进制。当前发布只提供 Windows x64 VST3。

## 快速上手

1. 插在母带总线末端，播放一段有代表性的音乐。先用 Input 把输入调进容易工作的范围，不用追着单次峰值转旋钮。
2. 从较低的 Moonlight 慢慢加；重点听鼓头、低频和人声有没有变清楚。
3. 用等响 A/B 检查是不是真的更好听，再看输出响度和 True Peak。

## 源码与构建

Windows x64，Visual Studio 2022 C++ 工具链和 CMake 3.21+。源码包内可运行原生测试宿主。 请在 [Releases](https://github.com/s17anilamgemini-ai/crescent/releases/tag/v0.1.9) 的 Assets 里选择 **`CRESCENT-0.1.9-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A one-knob Windows x64 VST3 mastering plugin with adaptive tonal and dynamic processing and level-matched monitoring. Download the Windows build or the corresponding source archive using the links above.
