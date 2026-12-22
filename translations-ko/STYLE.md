# Korean translation style

Follow the [shared translation workflow](../tools/TRANSLATE_PROMPT.md) for
fidelity, protected syntax and review. Use [glossary.yml](glossary.yml) for
Korean terminology.

## Voice and usage

Use natural Korean word order and 합니다-style explanations. Reserve 하세요
for instructions in the source. For example, describe a physical condition as
“Rydberg 펄스를 가하는 동안에도 원자는 광집게에 잡혀 있습니다.”
Use concise noun phrases for headings where appropriate, such as
“프로세서 제약을 위반하는 예제”.

Use “Jupyter 노트북” for the interactive document and “노트북 컴퓨터” for
a laptop when the two could be confused. In clear hardware contexts,
“노트북 CPU” is sufficient.

Use ordinary Korean punctuation and spacing. Attach particles naturally to
identifiers and code spans without changing the protected text.

## Terminology in context

Exact API identifiers take precedence:
Simulator, Estimator, Register, Operation, and their plural API page titles keep
their spelling. Distinguish quantum channels (양자 채널) from control channels
(제어 채널), and simulation (시뮬레이션) from emulation (에뮬레이션).
Follow the Korean README's established wording for shared terms: 노이즈,
커플링, 트랜스몬, 네이티브 연산, and 벨 상태. Use 큐디트 for qudit.
When the source introduces the term with an explanation,
use 큐디트(qudit, 다준위 양자 시스템).

## API reference headings

For API sections that list symbols, translate `Reference`, `Detailed reference`,
and `API` as “API 레퍼런스”, matching the API index. For headings that
list other API pages, use “API 레퍼런스 페이지”. This rule does not apply
to citations or programming references such as `RegisterRef`.
