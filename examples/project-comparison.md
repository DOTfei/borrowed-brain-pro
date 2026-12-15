# Can a new reader find installation instructions?

**Illustrative comparison.** The README observations are public. The proposed test has no participants or results yet.

## Decision

Try one shortcut to the existing Quickstart section in Borrowed Brain Pro. Assume the reader wants to install a skill and the maintainer can change documentation only. A's audience seeks education advice, while B targets builders. The shared task ends at finding the correct instructions.

## Side by side

| Step | A · zhangxuefeng-skill | B · Borrowed Brain Pro before this change | Implication |
| --- | --- | --- | --- |
| Find installation | [Opening navigation](https://github.com/alchaincyf/zhangxuefeng-skill#安装) links to 安装. | [P1 opening](https://github.com/DOTfei/borrowed-brain-pro/blob/bdb2c635af889901926aa0f0aa06b704e8312a92/README.md#L1-L24) offers language and website links. Quickstart comes later. | Adapt the shortcut. |
| Preview output | [效果示例](https://github.com/alchaincyf/zhangxuefeng-skill#效果示例) precedes installation. | [Worked example](https://github.com/DOTfei/borrowed-brain-pro/blob/bdb2c635af889901926aa0f0aa06b704e8312a92/README.md#L44-L98) also precedes setup. | Keep the preview. |

## What transfers

An early link might reduce scrolling. A competing explanation is that readers struggle to choose a platform even after finding the instructions. Record time to reach Quickstart separately from time to identify the correct command. A's installer may support different environments. Leave B's install commands unchanged. Neither README establishes conversion or explains popularity.

## Test on B

Draft for the maintainer. Prepare two copies of the same P1 README differing only by one link to Quickstart. Randomly assign ten first-time readers to two groups of five. Ask each to find the Codex install command within 30 seconds without running it. Count correct answers out of five per group. Do not compare whole releases, which differ in other ways.

- Two or more additional completions with the link → keep provisionally and repeat.
- No improvement or a decline → stop and check where readers hesitated.
- One additional completion or incomplete groups → inconclusive.

Review seven days after recruitment begins using the [review template](../templates/decision-review-template.md). This trial measures discoverability only.

## 中文摘要

两个 README 都先展示效果。参考项目开头有安装入口，Borrowed Brain Pro 的 P1 版需要继续往下找。建议保留示例，复用原有安装区，只增加一个跳转链接。如果读者能找到安装区，却选错平台，就该检查平台说明。

拟用两份只差一个链接的 P1 文档，每组随机分配 5 位新读者，统计 30 秒内找到正确 Codex 安装命令的人数。多完成至少 2 人就暂时保留并复测，持平或下降就暂停，多 1 人或人数不足则待定。维护者在招募开始 7 天后复盘。尚未开展用户试验。
