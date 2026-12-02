# Task Alignment

Task Alignment gives an AI assistant a repeatable way to agree on what to deliver, get your go-ahead, and verify the result. It answers straightforward questions directly, asks only consequential questions, and keeps the final report brief. Anyone can download it and use it for their own AI-assisted work.

## Quick start

| Where | How |
| --- | --- |
| Any text chat | Paste all of [the plain-text prompt](task-alignment-prompt.txt), then send a task. If attachments are supported, attach the file and say "Follow the workflow in the attached file." |
| Claude | In **Customize → Skills**, upload [the skill ZIP](task-alignment.zip) when custom skills and file creation are enabled. [Claude Help](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| Gemini web | Paste the plain-text prompt into a chat or a custom Gem's instructions. [Gemini Apps Help](https://support.google.com/gemini/answer/15235603?hl=en) |
| Gemini CLI | Extract the ZIP and run `gemini skills install ./task-alignment` from the directory that contains the extracted folder. [Gemini CLI docs](https://geminicli.com/docs/cli/skills/) |
| Other Agent Skills clients | Install the [task-alignment folder](task-alignment) using your client's skill import or discovery path. [Agent Skills specification](https://agentskills.io/specification) |

An installed skill follows its client's activation rules. A prompt pasted into one chat applies within that chat. The assistant uses the language you write in and works with the tools it has.

## Try it

- Ask “What is DNS?” for a direct answer.
- Ask “Compare these two proposals for a three-person team and deliver a one-page recommendation.” The assistant should agree on the scope and wait for your go-ahead.
