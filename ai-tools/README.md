# AI 工具

收录具体工具的高级用法。计划覆盖的工具包括 ChatGPT、Codex、Grok、DeepSeek、Claude、Gemini；以后若核对过其他工具，也放在这里。

每个工具先有一篇总览：入口在哪、适合什么任务、已经写明的限制，以及和本库其他笔记怎么接。更细的操作技巧放在该工具的子目录里，并由 [advanced-usage-index.md](./advanced-usage-index.md) 做全库检索。不在这里展开模型结构，也不把未核对的价格和套餐写进来。新功能的短讯可以先记在 [ai-frontier/](../ai-frontier/)，用法稳定后再写成工具笔记。

## 当前内容

- [高级技巧索引](./advanced-usage-index.md)：按产品和主题检索已写入的技巧。第一批已填 ChatGPT、Grok、Codex；本批增补 DeepSeek 与 ChatGPT 的 API / 成本笔记。Claude 技巧正文、Gemini、其他工具、跨平台技巧和高级工作流仍仅有占位说明。
- [ChatGPT](./ChatGPT.md)：对照官方文档整理网页、手机和 Windows 入口，适合大学生的对话 / Work / 项目用法，以及地区、用量和准确性方面的限制。未在该总览中展开 Codex，也未核价格。「本轮访问情况（2026-11-25，Asia/Shanghai）」记录研究环境请求 https://chatgpt.com 返回 HTTP 403（未登录、未做功能测试，Unverified）；官方支持地区名单仍为 Officially Documented。Codex 本轮未做上手测试（Unverified）。更细的技巧见 [chatgpt/](./chatgpt/)。
- [Codex](./Codex.md)：对照官方学习文档整理 ChatGPT 桌面应用、IDE 扩展、CLI 和 Cloud 入口，说明它适合软件开发、与 Chat / Work 的分工，以及 Windows、沙箱、地区和用量方面的限制。本轮未安装、未登录、未运行，状态为 Unverified。更细的技巧见 [codex/](./codex/)。
- [Claude](./Claude.md)：对照官方文档整理 claude.ai、桌面应用和手机入口，适合带资料提问和用项目做课程工作区的用法，以及年龄、地区、共用额度等限制。未写 Claude Code 操作步骤，也未核价格。同日访问记录：打开 https://claude.ai 返回 HTTP 200，并重定向到 https://claude.com/app-unavailable-in-region#_（未登录、未做功能测试，Unverified）；官方支持地点名单仍为 Officially Documented。高级技巧目录 [claude/](./claude/) 目前仅有占位说明，待后续批次。分享整理另见 [Claude Code 创始人的提示词与 Agent 工作法](../prompt-engineering/boris-cherny-claude-code-talk.md)。
- [Grok](./Grok.md)：对照官方文档整理 grok.com 与 iOS / Android 入口，适合对话、上传材料和生成内容的用法，以及用量、水印和地区说明不完整等限制。以 grok.com / 官方应用为准，未评测 Grok Bot，也未核价格。官方写明的文件上传仍是 Officially Documented 的产品说明，不是已完成的上手测试。同日未登录访问中，附件控件没有打开文件选择器，文件上传问答未完成（Unverified）。更细的技巧见 [grok/](./grok/)。
- [DeepSeek](./DeepSeek.md)：对照官方文档整理网页、官方 App、API 和 Harness 桌面端入口，适合课程问答、上传材料和按量调用的用法，以及网页/App「免费体验」与 API 计费不是同一套账等限制。本批新增总览与 [deepseek/](./deepseek/) 技巧正文；没有登录，也没有发送 API 请求，不标 Verified。2026-11-25 的未登录访问记录写在该总览中，并保留本页下文已有的同日观察原文。

## 以后怎么加笔记

1. 每个工具先保留一篇总览，文件名用工具的常用英文名（例如 `ChatGPT.md`、`Codex.md`）。总览只补充入口、适合的任务和限制，不要覆盖或删掉已经写入的访问记录。
2. 同一工具更细的技巧写入对应子目录（例如 `chatgpt/`、`codex/`），由该子目录的 `README.md` 做索引，并在 [advanced-usage-index.md](./advanced-usage-index.md) 中登记。不要为了同一条已经写过的研究另开平行总览。
3. 文末按 [笔记约定](../resources/conventions.md) 写来源链接、更新时间（Asia/Shanghai）、信息可信度。适用时写平台、技能门槛，以及免费 / 付费 / API 费用；费用未知就写未知。未登录、未实测的内容不得标为已实测或 Verified。
4. 回到本页「当前内容」，加上相对链接和一两句这篇覆盖什么，并更新本页的更新时间。
5. 通过 Pull Request 合并，不要直接推送到 `main`。

## 以后可能补的主题（尚未检索、尚未核实）

下面只是预定的笔记位置。没有结论，不能当资料用。第一批完成了 ChatGPT、Grok、Codex 的技巧正文；本批补充了 DeepSeek 总览与技巧，以及 ChatGPT 的 API / 成本笔记。其余子目录若尚未写入正文，仍只是占位说明。

Gemini 在 2026-11-25 仍没有单独总览笔记。同日只做了未登录查看，没有上传文件，登录测试按要求没有继续，状态为 Unverified：https://gemini.google.com/app 有输入区，但 Upload files、Add from Drive、More uploads 为禁用，并显示 “Sign in to try tools”；https://chat.deepseek.com 重定向到 https://chat.deepseek.com/sign_in（手机号/短信、密码、Apple、微信）。后一句 DeepSeek 观察仍保留在此，详细说明已写入 [DeepSeek.md](./DeepSeek.md)。本批仍不新建 Gemini.md。部分 Gemini 功能需要谷歌帐户，后续若写笔记会单独标明。

- [x] DeepSeek 的高级用法（总览见 [DeepSeek.md](./DeepSeek.md)，技巧见 [deepseek/](./deepseek/)；本轮未登录、未发 API 请求，不标 Verified）
- [ ] Claude 的高级技巧正文（总览已有；[claude/](./claude/) 目前仅占位）
- [ ] Gemini 的高级用法（[gemini/](./gemini/) 目前仅占位）
- [ ] 其他已核对工具（[other-tools/](./other-tools/) 目前仅占位）
- [ ] 跨平台通用技巧（[cross-platform-tips/](./cross-platform-tips/) 目前仅占位）
- [ ] 高级工作流与实际案例（[advanced-workflows/](./advanced-workflows/) 目前仅占位）

## 元数据

- 更新时间：2026-11-30（Asia/Shanghai）
- 来源：本目录当前文件清单；ChatGPT、Claude、Grok、DeepSeek 总览的官方文档来源与 2026-11-25 访问记录见各篇文末。Codex 总览与 `chatgpt/`、`grok/`、`codex/`、`deepseek/` 技巧笔记的来源见各篇文末。本页仍保留同日未登录查看 https://gemini.google.com/app 与 https://chat.deepseek.com 的原文。其余工具名单仍来自知识库结构规划。2026-11-30 仅增加指向 [Claude Code 创始人的提示词与 Agent 工作法](../prompt-engineering/boris-cherny-claude-code-talk.md) 的交叉链接，未改写上述访问记录，也未改写 DeepSeek 与 ChatGPT API / 成本笔记
- 信息可信度：部分核对。本页作为索引已与当前文件清单对齐。总览中对照官方文档的内容为 Officially Documented；2026-11-25 的地区访问和未登录入口观察为 Unverified，文件上传和 API 调用没有完成，不能当作已经完成的上手使用。DeepSeek 笔记与 ChatGPT API / 成本笔记同样没有登录实操，不能标为 Verified。Claude 技巧正文、Gemini、其他工具、跨平台技巧和高级工作流仍待后续研究补充。新增交叉链接只指向提示词目录里的分享整理，本页没有安装或评测 Claude Code，也没有写入价格
