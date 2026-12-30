# ASD-STE100-ZH：受控中文写作技能

本仓库是 [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) 的纯中文改造版。它按 ASD-STE100（Simplified Technical English，航空业受控英语标准）的「消除歧义」原则改写含糊、啰嗦的中文技术文本。

目标读者是**没有追问机会的下游**：另一个 agent（自动化代理）、翻译管线、非母语读者，或半年后的你。

## 改造思路

ASD-STE100 只定义了英文标准，不存在官方中文受控词表。英文常栽在多义词与从句结构，中文常栽在虚动词名词化、套话、同义轮换和长句串联。

本仓库采用「保留解析引擎、重写规则层」路线：

- 保留 `scripts/ste-lint.py` 的 CommonMark/GFM 解析与屏蔽引擎。它跳过围栏代码块、跨行行内代码、HTML 块、链接、表格分隔、引用块与 YAML frontmatter。
- 按中文失败模式重写规则层。默认句长上限为 **40 字/词**（说明句），指令句支持 **`--max-chars 25`**（汉字计 1，英文或数字词计 1）。
- 词汇规则仅作**方向性建议**，不复制 ASD 官方约 900 词英文词表。

## 前后对照

| 改写前 | 改写后 |
|---|---|
| 「本工具将会尝试对已经配置好的各个后端进行状态同步，如果检测到冲突，则会根据所设置的策略对其进行处理；否则将把冲突提交人工复核。」 | 「本工具将尝试同步已配置后端的状态。若发现冲突，本工具按已配置策略处理冲突。否则，本工具将冲突提交人工复核。」 |
| 「在处理您的请求时可能发生了错误，原因可能是预期的数据格式存在某种不匹配，这可能是由客户端版本过旧所导致的。」 | 「处理请求时可能已出错。原因可能是数据格式与预期不一致。客户端版本过旧可能导致此问题。」 |

注：第二条改写保留了情态词「可能」和状态体貌「已」（表示当前状态）。

更多示例（规则说明与 4 组 agent 输出实战）见 [`examples/before-after.md`](examples/before-after.md)。

## 安装

### 通过 skills CLI 安装

```bash
npx skills add bender2333/asd-ste100-skill
```

### 克隆到 Claude Code 技能目录

```bash
git clone https://github.com/bender2333/asd-ste100-skill ~/.claude/skills/asd-ste100-zh
```

## 用法

```text
把这段工具描述改写清楚
按受控中文改写这条报错，防止 agent 误读
给这段 agent 间指令消歧义
```

默认只返回改写后的正文。需要查看命中的规则时，加一句「给我看 diff」或「违反了哪些规则」。技能会输出「违反的规则 / 原文 / 改写后」表格。

## 工作方式

1. 选档：**Strict（严格）** 用于指令句（含程序步骤）、报错、工具描述与安全文本（上限 ≤ 25 字/词）。**中文-顺（STE-flavored）** 用于 README、PR 描述与说明句（上限 ≤ 40 字/词，词汇规则只提示不锁死）。
2. 通读原文，确认必须保留的事实、条件、范围与情态强度。
3. 逐句检查规则表与 6 类高频问题。长文档或需批量检查硬违规时，运行 `scripts/ste-lint.py` 做机械首查。
4. 改写违规句，保留全部原意与情态。缩短会丢精度时保留原文，并在正文后附一行 `保留原样：` 说明原因。

## 确定性 Linter

`scripts/ste-lint.py` 仅依赖 Python 标准库（Python 3.8+）：

```bash
python scripts/ste-lint.py 文件.md                 # 默认上限 40 字/词
python scripts/ste-lint.py --max-chars 25 文件.md  # 指令句用 25 字/词上限
python scripts/ste-lint.py --baseline 28 SKILL.md  # 基线模式（容忍 28 处既有硬违规）
python scripts/ste-lint.py --disable vague-word,synonym-rotation 文件.md
python scripts/ste-lint.py --json 文件.md          # 输出 JSON（含 units、max_chars）
python scripts/ste-lint.py --list-rules            # 查看全部 12 条规则与级别
python scripts/ste-lint.py --selftest              # 运行内置自检
```

### 规则一览

| 规则 ID | 级别 | 检查内容 |
|---|---|---|
| `semicolon` | 硬违规 | 全角 `；` 与半角 `;`（ASD-STE100 Rule 8.1） |
| `nominalization` | 硬违规 | 虚动词名词化（进行/作出/做出/加以/予以/给予/开展 + 动作名词） |
| `marketing-adjective` | 硬违规 | 营销形容词（`无缝`、`强大`、`赋能`、`闭环`、`极致`等） |
| `empty-phrase` | 硬违规 | 套话（`需要注意的是`、`值得一提的是`、`在一定程度上`等） |
| `long-sentence` | 硬违规 | 超出 `--max-chars`（默认 40，汉字计 1，英文或数字词计 1） |
| `synonym-rotation` | 硬违规 | 同文档混用可互换的同义词（含前后缀屏蔽，不合并错误/异常/报错/故障） |
| `dangling-conjunction` | 硬违规 | 列表项末尾悬空连词（中文连词及英文 `and`/`or`，豁免总和、波及等） |
| `passive-voice` | 建议 | 可能的被动语态（`被……`，排除被动/被窝/被子/被告/被褥） |
| `compound-aspect` | 建议 | 复合体貌（`已经……了/过`、`正在……中/着`） |
| `vague-word` | 建议 | 含糊词（`相关`、`有关`、`若干`、`一些`、`适当`等） |
| `halfwidth-punct` | 建议 | 中文字符之间混用半角 `, : ! ?`（`;` 仅由 `semicolon` 报告，不重复计数） |
| `dash-join` | 建议 | 破折号串联（`——`） |

**永不标记情态词**（可能、也许、大概、有时、倾向于）：置信度属于内容，不是文风。

### 内置测试夹具与仓库文档检查

- `examples/linter-edge-cases.md` 是内置测试夹具（固定输入文件），刻意包含 2 处悬空连词。运行 `python scripts/ste-lint.py examples/linter-edge-cases.md` 应报出 2 处 `dangling-conjunction`。linter 会忽略围栏代码块内的条目。
- `SKILL.md` 的规则表和清单引用了禁用写法，本身不会零违规。运行 `python scripts/ste-lint.py --baseline 28 SKILL.md` 可验证其当前硬违规基线。

## 局限与边界

- Linter 只做机械结构检查：
  - 不对比原文与改写结果。
  - 不判断情态强度是否变化。
  - 不证明语义完全保留。
  - 不检查名词短语层数（避免无词性标注带来的高误报）。
- 本技能只改善表达形式，不改善内容质量。空话改写后仍是短的空话。
- 本技能不用于创意、营销、文学文案，也不作为航空/国防认证工具。

## 参考与许可

- 规则分类与解析引擎上游：[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill)（MIT）
- [ASD-STE100 官方网站](https://www.asd-ste100.org/)（[下载申请页](https://www.asd-ste100.org/STE_downloads.html)）
- 规则映射详解见 [`references/writing-rules.md`](references/writing-rules.md)

MIT License，保留上游版权声明，见 [LICENSE](LICENSE)。
