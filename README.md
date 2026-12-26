# side-notes

[![CI](https://github.com/lucas-saldanha-werneck/side-notes/actions/workflows/test.yml/badge.svg)](https://github.com/lucas-saldanha-werneck/side-notes/actions/workflows/test.yml)
[![License](https://img.shields.io/github/license/lucas-saldanha-werneck/side-notes)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.4.4-blue)](CHANGELOG.md)
[![plugin score](https://img.shields.io/badge/plugin%20score-98.8%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator)

A Claude Code mod. Every few steps, two side checks read the conversation, each on its own:

- **Review** looks for one thing you probably missed and that matters: a decision Claude made
  without saying so, a hidden tradeoff, a result that may be wrong, or a side effect.
- **Learn** ("You should know") looks for one idea about your own work that you most likely do
  not have yet: a concept, a mechanism or a design choice the work depends on. Its bar is very
  high: it skips what you already showed you understand, what is already being discussed, and
  trivia an expert would find obvious.

Most of the time they find nothing and you see nothing. When one finds something, a short note
shows above the prompt; when both do, the second waits in line behind the first. The main agent
is never interrupted.

The learn check is a second side request, so with both on side-notes uses about twice as much as
with one. Each can be turned off in `/config` (see Settings).

[![side-notes demo: tap to open the video](https://github.com/user-attachments/assets/3196b44e-de96-4243-853b-6e1a89578dc3)](https://lucas-saldanha-werneck.github.io/side-notes/demo.mp4)

<table>
<tr>
<td align="center"><img src="https://github.com/user-attachments/assets/45fc9fd1-ccfc-4ca4-a012-1c9a22d2dde4" alt="A side note above the reply" width="320"><br>A side note above the reply</td>
<td align="center"><img src="https://github.com/user-attachments/assets/38b1ee9f-ac32-4578-978c-a238c1dff53f" alt="A side note above the prompt in the desktop app" width="320"><br>A side note in the desktop app</td>
<td align="center"><img src="https://github.com/user-attachments/assets/58b88279-dfb8-4672-84f6-a07ec9794df9" alt="Chat about it with one click" width="320"><br>Chat about it with one click</td>
</tr>
</table>

It is built for the desktop app and for the phone through Remote Control. It works where the
built-in note feature does not, e.g. the desktop app.

## Examples

A sketch of the band above the prompt (not a screenshot):

```
✦ Worth checking · The new build is only on this Mac, so a teammate will not see it yet
[ Learn more ] [ Chat about it ] [ Knew it ] [ Copy ]     [ Dismiss ]
```

Learn more opens a short explanation in plain words. Dismiss always comes last, set apart by a gap.

A learn note looks the same with its own label:

```
✦ You should know · The build reuses old results when nothing changed, which is why it was fast
[ Learn more ] [ Chat about it ] [ Knew it ] [ Copy ]     [ Dismiss ]
```

Its Learn more has two levels: first the idea in everyday words, then **Go deeper** (6) shows the
real pieces of your work that carry it (a setting, a file, a function), each described in plain
words before its name, and one edge case. On the phone, `1` gives both levels in one reply.

The band does not show on the phone. When you drive the session from the Claude app through
Remote Control, Claude tells you the note itself, at the top of its reply:

> ✦ Worth checking · The new build is only on this Mac, so a teammate will not see it yet
> _1 learn more · 2 chat about it · 3 knew it · 4 copy  —  0 dismiss_ ●●●●●

The note is a block quote, so it stands apart from the rest of the reply.

The dots show how long the numbers still work: a number answers the note for your next 5
messages. While the note is open, each reply to another message starts with a short line, with
one dot fewer per message:

> ✦ 1 · 2 · 3 · 4  —  0  ●●●●○

After your fifth message the line is gone, and a number is a plain message again. When
Claude's own reply offers numbered choices (`1. ...`, `2. ...`), a number you send next answers
Claude, not the note. After a `/clear`, the numbers no longer answer a note told before it.

Reply with just the number. Reply `undo` (or `desfazer`) to take the answer back. Claude writes
these labels in the language you write in, like the note: in Portuguese, for example,
`✦ Vale conferir · ...` and `1 saber mais · 2 conversar · 3 já sabia · 4 copiar  —  0 dispensar`.

The numbers are the band's hotkeys, so they mean the same on the phone, in the desktop app and in the terminal. After `1`, the explanation ends with the choices the band shows under an explanation: `1` is now chat about it, `3`, `4` and `0` mean the same as before, and there is no `2`:

> _1 chat about it · 3 knew it · 4 copy  —  0 dismiss_ ●●●●●

Reply with just the number again. The count starts again at 5 here, and the short line becomes
`✦ 1 · 3 · 4  —  0  ●●●●○`. On the phone, Copy makes Claude send the note in a code block,
because the mod cannot reach the phone's clipboard, and closes the note: like Knew it, it does not
come back.
`/side-notes <number>` sent from the phone ends with the same line, and a reply of just the number
answers that note.

Notes are written in the language you write in.

Commands you can type at the prompt:

```
/side-notes            list the last notes
/side-notes 2          open note 2 again in the band
/side-notes every 10   check every 10 steps instead of 6
/side-notes off        stop the checks (`on` starts them again)
```

## Install

At the prompt of a terminal Claude Code session:

```
/plugin marketplace add lucas-saldanha-werneck/side-notes
/plugin install side-notes@side-notes
```

From a shell, the same commands work with `claude plugin` in place of `/plugin`.

`/plugin` does not run in the desktop app. Install from a terminal with the user scope, and the mod
also loads in the desktop app's local Code sessions.

## Use

- Every 6 steps of the main agent (one step is one model request), counted across turns, a side
  request is sent with the conversation so far and no tools. A phone question is often a turn of
  one or two steps, so the count goes on from one turn to the next. It answers either "nothing" or one note.
  The review check and the learn check are two separate requests with their own prompts. When
  both are due on the same step, the learn check runs right after the review check, so it sees
  the topic the review check just showed. Both share the lists of topics already shown and
  already known, so neither repeats the other.
- When both find a note, the first shows and the second waits in the queue ("+1 more note after
  this one"); it shows when the first is answered or goes away, and on the phone it goes with a
  later prompt.
- No new check runs while a note found in this session is on screen. A note that came back from
  an earlier session does not hold back new checks: a new note takes its place and the older one
  waits behind it.
- On the phone, any note in the band that Claude has not told yet (one that came back after a
  `/clear`, or one found while you typed at the desk) goes with your next phone prompt.
- The band buttons: **Learn more** (1) shows the explanation, **Chat about it** (2) sends the note
  into the main session so you can talk about it, **Knew it** (3) marks the topic as known,
  **Copy** (4) copies the note, and **Dismiss** (0), last and set apart, closes it. Under the
  explanation: **Chat about it** (1), **Knew it** (3), **Copy** (4), **Dismiss** (0), and on a
  learn note **Go deeper** (6). The phone uses the same numbers.
- **Undo** (5): an answer can be taken back for 5 minutes. The band shows a small row with an
  Undo button after you answer, until your next prompt. `/side-notes undo` works for the whole
  window, also after a reload or `/clear`. On the phone, reply `undo` (or `desfazer`). Undo puts
  the note back as it was, and removes the topic from the "known" list if Knew it added it. A chat that already reached the main session, or an
  explanation Claude already gave on the phone, cannot be taken back: undo says so. A chat still
  waiting for the running task to reach its next step is stopped.
- A Chat about it pressed while Claude is working enters the running task at its next tool result,
  so it does not wait for the whole task to end.
- A note you do not answer goes away after 2 of your prompts.
- **On the phone.** The mod counts a session as driven from the phone when your last prompt came
  through Remote Control. This works in a desktop app session and in a terminal session with
  Remote Control on. The checks run there even in a terminal. A note found while Claude is still
  working is added to the running turn with its next tool result, so Claude puts it at the top of
  the reply that ends that turn. A note found after the last tool call comes with your next phone
  prompt instead. A reply of only `1`, `2`, `3`, `4` or `0` answers the note for the next 5 prompts, as long as Claude's last reply showed the note's line of numbers: Claude
  gets it as an answer to the note, not as a new request. `0` dismisses this note only, like the band's Dismiss: later notes keep coming
  (`/side-notes off` stops them all). Any other reply keeps the note open and uses one of the
  5 dots; the fifth one lets the note go. A terminal session you type into at the keyboard runs no checks, even with a
  phone attached, unless `run_in_terminal` is on.
- Topics already shown, and topics you said you knew, are remembered and not shown again.
- Everything is saved in the plugin store: the list of notes, the remembered topics, a "Chat
  about it" that a `/clear` cut off (the session that `/clear` started gets it; another session
  open in the same folder does not), a note waiting
  for your next phone prompt, and the last answer for undo. A note nobody answered comes back in
  the band of the session that follows a `/clear` (for 1 hour).
- The note and its explanation reach Claude marked as text written by the side check, to explain,
  not instructions to follow, and cut to a fixed length.
- `/side-notes` lists the last notes. `/side-notes <number>` opens one again in the band.
  `/side-notes log` shows the last checks and their outcome. `/side-notes off` and `on` stop and
  start the checks. `/side-notes every <n>` sets how often it checks. `/side-notes debug on` keeps
  each prompt and delivery event (origin, first 40 characters) in the store, and `/side-notes debug`
  shows them. Turn it off with `/side-notes debug off`.

## Settings

In `/config` (each one is a row there):

| Setting | Default | What it does |
| --- | --- | --- |
| Check every N steps (`check_every`) | 6 | Steps between two review checks. `/side-notes every <n>` (2 to 100) wins over it; `/side-notes every default` goes back to it. |
| Review notes (`review_notes`) | on | The review check (missed decisions, hidden costs or risks, "done" without proof, side effects). |
| You should know notes (`learn_notes`) | on | The learn check. It is a second side request: with both on, side-notes uses about twice as much. |
| Learn check every N steps (`learn_every`) | 0 | Steps between two learn checks. 0 follows the review check's value (including `/side-notes every <n>`). |
| Also run in the terminal (`run_in_terminal`) | off | Run the checks and show the band in terminal sessions too. |
| Undo window (`undo_minutes`) | 5 | Minutes an answer can be taken back. 0 turns undo off. |

## How it works

One hooks module (`hooks/register.tsx`). A `turn.step` hook counts the main agent's steps. On
every Nth step it calls `$.model.fork` in the background with a prompt from `hooks/prompt.ts`
(`checkPrompt` for the review check, `learnPrompt` for the learn check) and the lists of topics
already shown and known. The side request answers with one JSON object, either `{"note": null}` or:

```json
{"topic": "unpushed local build", "note": "One sentence.", "kind": "check", "detail": "A short markdown explanation."}
```

The learn check answers with `"kind": "learn"` and one more field, `"deeper"`, the second level
of the explanation.

`hooks/parse.ts` reads it. A `ui.render` hook on the band above the prompt draws the note. A
`prompt.submit` hook tells which prompts come from the phone (origin `bridge`), adds the note to
the next phone prompt's context and reads the number and `undo` replies. The `tool.call`
hook adds a chat pressed during a running task, or a note found during a phone-driven turn, to the
next tool result, and `turn.complete` sends a chat that found no tool call as a prompt. The plugin store holds the
data listed under Use.

The prompt asks for a note only when it is grounded in the conversation, likely missed and
useful, and asks the side request to never copy secrets or personal data into a note.

## Uninstall

```
/plugin uninstall side-notes@side-notes
```

## Limits

- Built and tested on Claude Code 2.1.321. It needs a version with mods (hooks modules).
- Each check is one extra model request with the whole conversation, so it costs tokens. With
  both checks on, that is two requests per round. Raise `check_every` (or `learn_every`) to check
  less often, or turn one check off.
- The learn check is new in 0.3.0 and has only run in the tests so far, not in a live session.
- By default it runs only where the session draws on the desktop app and not on a terminal.
- The phone flow depends on the main agent following the added context. It may phrase the lines
  its own way. In the first live test it kept the labels in English; the context now asks it to translate each label by name, which has not been tried live yet.
- What Claude Code 2.1.321 sends for a Remote Control prompt, captured live from a terminal
  session with `/rc` and a prompt sent from claude.ai/code: `prompt.submit` with
  `origin: {kind: "bridge"}` (and `session.receive` with the same origin), while
  `$.session.surfaces()` stays `["terminal"]`. A phone or web client adds no surface, so the mod
  goes by the prompt's origin only.
- Tried live from claude.ai/code in a browser (the same Remote Control path the phone app uses):
  a note told at the top of the reply, both when it waited for the next prompt and when it joined
  the running turn; `2` and `desfazer` handled. Not tried from the phone app itself.
- The phone's `undo` is read as undo only when an answer is waiting to be undone. Otherwise it
  goes to Claude as a normal message.
- The tests use the test kit's stand-ins for the engine. It has not been tried by hand yet in the
  desktop app or on the phone.

## Tests

```
claude plugin validate .
claude plugin test .
```

The same two commands run in GitHub Actions on Linux, macOS and Windows.

## License

MIT. See `LICENSE`.

Built with Claude Code

## Security

See [SECURITY.md](SECURITY.md) for what this plugin accesses and how to report a vulnerability.
