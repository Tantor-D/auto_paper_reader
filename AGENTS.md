# AGENTS.md

## 项目说明

本项目用于管理 Zotero PDF 库对应的论文精读笔记和配图。`papers/` 是 Zotero 管理的 PDF 目录，也是本项目的只读事实来源；本项目只管理笔记及其图片，不管理 PDF 文件本身。

## 目录约定

设 `papers/` 中某篇论文的实际路径为：

```text
papers/<related_path>/<file_stem>.pdf
```

对应产物统一存放为：

```text
deep_paper_notes/
  <related_path>/
    <file_stem>.md
  A_all_pics/
    <file_stem>/
      <pics_name>.png
      <pics_name>.jpg
```

- `<related_path>` 是 PDF 相对于 Zotero PDF 库根目录的目录部分，必须原样映射到 `deep_paper_notes/` 下；不得写入绝对路径，也不要包含 `..`。
- `<file_stem>` 是 PDF 去掉 `.pdf` 扩展名后的原始文件名。笔记扩展名必须为 `.md`，而不是 `.pdf`。
- `papers/` 及其所有内容只允许读取。任何程序或工作流都不得在其中创建、修改、移动、复制、重命名或删除文件和目录。
- 不得为 PDF 重新设计或规范化文件名。`<related_path>` 和 `<file_stem>` 必须以 `papers/` 下实际存在的路径与文件名为准，包括其中原有的空格、大小写、连字符和其他合法字符。
- 只有笔记目录可以由本项目创建和管理。笔记路径必须镜像 PDF 的实际相对路径，笔记文件名必须与 PDF 的实际文件名对齐，仅将扩展名 `.pdf` 替换为 `.md`。
- 笔记目录镜像 Zotero 的相对目录结构；图片则统一集中在 `deep_paper_notes/A_all_pics/` 下，并按 `<file_stem>` 分目录。
- 图片必须使用通用 Markdown 图片语法，并采用以 `/deep_paper_notes/` 开头的项目根相对路径，使笔记在项目内移动后仍能定位图片，也便于通用 LLM 和 Markdown 工具读取；禁止使用 Obsidian 的 `![[...]]` 嵌入语法。例如：

  ```md
  ![figure_1](/deep_paper_notes/A_all_pics/Attention_Is_All_You_Need/figure_1.png)
  ```
- `deep_paper_notes/` 中只保存最终 Markdown、`A_all_pics/` 和必要的镜像目录。抽取文本、source manifest、JSON/JSONL、草稿、lint 结果及其他中间产物统一放在 `tmp/`。
- 若 Zotero 库中不同路径存在同名 `<file_stem>.pdf`，会导致图片目录冲突。此时图片目录改用 `<file_stem>__<Zotero_item_key>`；笔记中的所有图片链接也必须使用该目录名。

## 默认论文阅读行为

当用户以自然语言提出“读这篇论文”“阅读 xxx 文章”“给这篇论文做笔记”“总结/精读某篇论文”等请求，且没有明确指定其他 prompt、输出格式或保存路径时，必须自动采用以下默认行为，不需要再次询问用户保存到哪里：

1. **默认 prompt**：读取项目根目录的 `default_prompt.md`，并将其作为论文笔记的唯一默认写作 prompt。不得继续寻找或使用旧文件名 `prompt_own.md`。默认工作流完全依据本文件和 `default_prompt.md` 执行；PDF 解析、证据抽取、图表处理、校验和复核由主 Agent 与论文专属 subagent 直接完成，不依赖额外的论文笔记工作流。
2. **默认执行单元**：每篇论文交给一个独立 subagent 阅读和起草；一个 subagent 原则上只处理一篇论文。主 Agent 负责确定 PDF、给出路径与约束、检查结果、修订并完成最终保存。用户指定单篇论文时，只处理该论文；此时不执行 `default_prompt.md` 中面向批处理场景的“递归扫描全部 PDF”“为全部论文建立映射”或“生成 `paper_notes/README.md`”等要求。只有用户明确要求批量阅读时，才启用这些批处理步骤。
3. **默认证据要求**：subagent 必须阅读整篇 PDF，包括摘要、引言、相关工作、方法、实验、结论，以及与方法、数据或实现相关的附录。不得只依据标题、摘要、已有笔记或网页简介生成内容。
4. **默认论文定位**：用户给出 `papers/` 下的路径时直接使用该文件；用户只给出文件名、标题或简称时，主 Agent 先在 `papers/` 中只读递归查找。仅有一个可信匹配时自动继续；存在多个同等匹配时才向用户确认，不得任意选择。
5. **默认笔记路径**：根据 PDF 在 `papers/` 中的实际路径自动计算，不向用户追问：

   ```text
   PDF:  papers/<related_path>/<file_stem>.pdf
   笔记: deep_paper_notes/<related_path>/<file_stem>.md
   ```

   例如：

   ```text
   papers/LLM/Foundation_Model/example.pdf
   -> deep_paper_notes/LLM/Foundation_Model/example.md
   ```

6. **默认图片路径**：最终被笔记实际引用的图片统一保存到：

   ```text
   deep_paper_notes/A_all_pics/<file_stem>/
   ```

   Markdown 中使用项目根相对链接：

   ```md
   ![图片说明](/deep_paper_notes/A_all_pics/<file_stem>/<pics_name>.png)
   ```

7. **默认中间产物路径**：PDF 文本抽取、source manifest、JSON/JSONL、草稿、lint 和复核结果全部写入 `tmp/`，不得混入 `deep_paper_notes/`，更不得写入 `papers/`。
8. **同名 PDF 冲突**：若不同 `<related_path>` 下存在同名 PDF，图片目录自动改为 `<file_stem>__<Zotero_item_key>`；如果无法取得 `Zotero_item_key`，主 Agent 必须选用稳定、无冲突且可回溯实际 PDF 的目录名，并在最终报告中说明。笔记路径仍按 PDF 的真实相对目录镜像保存。
9. **已有笔记处理**：如果默认目标笔记已存在，先检查内容。内容已经完整且符合 `default_prompt.md` 时，不做无意义重写；不完整时在保留有价值人工内容的前提下补充或改进。除非用户明确要求，不覆盖名称不同的人工版本，例如带 `_my_own`、`_draft` 等后缀的笔记。
10. **默认验收**：主 Agent 必须检查 PDF 与笔记对应关系、关键数字、公式、图表、具体示例、完整执行流程、事实与推断边界，以及所有图片链接是否存在。完成后只需向用户报告最终笔记路径、图片目录和读取/校验状态。
11. **覆盖规则**：用户当次明确指定的 prompt、文件名、保存路径、是否使用 subagent、是否插图或输出格式，优先于上述默认值；但 `papers/` 只读规则始终不可覆盖。

### Subagent 默认任务说明

主 Agent 委派论文阅读时，至少向 subagent 明确提供：

- 待读取 PDF 的准确路径；
- `default_prompt.md` 的路径，并要求严格遵循其结构和写作原则；
- 允许写入的草稿或最终文件路径；
- 对应图片目录和 Markdown 图片链接格式；
- `papers/` 只读、所有中间产物进入 `tmp/` 的约束；
- 必须核对的关键数字、公式、图表和附录；
- 完成后需报告完整读取情况、解析失败页面、不确定内容及数字/图表/公式核对情况。

主 Agent 不得把最终保存责任完全交给 subagent：应在收到草稿后完成事实核对、可读性复核、路径检查和最终写入。

## 项目自身的论文处理约定

- 一次只处理一篇论文，除非用户明确要求批量处理。
- 必须先完成全文证据读取，再开始写作；不得从标题、摘要或已有笔记直接生成最终笔记。
- 写作结构、解释深度和语言风格以 `default_prompt.md` 为准。
- 最终保存目标固定为 `deep_paper_notes/<related_path>/<file_stem>.md`。
- `papers/` 必须始终按只读方式访问；不复制、不移动、不重命名、不删除或改写 Zotero 管理的 PDF，也不在该目录生成任何临时文件。
- 根目录中的管理程序只能扫描 `papers/`，并据此创建、更新或检查 `deep_paper_notes/` 与 `tmp/` 下的内容；不得提供任何修改 `papers/` 的操作。
- 只有最终选定并实际被 Markdown 笔记引用的图片，才写入对应的 `deep_paper_notes/A_all_pics/<file_stem>/` 目录。
- Markdown 中的图片引用必须指向本论文自己的图片目录，并在最终保存后检查引用路径确实存在。
- 主 Agent 必须在最终保存前执行事实核对、数字和公式核对、图表检查、结构检查、可读性复核以及图片链接检查。
- 若 PDF 无法可靠解析、正文证据不完整或关键页面缺失，应停止生成正式笔记并报告问题，不得降级为摘要改写。

## 论文笔记语言规范

- 笔记正文以自然、准确的中文为主。
- 专有名词必须严格保持英文，不要翻译成中文或创造中英混合译名。
- 需要保持英文的内容包括但不限于：`token`、`Transformer`、模型名、方法名、数据集名、benchmark 名、metric 名、框架名、库名和正式缩写。
- 优先保持论文或官方来源中的标准拼写、大小写、连字符和版本号，例如 `GPT-4`、`LLaVA-1.5`、`ImageNet`、`PyTorch`。
- 普通叙述应使用流畅中文；允许在中文句子中直接嵌入上述英文专有名词，但不要把普通中文表达机械地替换成不自然的中英混杂文本。
- 对首次出现且可能含义不清的术语，可以用中文解释其作用，但术语本身仍保持英文，例如：`KV cache（用于保存历史 key/value 状态的缓存）`。

## Markdown 公式格式规范

- 论文笔记中的行内公式必须使用单个美元符号包裹，例如：`$x+y$`。
- 独立成行的公式块必须使用两个美元符号包裹，例如：

  ```md
  $$
  x+y=z
  $$
  ```

- 禁止使用 `\(...\)` 包裹行内公式，也禁止使用 `\[...\]` 包裹公式块。
- 主 Agent 在最终保存前必须检查 Markdown 中不存在旧式公式定界符 `\(`、`\)`、`\[`、`\]`。
