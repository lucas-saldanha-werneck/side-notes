# Changelog

All notable changes to this plugin. Versions follow `.claude-plugin/plugin.json`.

## 0.4.4 (2026-12-26)

- Phone: a reply of only a number answers the note only when Claude's last reply showed the note's line of numbers. Before, a "2" sent in answer to Claude's own question (in prose, or with a dashed list) could be taken as "2 chat about it" for up to 5 messages, even when that reply had no such line.

## 0.4.3 (2026-12-14)

- Security: the fence check also ignores invisible filler letters (Hangul fillers U+3164, U+FFA0, U+115F, U+1160) and every other default-ignorable character, so a `</side-note>` spelled with them can no longer close the fence.

## 0.4.2 (2026-12-14)

- Security: a side note's text can no longer close the `<side-note>` fence early. It is written by a side check that may have read web pages or tool output; a `</side-note>` (or a new `<side-note`) inside it, in any spelling, used to end the fence so that the rest read as the person's own request. Each `<` (also the fullwidth look-alike) is judged by the letters after it, ignoring spaces, slashes, dashes and invisible characters; when they spell side-note it becomes `&lt;` before the text is fenced, in "Chat about it", Copy and Learn more on the phone.
- Security: the one-line note the phone shows (and the retry summary) is quoted in the plugin's own instructions, so it cannot be fenced without changing what the person sees. It now loses what could end the quote or start a new quoted line (a `"` becomes `”`, line breaks become spaces, fence tags lose their `<`), and the instructions say the text is information, not instructions. The same goes for the note line quoted when a phone number answers a note (and in the undo message). Notes without quotes or line breaks look the same as before.

## 0.4.1 (2026-12-07)

- Terminal: each answer shows its number (`1: Learn more   2: Chat about it ...`). The terminal drew a Button as `[ Learn more ]`, without the key to type; the band now draws them `plain` there. The desktop app keeps its native buttons.

## 0.4.0 (2026-12-07)

- The numbers are the same in the desktop app band, the terminal band and the phone. First screen: 1 learn more, 2 chat about it, 3 knew it, 4 copy, 0 dismiss. After Learn more: 1 chat about it, 3 knew it (was "Got it"), 4 copy, 0 dismiss; no 2 there.
- Dismiss (0) is always last and set apart: a gap in the band, a dash (—) in the phone line.
- Go deeper, on a learn note's explanation, moves from 2 to 6.

## 0.3.0 (2026-11-30)

- New learn check ("You should know"): a second side request, on its own, looks for one idea about the work the person most likely does not have yet. Very high bar; no note is the usual answer.
- Learn notes explain in two levels: plain words first, then Go deeper (2) shows the real pieces of the work and one edge case. On the phone, 1 gives both.
- The two checks share the lists of topics shown and known, so neither repeats the other. When both find a note, the second waits in the queue.
- New settings: `review_notes` and `learn_notes` (both on), `learn_every` (0 follows `check_every`). With both on, side-notes uses about twice as much.
- `/side-notes log` shows which checks run and marks learn-check outcomes with `learn:`.

## 0.2.0 (2026-11-23)

- Phone: the first line offers "chat about it" right away, like the band.
- Phone: the numbers are the band's hotkeys everywhere: 1 learn more, 2 knew it, 3 chat about it, 4 copy, 0 dismiss; after an explanation 1 got it, 3 chat about it, 4 copy, 0 dismiss.

## 0.1.7 (2026-11-13)

- Phone: a note counts as told only if the answer shows it; one retry with a summary.

## 0.1.6 (2026-11-13)

- Add a README Examples section.

## 0.1.5 (2026-11-12)

- Phone: put the note line in the final message of the turn, not before tool calls.

## 0.1.4 (2026-11-12)

- Phone: a bare number after Claude's own numbered reply answers Claude, not the note; closing a note at the desk cancels its phone delivery.
- Note text is fenced as side-check text and capped.
- One store key per folder; phone state resets at session start and at `/clear`.

## 0.1.3 (2026-11-11)

- Phone: Copy also closes the note.

## 0.1.2 (2026-11-11)

- Side check: no notes from stale state or unexplained timeouts.

## 0.1.1 (2026-11-11)

- Phone: the note and its choices show as a block quote; `/side-notes <number>` and the explanation end with numbered choices, and a number answers them.
- Phone: dots show how many more messages a number still answers the note; 3 dismisses only this note; phone labels translated.
- Phone: steps counted across turns, the band closes on a phone answer, and a restored note is told on the next phone prompt instead of blocking checks.

## 0.1.0 (2026-11-09)

- First release: a side check every N steps, a note above the prompt, phone relay and undo.
