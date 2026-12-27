---
name: dispatch-outside-the-harness
description: Start a delegate with a terminal multiplexer when the harness cannot set the model, thinking level, and context combination you chose.
---

# Dispatch Outside the Harness

Read this when the configuration you chose in [choose-configuration.md](planning/choose-configuration.md) is one your harness cannot produce, or uses a model that only another harness can run, and the user is willing to use a terminal multiplexer.

Proprietary harnesses limit exactly this. The main agent cannot pick any {model × thinking × context fork} combination it wants. Claude Code and Codex both have this limit.

The bypass is a terminal multiplexer the user already runs, such as `herdr`, `tmux`, or `cmux`. Open a pane per delegate and start the session yourself with the CLI flags below. Then message that session through your harness's session-to-session messaging if it has one. If it does not, communicate through the multiplexer.

## CLI semantics

**Claude Code**

```text
claude --model MODEL --effort THINKING_LEVEL
```

To fork an existing session, add:

```text
--fork-session --resume SESSION_ID
```

**Codex**

```text
codex --model MODEL --config model_reasoning_effort=THINKING_LEVEL
```

The `=` in `--config` is required. Forking is a subcommand:

```text
codex fork SESSION_ID [--model MODEL] [--config model_reasoning_effort=THINKING_LEVEL]
```

**Antigravity CLI**

```text
agy --model MODEL_ID
```

`agy models` lists the IDs. Each ID includes the thinking level, for example `gemini-4-neon-high`. To continue an existing conversation, add:

```text
--conversation CONVERSATION_ID
```

No flag forks a conversation.

## A delegate in another harness

It works like any other delegate, with four differences:

1. **It cannot be a fork of your session.** Give it a [fresh-context brief](briefing/fresh-context.md).
2. **It can stop before it starts.** In a folder it does not know, the CLI first asks whether to trust the folder. Check that it is ready before you send the brief.
3. **Nothing wakes you when it is done.** Your harness does that only for its own delegates. Give the delegate the exact command that sends you a message, for example `herdr agent prompt YOUR_PANE "MESSAGE"`. Also set your own reminder, because its silence can mean failure.
4. **Its answer is easier to read from a file.** Ask it to write long results to a path that you name.
