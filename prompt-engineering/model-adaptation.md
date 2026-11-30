# 不同模型的提示词适配

[提示词的设计方法](./design-methods.md) 已经转述过 OpenAI 对推理模型与 GPT 模型的区分：前者更像「只要目标和成功标准的资深同事」，后者更像「需要说明书的同事」。这篇补上同一批官方文档里、当时还没有写进该笔记的可核对差异，并加上 Anthropic、Google Gemini 和 DeepSeek 文档里实际写到的内容。

下面这些差异都只对得上各自的官方页面。不要把一家的写法说成对所有产品都成立。ChatGPT、Grok、DeepSeek 等聊天界面里的「思考 / 推理」开关，是否等于文档里的 API 推理模型或思考模式，本批没有逐一实测，不能直接等同。

## 正文

### OpenAI：推理模型不要强行「一步步想」

OpenAI 在 [Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) 里写：推理模型（文档举例为 o 系列，如 o3、o4-mini）和 GPT 模型擅长的事情不同，不是简单的谁更好。推理模型更适合策略、规划、以及从含糊或大量信息里做判断；GPT 模型更适合步骤清楚、更看重速度和成本的执行。他们建议：若速度和成本最重要、任务也定义清楚，用 GPT 模型；若准确性和可靠性更重要、问题又复杂且要走很多步，再考虑推理模型。

对推理模型的提示，官方建议写得直接、简短，并列出几条和普通提示词习惯不太一样的做法：

- 不要额外要求它「一步步想」或「解释你的推理」。这些模型会在内部完成推理，再加这类句子通常没有好处，有时反而有害。
- 先尝试不举例子的写法；只有输出格式或要求较复杂时，再补少数几个例子。例子必须和指令高度一致，对不上反而容易变差。
- 约束要写明确，例如预算、范围或必须遵守的限制。
- 把怎样才算成功写具体，并让它继续推理、迭代，直到达到这些标准。
- 仍可用 Markdown、XML 标签或小标题，把指令、材料和问题分开。

[OpenAI Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) 对 GPT 类模型的说法正好相反：它们更受益于把完成任务所需的逻辑和材料写清楚。该页当时以 `gpt-6.2-astra` 作为通用文本生成的例子，并指向更新的模型提示指南。聊天产品里你看到的名字可能不同，不要把这一代号当成所有 GPT 产品的界面名称。

该页还有一些只适用于 API 的细节，例如部分推理模型改用 developer 消息，以及若希望回复使用 Markdown，可在说明开头写 `Formatting re-enabled`。这些不是聊天框里必须模仿的句子，这里只注明来源，不写成日常用法。

### Anthropic：能用产品自带的思考时，优先用它

Anthropic 在 [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) 里写：较新的 Claude 模型提供思考能力，尤其有助于工具调用之后的反省，以及复杂的多步推理。对采用自适应思考（adaptive thinking）的模型，文档认为它在内部评估中通常优于较早的「扩展思考 + 手动预算」方式。开启这类思考后，模型往往会在内部完成大部分多步推理；这时仍显式做提示词链，主要是为了检查中间结果，或必须按固定流水线走。详见 [复杂任务与长任务](./complex-and-long-tasks.md)。

[Best practices for prompt engineering for 2026](https://claude.com/resources/articles/best-practices-for-prompt-engineering) 把这一点写得更方便日常使用：若产品提供扩展思考，一般优先用它，而不是在提示词里手工要求分步思考。手工分步仍然有用的场合包括：扩展思考不可用（该文举例为免费版 Claude.ai，这是文章里的例子，本批没有核对该产品当前各套餐是否仍然如此），或者你需要能看见、能检查的推理过程。文章还补充：即便扩展思考可用，复杂任务上偶尔同时使用显式分步，也可以和内置思考互补，不是互相排斥。

若你需要看见思考过程，该文把手工分步分成三种，由简到繁：只加一句「先一步步想」；规定先想哪几件事、再给答案；用标签把思考和最终答开。需要你审查推理时，用后两种更合适。

该官方最佳实践页现在还按具体模型列出了单独的提示指南（例如不同版本的 Fable、Mythos、Opus、Sonnet、Haiku）。那些页面讨论的是各模型自己的差异，本批没有逐页读完，因此不在这里概括「某一个 Claude 模型该怎么写」。若你固定使用其中某一个模型，应直接打开该页，不要把本篇的一般建议当成该模型的专用说明。

### Google Gemini 3：默认先写得直接、简洁

Google 在 [Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) 的 “Gemini 3” 一节写到：Gemini 3 更适合直接、结构清楚、把任务和约束说明白的提示。建议包括：

- 把目标说清楚、说简短，避免不必要或过分劝说式的语言。
- 用一致的分隔方式（XML 风格标签或 Markdown 标题）区分提示的不同部分，一篇里选定一种就保持下去。
- 含义容易含糊的词或参数，要先解释。
- 默认回答偏直接、偏短。若你需要更口语或更详细的回复，必须在指令里明确提出来。
- 关键的行为约束、角色和输出格式，放在系统说明或用户提示的最前面。
- 材料很多时，先给全部上下文，再把具体问题放在最后；大段材料之后可用「根据上面的信息……」过渡。最后这一点与 [设计方法](./design-methods.md) 中已核对的内容一致，这里只作提醒。

同一节还写到 Gemini 2.5 和 3 系列会在内部生成思考文本，因此通常不必再要求模型在可见回复里列出提纲、计划或详细推理步骤。对需要大量推理的问题，简单加一句 “Think very hard before answering”（先认真想清楚再答）有时能提升表现，但会多花思考用量。要注意：同一页后面的 Gemini 3 示例模板，仍然在末尾保留了 “Remember to think step-by-step before answering”，并包含「先计划、再执行、再核对、再按格式输出」的步骤。也就是说，官方既说内部思考常常使「可见的推理提纲」不再必要，又在示例模板里保留了分步提醒。不要把其中一句单独说成唯一规则；需要更详细或需要你看见计划时，就在提示里明确写出来。

### DeepSeek：官方写的是思考模式本身，不是另一套提示词手册

本批打开了 DeepSeek 的 [Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode/) 文档。它说明：开启思考模式时，模型会先输出一段思维链，再给出最终答案，用来提高最终回复的准确性。文档主要讲 API 里如何开关思考、如何设置努力程度（默认开启，默认努力程度为 `high`），以及思维链内容在多轮对话和工具调用中要如何回传。

这份页面没有再给出一套像 OpenAI 那样的「思考模式下不要写请一步步想」的提示词写作手册。因此，本文不编造 DeepSeek 专用的提示词规则。聊天产品里是否默认开启思考、界面名称是什么，本批没有打开 DeepSeek 聊天页逐项核对，不能把 API 默认值直接写成网页版的操作说明。

### 日常可以怎么选

先看你实际打开的是哪一类能力，再决定提示词写多细。下表只整理已经核对过的官方说法，不是跨产品实测结论。

| 你现在的情况 | 官方文档里可以核对的建议 |
| --- | --- |
| 使用 OpenAI 文档中的推理模型，或产品明确把它当成内部推理模型来用 | 给目标和成功标准，提示写直接；不要额外加「请一步步想」或「解释你的推理」。见 [Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) |
| 使用 OpenAI 文档中的 GPT 类模型，步骤或格式容易不稳 | 把步骤、逻辑和所需材料写明确。见 [OpenAI Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) |
| 使用提供内置思考的 Claude | 优先打开产品自带的思考；需要看见推理过程、或思考不可用时，再用引导式或带标签的分步。见 Anthropic 的最佳实践页与 2026 年文章 |
| 使用 Gemini 3 | 提示写直接、结构清楚；默认不要期待很长的闲聊式回答。通常不必强求可见的推理提纲；需要详细计划或更长回复时，在指令里明确提出。见 [Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) |
| 使用 DeepSeek 的思考模式 | 官方文档确认存在「先思维链、后最终答案」的模式，并说明 API 开关；没有另给一套聊天提示词专属写法 |
| 任何模型 | 把身份、指令、例子和材料分开；材料不足时允许说「未说明」。这些通用写法见 [设计方法](./design-methods.md) |

在 ChatGPT、Grok 或其他对话框里，如果你只是打开了名为「思考」或「推理」的开关，不要自动套用 OpenAI o 系列的全部规则。先看该产品自己的说明；拿不准时，可以先只写目标和验收标准，若格式不稳或漏步骤，再补更细的步骤。这是使用上的谨慎做法，不是某一家官方对所有这些产品的统一规定。

Grok 以及其他未在上面列出的产品，本批没有打开对应的官方提示词文档，因此不加「专用适配」结论。

## 元数据

- 更新时间：2026-11-30（Asia/Shanghai）
- 来源：
  - [OpenAI Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices)（推理模型与 GPT 模型如何选；推理模型宜直接、不要强行分步思考、先零样本再按需补例子、写清成功标准）
  - [OpenAI Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)（GPT 类模型宜把逻辑和材料写明确；文中出现的示例模型名为当时页面所写）
  - [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)（自适应思考、多数多步推理可在内部完成、按模型分列的提示指南入口）
  - [Best practices for prompt engineering for 2026](https://claude.com/resources/articles/best-practices-for-prompt-engineering)（优先用扩展思考；手工分步的三种写法；二者可以互补）
  - [Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) 的 “Gemini 3” 与 “Enhancing reasoning and planning”（直接、简洁、默认短答；内部思考与示例模板中的分步提醒）
  - [DeepSeek Thinking Mode](https://api-docs.deepseek.com/guides/thinking_mode/)（思考模式先输出思维链再给最终答案；API 开关与默认努力程度）
- 信息可信度：部分核对（各家差异已对照上述官方文档；未在 ChatGPT、Claude、Gemini、DeepSeek 或 Grok 的聊天界面上逐项实测，不能把 API 或文档中的模型名称直接等同为网页里的开关。Anthropic 文章举例「免费版 Claude.ai 可能没有扩展思考」，本批未核对当前套餐。Claude 各模型的专用提示页未逐页读完。DeepSeek 聊天界面的默认行为未打开网页核对）
- 平台：依据各官方文档的模型与 API 说明整理；聊天产品中的对应关系待实测
- 技能门槛：能分辨自己正在用的产品，以及是否打开了「思考 / 推理」一类开关；不要求会写代码
- 费用：未知（各页提到推理或思考可能更慢、或占用更多思考用量，但本批未核对具体价格或配额。Anthropic 文章提到的免费版只作为该文自己的例子转述）
