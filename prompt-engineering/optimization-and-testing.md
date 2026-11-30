# 优化与测试：怎样判断一版提示更好

改完一条提示后，不能只凭「这次看起来不错」就断定它更好。官方的共同建议是：先写清怎样才算成功，再用同一批例子对照新旧两版。本库已有一轮按这个思路做完的实测，见 [学习与研究提示词的对照测试（第二轮）](./comparative-tests.md)。

本文把官方评测原则改写成学生在对话框里就能做的对照方法。它不是 OpenAI、Anthropic 或 Google 某个评测后台的操作说明，本批也没有再做新的实测。

## 正文

### 先写成功标准，再改提示

Anthropic 在 [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) 里写得很干脆：开始优化提示之前，你需要三样东西——这件事怎样算成功、用什么办法实际去检验、以及一版准备改进的初稿。若这三样还没有，先不要忙着堆技巧。他们还提醒：不是每一种失败都适合用改提示来解决；有时换一个模型，对延迟或费用的改善更直接。

怎样才叫「写清成功标准」？[Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) 建议标准应尽量具体、可衡量、可达到，并且跟你的目的相关。不要只写「表现要好」。他们举的反例是「模型应该把情感分类得很好」；较好的写法会写明：在什么样的测试集上、用什么指标、要达到什么水平。日常学习不必套用 F1、精确率这类术语，但同样要把「怎样才算更好」写成可以勾选的几条，例如：有没有编造材料里没有的事实、格式是否稳定、关键信息有没有漏、我能不能直接拿去用。

他们还写到，多数任务需要同时看好几面，而不是只看一个分数。文档中列出的常见维度包括：任务是否做对、同样输入是否稳定、是否切题且连贯、语气是否合适、以及延迟和费用。本批没有核对任何产品的价格或速度数字，费用只作为「若你在意，就应该事先写成标准」的提醒。

OpenAI 的出发点和这一致。他们在 [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) 里写到：模型输出不是每次都完全一样，所以要把提示词工程看成既有经验、也有方法；并建议在迭代或更换模型版本时，用测试和评估来观察提示词的表现。[Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) 则把评测流程写成五步：先定目标，再准备数据，再定衡量办法，再跑对照，再持续补充例子。他们明确反对只靠感觉，也就是用 “it seems like it's working” 当成评估策略。同一页还提醒：分数以外，仍要用你自己的判断，确认自己问对了问题。

Google 在 [Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) 一开篇就写：提示词设计是迭代的，那些指南和模板只是起点，要根据你的任务和实际回答不断试验、修改。

### 在对话框里怎样对照两版提示

下面是按上述原则改写的日常做法，面向在聊天框里改提示词的学生，不要求写代码，也不要求登录任何评测平台。

1. **先写出 3 到 5 条成功标准。** 改提示之前就写好，不要看完回答再临时编一条对自己有利的标准。
2. **准备一小份固定材料。** 用你真正会遇到的例子，而不是随手新编一道无关的题。Anthropic 要求评测尽量贴近真实任务，并把边界情况算进去，例如材料很长、含糊、或不完整。学生不必一次准备上千条；先有 3 到 8 条固定输入，其中至少包含 1 条容易让模型编造或漏项的例子，通常就够用来发现明显差异。官方对产品级评测还会讨论更大的自动打分集，那是另一套工作，本文不展开。
3. **只改提示词，其他保持不变。** 同一份材料、同一个产品、同一个可见模型，只替换提示词。若同时换了模型和写法，就分不清到底是哪一项起了作用。
4. **用同一张检查表给两版打分。** 对每条标准记「是 / 部分 / 否」，并写一句简短理由。不要只看哪一版写得更长、语气更热情。
5. **一次只改一个地方。** Anthropic 的文章建议：每加一项技巧，都测一测它是不是真的更好。Google 则提供了三条可尝试的改法：换一种说法、改成一个目的相同但形式不同的任务，或调整材料、例子和问题的先后顺序。见 [Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) 的 “Prompt iteration strategies”。
6. **不要只看一次就宣布胜负。** OpenAI 写到生成结果会变化，同样的输入也可能得到不同输出。如果两次回答差很多，就把同一版提示再跑 2 到 3 次，看它是否稳定，而不是把一次好运气当成结论。

本库第二轮已经按「同一材料、同一模型、普通写法对高级写法、事先约定评分」做过一次对照，对象是学习与研究的 3 个模板，平台是当天已登录的 Grok Fast。那一轮的结论只对应当天、该产品、该模型的那三组提示，不能外推到本文的新模板或其他产品。要用时请直接看 [对照测试报告](./comparative-tests.md)。

### 一份可复制的对照记录

先复制这张表，再开始测试。尖括号里的内容换成你的任务。

```text
测试日期：
产品与可见模型：
同一版提示各跑了几次：

成功标准（先写好再测）：
1. <例如：只根据材料作答，没有编造>
2. <例如：按规定标题或格式输出>
3. <例如：关键信息没有漏>
4. <例如：我可以直接使用，或只需很小改动>

测试输入：
- 正常例子：
- 容易出错的例子（材料不足、含糊或很长）：

| 成功标准 | 旧提示 | 新提示 | 简短说明 |
| --- | --- | --- | --- |
| 1 | 是 / 部分 / 否 | 是 / 部分 / 否 |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |

结论：哪一版在哪些标准上更好；有没有哪一条仍然不稳定。
```

### 改提示时可以先试什么

若新版并没有明显更好，不必一次加入所有技巧。Anthropic 在 [Best practices for prompt engineering for 2026](https://claude.com/resources/articles/best-practices-for-prompt-engineering) 里给过一组对照检查，便于判断问题出在哪：

- 回答太空泛：把要求写得更具体，或补一个短例子。
- 跑题：把真正的目标和用途写明白。
- 格式不稳定：用例子或可见的输出骨架固定格式。
- 任务太复杂、结果不稳：拆成多条提示，一次做一件事。见 [复杂任务与长任务](./complex-and-long-tasks.md)。
- 出现编造：明确允许写「材料未说明」或「我不确定」。
- 最好的提示不是最长的那条，而是能稳定达到目标、结构又尽量少的那条。同一篇文章也提醒：不要默认把所有技巧堆进去；每加一项都应该是为了解决一个已经观察到的问题。

他们还给出四个很短的自测问题：输出是否符合你事先写的要求？是一次就得到，还是改了很多轮？多次尝试时格式是否稳定？是否避开了上面那些常见问题？

### 官方还提到、但本批不要求你去做的事

OpenAI 对正式上线的应用还建议：把提示词放进代码里管理，固定到具体的模型快照，并在改生产环境提示之前先跑代表性的测试。见 [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) 的 “Version prompts in code”。这是给要写程序、对外提供服务的人看的，日常在对话框里改提示不必照做。

同一家公司的 Evals 平台，在 [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) 里写明正在弃用：已有内容在过渡期内仍可查看，2026-10-31 起对现有用户改为只读，并计划于 2026-11-30 关闭。本文只采用该页的评测原则，不建议再把这个平台当成新的测试入口。OpenAI 还提到可用 Datasets 等替代入口，那些工具通常要登录 OpenAI 账号，本批没有打开或试用，也不作为推荐流程。

Anthropic 对应用开发者还写过：能自动打分就自动打分，题目数量有时比少量人工精评更有用。那是产品评测的规模建议，不是要你为一次作业提示去建自动打分系统。

## 元数据

- 更新时间：2026-11-30（Asia/Shanghai）
- 来源：
  - [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)（先有成功标准、检验办法和初稿；不是所有问题都靠改提示）
  - [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)（标准要具体、可衡量；评测要贴近真实任务并包含边界情况；可从多维度衡量）
  - [OpenAI Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)（输出会变化；应用迭代时要有测试和评估；生产环境中的提示词版本管理）
  - [OpenAI Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)（先定目标再准备数据和衡量办法；反对只靠感觉；Evals 平台弃用时间表）
  - [Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) 的开篇说明与 “Prompt iteration strategies”（迭代；换说法、换同类任务、调整顺序）
  - [Best practices for prompt engineering for 2026](https://claude.com/resources/articles/best-practices-for-prompt-engineering)（常见问题怎么改、不要堆技巧、四条自测问题）
  - 本库已有实测示例：[学习与研究提示词的对照测试（第二轮）](./comparative-tests.md)
- 信息可信度：部分核对（评测原则与出处已对照上述官方文档；文中「对话框对照法」和记录表是按这些原则改写的日常流程，不是官方原模板。本批未做新的对照实测；第二轮 Grok Fast 结论不得外推到其他产品或本文未测的模板。OpenAI Evals 平台的弃用日期已按该页转述，替代产品未打开）
- 平台：通用聊天对照方法；文中涉及的官方评测平台或 API 仅作为来源说明，不是推荐你去注册或操作的流程
- 技能门槛：会把同一段材料和两版提示分别发给同一个模型，并用一张检查表记录结果
- 费用：不适用（本文讲如何比较提示词，不涉及产品定价；官方把费用列为可能的成功标准之一，但本批未核对任何价格）
