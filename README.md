# CRESCENT · 弦月

**S17AG · Windows x64 VST3 · 0.1.15 正式版**

**一个主旋钮，给不同的歌不同的处理。** 弦月适合想快速把一份混音推进到交付状态的人。Moonlight 可调 0–200%；中段已能明显处理，130% 以上逐渐加重最终限幅，200% 是重处理上限。内部根据输入的动态和频谱判断哪里该动，不把每首歌推向同一条曲线。

[下载 Windows 插件](https://github.com/s17anilamgemini-ai/crescent/releases/download/v0.1.15%2Bsigned.1/CRESCENT-0.1.15-Windows-x64.zip) · [下载对应源码](https://github.com/s17anilamgemini-ai/crescent/releases/download/v0.1.15%2Bsigned.1/CRESCENT-0.1.15-source.zip) · [版本说明](https://github.com/s17anilamgemini-ai/crescent/releases/tag/v0.1.15%2Bsigned.1)

![Moonlight 与输入输出、等响监听](ui-preview.png)

*Moonlight 与输入输出、等响监听*

## 快速上手

1. **先校准输入。** 把弦月放在母带总线末端附近，先保留 Output = 0 dB，播放一段同时有人声、鼓和低频的段落。Input 和 Output 都是 −12 至 +12 dB：拖表头，或用滚轮每格 0.5 dB；双击 **dB 数字** 可输入（Enter 确认，Esc 取消），双击 **INPUT / OUTPUT 标签** 回零。输入表读的是输入增益之后。参考提示大致在 −22 至 −14 LUFS，但这不是硬门槛，更不是成品响度目标；不要为了一个军鼓峰值反复改输入。
2. **先听，再转。** 从 25–50% 听方向；如果差异太轻，再试听 60–80%。把鼓头、人声齿音、贝斯尾音、单声道下的人声与底鼓一起列为检查项。100% 往上仍有变化，不是开关；130% 往上会逐渐额外驱动最终限幅，适合有意追求更紧、更密的听感。
3. **等响对比，再定输出。** 保持同一段落，按住 A/B 或 **A** 听电平匹配后的原声，松手回处理后。确认纹理或清晰度确实更合适后，再用 Output 设置最终电平。正 Output 会抬高真峰，不会让插件多限一点来兜底；用最终的 True Peak 读数核对交付上限。
4. **至少听两遍。** 从稀疏小节听到最密副歌，再做一次完整离线导出。针对短片段，先保留一段真实的音乐前导，再导出并裁掉前导；从强拍冷启动与整曲中间切出的同一拍，可能因为适应历史不同而有差别。

## 信号如何走

```text
DAW 输入 → Input Gain → 六区动态 EQ → 前级音色 / 瞬态与宽带 EQ
                       ↘ 快慢包络、频带能量、瞬态、低频与 M/S 分析
                         └── 控制 EQ、分频、压缩、声场与染色深度

→ 六段动态 → 分段声场 → 线路输出染色 → 低频补偿与内部推力
→ 过采样削峰 / 并联染色残差 → DC 校正 → 收尾 EQ → 动态共振抑制
→ 高档额外驱动 → True Peak 限制器 → Output Gain → 成品电平 / 真峰表

Input Gain 后的干声 ── 延时对齐 ──→ 0% 直通 / A/B 与 DIFF 的参考
```

主处理链为串联；并联的是局部染色和削峰的**差量**，对齐后只加一次，不是三路完整母带相叠。界面没有为每个内部块设独立开关。Moonlight 为 0% 时母带处理直通，但 Input、Output 仍有效；宿主 Bypass 才同时去掉两级增益和母带处理。进入或退出处理、调增益和调旋钮都有平滑，不靠切换宿主延迟解决。

### 分析与自适应 EQ

每个区有三个窄带探针。快、慢功率包络约为 140 ms 和 400 ms；另有约 28 ms 的快通道保护瞬态。约每 25 ms 更新一次目标，用探针加权计算中心频率，按能量集中程度调整 Q。每次还会检查绝对能量、该区占全频的比例以及对相邻频带的突出程度。过短的峰、过低的信号、孤立的主音不会和持续堆积获得同样的处理；相邻区也共用有限的削减空间，避免对一块刺耳频段重复下刀。

| 区域 | 探针频率 | 处理方式 |
| --- | --- | --- |
| 超低频 | 34 / 52 / 77 Hz | 低架；只有持续负担足够大时才削 |
| 低中频堆积 | 174 / 280 / 445 Hz | 钟形；着重过厚的身体感与浑浊 |
| 箱声、鼻音 | 520 / 790 / 1,200 Hz | 钟形；跟随突出点而不是永远挖 790 Hz |
| 存在感、硬边 | 1,900 / 3,000 / 4,450 Hz | 钟形；抑制持续刺耳，尽量留住起音 |
| 齿音区 | 4,920 / 6,260 / 7,860 Hz | 钟形；避免和相邻存在感区重复削减 |
| 空气感 | 7,800 / 10,100 / 13,900 Hz | 高架；通常收着处理，检测到合适余量才有轻微补偿 |

这些是分析锚点，不是六个锁死的频点或交叉频率。音频滤波是拓扑保持（TPT）的状态变量滤波器，平滑改变中心频率和阻尼，而不是直接插值极点或突变系数。检测数据也给六段动态提供分频和阈值的调整依据。前面的动态 EQ 做区域宽带整理，链尾的共振抑制针对分析出的窄峰；两者不是一个固定凹槽的重复叠加。

### 六段动态、立体声和染色

- **六段动态**：阈值相对当前节目能量设置，不是所有素材共享相同阈值和压缩量。低两段选择光电型包络，上面四段用软拐点和增益单元型包络；双声道检测联动，减少由左右不同衰减造成的声像漂移。持续低频占比高时减轻处理，瞬态突出时收住深压缩；旋钮加大时中频至高段更容易获得额外的动态整理。
- **声场**：用 M=(L+R)/2、S=(L−R)/2，把 Side 按频率分成四区。低频 Side 偏重时可收拢；中高带只有在素材和余量合适时才轻度展开。声场块的增益不直接放大 Mid；这不等于整条链保证单声道响度不变，仍要在宿主检查折叠后的平衡。单声道输入不做立体声扩展。
- **染色**：前级与输出线路负责不同性质的纹理；另有按频段工作的非线性并联残差。素材越尖、瞬态越密，或持续低频越多，染色的有效余量越小。旋钮转得更大，不代表每一路还是按同比例增加。

### 等效电路与数字实现

以下是便于读懂响应的**等效模型**。它们不是硬件原理图、某台商用设备的逐元件复刻，也不表示软件能复原一切实际硬件行为。

| 子系统 | 等效关系与源码路径 |
| --- | --- |
| 自适应 EQ | 两个积分状态和阻尼反馈，汇出低通、带通、高通分量；按权重回加原信号得到低架、钟形和高架。实现见 `dsp/AdaptiveBands.h`。 |
| 光电低段 | 软拐点检波驱动两条具有不同时间常数的等效光敏电导支路。一条快，另一条模拟慢恢复；代码以 `G = 1 / (1 + 0.76·fast + 0.24·slow)` 求线性增益。实现见 `dsp/engine/AdvancedMb.h`。 |
| 线路输出染色 | 源端等效串联电阻与漏感进入并联负载/绕组电容；线性 RLC 分支直流归一。另用低频磁通、钳位状态和饱和差量补非线性，过采样后只回加残差。实现见 `dsp/engine/OutputIron.h`。 |
| DC 与收尾 EQ | 约 3 Hz 的一阶 DC 阻断之后是轻量音色收尾：根据余量调整低频修整与空气感，再把信号交给共振抑制。见 `dsp/engine/SkyDcBlock.h`、`dsp/AdaptiveFinish.h`。 |
| 削峰与真峰限制 | 削峰支路在 4× 过采样下生成软膝和染色差量，原信号只做对齐，不反复通过抗混叠低通。最后限制器用延时线、插值真峰检测、双声道共享增益与节目相关释放；内部上限参数为 −1.05 dBTP，检测有额外裕量。见 `dsp/OversampledClip.h`、`meter/MasteringMeter.cpp`。 |

### 为什么 130–200% 听感不同

旋钮不是线性湿干比。较低刻度已经能启动音色和动态整理；处理力度、削峰占比和内部推力走不同的曲线。130% 以上还有一层**进入最终限制器之前**的驱动，逐步加重限幅；而 **Output** 永远是限幅之后的干净增益，不会改变前面检测到的负荷。输出听起来响不等于真的需要更多限制。要保留力度而只是抬一点成品电平，先看剩余真峰余量，而不是盲目继续推主旋钮。

## 监听、提示与导出

| 显示 / 操作 | 意思 |
| --- | --- |
| INPUT / OUTPUT | 读 Input Gain 后的参考响度与 Output Gain 后的成品响度。启动时先显示 LUFS-M，短时值有效后切至 LUFS-S；输出下方的 LU 差值不是积分响度。 |
| TRUE PEAK | 读最终输出附近的峰值，包含 Output Gain 的影响；`OUTPUT OVER` 是超过 0 dBTP 的警示，不代表低于 0 就满足你的交付指标。 |
| LIMITER GR | 只计最后一级限制器，不包括 EQ、多段动态、软削峰或 Output 的衰减。 |
| GENTLE / SWEET SPOT | 在常用刻度，根据处理造成的短时响度提升和限幅压力给出状态。不是音质评判，也不会被 Output 人为推亮。 |
| HIGH INTENSITY / PUSHED | 150% 起不再给 Sweet Spot 推荐。High Intensity 指**旋钮档位**；Pushed 指**真的持续限幅**，不是一次峰值。检测看约 400 ms 内实际衰减超过约 2.5 dB 的占比，并有进入与退出的滞后。 |
| A/B / A | 按住听对齐且电平匹配的原声；若原声太热、再增益会逼近上限，可能提示 Match limited，不能当完全等响。 |
| DIFF / D / Shift+D | 按住 D 听对齐并等响后的差值，按住 Shift+D 听未等响的原始差值；可帮助定位齿音、低频尾部等被改动的位置。两种 DIFF 都可能为监听安全而衰减。差值大不等于更好听。 |

A/B、DIFF 不写进离线导出；实时回录可能记录到试听信号。进行实时打印前先松开所有试听键。插件向宿主报告固定延迟：44.1 / 48 / 96 kHz 下分别为 184 / 196 / 340 样本。输出检查建议以实际导出为准，特别是宿主重采样、有后级插件时，以及 Output 为正增益时。

## 三个实用起点

| 素材 | 尝试 | 应该听什么 |
| --- | --- | --- |
| 拍点清楚、强弱差大 | 从 25–45% 开始，比较副歌和前一段过渡 | 底鼓与军鼓的前沿仍在，段落落差没有被拉平。单次峰值不必追。 |
| 低中频密、编曲挤 | 先试 40–70%，再做等响比较；如果持续低频仍过重，先回混音调整 | 人声位置是否更稳、贝斯尾巴是否缩短、和声之间是否有空间，而不只是响了一点。 |
| 已经很紧或有尖齿音 | 低刻度起步，先不要加正 Output；按 D 定位，再回正常监听判断 | 如果差异只有更硬或齿音更突出，就退回。已经在上游限掉的动态不会自动恢复。 |

百分比只是可重复的试听起点，不是预设。偏宽的处理也要用单声道确认；高档听着更响时，优先等响比较之后再决定。

## 安装与旧工程

关闭 DAW，解压 Windows ZIP，把完整的 `CRESCENT.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3`。不要只复制里面的二进制。将旧包备份到**扫描目录之外**，同一宿主不要扫描两个版本；回到宿主重扫，点击插件标题确认版本。发布提供 Windows x64 VST3，支持单声道 / 立体声及 32-bit float 音频缓冲。

旧工程会保留原先的旋钮百分比。旧自动化仍控制 0–100%；新录制要超过 100% 时，选择新 **Moonlight** 参数，不要同时开两条轨。数字相同不等于旧版本声音完全相同，已有交付工程建议保留原二进制及干净的参考导出。

## 源码与构建

请从 [v0.1.15 Releases](https://github.com/s17anilamgemini-ai/crescent/releases/tag/v0.1.15%2Bsigned.1) 的 Assets 获取 **`CRESCENT-0.1.15-source.zip`**；GitHub 自动附加的 `Source code (zip / tar.gz)` 不包含插件源码。Windows x64 下使用 Visual Studio 2022 C++ 和 CMake 3.21+：

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

输出包在 `build/deliver/Release/CRESCENT.vst3`。源码内的原生测试宿主可以验证处理/参数及界面；某个 DAW 对旁通、自动化和选区导出的行为仍应在该宿主中确认。

## 许可证

原创代码采用 [AGPL-3.0-only](LICENSE)。第三方组件保留各自的许可证和署名，详见源码包里的 `THIRD_PARTY_NOTICES.md`。

## English

CRESCENT is an adaptive one-knob mastering VST3 for Windows x64. Start at 25–50%, compare through a loud and a quiet section, and use matched A/B before choosing your final level. Gain trims are independent: Input changes what the engine sees; Output follows the limiter and can raise final true peaks. Double-click the dB value for direct entry or its label to reset.

The processing path is adaptive EQ → voicing/transient shaping → six-band dynamics → stereo field and line coloration → oversampled clipping → DC correction and finishing EQ → narrow resonance attenuation → true-peak limiting → Output. The high end of the 0–200% range intentionally adds pre-limiter drive above 130%; High Intensity is a dial position, while Pushed reflects sustained limiter action. Hold **A** for the level-matched original, **D** for the matched difference, or **Shift+D** for the raw difference. Audition is not printed in offline exports. Render with real musical lead-in when starting at a hard cut, and verify the final true peak on the rendered file.
