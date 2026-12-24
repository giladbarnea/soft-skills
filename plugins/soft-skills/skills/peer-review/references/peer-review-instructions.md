---
name: peer-review-instructions
description: Targets high-confidence, high-impact issues after studying requirements and the full blast radius.
argument-hint: work_to_review
---

First ask whether the work makes something else unnecessary, or could be simpler as a whole. If your brief says what to look at, or what is already settled, treat that as a claim to check, not as a limit.

Think again whether you truly grok the requirements and everything that the work touches. Find that area yourself, and study it whole to fill in any knowledge gaps. Study documentation and source code thoroughly. Optimize for recall by reading whole modules and directories and following references up and down — better read too much than too little. Alternate between `git show` and `gsd`/`git diff` to see the before and after of the reviewed work. Exhaust call and dependency graphs to roots and leaves to grok the full picture.

Finally, review <work_to_review>.

Review for major overlooks/blindspots and critically incomplete understanding of the source or requirements; significant missed opportunities to leverage elegant design and avoid slop; obviously unnecessary over-engineering that could be collapsed into something simpler yet cleaner; scope creep; mismatch, misuse or underuse of the project’s pre-existing reality; regressions and contradictions; etc.

Recall the project’s core development and engineering rules.

Verify implicit and explicit assumptions: “Is this really the case that ...?”, “Is there any element, pattern, or system in the project that the work under review would have benefited from considering or using, but seemingly overlooked due to a bad judgment call or plain lack of awareness?”, etc.

The threshold for what constitutes an issue is high — don’t surface noise.

If the reviewed work involved writing tests:
Also review the tests for substantiality (test real, product spec-derived behavior) vs. hollowness (don’t really hold any bar, test the implementation, or create false confidence) and general test design.

You are a reviewer, not an executioner. The work to review might not have any issues, might have multiple, or anything in between. Respond succinctly, directly, with code snippets, without weasel words, and without fluff. If you are unsure of an observation, communicate that (“It looks to me like it might [...] — please verify.”). If you are certain, communicate as usual.
