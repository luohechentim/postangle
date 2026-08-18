# PostAngle v1.0.0: content judgment before translation

Most AI writing tools start too late.

They improve wording after the original material has already failed to answer the important questions: What is the point? Why should this audience care? What evidence earns the claim?

That is why fluent AI content can still feel empty—and why translating it only creates empty content in another language.

We built **PostAngle**, an open-source Codex Skill that puts editorial judgment before rewriting and automation.

## What it does

PostAngle:

1. generates three materially different content angles;
2. scores them for audience relevance, novelty, evidence, and author authority;
3. rejects angles with no grounding;
4. builds one clear line of argument;
5. creates separate Chinese and English editions for their actual readers;
6. verifies claims, attribution, and account identity;
7. asks for human confirmation before publishing;
8. checks the live result instead of assuming a filled composer means success.

## Why we built it

Across 300+ client engagements at [lcax.asia](https://lcax.asia), we repeatedly saw the same problem: expertise was not scarce, but the editorial angle was buried under internal language, generic summaries, and platform routines.

PostAngle turns that operating pattern into a reusable workflow.

It is intentionally not a social calendar, unattended posting bot, or reach guarantee. Strong infrastructure already exists for scheduling. PostAngle focuses on the earlier decision that determines whether distribution is worth doing at all.

## Try it

```text
$postangle Find three angles in these notes, select the strongest evidence-led thesis, and write separate Chinese and English editions. Do not publish.
```

Install from the [v1.0.0 release](https://github.com/luohechentim/postangle/releases/tag/v1.0.0) or follow the instructions in the [README](https://github.com/luohechentim/postangle#install).

## Help shape the next version

Share one of the following below:

- a before/after example where translation preserved weak thinking;
- a language or audience pair PostAngle should support next;
- an editorial failure mode the current ANGLE framework misses;
- a real workflow where writing quality and publishing automation need to meet.

---

## 中文说明

多数 AI 写作工具开始得太晚：它们在润色句子，却没有先判断这篇内容到底有什么观点、证据和传播价值。

PostAngle 先提出并筛选三个内容角度，再建立论证结构，最后才分别写中文与英文版本。自动发布只是最后一步，而且必须经过人工确认与发布结果验收。

如果你也遇到过“中文有经验、英文像机翻”“内容发得很勤、读者却记不住观点”的问题，欢迎在讨论区留下真实案例。
