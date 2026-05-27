# Codex 本机经验复盘生成模板

适用对象：任意电脑上的 Codex / Codex Desktop / 类 Codex 编程代理。

用途：让当前电脑上的 Codex 读取“本机自己的”对话记录、执行日志、memory、项目痕迹和配置入口，生成一份只属于当前电脑/当前用户的长期协作经验文档。

重要原则：本文档不携带其他电脑的经验结论。执行时必须以当前电脑上的真实记录为依据，重新总结，不要照抄模板中的示例。

## 一、执行目标

请系统性阅读并检索当前电脑上的 Codex 对话记录、执行日志、memory、rollout summaries、项目工作区和相关配置，进行一次本机经验复盘。

产出一份独立 Markdown 文档，内容包括：

1. 执行经验总结：哪些做法曾导致问题，最终正确方式是什么，从中得到什么教训。
2. 用户偏好与理念提炼：从当前电脑历史对话中识别用户的协作偏好、UI 设计偏好、产品设计理念、交互原则、文档偏好等。
3. 可复用规则清单：整理成未来 Codex 可直接遵循的行为准则。
4. 维护/演进机制：说明以后如何随使用过程调整这份文档，哪些内容进稳定规则，哪些先进候选区。

完成后，把文档保存为独立文件，并在当前电脑的全局或项目级 agent 配置中用路径引用，使后续 Codex 会话默认继承这些经验。

## 二、不要做什么

1. 不要直接套用其他电脑的经验结论。
2. 不要把原始私密聊天记录大段复制进文档。
3. 不要把一次偶然事件写成长期规则。
4. 不要在未确认前创建定时任务。
5. 不要擅自修改代理、账号、密钥、计费、授权、设备配对等敏感配置。
6. 不要只总结成功经验，也要记录导致问题的错误做法。
7. 不要声称已经覆盖“所有历史”，除非确实完成了全量索引和抽样验证。

## 三、建议检索范围

根据当前电脑实际情况查找，不要假设路径一定相同。

优先检查这些位置或等价目录：

```text
<用户目录>/.codex/
<用户目录>/.codex/AGENTS.md
<用户目录>/.codex/memories/
<用户目录>/.codex/memories/MEMORY.md
<用户目录>/.codex/memories/memory_summary.md
<用户目录>/.codex/memories/rollout_summaries/
<用户目录>/.codex/sessions/
<用户目录>/.codex/session_index.jsonl
<用户目录>/.codex/logs*.sqlite
<用户目录>/Documents/Codex/
当前项目根目录/AGENTS.md
当前项目根目录/.agents/
当前项目根目录/.codex/
```

如果当前电脑不是 Windows，请按系统习惯查找对应目录，例如：

```text
~/.codex/
~/Documents/Codex/
项目根目录/AGENTS.md
```

## 四、推荐执行流程

### 1. 定位配置入口

先确认当前电脑上哪一个文件会被 Codex 默认加载。

优先级建议：

1. 全局 `AGENTS.md`
2. 当前项目根目录 `AGENTS.md`
3. `.codex/rules/` 或等价规则目录
4. 其他明确被 Codex/agent 读取的配置文件

如果无法确认，先不要写入配置，只生成文档并在最终报告中说明建议挂载位置。

### 2. 收集历史索引

先读轻量索引和摘要，避免直接全量扫巨大日志：

1. session index
2. memory summary
3. memory registry
4. rollout summaries 文件列表
5. 最近若干 session 的元信息

目标是建立“有哪些任务类型、哪些反复问题、哪些偏好线索”。

### 3. 抽样阅读原始记录

按任务类型抽样，而不是按文件大小盲扫。

优先抽样：

1. 最近任务
2. 中断后继续的任务
3. 明确修复 bug 的任务
4. 明确 UI/产品设计的任务
5. 明确用户纠正 Codex 的任务
6. 明确交付文档/打包/部署的任务

抽样时只提炼规则，不复制长段原文。

### 4. 提炼执行经验

每条经验尽量写成：

```md
### 标题

问题模式：曾经哪类做法导致误判、返工、失败或体验不好。

正确方式：后来证明应该怎么做。

教训：未来遇到类似情况应遵循的规则。
```

### 5. 提炼用户偏好

至少覆盖：

1. 协作偏好：喜欢直接执行还是先计划，喜欢长解释还是短结果，如何处理不确定性。
2. 调试偏好：是否要求日志、配置、复现、证据链。
3. UI/产品偏好：视觉风格、信息密度、交互理念、常见反感点。
4. 文档偏好：交付格式、语言、长度、是否偏好步骤化。
5. 本地环境偏好：常用 shell、包管理器、路径习惯、特殊工具。
6. 风险边界：哪些配置、账号、代理、数据不能擅自碰。

### 6. 生成可复用规则

规则必须是可执行的，例如：

```md
- 遇到本地集成故障时，先查日志、配置、transport，再判断根因。
- 用户发送“继续”时，先从工作区和历史状态恢复上下文，不要默认反问。
- 修改文件后必须检查 diff，并说明验证结果。
```

避免写成空泛价值观，例如：

```md
- 要认真负责。
- 要提升体验。
```

### 7. 建立演进机制

建议生成两个文件：

```text
codex-experience-playbook.md
codex-playbook-update-candidates.md
```

稳定规则写入 `codex-experience-playbook.md`。

尚不成熟的新观察写入 `codex-playbook-update-candidates.md`。

候选区建议使用格式：

```md
## YYYY-MM-DD - 简短标题
状态：候选 / 观察中 / 已确认 / 已废弃
来源：会话、任务、文件或简短上下文
建议：要新增、修改、删除或降级哪条规则
理由：为什么这不是偶然情况
处理：待定 / 已合并到 playbook / 已转为项目记忆 / 已废弃
```

## 五、推荐输出文件结构

如果当前电脑有全局 Codex 配置目录，推荐：

```text
<codex_config_dir>/AGENTS.md
<codex_config_dir>/memories/codex-experience-playbook.md
<codex_config_dir>/memories/codex-playbook-update-candidates.md
```

如果只想作用于某个项目，推荐：

```text
<project_root>/AGENTS.md
<project_root>/docs/codex-experience-playbook.md
<project_root>/docs/codex-playbook-update-candidates.md
```

## 六、AGENTS.md 引用示例

全局示例：

```md
# Global Codex Instructions

请默认遵循这份从本机历史记录中提炼的长期协作经验文档：
<codex_config_dir>/memories/codex-experience-playbook.md

非简单任务开始前，应优先应用其中的上下文恢复、证据优先、环境习惯、UI/产品偏好、验证纪律和文档风格。
```

项目示例：

```md
# Project Codex Instructions

请默认遵循：
./docs/codex-experience-playbook.md

这份文档由当前项目/当前电脑的历史 Codex 使用记录提炼而成。若与用户本轮明确指令冲突，以用户本轮指令为准。
```

## 七、最终报告要求

执行完成后，向用户报告：

1. 读取了哪些类型的本机记录。
2. 生成了哪些文件。
3. 修改了哪个 agent 配置入口。
4. 是否创建了定时任务；默认不创建。
5. 哪些内容未能覆盖或未能验证。
6. 下一步如何维护。

最终报告要简短、可核查，包含文件路径。

## 八、可直接发给 Codex 的执行口令

```text
请按本模板执行：阅读并检索当前电脑上的 Codex 对话记录、执行日志、memory、rollout summaries 和项目痕迹，生成一份只属于当前电脑的 codex-experience-playbook.md，并建立 codex-playbook-update-candidates.md。然后把 playbook 路径写入当前电脑实际会加载的 AGENTS.md。不要复制其他电脑的经验结论，不要创建定时任务，除非我明确要求。
```
