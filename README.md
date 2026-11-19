# Task Alignment · 任务对齐与交付

Task Alignment gives an AI assistant a repeatable way to agree on what to deliver, get your go-ahead, and verify the result. It answers straightforward questions directly, asks only consequential questions, and keeps the final report brief. Anyone can download it and use it for their own AI-assisted work.

这个 Skill 帮你和 AI 先确定目标、交付内容和格式，再确认开始，完成后核验并简报。简单查问直接答，复杂任务按需澄清。任何人都可以下载并在自己的 AI 工作中使用。

## Quick start / 快速使用

| Where / 使用场景 | How / 怎么用 |
| --- | --- |
| Any text chat / 任意文本对话 | Paste all of [the plain-text prompt](task-alignment-prompt.txt), then send a task. If attachments are supported, attach the file and say "Follow the workflow in the attached file." 将通用提示词全文粘贴给模型，再发任务。支持附件时，也可以发文件，并告诉模型「按附件中的流程协作」。 |
| Claude | In **Customize → Skills**, upload [the skill ZIP](task-alignment.zip) when custom skills and file creation are enabled. 若已启用自定义 Skill 和文件创建，在「Customize → Skills」上传 ZIP。[Claude Help](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| Gemini web / Gemini 网页版 | Paste the plain-text prompt into a chat or a custom Gem's instructions. 可粘贴到对话，也可以作为自定义 Gem 的指令。[Gemini Apps Help](https://support.google.com/gemini/answer/15235603?hl=en) |
| Gemini CLI | Extract the ZIP and run `gemini skills install ./task-alignment` from the directory that contains the extracted folder. 解压后，在该文件夹的上一级目录执行这条命令。[Gemini CLI docs](https://geminicli.com/docs/cli/skills/) |
| Other Agent Skills clients / 其他支持 Agent Skills 的客户端 | Install the [task-alignment folder](task-alignment) using your client's skill import or discovery path. 按客户端的导入或发现规则安装文件夹。[Agent Skills specification](https://agentskills.io/specification) |

An installed skill follows its client's activation rules. A prompt pasted into one chat applies within that chat. The assistant uses the language you write in and works with the tools it has.

安装版按客户端规则加载。粘贴到对话里的版本在该对话中使用。模型会按你使用的语言回复，并根据实际可用的工具执行。

## Try it / 试用

- Ask “What is DNS?” for a direct answer. 问「DNS 是什么？」，模型应该直接答。
- Ask “Compare these two proposals for a three-person team and deliver a one-page recommendation.” The assistant should agree on the scope and wait for your go-ahead. 发一个需要取舍和交付的任务，模型应该先确认目标和交付形式，等你说「可以开始」。
