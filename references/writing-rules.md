# ASD-STE100 写作规则与中文化说明

本文件概括 ASD-STE100（Simplified Technical English）的公开规则类别，并说明本技能如何将这些原则映射为受控中文写作规则。本仓库不包含标准正文，也不复制其约 900 词官方英文词表。如需航空/国防认证级标准文本，请向官方网站申请免费下载。

## 什么是 ASD-STE100

ASD-STE100 是一种受控自然语言，最初发布于 1986 年（AECMA Document PSC-85-16598）。它现由欧洲航空航天与国防工业协会（ASD）下的 STEMG 维护。标准自 Issue 6（2013）起可免费申请下载，当前版本为 Issue 9（2025 年 1 月）。

核心结构：

- **9 节共 53 条写作规则**：覆盖选词、语法、句法结构与文风。
- **官方受控词表**：约 900 个核准英文词（一词一义、一词一词性），以及约 1,200 个禁用词与替换建议。
- **术语扩展机制**：允许组织在基础词表之外维护本领域的核准技术名词与动词表。

## 英文规则 ↔ 中文失败模式映射

ASD-STE100 只定义了英文标准，不存在官方中文受控词表。中文化不是逐字翻译，而是把同一条「消除歧义」原则映射到中文的高频失败模式：

| 上游 ASD-STE100 类别 | 英文高频坑 | 中文高频坑 | 本技能做法 |
|---|---|---|---|
| 一词一义 / 一词一词性 | `check / verify / confirm` 混用；`oil` 兼作名/动 | 用户/客户/使用者混用；检查/校验/核对混用 | 降级为**方向性规则**；linter 只检同文档内同义轮换，不合并语义不同的概念（如错误/异常/报错/故障） |
| 动词优先（Rule 3.7） | `perform an analysis of` | 虚动词名词化：`进行/作出/加以/予以 + 动作名词` | 硬规则 `nominalization`：直接改为动词 |
| 禁用短语动词（Rule 9.3） | `take off`、`spin up` | 中文无对应语法；但常见空洞套话与营销词 | 用硬规则 `empty-phrase` 与 `marketing-adjective` 替换 |
| 简单时态 | 现在完成时（`have received`） | 复合体貌（`已经……了/过`、`正在……中/着`） | 建议规则 `compound-aspect`：无当前相关性时简化；承载状态或情态时保留 |
| 主动语态 | `is deleted by the agent` | 被动式 `被……` | 建议规则 `passive-voice`：施事明确时用主动语态 |
| 一句一动作与句长上限 | 指令 ≤ 20 词，说明 ≤ 25 词 | 长句串联（分号、破折号、多层定语/从句） | 指令 ≤ 25 字，说明 ≤ 40 字（linter 默认 40，可传 `--max-chars 25`） |
| 禁用分号（Rule 8.1） | 半角 `;` | 全角 `；` 与半角 `;` | 硬规则 `semicolon` 两者均拦截 |
| 名词短语堆叠（≤ 3 词） | 4+ 词英文名词串 | 多层修饰名词串（如「高压燃油泵进口阀门总成」） | 人工/模型检查（不做无词性标注的正则硬检，避免高误报） |
| 不省略成分 | 省略主语、冠词导致歧义 | 缺主语/范围限定（如「未备份将丢失」） | 人工/模型检查，补齐对象与条件 |
| 段落与列表结构 | 单主题、≤ 6 句、序列用列表 | 多主题长段、步骤挤在一句 | 规则表要求 + `dangling-conjunction` 检查未闭合列表项 |
| 标点与清晰度 | 英文标点一致性 | 中文语境混用半角 `, : ! ?`、破折号串联 | 建议规则 `halfwidth-punct`、`dash-join` |
| 含糊词 | — | `相关 / 有关 / 若干 / 一些 / 适当 / 等等 / 大致` | 建议规则 `vague-word` |

## 两条硬约束

1. **情态永不弱化或升级**：`可能`、`也许`、`大概`、`有时`、`倾向于` 表达作者的置信度。置信度属于内容，不是修饰。删掉情态词换取短句会篡改结论。linter 永不标记情态词。
2. **不凭空增补事实**：改写只调整形式，不添加原文未陈述的原因、频率、机制或额外动作。

## 为什么「错误 / 异常 / 报错 / 故障」不放进同义组

与上游 `error / fault / failure` 一致，这四个词在工程语境里指向不同对象：错误状态、程序异常、对外错误输出、硬件或服务故障。把它们合并为同义组会抹平语义差异。因此 `scripts/ste-lint.py` 的 `SYNONYM_GROUPS` 不包含这组词。

## 为什么保留 CommonMark/GFM 解析引擎

`scripts/ste-lint.py` 复用上游经多轮修复的 Markdown 解析与遮蔽逻辑，在检查规则前先遮蔽：

- 围栏代码块（反引号与波浪线，含引用块与列表项内嵌围栏）
- 跨行行内代码段、转义字符、字符实体、HTML 块与注释
- Markdown 链接目标、引用标题、尖括号自动链接、GFM 裸 URL
- Markdown 表格分隔符与单元格边界
- YAML frontmatter（仅检查 `description` 字段）

这样可以显著降低在复杂 README、嵌套列表和含代码文档里的误报率。

## 参考来源

- [ASD-STE100 官方网站](https://www.asd-ste100.org/)
- [ASD-STE100 — 关于 STE](https://www.asd-ste100.org/about_STE.html)
- [ASD Europe — Simplified Technical English](https://www.asd-europe.org/standards-specifications/simplified-technical-english/)
- [Simplified Technical English — Wikipedia](https://en.wikipedia.org/wiki/Simplified_Technical_English)
- [TechScribe — ASD-STE100 Simplified Technical English](https://www.techscribe.co.uk/techw/asd-simplified-technical-english.htm)
- [SKYbrary — Simplified Technical English (STE)](https://skybrary.aero/articles/simplified-technical-english-ste)
- 上游英文版技能：[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill)（MIT）
