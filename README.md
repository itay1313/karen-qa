# Karen

**Your AI says the page is done. Karen has six notes.**

Karen is a skill for Claude Code. She opens your page, or your whole app, in a real browser, measures it to the letter, and tells you what is off: the text that stands too close to the edge, the one gap that is 33 when the others are 28, the button label that sits 2.7px too low.

She is annoying. She is also right, and she brings the fix.

[![A surf school dashboard before and after: violet cards and emoji become one tide chart](docs/before-after.gif)](docs/before-after.mp4)

The same app and the same numbers, redesigned from her notes. Her script finds 19 on [the page before](examples/before-after/before.html) and none on [the page after](examples/before-after/after.html).

This is what her notes look like on a page:

![A landing page with Karen's six notes circled in red pen](docs/marked.png)

```
It could be beautiful. First, six notes.

2. It's not in the middle. I didn't measure. Fine, I measured.
   22px above the letters, 16.6px below. The text sits 2.7px too low.
   Fix: Move 2.7px of padding from the top to the bottom.

3. I noticed. Everybody notices. Only I say it.
   Gaps across the row: 28, 28, 33px. One of these is not like the others.
   Fix: Use one gap for all of them (28px), set on the parent, not on the children.
```

And when there is nothing left:

> Wow. This is really beautiful. I measured everything and there is nothing to fix. Give me a minute, I'll think of something.

She will. When the mistakes run out she moves on to ideas, and says that they are ideas.

## Install

In Claude Code:

```
/plugin marketplace add itay1313/karen-qa
/plugin install karen@karen-qa
```

Then:

```
/karen:karen http://localhost:3000
/karen:karen fix
```

Or just say "ask Karen to look at this page".

There is nothing else to install. She uses the Chrome, Edge or Chromium you already have, and Node 22 or later.

## Why not ask the AI to look at a screenshot?

A model looking at a screenshot guesses. It says "consider increasing the padding" about a page with perfect padding, and misses the gap that is 5px off. Karen splits the job:

1. **The tape.** A script measures the live page. Distances go to the letters, from cap height to baseline, not to the invisible line box around them. That is how a label with "equal" padding still turns out to sit too low.
2. **The eye.** Claude looks at the screenshots, throws out what was done on purpose, and adds what no tape can find: numbers that don't add up, a month missing from an average, one thing with three names.
3. **The mouth.** At most six notes, each with a number, a place and a fix. If only three are real, you get three, and then what she would do if it were hers.

## What she notices

| | |
|---|---|
| **Too close** | text against a box, a picture, the window's edge, or other text |
| **Not in the middle** | labels in buttons and rows, icons beside words |
| **Uneven** | gaps in a list, air above and below a section, the distance from a head to its text |
| **Almost** | almost aligned, almost the same height, almost the same grey, 15px beside 16px |
| **Hard to read** | contrast, also over a photo, at its worst spot, tight lines, long lines, tiny text, one lonely word on the last line |
| **Broken** | sideways scroll, cut letters, text over text, squashed pictures, Lorem |
| **Nobody read it again** | links that go nowhere, last year's copyright, two kinds of quotation marks, a word written twice |
| **Made by a machine** | violet gradients, gradient text, emoji as icons, everything centred |

She checks a desktop and a phone, and goes through the page with the keyboard. She reads right-to-left pages from the right, and measures Hebrew by Hebrew letters. She answers in the language you talk to her in.

## A whole app

```
/karen:karen review the whole app
```

She goes through the screens, up to twelve in a run, and compares them. That is where the good ones are:

```
Did two different people make these pages? They should talk.
   The main heading size is 48px on 3 screens and 44px on /about.
```

Claude opens the menus, the dialogs, the empty list and the form with errors, and she looks at those too.

## Fix, and look again

`/karen:karen fix` finds the cause in your code (the token, the component, the parent's `gap`), changes it, and measures again:

```
Last time: 4 fixed, 2 not (3, 5). I noticed.
```

## Without Claude

The tape works on its own, also in CI:

```bash
git clone https://github.com/itay1313/karen-qa
node karen-qa/skills/karen/scripts/karen.mjs http://localhost:3000 --strict
```

`--strict` exits with 1 while something is broken. You get a `report.html` with every note marked in red pen, ready to send to whoever made the page. That may be you.

| Option | |
|---|---|
| `--crawl 8` | follow the site's own links |
| `--click ".menu"` | press this first |
| `--dark` | the dark colours |
| `--cookie "session=..."` | a page behind a login |
| `--width 1440,768,390` | window widths |
| `--scope ".pricing"` | one part of the page |
| `--all` | every note, not only six |
| `--ignore tiny-text` | leave a rule out |
| `--since old.json` | what was fixed since then |
| `data-karen-ignore` | on an element: keep her away from it |

## When she is wrong

Then it's a bug, and she would hate that. Open an issue with the page and the note. Every rule in [the tests](test/karen.test.mjs) has a page that breaks it and a page that is close but fine. `npm test` runs them.

This is version 0.1. The measuring has tests; the taste is new, and will get better with your issues.

On her own the script sees a page as it loads. Give her `--click` for what is behind a button. She looks at web apps, not native ones.

## Fewer notes next time

Karen finds the gap that is 33 after it's there. [Flash DSM](https://flashdsm.com/?utm_source=karen&utm_medium=readme) gives your agent the design system before it writes the page, so there are real tokens to use instead of a guess. Same maker as Karen. She works fine without it, and she doesn't send your pages anywhere.

## License

MIT. The name is a joke about being picky. If your name is Karen, you have great taste.
