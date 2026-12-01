# 中文学位论文写作与审查 Skill

`thesis-workflow-zh` 把中文工科论文中反复使用的流程整理成一个 Codex Skill。从作者的研究材料起草，按来源核对公式、图表和结论，修整语言与章节衔接，再按需要检查 Word 稿。

## 可以做什么

| 用途 | 交付内容 |
| --- | --- |
| 提纲与正文 | 章节职责、材料对应、段落主线、正文和待补证据 |
| 语言精修与降低 AI 感 | 修改套话、机械衔接、预防式辩解和重复解释，保留假设、术语、数据和归属 |
| 逻辑与技术审查 | 逐项核对公式、算法、实验条件、图表、引用和结论，指出章节接口与证据范围的问题 |
| 定向修订与排版 | 依据确认的问题改稿，核对学校模板、MathType 或 Word 公式、编号、目录和分页，可另交对照稿 |

## 下载与安装

### 在 Codex 中安装

如果已有 `$skill-installer`，在 Codex 输入：

```text
使用 $skill-installer 从 GitHub 仓库 845071542/-skill 的 main 分支安装 skills/thesis-workflow-zh。
```

### 手动安装

1. 在本仓库点击 **Code → Download ZIP**，或运行 `git clone https://github.com/845071542/-skill.git thesis-workflow-zh-repo`。
2. 将解压或克隆所得的 `skills/thesis-workflow-zh` 整个文件夹复制到 Codex 的用户技能目录，保留 `agents` 和 `references`。常用路径为 `~/.codex/skills`，Windows 为 `%USERPROFILE%\.codex\skills`。若已配置 `CODEX_HOME`，使用该目录下的 `skills`。
3. 在新的 Codex 对话中输入 `$thesis-workflow-zh` 并添加任务。若列表未刷新，重启 Codex 后重试。

技能本身是 Markdown 指令和参考资料。审查 Word、PDF、LaTeX 或验证 MathType 的能力取决于运行环境和可用工具。单段文字的润色可以直接粘贴正文。

## 可直接复制的请求

### 从已有材料拟定提纲

```text
使用 $thesis-workflow-zh，读取「当前主稿」「对应研究成果」「学校模板」，为第四章拟定写作提纲。逐节说明任务、材料、核心公式和图表，核对与相邻章节的关系。优先合并仅有少量文字的三级标题。这轮只给提纲。
```

### 润色正文

```text
使用 $thesis-workflow-zh，润色以下正文及其与上下文的连接。合并重复条件，删去防御性表达和过度解释，保留推导、比较条件、术语、公式和引文。交付可直接使用的替换文本。
```

### 对照源材料，只审不改

```text
使用 $thesis-workflow-zh，在本地对照「源论文」「实验记录」「学校模板」审查指定章节。核对公式、变量定义、算法、图表、数值、引用、论证和语言。每项给出位置、短引、依据、优先级、确定性及修改建议。只交付审查报告。
```

### 按问题清单写回 Word

```text
使用 $thesis-workflow-zh，仅修改审查报告中的 ISSUE-01 到 ISSUE-04。备份当前主稿，按学校模板写回指定 Word 文件，保留已有 MathType 对象和引用。先做技术复核，再润色并检查正文与相邻段的连接。复查文件结构、改动页、相邻页和目录，可另生成带红色修订的对照副本。
```

### 自动完成完整章节

```text
使用 $thesis-workflow-zh，按「已确认提纲」和「项目写作约定」完成第五章。依次核对材料、起草、审查技术事实、润色并复审。在明确的授权范围内写回主稿，检查版式和完整性。分开汇报正文进度、已核范围和待补材料。
```

## 为自己的论文设定规则

可复制[项目约定模板](skills/thesis-workflow-zh/references/project-profile.md)，填写学校模板、技术证据优先级、写作偏好、术语、引用体例、公式编辑方式和图例语言。调用时提供该文件与目标稿件。减少套话和模板化句式是文本编辑目标。检测分数以实际检测为准。

技能入口与详细流程见 [SKILL.md](skills/thesis-workflow-zh/SKILL.md)。

## 来源与致谢

流程来自工科硕士论文的写作、审查和返修实践，整理了少用防御性解释、按原始材料核对、检查章节接口、精简参数与保留数学对象等做法。以下技能提供了方法参考。本仓库使用重新编写的说明和示例，安装时只需本 Skill。

- 章节职责、研究贡献与证据组织参考 [engineering-thesis-writing-zh](https://github.com/LiuZeyu1119/chinese-thesis-writing-skills/tree/main/skills/engineering-thesis-writing-zh)。
- 问题定位、证据与覆盖范围参考 [thesis-audit-reviewer](https://github.com/TashanGKD/tashan-research-skills/tree/main/skills/thesis-audit-reviewer)。
- 中文学术表达与事实保真参考 [academic-humanizer-zh](https://github.com/yllscar728/academic-humanizer-zh)。
- 写作实践还参考了 nature-writing 的先做论证规划再成稿的做法，以及 docx-toolkit 与 Codex Documents 的文档结构和页面复核流程。Word 验收按当前环境选择可用工具。
