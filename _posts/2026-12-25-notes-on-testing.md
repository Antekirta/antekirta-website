---
title: Notes on testing
category: engineering
topic: Testing
---

A useful regression test starts with **what someone can observe**. If an interrupted upload leaves a draft behind, the test can check that the draft is still editable and that a second attempt publishes it once.

Keep the sequence short enough to read in one sitting:

- Start with a draft that has never been published.
- Interrupt the upload and check that the draft is still available.
- Retry and check that exactly one published entry appears.

When the test fails, the step that broke should tell the next person where to look.
