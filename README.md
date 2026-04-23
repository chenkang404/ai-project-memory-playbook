# AI Project Memory Playbook

推荐的公开仓库名：

- `ai-project-memory-playbook`

备选名称：

- `ai-collab-knowledge-playbook`
- `ai-context-bootstrap-playbook`
- `ai-topic-capture-playbook`

这个仓库的主目标不是单独推广某一个 skill，而是推广一套可复用的 AI 协作方法：

- 如何把高价值多轮讨论沉淀成项目长期知识资产
- 如何让 AI 在后续协作中继续遵守这些规则并复用这些结论

仓库里包含两部分内容：

- 方法论和案例
- 一个用于在新项目里快速落地这套方法的 skill

你可以把它理解成：

> 一个关于“如何把 AI 对话变成项目长期知识资产”的仓库，附带一个用于初始化这套机制的 skill。

当前仓库重点沉淀两类高价值 AI 协作经验：

- 如何分析“对时间敏感、会自然增长”的特征，避免模型被时间漂移误导
- 如何让 AI 在多轮讨论形成稳定结论后，主动提示是否需要总结并保存

本仓库中的业务案例已经做过匿名化处理。原始业务特征被替换成通用名称，例如：

- `entity_tenure_days`
- `account_age_days`
- `days_since_onboard`

这些特征都保留了同一个关键属性：它们会随着时间自然增长，因此容易引发“真实生命周期信号”和“纯时间漂移”之间的混淆。

## 这个仓库适合谁

- 希望把 AI 从“临时问答工具”变成“长期协作助手”的团队
- 需要把多轮讨论沉淀成可复用知识的项目
- 在建模、策略、分析工作中经常遇到时间漂移问题的团队

## 3 分钟看懂这个仓库

### 如果你只有 3 分钟
- 这不是一个只卖 skill 的仓库。
- 这是一个把 AI 对话转成项目长期知识资产的方法论仓库。
- 它回答两个问题：
  - 高价值讨论怎么沉淀，而不是留在聊天记录里
  - 新项目怎么快速搭起这套机制

### 你应该先看什么
1. 看这个 `README.md`
2. 看 [`project_context/topics/time_sensitive_feature_design.md`](./project_context/topics/time_sensitive_feature_design.md)
3. 看 [`project_context/topics/ai_topic_capture_workflow.md`](./project_context/topics/ai_topic_capture_workflow.md)
4. 如果你想把这套方法复制到别的项目，再看 [`skills/project-context-bootstrap/`](./skills/project-context-bootstrap/)

### 你最终会拿到什么
- 一套 repository 级 AI 协作框架
- 一套 topic note 沉淀机制
- 一套“什么时候该总结并保存”的 AI 提醒规则
- 一个可用于新项目初始化的 skill

## 仓库主次关系

### 主要内容
- AI 协作方法论
- 可复用的话题沉淀结构
- 两个匿名化案例

### 配套内容
- `project-context-bootstrap` skill

这个 skill 不是仓库最终目的，而是把这套方法快速复制到新项目里的脚手架。

## 适合怎么对外介绍

可以直接用下面这段：

> `ai-project-memory-playbook` is a practical playbook for turning high-value AI conversations into durable project knowledge. It includes reusable repository patterns, topic-based note capture, anonymized case studies, and a bootstrap skill for applying the same framework to new projects.

## 核心思想

### 1. 时间敏感特征不是天然错误

像 `entity_tenure_days` 这样的特征可能是有效信号，因为时间增长本身可能对应实体生命周期变化。

真正需要警惕的是：

- 模型过度依赖原始连续时长
- 样本只因为“自然老了几天”就跨过大量阈值
- 分数和策略阈值语义随时间滑动

因此更合理的目标是：

- 时长类特征描述生命周期阶段
- 行为类特征描述当前风险状态

### 2. 高价值对话需要“沉淀机制”

不是所有对话都值得保存，但下面这些值得：

- 多轮讨论后形成了稳定结论
- 讨论出了可复用的判断框架
- 给出了未来会重复使用的决策规则
- 话题准备切换，但当前结论值得留下

这时 AI 不应等用户自己想起来，而应主动提示：

“这段讨论已经形成可复用结论，是否要整理成 topic note 保存下来？”

## 推荐目录结构

```text
ai-project-memory-playbook/
├── AGENTS.md
├── README.md
└── project_context/
    ├── conventions.md
    ├── session_notes.md
    ├── topics_index.md
    └── topics/
        ├── time_sensitive_feature_design.md
        └── ai_topic_capture_workflow.md
```

## 文件职责

### `AGENTS.md`
- 放仓库级工作规则
- 定义 AI 在这个项目里应遵守的默认协作方式

### `project_context/conventions.md`
- 放具体流程
- 例如什么时候提示保存 topic、保存后更新哪些文件

### `project_context/session_notes.md`
- 放按日期记录的工作日志
- 适合短期过程和当天结论

### `project_context/topics_index.md`
- 主题索引页
- 用来发现已经沉淀过哪些话题

### `project_context/topics/*.md`
- 单主题知识文件
- 每个文件只讲一个稳定话题

## 可直接推广的实践

### 实践 1：用 topic 文件保存高价值结论

不要把所有知识都堆在一个大文件里。更推荐：

- 一个主题一个文件
- 再加一个总索引

### 实践 2：让 AI 自己判断何时提醒保存

推荐触发条件：

- 同一主题连续讨论了 2 到 3 轮以上
- 已从“现象”推进到“机制”和“边界”
- 已经形成稳定结论或框架
- 对话即将切换到别的话题

### 实践 3：分析时间敏感特征时，优先区分两件事

- 合理的风险演化
- 纯时间推进导致的模型过敏

推荐改造方向：

- 分桶
- 截断
- 生命周期标签
- 行为强度 / 时长归一化特征
- 时间切分验证

## 如何使用

1. 把这个仓库作为模板复制到你的项目中
2. 在 `AGENTS.md` 中写入你的协作规则
3. 在 `project_context/conventions.md` 中写入 topic capture 流程
4. 让 AI 在多轮讨论收束时提示是否需要沉淀
5. 把沉淀后的结论放入 `project_context/topics/`

## 当前匿名案例

本仓库已包含两个匿名案例：

- [`time_sensitive_feature_design.md`](./project_context/topics/time_sensitive_feature_design.md)
- [`ai_topic_capture_workflow.md`](./project_context/topics/ai_topic_capture_workflow.md)

## 配套 Skill

仓库还包含一个配套 skill：

- [`project-context-bootstrap`](./skills/project-context-bootstrap/)

它的职责是帮助使用者在新项目里快速建立：

- `AGENTS.md`
- `project_context/`
- `topics/`
- topic capture workflow

所以：

- 如果你想理解这套方法，看案例和上下文结构
- 如果你想把这套方法复制到别的项目，用这个 skill

## 后续扩展建议

- 增加 topic 模板
- 增加建模评审模板
- 增加“何时该重训 / 何时只调阈值”的决策模板
- 增加“AI 对话如何转化为团队知识库”的 SOP
