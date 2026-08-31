# Zotero 论文精读笔记项目

本项目把 **Zotero 中已经整理好的论文 PDF** 直接变成适合长期保存和检索的中文精读笔记。它解决的核心问题是：论文已经在 Zotero 中，但每次都要手动寻找 PDF、指定输出位置、复制图片、组织笔记目录，并重复告诉模型应该怎样阅读。

配置完成后，你只需要对 Agent 说：

```text
请阅读 xxx 这篇论文
```

Agent 就会自动在 `papers/` 中定位 PDF，使用 `default_prompt.md`，为该论文分配独立 subagent，阅读正文和附录，生成笔记、抽取必要图片，并把所有产物放到约定位置。

本项目**不建立第二套 PDF 库**。你可以直接复用 Zotero + Attanger 已经管理的附件路径：把 Attanger 的链接附件目标目录设置为本项目的 `papers/` 即可。之后 Zotero 负责收集、重命名和组织 PDF，本项目负责读取这些 PDF 并生成笔记。

> 注意：这里接入的是 Zotero 的**链接附件文件目录**，不是包含 `zotero.sqlite` 的 Zotero Data Directory。不要把 Zotero 数据库目录改到本项目中，也不要让 Agent 修改 `papers/`。

`papers/` 是论文 PDF 的只读事实来源；项目自身只管理工作规则、默认 prompt 和相关工具配置。生成的论文笔记、图片及中间产物默认不提交到 Git。

## 项目结构

```text
.
├── AGENTS.md
├── default_prompt.md
├── README.md
├── .gitignore
├── papers/
│   └── <related_path>/
│       └── <file_stem>.pdf
├── deep_paper_notes/
│   ├── <related_path>/
│   │   └── <file_stem>.md
│   └── A_all_pics/
│       └── <file_stem>/
│           ├── <pics_name>.png
│           └── <pics_name>.jpg
└── tmp/
    └── ...
```

### `AGENTS.md`

项目的执行规则，包括：

- `papers/` 必须只读；
- 如何根据 PDF 路径计算笔记和图片路径；
- 默认使用哪个 prompt；
- subagent 的任务范围；
- 图片引用格式；
- 已有笔记、同名 PDF 和中间产物的处理方式；
- 笔记语言、事实核对和最终验收要求。

### `default_prompt.md`

论文阅读和写作的默认 prompt。它规定笔记的章节结构、解释深度、具体示例、公式说明、实验分析、局限性、术语表和自测问题等要求。

如果一次任务中没有明确指定其他 prompt，Agent 必须默认使用该文件。

### `papers/`

Zotero 管理的 PDF 目录，也是论文内容的事实来源。

该目录及其中所有文件只允许读取，不允许创建、修改、移动、复制、重命名或删除。项目不会对 PDF 文件名进行规范化。

### `deep_paper_notes/`

存放最终 Markdown 笔记和最终选用的图片。

笔记目录镜像 PDF 在 `papers/` 中的相对目录。例如：

```text
papers/LLM/Foundation_Model/example.pdf
```

对应：

```text
deep_paper_notes/LLM/Foundation_Model/example.md
```

图片不跟随论文的分类目录，而是统一集中到：

```text
deep_paper_notes/A_all_pics/example/
```

Markdown 中必须使用项目根相对路径：

```md
![图片说明](/deep_paper_notes/A_all_pics/example/figure_1.png)
```

不要使用 Obsidian 的 `![[...]]` 图片嵌入语法。

### `tmp/`

存放所有中间产物，例如：

- PDF 抽取文本；
- source manifest；
- JSON 和 JSONL；
- 草稿；
- figure/table decision；
- lint 结果；
- quality review 和 readability review。

这些文件不是最终笔记，不应放进 `deep_paper_notes/`。

## 将 Zotero 和 Attanger 接入本项目

### 工作方式

推荐的数据流是：

```text
浏览器下载或 Zotero Connector 添加论文
                ↓
Zotero 创建或更新论文条目
                ↓
Attanger 重命名 PDF，并移动到本项目的 papers/
                ↓
Agent 只读访问 papers/，生成笔记和图片
                ↓
deep_paper_notes/ + tmp/
```

这样做的好处是：

- Zotero 继续负责条目元数据、引用、标签、批注和附件入口；
- Attanger 负责把附件变成命名稳定、目录清晰的 linked files；
- 本项目直接读取同一批 PDF，不需要复制或导出 Zotero 库；
- PDF、笔记、图片和中间产物的职责清晰，不会相互混杂；
- 重新整理 Zotero collection 后，只要实际 PDF 路径保持可定位，仍可继续生成笔记。

### 1. 安装 Attanger

Attanger 是 Zotero 的附件管理插件，可以重命名附件，并把附件移动或复制到可预测的外部目录。

基本安装方式：

1. 从 Attanger 官方 GitHub Releases 下载 `.xpi`；
2. 在 Zotero 中打开 `Tools → Plugins`；旧版本可能显示为 `Tools → Add-ons`；
3. 点击齿轮菜单，选择从文件安装插件；
4. 选择下载的 `.xpi`，按提示重启 Zotero。

### 2. 将 Attanger 的目标目录设为 `papers/`

打开 Zotero 的 Attanger 设置：

- Windows/Linux 通常为 `Edit → Settings → Attanger`；
- macOS 通常为 `Zotero → Settings → Attanger`。

建议按下面的方式配置：

| 设置 | 建议值 | 说明 |
| --- | --- | --- |
| Source path / 源路径 | 可选：浏览器下载目录 | 主要供 Attanger 的“Attach New File”等操作寻找近期下载文件；只使用 Zotero Connector 自动保存时可按自己的工作流设置或留空 |
| Attach type / 附加类型 | `Link` / 链接 | 让 Zotero 引用外部文件，而不是再复制一份到 Zotero 内部 storage |
| Destination path / 目标路径 | 本项目的绝对路径 `/path/to/this-project/papers` | Attanger 最终把 PDF 放到这里 |
| Auto move / 自动移动 | 开启 | 新增附件后自动移动到目标目录；第一次使用时建议先拿少量文件测试 |
| Auto rename / 自动重命名 | 开启 | 按 Zotero 的 filename template 统一文件名 |
| Subfolder format / 子目录格式 | 可选，例如 `{{collection}}` | 希望按 Zotero collection 建目录时使用；生成的目录会成为 `<related_path>` |

例如，假设项目位于：

```text
/Users/your-name/Research/Attanger_pdfs
```

那么 Attanger 的目标目录应设置为：

```text
/Users/your-name/Research/Attanger_pdfs/papers
```

不要将目标目录设置为 `deep_paper_notes/`，也不要将 Zotero 的整个 Data Directory 设置为项目目录。

### 3. 设置 Zotero 的 Linked Attachment Base Directory

如果使用 Attanger 的 `Link` 模式，建议在 Zotero 中打开：

```text
Settings → Advanced → Files and Folders
```

将 **Linked Attachment Base Directory** 设置为同一个 `papers/` 目录。这个设置不会移动文件；它让 Zotero 尽量以相对于该根目录的方式记录 linked files，尤其适合不同电脑上的项目绝对路径不同时使用。

例如：

```text
Linked Attachment Base Directory:
/Users/your-name/Research/Attanger_pdfs/papers
```

在另一台电脑上，仓库可以位于不同的绝对路径，只要那台电脑也把 Linked Attachment Base Directory 指向它自己的 `<project>/papers/`。

> Linked files 不等同于 Zotero Stored Files。使用前建议先备份，并用少量论文测试“添加、打开、重命名、移动”是否正常。移动项目或修改目录结构后，也应确认 Zotero 仍能打开附件。

### 4. 设置 PDF 文件名格式

在 Zotero 的文件重命名设置中，可以使用本项目推荐的模板：

```text
{{ year suffix="_" }}{{ title case="snake" truncate="100" }}
```

它会生成类似下面的文件名：

```text
2025_qwen3_embedding_advancing_text_embedding_and_reranking_through_foundation_models.pdf
```

这个格式的优点是：

- 文件按年份自然排列；
- 标题使用 snake_case，命令行和 Markdown 路径更稳定；
- `truncate="100"` 避免文件名过长；
- PDF 的 `<file_stem>` 可直接成为笔记名和图片目录名。

Zotero 中通常可从下面的位置修改：

```text
Settings → General → File Renaming → Customize Filename Format
```

不同 Zotero 版本的文字可能略有差异。Attanger 使用 Zotero 原生 filename template，因此重命名规则应在 Zotero 的文件重命名设置中配置。

### 5. 可选：让 Zotero collection 映射为目录

如果你希望得到这样的 PDF 结构：

```text
papers/LLM/Foundation_Model/example.pdf
```

可以在 Attanger 中启用子目录，并将 subfolder format 设置为类似：

```text
{{collection}}
```

Attanger 会根据 collection 生成目标子目录。本项目不要求固定分类体系，只要求保留 `papers/` 中实际存在的相对路径。例如：

```text
papers/LLM/Foundation_Model/example.pdf
```

会自动对应：

```text
deep_paper_notes/LLM/Foundation_Model/example.md
```

如果不使用 collection 子目录，PDF 直接放在 `papers/` 根目录也可以，对应笔记同样直接放在 `deep_paper_notes/` 根目录。

### 6. 做一次最小测试

正式迁移或批量整理前，建议用一篇论文测试：

1. 在 Zotero 中创建或保存论文条目；
2. 让 Attanger 重命名并移动附件；
3. 确认 PDF 出现在本项目的 `papers/` 或其子目录；
4. 在 Zotero 中双击附件，确认仍能正常打开；
5. 对 Agent 说“请阅读 `<论文标题>`”；
6. 确认 Markdown 出现在镜像的 `deep_paper_notes/` 路径；
7. 确认笔记引用的图片存在于 `deep_paper_notes/A_all_pics/<file_stem>/`。

完成这一步后，后续论文通常只需要正常加入 Zotero，然后直接让 Agent 阅读即可。

## 默认使用方法

### 阅读一篇论文

可以直接告诉 Agent PDF 路径：

```text
请阅读 papers/LLM/Foundation_Model/example.pdf
```

也可以只给出论文文件名、标题或简称：

```text
请阅读 example 这篇论文
```

Agent 会执行以下流程：

1. 在 `papers/` 中定位论文；
2. 读取项目根目录的 `default_prompt.md`；
3. 为该论文创建一个独立 subagent；
4. 阅读完整 PDF，包括正文和相关附录；
5. 抽取并核对关键数字、公式和图表；
6. 按 `default_prompt.md` 的结构生成中文笔记；
7. 主 Agent 复核事实、可读性和图片路径；
8. 自动保存到与 PDF 相匹配的 `deep_paper_notes/` 路径。

用户不需要另外指定笔记和图片保存位置。

### 默认路径推导

若 PDF 为：

```text
papers/<related_path>/<file_stem>.pdf
```

则默认笔记为：

```text
deep_paper_notes/<related_path>/<file_stem>.md
```

默认图片目录为：

```text
deep_paper_notes/A_all_pics/<file_stem>/
```

例如：

```text
PDF:
papers/LLM/Foundation_Model/2025_qwen3_embedding.pdf

笔记:
deep_paper_notes/LLM/Foundation_Model/2025_qwen3_embedding.md

图片:
deep_paper_notes/A_all_pics/2025_qwen3_embedding/
```

若不同目录中存在同名 PDF，图片目录按照 `AGENTS.md` 的规则增加 Zotero item key，以避免冲突。

### 指定自定义输出

当次请求可以覆盖默认 prompt、输出文件名或保存位置。例如：

```text
请使用 custom_prompt.md 阅读 papers/example.pdf，
并将结果保存为 deep_paper_notes/example_review.md。
```

用户在当前请求中的明确要求优先于默认值，但 `papers/` 只读规则始终有效。

### 批量阅读

只有明确提出批量要求时，Agent 才会扫描和处理多篇论文，例如：

```text
请阅读 papers/LLM/Foundation_Model/ 下的全部论文。
```

批量处理时仍遵循“一篇论文对应一个 subagent”的原则，并控制并发数量。普通的单篇阅读请求不会触发全库扫描，也不会自动生成旧式的 `paper_notes/README.md`。

## 默认笔记特点

默认笔记强调可读性和具体解释，而不是只改写摘要。主要包括：

- 一句话总结和简介性总结；
- 必要背景与问题定义；
- 输入、输出和优化目标；
- 直观示例；
- 核心方法的模块拆解；
- 完整训练与推理流程；
- 方法运行的具体示例；
- 关键公式及逐符号解释；
- 数据、实现细节和缺失信息；
- 实验设置、关键数字和消融实验；
- 事实、作者解释与读者推断的区分；
- 局限、复现难点和术语表；
- 论文结构导航和自测问题。

笔记正文以自然中文为主，模型名、方法名、数据集、benchmark、metric、框架和正式缩写保持论文中的英文写法。

## 已有笔记的处理

如果默认目标笔记已经存在，Agent 会先检查其内容：

- 已经完整且符合 `default_prompt.md`：不做无意义重写；
- 内容不完整：在保留有价值人工内容的前提下补充；
- 名称带 `_my_own`、`_draft` 等后缀的人工版本：除非明确要求，否则不覆盖。

## Git 管理范围

Git 默认保留：

- `AGENTS.md`；
- `default_prompt.md`；
- `README.md`；
- `.gitignore`；
- 后续加入的管理脚本和配置文件。

Git 默认忽略：

- `papers/` 中的 Zotero PDF；
- `deep_paper_notes/**/*.md` 中的具体论文笔记；
- `deep_paper_notes/A_all_pics/` 中的论文配图；
- `tmp/` 中的全部中间产物；
- 旧版实验目录 `paper_notes_own/`；
- 系统和编辑器临时文件。

如果未来需要提交某一篇笔记，可使用 `git add -f <笔记路径>` 强制添加，或者在 `.gitignore` 中为该文件增加例外规则。

## 官方参考资料

- [Attanger 官方仓库与安装说明](https://github.com/MuiseDestiny/zotero-attanger)
- [Zotero：Linked Attachment Base Directory](https://www.zotero.org/support/preferences/advanced#files_and_folders)
- [Zotero：File Renaming](https://www.zotero.org/support/file_renaming)
- [Zotero：Stored Files 与 Linked Files](https://www.zotero.org/support/attaching_files)
- [Zotero：Data Directory](https://www.zotero.org/support/zotero_data)

## 注意事项

1. 不要手动或通过 Agent 修改 `papers/`。
2. 不要更改 PDF 的原始文件名和目录结构。
3. 最终 Markdown 中只能引用真实存在的图片。
4. 只有最终选中并被笔记引用的图片才应进入 `A_all_pics/`。
5. 论文没有提供的信息必须标注“论文未说明”，不能猜测。
6. 若 PDF 无法解析或证据不完整，应报告失败原因，而不是根据摘要补全整篇笔记。
