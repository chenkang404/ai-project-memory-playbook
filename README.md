# AI Project Memory Playbook

我创建这个仓库，是为了把高价值的 AI 多轮讨论，从“聊天记录”变成“项目长期知识资产”。

I created this repository to turn high-value multi-turn AI discussions from chat history into durable project knowledge.

我想解决两个实际问题：

- 当我和 AI 讨论一个复杂问题时，最后形成的结论怎么沉淀下来，而不是散落在对话里
- 当我在新项目中继续使用 AI 时，怎么让这种沉淀机制从一开始就建立起来

I want to solve two practical problems:

- When I discuss a complex problem with AI, how do I preserve the conclusion instead of leaving it scattered across chat history?
- When I start using AI in a new project, how do I establish this preservation mechanism from the beginning?

这个仓库里的内容围绕这两个问题展开。

Everything in this repository is organized around those two questions.

## 我在这个仓库里放了什么

## What I Put In This Repository

我把仓库分成了两层：

- 一层是方法和案例
- 一层是把这套方法快速复制到新项目里的工具

I split this repository into two layers:

- one layer for methods and case studies
- one layer for tools that help me apply the same method quickly in a new project

方法和案例部分，主要放在 `project_context/` 下面。

The methods and case studies mostly live under `project_context/`.

- [`project_context/conventions.md`](./project_context/conventions.md)
  这里定义了 topic capture workflow，也就是 AI 应该在什么时机提醒我保存一个值得复用的话题。  
  This defines the topic capture workflow: when AI should remind me to save a reusable discussion as a topic.

- [`project_context/topics_index.md`](./project_context/topics_index.md)
  这里是话题索引，用来统一管理已经沉淀下来的主题。  
  This is the topic index, used to keep saved topics discoverable.

- [`project_context/topics/time_sensitive_feature_design.md`](./project_context/topics/time_sensitive_feature_design.md)
  这里记录了一个匿名化建模案例：当某个特征会随着时间自然增长时，怎么判断它是在表达真实生命周期信号，还是让模型对时间过度敏感。  
  This captures an anonymized modeling case: when a feature grows naturally over time, how to tell whether it represents real lifecycle signal or makes the model overly sensitive to time itself.

- [`project_context/topics/ai_topic_capture_workflow.md`](./project_context/topics/ai_topic_capture_workflow.md)
  这里记录了另一个核心话题：AI 应该如何判断一段多轮讨论已经形成稳定结论，并主动提醒用户保存它。  
  This captures another core topic: how AI should detect that a multi-turn discussion has reached a stable conclusion and proactively prompt the user to save it.

工具部分，是 [`skills/project-context-bootstrap/`](./skills/project-context-bootstrap/) 这个 skill。

The tooling layer is the [`skills/project-context-bootstrap/`](./skills/project-context-bootstrap/) skill.

我把它放进仓库里，不是因为这个仓库的最终目的只是做一个 skill，而是因为我希望这套方法可以被快速带到别的新项目里。这个 skill 的作用，就是帮助我在一个新仓库里快速建立：

- `AGENTS.md`
- `project_context/`
- `topics/`
- topic capture workflow

I included it here not because the final goal of this repository is to ship a single skill, but because I want this working model to be easy to carry into other projects. The role of this skill is to help me quickly establish the following in a new repository:

- `AGENTS.md`
- `project_context/`
- `topics/`
- a topic capture workflow

## 我为什么要做这个仓库

## Why I Built This Repository

我在实际使用 AI 的过程中发现，真正有价值的内容，往往不是单轮回答本身，而是多轮讨论后慢慢形成的这些东西：

- 判断框架
- 边界条件
- 取舍逻辑
- 可复用的结论

In practice, I found that the most valuable output from AI is often not the single reply itself, but what emerges after several rounds of discussion:

- decision frameworks
- boundary conditions
- tradeoff logic
- reusable conclusions

如果这些内容只停留在聊天记录里，它们很快就会丢失。下一次碰到类似问题，我还要重新解释、重新推导。

If those things stay only in chat history, they get lost quickly. The next time I face a similar problem, I have to explain everything again and reason it out from scratch.

所以我想要的不是一个只会回答问题的 AI，而是一个能够参与协作、帮助我沉淀项目记忆的 AI。这个仓库就是围绕这个目标搭起来的。

So what I want is not an AI that only answers questions. I want an AI that can participate in collaboration and help me accumulate project memory. This repository is built around that goal.

## 这个仓库的核心想法

## The Core Idea Behind This Repository

我现在采用的是一种很简单的分层方式：

- `AGENTS.md` 放仓库级协作规则
- `project_context/conventions.md` 放具体流程
- `project_context/session_notes.md` 放按日期记录的过程
- `project_context/topics/` 放可复用的稳定结论
- `project_context/topics_index.md` 放统一索引

Right now I use a simple layering model:

- `AGENTS.md` stores repository-level collaboration rules
- `project_context/conventions.md` stores concrete workflows
- `project_context/session_notes.md` stores dated process notes
- `project_context/topics/` stores reusable stable conclusions
- `project_context/topics_index.md` stores the shared index

这样做的目的，是把“当天做了什么”和“以后还会反复用到什么”分开。

The purpose is to separate “what happened today” from “what will likely be reused later.”

我不想把所有内容都堆在一个大文档里，也不想让重要结论只存在于某次对话里。所以我选择：

- 用 `session_notes.md` 记录当天过程
- 用单独 topic 文件记录稳定话题
- 用 topic 索引维持可发现性

I do not want everything piled into one large document, and I do not want important conclusions to exist only inside a past conversation. So I chose to:

- use `session_notes.md` for day-by-day process notes
- use separate topic files for stable reusable themes
- use a topic index to keep them discoverable

## 这个仓库里的匿名案例

## The Anonymized Case In This Repository

为了避免暴露真实业务信息，我把原始特征名换成了中性名字，例如：

- `entity_tenure_days`
- `account_age_days`
- `days_since_onboard`

To avoid exposing real business details, I replaced the original feature names with neutral examples such as:

- `entity_tenure_days`
- `account_age_days`
- `days_since_onboard`

这些名字不对应具体业务字段，但保留了同一个关键性质：它们会随着时间自然增长，因此非常适合用来讨论“时间敏感特征”的建模问题。

These names do not map to any specific business field, but they preserve the same important property: they grow naturally over time, which makes them useful for discussing time-sensitive feature design.

我这样处理的目的，是让这个仓库既能公开分享，又不会丢失问题本身的结构。

The point of doing this is to make the repository shareable in public without losing the structure of the original problem.

## 我希望这个仓库怎么被使用

## How I Hope This Repository Will Be Used

我希望读这个仓库的人，不只是把它当成一个说明文档，而是把它当成一个可直接复用的工作方式。

I hope people who read this repository do not treat it as just documentation, but as a working model they can directly reuse.

如果你想理解这套方法，可以先看：

1. [`project_context/topics/time_sensitive_feature_design.md`](./project_context/topics/time_sensitive_feature_design.md)
2. [`project_context/topics/ai_topic_capture_workflow.md`](./project_context/topics/ai_topic_capture_workflow.md)
3. [`project_context/conventions.md`](./project_context/conventions.md)

If you want to understand the method first, start with:

1. [`project_context/topics/time_sensitive_feature_design.md`](./project_context/topics/time_sensitive_feature_design.md)
2. [`project_context/topics/ai_topic_capture_workflow.md`](./project_context/topics/ai_topic_capture_workflow.md)
3. [`project_context/conventions.md`](./project_context/conventions.md)

如果你想把这套机制直接带到一个新项目里，可以再看：

4. [`skills/project-context-bootstrap/`](./skills/project-context-bootstrap/)

If you want to bring the same mechanism into a new project, then look at:

4. [`skills/project-context-bootstrap/`](./skills/project-context-bootstrap/)

## 我最终想推广的，不是一个 skill

## What I Ultimately Want To Promote Is Not Just A Skill

我最终想推广的，是一种 AI 协作方式：

- 让 AI 不只是回答问题
- 让 AI 帮我识别哪些讨论值得沉淀
- 让 AI 在合适的时候提醒我保存这些内容
- 让这些内容在后续项目协作中继续被复用

What I ultimately want to promote is a way of collaborating with AI:

- AI should do more than answer questions
- AI should help identify which discussions are worth preserving
- AI should remind me at the right time to save those conclusions
- those saved conclusions should remain reusable in later project work

skill 只是实现这件事的一个工具。

The skill is only one tool for implementing that model.

真正重要的是，这个仓库想表达的工作模型：

AI 对话不应该只产生即时回答，也应该逐步积累成项目自己的长期记忆。

What matters more is the working model this repository tries to express:

AI conversations should not only produce immediate answers. They should also accumulate into long-term project memory.
