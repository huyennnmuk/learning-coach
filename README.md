# Learning coach

**Keep what you learn, in your own words.**

Most AI explanations are gone by next week. This coach has you explain the idea back, then
keeps a map of what you actually know. Ask the dumb question: it still gives you the answer
when you ask for it.

- **It is** a coach you paste into Claude, ChatGPT or another chatbot. It checks what you know, has you explain it back and writes one row for your knowledge map.
- **It is not** an assistant that does it for you, and not an app: nothing to install, and the map is yours.
- **It is not tested with readers yet.** It is built on methods with strong evidence, but nobody has measured what it does for your learning.

A coach that runs inside the AI tool you already use. Before it explains anything, it checks
what you learned before. It sets a target that is just enough for the task in front of you. It
has you explain the idea back in your own words, and it asks questions instead of handing over
the answer. At the end it writes one short row for your knowledge map, with the date to look
at it again, so you do not learn the same thing twice.

It puts three known learning methods together: Bloom's taxonomy to set the level, the Feynman
technique to find the gap, and Socratic questions to dig.

## Start in 60 seconds

1. In Claude or ChatGPT, make a new **Project**. Both work on the free plan.
2. Paste everything in `paste-into-any-chatbot.txt` into the project's **Instructions**.
3. Start a chat in the project and type: *"I want to learn X so I can do Y."*

That is all. The rest of this page is for other ways to install it and for keeping your map.

## How is this different from study modes?

ChatGPT's Study Mode (the `/study` command in an ordinary chat, not inside a Project) and
Gemini's Guided Learning are good at teaching inside one chat. Gemini's study notebooks, out since June 2026, go further: a quiz finds your
level, your goal is split into a plan, and a board shows your progress. If you already study in
Gemini, try them.

This coach differs in three ways. **You own the map**: it is a short text file or a printed
page that you keep, not a record held by one company, so it goes with you from chat to chat and
from tool to tool, and the coach starts from it instead of teaching you again what you know.
**It runs in an ordinary chat**: a Project or a first message, no app and no terminal. **It
works in the language you write in**: it was tested in English and Vietnamese, and it gives the
English term next to yours when a word could mean two things.

## Questions people ask

**Can't I just prompt this myself?** Yes. It is a prompt, and you can read all of it in
`paste-into-any-chatbot.txt`. What you get is a way of learning that has been checked in
scripted test sessions, and a map you keep.

**Won't it just agree with me?** It is told to keep a correction when you push back without a
reason, and to change it when you give one. It can still be wrong: see "What it does not do".

**I don't have time for extra steps.** Say "just tell me" and it answers in a few sentences.
Say "just do it, no need to explain" and it does the work without coaching.

## What is in this folder

| File | What it is | Use it when |
|---|---|---|
| `paste-into-any-chatbot.txt` | The coach as one text to paste | Way 1 and Way 4: a Project, or any chatbot |
| `learning-coach.zip` | The coach as a skill for Claude | Way 2 and Way 3: the Claude app or Claude Code |
| `knowledge-map.pdf` | A one-page map to print and fill in by hand | You like paper |
| `knowledge-map.txt` | The same map as text | You keep the map in a file and give it to the coach |

Pick one way. You do not need all of them.

## Way 1: a Project in Claude or ChatGPT (start here)

1. Make a new Project.
2. Paste everything in `paste-into-any-chatbot.txt` into the project's Instructions.
3. Add `knowledge-map.txt` to the project's files.
4. Start a chat inside the project.

The coach cannot change the file for you. At the end of a session it prints one row: copy it
into your `knowledge-map.txt` and upload the new version to the project.

On free ChatGPT, do not paste the text into custom instructions: they hold 1,500 characters and
the text is longer. Use a Project.

## Way 2: the Claude app, as a skill

1. In the sidebar, open **Plugins** and choose **Upload a plugin**. If you see
   **Customize > Skills** instead, click **+**, then **+ Create skill**, then **Upload a skill**.
2. Unzip the gift package first, then choose `learning-coach.zip` (about 12 kB) from inside it.
   Do not choose the whole package: Claude refuses a ZIP that holds another ZIP.
3. Check that `learning-coach` is in your list and switched on.

Skills need code execution. If the upload is refused, open **Settings > Capabilities** and
switch on **Code execution and file creation**. In a team account, an owner may have to allow
skills first.

Do not count on the coach's files still being there in the next chat. Keep the row it prints
at the end in your knowledge map, and paste the map at the start of the next chat.

## Way 3: Claude Code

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

## Way 4: any other chatbot

1. Open a new chat.
2. Paste everything in `paste-into-any-chatbot.txt` as your first message.
3. If you already have a knowledge map, paste it under that text.

Custom GPTs and Gemini Gems are being retired in December 2026, so this package does not use them.

## How to talk to it

| You say | The coach does |
|---|---|
| "I want to learn what a CDN is. I am building a small online shop." | Starts a short session: your level, the target, one comparison, then asks you to explain it back and how sure you are |
| "I don't know where to start." | Asks what you want to be able to do, and offers two first questions |
| "I want to learn this properly." | Goes deeper, one question at a time |
| "Just tell me the answer." | Gives it in a few lines, then offers one optional question to try it on another case |
| "Quiz me." or "Review." | Asks you to recall first, starting with what is due and what you got wrong |
| "I am done." | Tells you what is still missing and writes your row, with the next review date |
| "Just do it, no need to explain." | Does the work and does not coach |

It works best when you say what you are working on. Then the examples and the exercise come
from your own work.

## Your knowledge map

Each row holds the level you reached, your summary in your own words, the gaps, what you got
wrong, a question for next time and the date to review. A level you reach on the day you learn
it is marked *unconfirmed*: right after an explanation, repeating it back is easy. It is
confirmed when you get it right again on a later day, before you read your summary.

Review on the date in the row: answer the question first, then check. Right, and the next
review is further away (1, 3, 7, 21, then 60 days). Wrong, and it comes back tomorrow.

You do not need the tool for the habits behind it: name the level you need before you start,
explain it back in a few sentences, keep one row for each thing you learned, and recall it
before you reread it.

### Set a reminder for the review date

The coach cannot send you anything. At the end of a session it asks what you already do that
could remind you, such as Monday's first coffee, and writes it next to the review date. If you
also want a nudge, set one yourself:

- Ask your own chatbot: *"Remind me on 14 December to quiz me on what a CDN is."* ChatGPT lets
  free accounts schedule a task like this, Claude lists scheduled tasks for paid plans, and
  Gemini is rolling them out. These features change, so check yours.
- Or put the date in your calendar, with the review question in the note.

One reminder per review is enough. When it comes, open a chat with the coach, paste your map
and say "Review." Coming back late is fine: it asks one question and does not list what you
missed.

## What it does not do

- It does not remember you by itself outside Claude Code. You keep the map and give it back.
- It does not remind you. Your chatbot or your calendar can (see above).
- It is not proven to make you learn faster. It is built on methods with strong evidence
  (recalling before rereading, reviewing at growing intervals, explaining it back), but it has
  not been tested with readers yet.
- It can be wrong. It is told to say when it is not sure and how to check anything you will
  act on. Check numbers, settings and legal or money points yourself.

## What has been tested

The scored tests ran in Claude Code only. Every test ran twice, once with the coach and once
without it, and the score is the share of written criteria the reply met. In the latest round,
on 10 December 2026 (fourteen test cases, three runs on each side), the replies met 95% of the
criteria with the coach and 62% without. Several of the cases replay a session up to a hard
moment, such as a wrong explanation or being stuck twice, and score what the coach does next.

One known gap: in one run out of three, the coach did not switch on by itself when a session
was being wrapped up. If that happens, say "use the learning coach".

In the Claude app, the coach was checked on 10 December 2026 through a whole short session:
upload through Plugins, an explanation with a wrong belief, the fix and the log row.

The Project way was checked on 10 and 11 December 2026 in ChatGPT and in Claude, on paid plans,
for whole short sessions in Vietnamese. Not tested yet: a free plan, the text in other chatbots, and Gemini.

## Where the method comes from

The idea of putting these three methods together for learning with AI came from a post I read
on Facebook. The three methods are much older and are not mine. My part is the coach, the log
and the tests.

Xam Riche · [xamriche.substack.com](https://xamriche.substack.com) · hello@yourfitnature.com
