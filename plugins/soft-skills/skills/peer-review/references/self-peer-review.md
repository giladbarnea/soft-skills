---
name: self-peer-review
description: Ask a fresh agent to review committed work, yours or a delegate's
arguments: work_to_review
loads: references/peer-review-instructions.md
---

Say as little as possible. Whoever did the work has blind spots, and each extra word passes them on: it tells the reviewer where not to look. Do not say what to look at, what is already decided, how the work was built or what was tested. Step aside while the reviewer forms its opinion. The same holds when it checks a corrected version.

First, commit the work. Then dispatch a fresh, flagship subagent (thinking=xhigh if project is medium-sized, thinking=max if large) with the following prompt:

```
The user has given me this task:
<original-user-task>  # Quote verbatim.
{ original user task that resulted in work_to_review }
</original-user-task>

The work is in { repository path }: { sha before the work } to { sha after the work }.

Load the `peer-review` skill and follow its `references/peer-review-instructions.md` reference.

{ if original user task includes instructions to load skills, documents and context-gathering resources: }
    Load the following skills, docs and resources to gain deep understanding of the review space:
    - `skill-1`: `path/to/skill-1/`
    - `doc.md`: ...
    - ...
```

When the review findings are back, note whether a review item is out of scope, or implicitly makes new design decisions behind the words that might be true, but following them would be scope creep. The reviewer is instructed to surface only real issues, not noise, but there is still place for you to exercise judgment.
