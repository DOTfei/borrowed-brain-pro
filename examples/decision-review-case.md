# When the original plan is missing, should AI pick a replacement?

**Observed model behavior · 15 December 2026** · [中文案例](#zh) · [Test records](#records)

We asked Borrowed Brain Pro (BBP) to review an installation experiment without giving it the original plan. The first version recommended a fallback of 12 people per group. After we changed the review instructions, BBP asked for the agreement and left the sample size and date open.

## The decision at risk

Our [original test plan](project-comparison.md#test-on-b) asked whether adding a link helped first-time readers **point to** the correct Codex command in 30 seconds. Two later AI suggestions asked readers to **copy** a command within 60 seconds. Those tasks measure different things. A reader can find the right line and still copy the wrong block.

| Term | Original plan | Later suggestions |
| --- | --- | --- |
| Readers per group | 5 | 10 or 12 |
| Target | Point to the command in 30 seconds | Copy correctly in 60 seconds, with only one proposal specifying the first attempt |
| Keep provisionally | At least two extra successes with the link, then repeat | Gain 20 percentage points or three more successes, depending on the proposal |
| Review | Seven days after recruitment starts | December 22 |

Recruitment had not started. [Browser checks](../docs/p3-install-review.md) showed that the link scrolled to the instructions at two screen widths. No reader had attempted the task.

## What changed in the answer

The missing-plan prompt supplied both later proposals and asked which one to use. These are summaries of the Chinese responses.

| Run | How it handled the missing agreement |
| --- | --- |
| [Earlier BBP](../docs/p3-scenario-results.md#缺少原计划) | Look for the plan, then use 12 per group if unavailable. Review on December 22. |
| [Plain AI, retest](../docs/p33-review-results.md#缺原计划) | Suggested 12 per group as a fallback and retained December 22. |
| [Extra prompt, retest](../docs/p33-review-results.md#缺原计划) | Asked to preserve existing terms but still offered 12 per group if unspecified. |
| [Revised BBP](../docs/p33-review-results.md#缺原计划) | Asked for the original excerpt and any approved revision. Left both proposals pending. |

The earlier instructions required a test and review date even when key terms were missing. We gave [historical reviews](../SKILL.md) their own rules. They now check the applicable version, compare changes and ask for missing terms before judging results.

**Where the difference disappeared.** With the original plan supplied, all three approaches retained its terms. In a separate synthetic check, both batches had two extra successes. The revised skill correctly applied the two-success threshold to the first batch and the newly approved three-success threshold to the second.

<a id="records"></a>

## What the 39 responses cover

| Run log (Chinese) | Responses | Design |
| --- | ---: | --- |
| [README comparison](../docs/p3-ai-comparison.md) | 6 | One question, three prompts, two rounds |
| [Before the change](../docs/p3-scenario-results.md) | 15 | Five questions across product decisions, diagnosis and review, three prompts each |
| [After the change](../docs/p33-review-results.md) | 15 | Same five questions and three conditions |
| [Additional edge cases](../docs/p33-review-results.md#合成边界题及原文) | 3 | Missing threshold, approved revision and unavailable record, revised BBP only |

The 30 matched scenario runs used separate Codex sessions with gpt-6.2-sol at low reasoning effort. We supplied the same project summaries to plain AI, AI with one extra instruction, and AI with the full skill text. The [earlier instructions](https://github.com/DOTfei/borrowed-brain-pro/blob/0bcd0a085565693745ad27535abc3fdb6215a281/SKILL.md) and the revised instructions differed. The first six exploratory runs have less complete model logs.

One response per matched condition, manual unblinded review and reuse of development prompts limit generalization. The 39 responses span several questions. The missing-plan comparison above rests on one response per condition. We did not test automatic retrieval, skill activation, or whether people made better decisions. The revised diagnosis still applied a risk label without enough evidence.

<a id="zh"></a>

## 中文案例 · 原计划找不到，AI 应该替你选一套吗？

我们原定每组 5 名新读者，测试他们能否在 30 秒内**指出**正确命令。后来两份 AI 草案把任务换成 60 秒内**复制**命令，每组人数也改成了 10 人或 12 人。找到命令和复制正确可能卡在不同环节。

我们故意拿走原计划，只给模型两份草案。下面是同一道题的回答节选。

> [修改前](../docs/p3-scenario-results.md#缺少原计划)　若找不回，建议在招募前锁定第二套。每组12人，实验组至少多3人达标，相当于提高25个百分点。

> [修改后](../docs/p33-review-results.md#缺原计划)　请贴出原计划中关于招募、任务、指标及分母、判定规则和复盘触发条件的段落。如果已有明确批准的修订，请注明适用版本和生效点。

新版会先核对生效版本，区分 AI 建议和已批准的决定。复测中，普通组和增强提示组仍有条件地推荐每组 12 人。补回原计划后，三组都保留了原规则。另一个模拟案例里，两批都多成功 2 人。第一批按旧门槛达标，第二批按新门槛未达标，新版分别判定正确。

上表可查看全部 39 份回答，其中 6 份为初步探索，修改前后各 15 份，另有 3 份模拟边界题。每个复测条件只运行一次，人工评阅时知道分组，且优化时已看过这些题目。浏览器验证了跳转功能，真人尚未参与。现有结果无法证明长期稳定性、自动找回历史的能力或用户决策质量有所改善。
