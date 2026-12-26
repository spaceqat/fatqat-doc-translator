# Simplified Chinese translation style

Follow the [shared translation workflow](../tools/TRANSLATE_PROMPT.md) for
fidelity, protected syntax and review. Use [glossary.yml](glossary.yml) for
Chinese terminology.

## Voice and usage

Use concise written Chinese. Prefer concrete subjects and verbs. For example,
“施加里德堡脉冲时，原子仍由光镊夹持” describes the physical condition
without turning it into advice such as “到位后先别放下原子”.
Keep established headings such as “从原子轨迹还原量子线路”.

Use “Jupyter Notebook” for the interactive document and “Notebook” on later
mentions when clear. Use “笔记本电脑” for a laptop, including “笔记本电脑的 CPU”.
Avoid the ambiguous standalone “笔记本” in either context.

Use full-width Chinese punctuation in prose. Keep half-width characters in
code, paths and numbers. Leave a space around inline code, Latin words and
numbers next to Chinese text, but no space next to full-width punctuation.

Avoid “构建” in Chinese prose. Choose a concrete verb for the action: 编写 a
Program or circuit, 创建 an object, 生成 a schedule or matrix, 建立 a model,
实现 a gate, and 制备 a quantum state. For documentation output, use 生成文档
or 更新预览. Keep code identifiers such as build_template() unchanged.

## Terminology in context

An API name such as `Estimator` takes precedence over the generic term 估计器.
For eager execution, say that execution has finished when the Job is returned.
Avoid “急切执行”. A hardware profile (设备模型) defines supported operations,
resources and connectivity rules. Use “硬件约束模拟” in headings and navigation
for hardware-profile simulation, and “硬件约束模拟器” for the simulator.
Do not imply a configuration file or a pulse-level physical model.
Use 综合征 for syndrome, 复苏 for quantum revival and 淬火 for quantum quench.

Use “线路” for a quantum circuit. Avoid “电路” and “量子电路”. Keep
`QuantumCircuit` unchanged. Use standard terms such as 量子态、密度矩阵、
哈密顿量、可观测量 and 期望值. Where needed, disambiguate a term on first
use with its English equivalent in parentheses.

Distinguish quantum channels (量子信道) from control channels (控制通道).
Use 模拟器 and 模拟 for simulator and simulation, 仿真器 and 仿真 for
emulator and emulation. Keep the class name `Simulator` unchanged.

Keep class names in API titles and navigation labels. Where the source
includes a description, use a form such as “Estimator：计算期望值”.
Use Registers and Operations for their API page titles; keep Register and
Operation when referring to API objects or types. In user-guide prose, use
the specific meaning when clear: 量子门, 旋转, 测量, or 脉冲块. Do not turn
every Operation into a gate: reset, atom placement, and pulses also belong
to this API. Generic quantum/classical registers may remain 量子/经典寄存器;
preserve the source’s explanation of their role as grouped program resources.
Do not change unrelated words such as 操作数, 操作系统, or 注册.

For terms with several meanings, use the `contextual_terms` section of
`glossary.yml`. In particular, use the concrete term for a register member
when its type is clear, and describe what a `RegisterView` selects.
For quantum-state population, avoid 布居. Describe the probability of
occupying the relevant level or state, using the glossary's population
entries to distinguish occupation from transfer.

Reuse established navigation labels when English wording changes without
changing the topic. In headings for case studies, name the physical
behavior being studied when that is clearer than a literal translation.

## API reference headings

For API sections that list symbols, translate `Reference`, `Detailed reference`,
and `API` as “API 参考”, matching the API index. For headings that
list other API pages, use “API 参考页”. This rule does not apply
to citations or programming references such as `RegisterRef`.
