# CRESCENT · 弦月

**S17AG · Windows x64 VST3 · 0.1.15 预发行**

**一个主旋钮，给不同的歌不同的处理。** 弦月适合想快速把一份混音推进到交付状态的人。Moonlight 可调 0–200%；中段已能明显处理，130% 以上逐渐加重最终限幅，200% 是重处理上限。内部根据输入的动态和频谱判断哪里该动，不把每首歌推向同一条曲线。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/crescent/releases/download/v0.1.15/CRESCENT-0.1.15-Windows-x64.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/crescent/releases/download/v0.1.15/CRESCENT-0.1.15-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/crescent/releases/tag/v0.1.15)

![Moonlight 与输入输出、等响监听](ui-preview.png)

*Moonlight 与输入输出、等响监听*

## 主要功能

- **六区自适应 EQ**：会随输入移动处理重点，持续堆积与一闪而过的瞬态不会被同样对待。
- **六段动态、染色和立体声**：一起工作，不需要逐个调；已有足够动态或过重低频时，不硬加同样的处理量。
- **收尾**：动态共振清理、削峰与真峰限制配合，目标是响起来时仍保留鼓头和段落落差。
- **输入和输出**：双击 Input / Output 的 dB 数字可直接输入。Output 在限幅之后，只调整最终音量；正增益可能让真峰超过限制器上限。
- **试听**：A/B 可以等响比较；按住 **D** 听等响差值，**Shift+D** 听原始差值。差值监听不进导出。

## 高档提示

150% 起不再提示 Sweet Spot。**High Intensity** 表示旋钮在重档；**Pushed** 表示最终限制器持续重压。Limiter GR 不包含前级的动态 EQ、分频压缩或削峰。

## 一个旋钮控制什么

**Moonlight 控制处理意图和力度。** 同一个刻度下，偏厚的混音与偏薄的混音不会套用同一条 EQ 曲线。内部会随输入调整处理的重点和幅度；Input 则是进入这条链前的增益，两者可以独立使用。

1. **适应输入。** 自适应 EQ 会调整各区的处理重点；持续的低中频堆积和偶发的单拍峰值不该触发同样的反应。
2. **塑造动态、纹理与宽度。** 分段动态、染色和立体声处理共同调整音色。旋钮拧高不意味着每个模块都按同一比例拉满。
3. **收尾与输出。** 链中以软削峰分担短峰压力；临近输出时依次做收尾 EQ、动态共振抑制和真峰限制。最后检查的是成品峰值和听感，而不是把所有歌推到同一响度。

## 三种听法

- **鼓点清楚、段落反差大的歌**：循环副歌和前后过渡。重点听鼓头是否仍然利落、安静段到副歌的落差是否还在；不要因为一次孤立峰值就降 Input。
- **低中频密、编曲挤的歌**：加一点 Moonlight 后听人声位置、贝斯尾音和和声的边界。用等响 A/B 排除“更响所以更清楚”的错觉。
- **已经限得很紧的混音**：从很低的力度开始。如果等响后只剩更多硬度或齿音，就退回去。已经在上游失掉的动态不会靠这条链自动回来。

## 监听和导出

**A/B** 用来在相近响度下比较原始与处理后信号；**D** 听等响差值；**Shift+D** 听未等响的原始差值。差值适合定位哪些内容被改变，不适合单独判断音质。导出前以正常处理监听为准。

弦月的适应过程会用到前面的音频。试听时可以循环最密的一段；导出时尽量从歌曲开头开始。如果只导一小段并且从强拍切入，可以在 DAW 里先预留一段真实的前导音频，导出后再裁到目标起点。

## 安装

关闭 DAW，解压插件 ZIP，把完整的 `CRESCENT.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3`。在宿主的插件管理器里重新扫描。不要单独复制文件夹里的二进制。当前发布只提供 Windows x64 VST3。

## 快速上手

1. 插在母带总线末端，播放一段有代表性的音乐。先用 Input 把输入调进容易工作的范围，不用追着单次峰值转旋钮。
2. 从较低的 Moonlight 慢慢加；重点听鼓头、低频和人声有没有变清楚。
3. 用等响 A/B 检查是不是真的更好听，再看输出响度和 True Peak。

## 常见问题

- **力度越高越好？** 不必。让鼓头、段落反差和声像决定力度；等响后区分不出收益，就没有必要再加。
- **为什么换歌后，同一个刻度听起来不同？** 处理依据是当前输入的频谱和动态，Moonlight 不直接等于固定的增益或 EQ 数值。
- **下载哪个文件？** Windows ZIP 是可安装的 VST3；`-source.zip` 是对应版本源码。

## 源码与构建

Windows x64，Visual Studio 2022 C++ 工具链和 CMake 3.21+。源码包内可运行原生测试宿主。请在 [Releases](https://github.com/s17anilamgemini-ai/crescent/releases/tag/v0.1.15) 的 Assets 里选择 **`CRESCENT-0.1.15-source.zip`**；GitHub 自动生成的 `Source code (zip / tar.gz)` 不包含此版本的插件源码。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

A one-knob Windows x64 VST3 mastering plugin with adaptive tonal and dynamic processing and level-matched monitoring. Download the Windows build or the corresponding source archive using the links above.

### Getting started

Insert CRESCENT near the end of the master bus. Set Input independently, loop a representative passage, and bring up Moonlight while listening to the drums, bass and vocal balance. The same setting can act differently on different material. Use matched A/B to judge the result, hold **D** for the matched difference or **Shift+D** for the raw difference. When exporting an excerpt with a sharp entrance, include a short musical lead-in and trim it after rendering if needed.
