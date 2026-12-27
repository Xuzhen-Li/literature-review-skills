[中文](README.zh.md) / [English](README.md)

# literature-review-skills

这套技能不绑定某一款特定的 AI 代理，能陪你从一个还很模糊的选题开始，一步步完成综述初稿直到返修，而且每一条论点都对应项目里实际保存的文献来源。技能里内置了公开的报告规范（PRISMA 2020、PRISMA-S、Cochrane 手册第 4 章、JBI 范围指南、ICMJE、COPE），以及 PubMed、Web of Science、Scopus、Zotero、Unpaywall、Crossref 和 RightsLink 的官方流程。代理会在每个人工确认节点停下来等你拍板，绝不编造引用。

如果你正在写叙述性综述、系统性综述、范围综述或伞形综述，希望有一套可以复用的文件夹结构，并且需要一个不会跳过纳排标准、检索报告或权限申请的代理，这套技能就是为你准备的。

## 快速开始

1. 先按你正在用的工具安装技能包，运行 `bash install.sh --target claude`（也可以把目标换成 `cursor`、`codex` 或 `all`）。如果你用的是 ChatGPT 或 DeepSeek，请直接看 `platform/README.md`。
2. 打开 [docs/START_HERE.md](docs/START_HERE.md)，对照下表找到最符合你当前进度的起点：

| 你手头有 | 从这里开始 |
| --- | --- |
| 只有选题 | 输入 `start a new review on <topic>`（例如 `start a new review on drought responses in grapevine`，会自动调用 `review-project-setup`） |
| 自己的文献列表或 DOI 列表 | 从 Zotero 导出成 RIS，或整理成带 `doi,title,year` 表头的 CSV，运行去重时加上 `--source manual` |
| 一份初稿 | 直接用 `review-writing`（不需要建项目文件夹） |
| 接近定稿的稿件 | 依次运行 `journal-selection`、`manuscript-polishing`、`submission-package` |
| 审稿意见 | 直接用 `reviewer-response` |

3. 如果一时不确定自己做到哪一步了，直接输入 `what is the next step`，就能调用 `review-orchestrator` 帮你查看下一步。

## 功能

- 全套包含 18 项技能，从项目初始化一直覆盖到逐条回复审稿意见。需要推进时，`review-orchestrator` 会读取 `project.yaml`，自动把你引到下一项技能。
- 全程不需要登录账号。代理会通过免费 API（OpenAlex、Europe PMC、PubMed、Semantic Scholar、arXiv，以及可选的 Crossref）检索文献并下载开放获取 PDF；只有它实在下载不到的必需文献，才会整理成一份按重要程度排序的简短清单（附上 DOI 和理由）请你帮忙补充。Web of Science、Scopus 和 Zotero 都是可选项。
- 流程中设有 6 个人工确认节点，分别用来锁定主题、检索式、纳入标准、大纲、目标期刊和最终定稿。还有 1 个可选节点 `institutional_access`，只有使用订阅数据库时才会用到。每个节点你只需要回复一句固定的确认话术，代理就会把决定记录在案。
- 整篇综述都围绕一张证据表展开，草稿里的每一句事实陈述都会对应到证据 ID，找不到来源的会保留 `[NEEDS SOURCE]` 标记。
- 内置经过测试的去重脚本，按 `DOI`、`PMID` 以及标准化标题和年份依次去重，并根据 API 下载的 CSV 以及可选的 RIS、PubMed NBIB、CSV 导出文件写出 PRISMA 识别数量统计。
- 标识符验证脚本（`skills/search-export-and-dedup/scripts/verify_ids.py`）会通过 Crossref（DOI 注册机构）核验 `DOI`（通常以 10. 开头、用来标识论文的数字对象标识符），并通过 NCBI（美国国家生物技术信息中心）核验 `PMID`（PubMed 论文数字编号），把存疑的条目打上 `[VERIFY]` 标记后单独输出到 `identifier_check.csv`，不会改动原来的输入文件。
- 你可以运行 `skills/manuscript-polishing/scripts/export_refs.py`，把记录表格导出成 BibTeX（LaTeX 使用的纯文本参考文献格式）和 CSL-JSON（Pandoc 和 Zotero 使用的参考文献格式）。
- 支持配合 ASReview LAB 使用，可以把文献库导出到 ASReview LAB 里筛选，筛完后再把结果导回暂存文件。
- 支持引文滚雪球（Citation snowballing），利用 OpenAlex 从种子文章自动发现向后和向前的引文。
- 图表默认全部原创，同时生成可编辑的 SVG 和 PDF 文件。如果某张图需要重复使用或改编，系统会先把它登记下来以便申请权限，而不会直接复制或裁剪。
- 写叙述性综述时，可以只保留你确认过的核心文献，把其余文献记录为未阅读；写系统性、范围或伞形综述时，仍然会逐条筛选所有去重后的记录。
- 综述大纲会把局限性和下一步研究问题拆成独立章节。目标期刊锁定后，系统会更新样式简报，接下来的润色步骤也会照着该期刊的标题模式、摘要形状和图表预算来调整。
- 项目文件、模板以及代理生成的输出内容均为英文。

## 工作流

项目里的文件夹编号只是用来放文件的存储位，下面这张流程图才是实际干活的顺序。锁定期刊排在润色之前，这样润色时就能直接照着目标期刊的格式要求来改稿。只要图表登记表里出现了改编或重复使用的条目，就可以提前启动 `figure-permissions`；不过最终投稿必须等这些条目的权限全部结清之后才能进行。

```mermaid
flowchart TD
  userNode([Researcher]) --> orch[review-orchestrator]
  orch --> setup[review-project-setup]
  setup --> scope[review-scoping-and-gaps]
  scope -->|topic lock| strat[search-strategy-builder]
  strat -->|search lock| dedup[search-export-and-dedup]
  dedup --> screen[literature-screening]
  screen -->|inclusion lock| zotero[zotero-library-sync]
  zotero --> read[paper-deep-reading]
  read --> exemplars[exemplar-review-analysis]
  exemplars --> outline[review-outline-builder]
  outline -->|outline lock| figs[review-figures-and-tables]
  figs --> draft[review-section-drafter]
  draft --> journal[journal-selection]
  journal -->|journal lock| refresh[exemplar-review-analysis]
  refresh --> polish[manuscript-polishing]
  polish --> perms[figure-permissions]
  perms --> submit[submission-package]
  submit -->|final submit by the user| decision([Decision letter])
  decision --> respond[reviewer-response]
  respond --> polish
```

## 技能

| # | 技能 | 用途 |
|---|-------|---------|
| 0 | `review-orchestrator` | 整个流程的入口。它会读取 `project.yaml` 和 `LOG.md`，告诉你当前处在哪个阶段，引导你进入下一个技能，并严格把关人工确认节点。 |
| 1 | `review-project-setup` | 建立项目目录结构，向你了解几个基础问题（主题、领域、综述类型、目标读者、时间表），然后写入 `project.yaml`（包含 `narrative_core_cap`）。这里不会要求登录账号，因为默认走免费 API 和开放获取下载；只有你明确说明自己有图书馆账号时，才会把 Web of Science 或 Scopus 加进来。 |
| 2 | `review-scoping-and-gaps` | 先做一轮背景扫描，整理出候选切入角度、知识空白说明和可行性统计，并推荐一个最合适的角度，最后在「锁定主题」人工节点停下。之后在文献导出后，可选的聚类步骤也可以按需要提议重新打开这个节点。 |
| 3 | `search-strategy-builder` | 把 PICO、PEO 或 SPIDER 概念拆解成同义词、MeSH 词表和字段标签，为免费 API（OpenAlex、Europe PMC、PubMed、Semantic Scholar、arXiv）写出检索式，并在启用时补充 Web of Science 或 Scopus 的检索式；接着由代理自己跑一遍记录命中数，并整理出 PRISMA-S 报告块，在「锁定检索式」人工节点等你确认。遇到命中数特别极端的情况，它可以先给出宽泛、适中、严格三套检索式供你挑，最后只锁定其中一套。 |
| 4 | `search-export-and-dedup` | 用免费 API（`api_search.py`）跑完已锁定的检索式，每个来源单独存成一份 CSV。你可以按需补充订阅数据库导出的文件，之后它会完成合并去重，并写入 PRISMA 文献识别数量。 |
| 5 | `literature-screening` | 制定并执行纳入和排除标准，先做标题/摘要初筛、再做全文复筛并逐条记下排除原因，可选计算 Cohen's kappa，并汇总 PRISMA 2020 流程数据。如果是叙述性综述，则只保留你确认的核心文献，其余记录为未阅读。 |
| 6 | `zotero-library-sync` | 先批量下载合法的开放获取 PDF（`find_oa_pdfs.py`），脚本没下到的文献再由代理用自己的浏览器或抓取工具逐篇重试（`agent_retry.py`），然后对仍然缺全文的文献做分级，只把必读文献整理成排好序的 `please_fetch.md` 清单交给你。阅读进度不会干等着上传，Zotero 导入和分类都是可选项，绝不使用影子图书馆，也只在你明确要求时才导出笔记。 |
| 7 | `paper-deep-reading` | 逐篇写出单篇文献笔记，并把提取出的信息填进证据表。原文引用只保留简短片段，且必须附带页码。 |
| 8 | `exemplar-review-analysis` | 读 3-5 篇你能打开的近期综述，总结成一份样式简报。等目标期刊锁定之后，再对照这本期刊近期发表的综述更新这份简报。 |
| 9 | `review-outline-builder` | 搭建主题大纲，写清每一节的论点、对应证据 ID、计划配图、字数预算，以及局限性和下一步研究问题，最后停在「锁定大纲」人工节点。如果你写的是系统性综述，这里还会附上注册提醒和偏倚工具检查清单。 |
| 10 | `review-figures-and-tables` | 规划原创的图1论证导图、综合表格和图表登记表，并为每一张原创图表生成 SVG 和 PDF 文件。 |
| 11 | `review-section-drafter` | 对照大纲和证据表一节一节起草正文，让每句话的措辞严谨程度与证据相匹配。写完的初稿必须包含局限性和下一步研究问题。 |
| 12 | `journal-selection` | 查看期刊官方页面（核对收录范围、综述文章类型、邀请规则、OA 与版面费、审稿周期、数据库收录情况），筛出 3-5 本候选期刊并推荐一本，停在「锁定期刊」人工节点。分区或引用指标只记录当天打开的官方页面数据。 |
| 13 | `manuscript-polishing` | 按照更新后的样式简报和目标期刊要求调整初稿，润色语言，并逐条对照证据表核查论点，不提出新的主张。 |
| 14 | `figure-permissions` | 为每一张重复使用或改编的图表登记许可证、RightsLink 或出版商许可申请、署名要求以及残余风险。 |
| 15 | `submission-package` | 准备好投稿信（同时提供 markdown 和 docx 版本）、摘自期刊作者页面的领域指南、标题页、声明文件、带利益冲突检查的推荐审稿人，以及上传检查清单。重点（Highlights）和原创视觉摘要只在作者页面要求时才会起草。 |
| 16 | `reviewer-response` | 把每一条审稿意见编好号，逐条起草回复，并且只引用实际做出的修改。 |
| 按需 | `review-writing` | 用来修订已有的综述草稿或 Word 文件：先盘点、诊断论证，再按机制或问题重构，去掉模板化“AI 味”，保持 Zotero 引用域为活动域，最后逐页渲染检查。既可以在项目里用，也能单独用于一篇稿件。 |

## 安装

运行 `install.sh` 脚本时，它会把每个包含 `SKILL.md` 文件的 `skills/<name>` 目录（也就是一项技能）安装到你的工具里，默认用链接模式，也可以改成复制模式。链接模式会通过符号链接（可以理解成快捷方式）去读取 `shared/`，所以你下载下来的克隆文件夹（也就是本仓库在你电脑上的本地副本）要一直留在原处别挪动；复制模式则会把仓库里的 `shared/` 目录直接复制一份，放进每个技能的 `<name>/shared/` 里。

| 工具 | 用户目录目标路径 | 项目目录目标路径 |
|------|------------------|---------------------|
| Cursor | `~/.cursor/skills/<name>` | `DIR/.cursor/skills/<name>` |
| Claude Code | `~/.claude/skills/<name>` | `DIR/.claude/skills/<name>` |
| Codex / agents | `~/.agents/skills/<name>` | `DIR/.agents/skills/<name>` |

```bash
bash install.sh --target cursor --mode link
bash install.sh --target claude --mode copy
bash install.sh --target codex
bash install.sh --target all --dry-run
bash install.sh -h
```

下面说明每个参数的用法。`--target` 可以填 `cursor`、`claude`、`codex`、`agents` 或 `all`（默认是 `all`，会同时装给 `cursor`、`claude` 和 `agents`）。`--mode` 可以选 `link`（默认）或 `copy`。`--project DIR` 会把技能装到你指定的已有目录里，而不是默认的 `$HOME`（你的用户主目录）。加上 `--dry-run` 只会打印接下来打算做什么，不会真的写入文件。再次执行 link 安装时，已经正确的符号链接会保持不变；再次执行 copy 安装时，则会直接替换每个目标技能目录以及里面的 `shared/` 副本。装完之后记得新开一个对话会话，工具才会重新加载这些技能。

所有路径都支持 `$HOME`。在 macOS 上，打开「终端」（应用程序 > 实用工具 > 终端）就能输入命令；在 Windows 上，如果你装过 Git for Windows，直接用 Git Bash 就行，只有在 `bash` 已经加入环境变量 PATH 的情况下才用 PowerShell。例如：

```
bash install.sh --target all --mode link
```

以后如果想卸载，加上 `--uninstall` 参数即可。它只会删掉本仓库建出来的符号链接，以及带有 `.lrs-installed`（用来识别本仓库安装记录的标记文件）的副本；早期版本留下的未标记副本会被跳过，真要清掉的话，可以先重新跑一次 copy 安装再卸载，或者直接手动删除。卸载时也会顺手清理掉那些用本仓库技能命名、且指向以 `/skills/<name>` 结尾的悬空符号链接，其他悬空链接则原样保留。空下来的技能根目录不会被删掉，旧的 `~/.codex/skills` 目录也不会自动清理，不需要的话手动删掉即可。

如果想在本地验证仓库里的脚本是否正常，可以运行测试：

```bash
python3 -m pytest
```

## 项目文件夹

运行 `review-project-setup` 后，它会帮你建好下面这套项目文件夹结构：

```text
<project>/
  project.yaml
  LOG.md
  00-scope/
  01-search/
  02-records/
  03-screening/
  04-library/
  05-reading/
  evidence/evidence_table.csv
  06-exemplars/
  07-outline/
  08-figures/
  09-draft/
  10-polish/
  11-journal/
  12-permissions/
  13-submission/
  14-revision/
```

其中 `evidence/evidence_table.csv` 会在你第一次做深度阅读时，按照 `shared/evidence_table_schema.md` 的格式创建。人工节点的定义写在 `shared/gates.md` 里，句子级别的规则写在 `shared/writing_rules.md` 里。

## 原则

1. 每一句陈述事实的话都要对应到 `evidence/evidence_table.csv`，找不到来源就标上 `[NEEDS SOURCE]`。
2. 凡是未知的标识符和数据，都会标为 `[VERIFY]`。代理不会编造 DOI、PMID、作者、年份、期刊名称或统计数据。
3. 代理会在 6 个人工确认节点停下来等你拍板。登录数据库、缴费支付、签署版权转让，以及在期刊系统里点 Submit 按钮，全部由你亲自操作。
4. 影响因子、版面费（APC）、字数限制和收录范围这类信息，一律从期刊官方页面直接复制并记录日期。
5. 图表默认都画成原创的 SVG 和 PDF 文件；只有图表登记表里明确标明是改编或重复使用的图，才会在提交前运行 `figure-permissions`。已发表的图表绝不会被裁剪处理。
6. 整个项目共用一个文件夹，每一项技能从前面步骤留下的目录里读数据，再把自己的结果文件存进对应的目录。
7. 你的每一个决定都会追加写进 `LOG.md`，不会被删除。即使使用决策卡片，它也不能替代是或否的人工锁定。

## 免责声明

这套技能不能替代作者本人对综述内容负起的责任：你仍然需要亲自检查每一处引用和数字，并遵守数据库条款和出版商协议。这套工具不会代为提交稿件、支付版面费、转让版权或登录数据库。通过 `final_submit` 仅记录你已经判断投稿材料准备妥当、可以由你自己上传。AI 工具不具备作者资格（ICMJE: <https://www.icmje.org/recommendations/>）。

## 许可证

MIT. Copyright (c) 2026 Xuzhen Li. See [LICENSE](LICENSE).

## 插件安装

如果你更习惯用插件方式安装，先简单说两个概念：插件就是给程序加新功能的附加组件，而市场文件就是一份清单，告诉程序怎么识别和使用这个插件。Claude Code 采用 `.claude-plugin/` 打包格式，并读取 `.claude-plugin/marketplace.json` 文件。直接在 Claude Code 的聊天框里输入下面两条命令即可：

```text
/plugin marketplace add Xuzhen-Li/literature-review-skills
/plugin install literature-review-skills@literature-review-skills
```

支持 Agent Plugins 标准的工具使用根目录的 `plugin.json` 打包格式，其中 Codex 读取的是 `.agents/plugins/marketplace.json` 文件。下面会用到终端，也就是一个能直接打字向电脑发指令的文本窗口。请打开 macOS 的「终端」或 Windows 的 PowerShell，输入下面这条命令为 Codex 添加市场来源，然后再回到 Codex 的聊天框里输入 `/plugins` 完成插件安装：

```bash
codex plugin marketplace add Xuzhen-Li/literature-review-skills
```

本仓库没有提供 Cursor 的市场文件，所以 Cursor 用户需要直接把仓库克隆到本地（克隆就是把网上的整个文件夹原样下载一份到你电脑里）。打开 macOS 的「终端」或 Windows 的 PowerShell，输入下面这条命令：

```bash
git clone https://github.com/Xuzhen-Li/literature-review-skills $HOME/.cursor/plugins/local/literature-review-skills
```

最后提醒一句，符号链接是指向电脑上另一个文件夹的快捷方式文件。放在 `plugins/local` 下面、指向别处的符号链接会被直接跳过，所以一定要把文件直接复制或克隆到那个目录里。
