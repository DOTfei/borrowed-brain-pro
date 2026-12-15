# Can readers find the Codex install command?

**Status • Technical check completed 2026-12-15. Human trial pending, 0/10 enrolled.**

The maintainer adopted an installation shortcut in [P2](https://github.com/DOTfei/borrowed-brain-pro/commit/0bcd0a085565693745ad27535abc3fdb6215a281) after comparing two projects. The [original proposal](../examples/project-comparison.md) asks whether first-time readers can find the right command within 30 seconds. This record separates the working link from its effect on readers.

## Browser check

Both local pages use the [P1 English README](https://github.com/DOTfei/borrowed-brain-pro/blob/bdb2c635af889901926aa0f0aa06b704e8312a92/README.md) from the introductory quote onward with the same banner, local styles and Quickstart anchor. Only B adds a “Find installation instructions” link after the quote. The generated HTML was checked for equality after removing this link.

| Chrome viewport | A initial | B initial | B after shortcut |
| --- | ---: | ---: | ---: |
| 375 × 812 | 3871 px | 3912 px | 124 px |
| 1280 × 812 | 2636 px | 2677 px | 99 px |

Values are the rounded vertical position of the top of the installation code block relative to the viewport. A click brought the block into view at both widths. The check used local styling, omitted language links and badges, and did not time a reader or run any installation. On narrow displays the command may require horizontal scrolling. P2 uses different link wording. No claim about faster discovery or adoption follows from these measurements.

## Trial protocol

The maintainer assigns ten consenting first-time readers to the next unused row of a shuffled list, five per page. Use the same desktop viewport, clean tabs and no coaching. Start timing when the assigned page is shown. Give everyone the same task.

> Find the Codex installation command and point to it. Do not run it or leave this page. You have 30 seconds.

Record when Quickstart is first visible and when the answer is given. A correct answer points to the line ending in `~/.codex/skills/borrowed-brain-pro` within 30 seconds. Record timeouts as failures. Use anonymous IDs and omit private notes. A quick jump followed by a wrong answer suggests platform selection needs attention.

Review seven days after recruitment begins. Preserve the [original thresholds](../examples/project-comparison.md#test-on-b). Incomplete groups or one additional correct answer in B are inconclusive. With five per group, keep provisionally and repeat if B has at least two additional successes. Stop and investigate if B ties or trails A. Record both counts out of five, limitations and the next action. Keep individual records local.
