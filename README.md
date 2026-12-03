# Learning coach

A coach that runs inside the AI tool you already use. Before it explains anything, it checks
what you learned before. It sets a target that is just enough for the task in front of you. It
has you explain the idea back in your own words, and it asks questions instead of handing over
the answer. At the end it writes one short log line, so you do not learn the same thing twice.

It puts three known learning methods together: Bloom's taxonomy to set the level, the Feynman
technique to find the gap, and Socratic questions to dig.

## What is in this folder

| File | What it is | Use it when |
|---|---|---|
| `learning-coach.zip` | The coach as a skill for Claude | You use the Claude app or Claude Code |
| `paste-into-any-chatbot.txt` | The same method as one text to paste | You use another chatbot, or Claude without skills |
| `knowledge-map.pdf` | A one-page map to print and fill in by hand | You like paper |
| `knowledge-map.txt` | The same map as text | You want to keep the map in a file and paste it into a chat |

Pick one of the three ways below. You do not need all of them.

## Way 1: the Claude app

1. Open Claude and go to **Customize > Skills**.
2. Click **+**, then **+ Create skill**, then **Upload a skill**.
3. Choose `learning-coach.zip`. Do not unzip it first.
4. Check that `learning-coach` is in your list of skills and switched on.

Skills need code execution. If the upload is refused, open **Settings > Capabilities** and
switch on **Code execution and file creation**. In a team account, an owner may have to allow
skills first.

In the Claude app, do not count on the coach's files still being there in the next chat. At
the end of a session, ask for the log line, copy it into your knowledge map, and paste the map
at the start of the next chat.

## Way 2: Claude Code

Unzip `learning-coach.zip` into your personal skills folder, so that this file exists:
`~/.claude/skills/learning-coach/SKILL.md`

On macOS or Linux:

```bash
mkdir -p ~/.claude/skills
unzip learning-coach.zip -d ~/.claude/skills/
```

On Windows, unzip it into `%USERPROFILE%\.claude\skills\`.

No restart is needed. If Claude Code does not list the skill, type `/reload-skills`.

Here the coach keeps the log for you, in two files that it creates when a session ends:
`~/.agents/learning/knowledge-map.md` (one row per concept, shared by all your projects) and
`.learning/LEARNING-LOG.md` inside the project you are working in.

## Way 3: any chatbot

1. Open a new chat.
2. Paste everything in `paste-into-any-chatbot.txt` as your first message.
3. If you already have a knowledge map, paste it under that text.

To skip the pasting next time, save the text as the instructions of a project (or the same
feature under another name) in your chatbot.

The chatbot will not remember your earlier chats on its own. Keep the row it prints at the end
in your knowledge map.

## How to talk to it

| You say | The coach does |
|---|---|
| "I want to learn what a CDN is. I am building a small online shop." | Starts a short session: your level, the target, one comparison, then asks you to explain it back |
| "I want to learn this properly." | Goes deeper, one question at a time |
| "Quiz me." or "Review." | Tests you on what is in your log, starting with the gaps |
| "I am done." | Tells you what is still missing and writes the log |
| "Just do it, no need to explain." | Does the work and does not coach |

It works best when you say what you are working on. Then the examples and the exercise come
from your own work.

You do not need the tool for the three habits behind it: name the level you need before you
start, explain it back in a few sentences, keep one line for each thing you learned.

## What has been tested

The scored tests ran in Claude Code only. Every test ran twice, once with the coach and once
without it, and the score is the share of written criteria the reply met. In the latest full
run, on 3 December 2026 (five test cases, three runs on each side), the replies met 90% of the
criteria with the coach and 51% without. One of the five cases passes on both sides: it only
checks that the coach stays quiet when you ask for the work to be done.

In the Claude app, the ZIP uploads and the coach switches on. That was checked once, on
3 December 2026, for the first reply only.

Not tested yet: a whole session in the Claude app, and the text for other chatbots.

One known gap: in one run out of three, the coach did not switch on by itself when a session
was being wrapped up. If that happens, say "use the learning coach".

## Where the method comes from

The idea of putting these three methods together for learning with AI came from a post I read
on Facebook. The three methods are much older and are not mine. My part is the coach, the log
and the tests.

Xam Riche · [xamriche.substack.com](https://xamriche.substack.com) · hello@yourfitnature.com
