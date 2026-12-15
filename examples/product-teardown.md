# Does showing an example first help new builders start?

**Illustrative.** The page order is observable. The experiment below is a draft and has no results.

## Evidence

The [English README at the time of review](https://github.com/DOTfei/borrowed-brain-pro/blob/9b7563fb0128ea03601f5faef9c88a7483d4d1c2/README.md) puts “Worked Decision Example” before “Quickstart”. A reader can see a launch question and a proposed test before running an install command. The page supplies no measurements of first use.

## Possible explanation

Seeing a concrete output may help a newcomer recognize a similar decision and try the tool. An alternative is that motivated visitors arrive with a question already in mind and would start regardless of page order. Record whether visitors already have a question before assigning them a page.

## Transfer

Adapt the ordering for a tool whose output is hard to picture. Keep the install shortcut visible for returning users. Skip the change if readers already understand the output and struggle mainly with setup.

## Smallest useful test

Draft for the project maintainer. Randomly assign ten first-time builders to two equal groups. Give each group the same README with only the example and setup order changed. Use the same supported AI tool and offer no coaching.

Count how many in each group independently submit a relevant decision and receive a proposed test within five minutes. Record setup failures separately. Compare example-first with setup-first.

- At least two more completions out of five with example-first → keep provisionally and repeat with more readers.
- Equal or fewer completions → stop the rollout and inspect where readers got stuck.
- One more completion, an incomplete group or a tool outage → inconclusive. Repeat before deciding.

Proposed review date is seven days after recruitment starts. Preserve the original counts, prior intent and limitations in the [review record](../templates/decision-review-template.md). This small trial cannot establish an effect on long-term use.

## 中文速读

旧版 README 把示例放在安装前。读者可能因此更容易代入自己的问题，也可能本来就打算试用。现有材料没有首次使用数据。

拟请维护者把 10 位新用户随机分为两组，每组 5 人。只交换示例和安装说明的顺序，记录每组有几人在 5 分钟内独立提出相关决策并获得测试建议。示例优先组多完成至少 2 人就暂时保留并扩大测试，持平或更少就暂停，多 1 人、人数不足或工具故障则待复测。招募开始 7 天后复盘。实验尚未执行。
