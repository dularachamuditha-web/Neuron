# Neuron — Learn Claude, free

Neuron is a free learning website about Claude. It teaches **prompting** and **making your own skills**, and it ships two ready-made libraries you can use in Claude Code today: a **prompt library** (44 prompts) and a **skill library** (38 skills).

The whole website is **one self-contained HTML file**. There is no build step, no framework, no server and no account. Every lesson, prompt and skill is written inside the file, so you can host it for free, or send the file to a friend and it works for them offline.

> Neuron is an independent learning site and is not affiliated with Anthropic.

---

## Contents

1. [What is on the site](#what-is-on-the-site)
2. [Features](#features)
3. [Quick start](#quick-start)
4. [Using the libraries](#using-the-libraries)
5. [Mobile and browser support](#mobile-and-browser-support)
6. [Privacy and offline use](#privacy-and-offline-use)
7. [Contact and requests](#contact-and-requests)

---

## What is on the site

| Section | What it is |
|---|---|
| **Hero** | The top of the page, with an interactive 3D scene of floating terminal-style icons and a pixel mascot that react to your cursor or touch. |
| **What you'll learn** | Cards that lead to the lessons. |
| **Prompting in Claude Code** | A lesson on writing specific prompts, planning first, and giving Claude a check to run. It is written with free-plan users in mind, where every message counts against a usage limit. |
| **Prompt library** | 44 named prompts you can copy and view. |
| **Make your own skill** | A lesson on why skills help, how to create one, and how to use it. |
| **Skill library** | 38 ready-made skills you can view, copy and download as `.zip` files. |

### Prompt library categories

Best practice, Coding, Day to day, Development, Debugging, Learning, Research, UI development and Settings. Each prompt has a short name such as `/code-review`, `/stack-trace` or `/ui-component`.

### Skill library

Includes Web UI development, PhD-level lecturer and tutor, Data Visualization, Code Review, Simplify, Security Review, Claude API, the Token Optimizer Suite, App Architect, API Designer, Database Designer, Project Planner, Learning Planner, Daily Planner and more.

---

## Features

- **Single file.** One `.html` file holds the design, the lessons and the full text of every prompt and skill.
- **Swipe carousel** for both libraries: drag with a mouse, swipe on a phone, use the arrow buttons, or use the left and right arrow keys.
- **View sheet.** Tap *View* on a card to open a sheet with two tabs: **Read** (a clean formatted version) and **Source** (the raw text with line numbers).
- **Copy buttons** on every prompt and skill card.
- **Skill downloads.** Each skill downloads as a `.zip` containing `skill-name/SKILL.md`. A **Download all skills** button builds one zip with every skill. The zip files are created inside your browser by the page itself, so no server is involved.
- **Light and dark theme.** A sun/moon button switches themes. The choice is remembered on that device.
- **Animations.** Floating 3D hero, liquid-glass navigation bar, slow orange background glow, card entrance effects and a circular reveal when switching theme.
- **Mobile friendly.** Tested at 360, 390 and 768 pixels wide. No sideways scrolling, a bottom-sheet viewer on phones with swipe-down to close, and lighter effects on touch devices to save battery.
- **Accessible controls.** Keyboard navigation, focus outlines, labelled buttons, a focus trap inside the view sheet and live status messages when you copy.

---

## Quick start

### Open it locally

1. Download the file.
2. Double-click it. It opens in your browser. No install is needed.

### Share it

Send the `.html` file to anyone. They can open it, copy prompts and download skills without internet. The only outside resource is the Google Fonts stylesheet. Without internet the page uses default fonts and everything else still works.

---

## Using the libraries

### Prompt library

1. Swipe to a prompt, then tap **Copy prompt**.
2. Paste it into Claude Code and replace `$ARGUMENTS` with your own request.
3. To keep it as a reusable command, save the copied text as a `.md` file in `.claude/commands/` in your project (or `~/.claude/commands/` for every project). The file name becomes the command, so `code-review.md` becomes `/code-review`.

Each prompt starts with a small header that holds its `name`, a one-line `description` and sometimes an `argument-hint`. The text after the header is the instruction Claude follows.

### Skill library

1. Tap **Download skill** on one card, or **Download all skills (.zip)** at the top.
2. Unzip into `.claude/skills/` in your project, or `~/.claude/skills/` to use the skills in every project.
3. In Claude Code, type `/` followed by the skill name, then your request in plain language.

You can also tap **Copy skill** and paste the text into a file named `SKILL.md` inside a folder with the skill's name.


---

## Mobile and browser support

- Works in current versions of Chrome, Edge, Safari and Firefox on desktop, iPhone and Android.
- The glass-style navigation effect is only used on desktop Chrome-based browsers. Phones get a lighter blur.
- Downloads and copying use standard browser features. If a browser blocks copying, the page tells you and suggests another option.
- Some in-app browsers (inside social apps) restrict downloads. If a download does not start, open the page in your normal browser.

---

## Privacy and offline use

- There are no accounts, no tracking scripts and no analytics.
- The only thing the page stores is your theme choice (light or dark) in your browser's local storage.
- Skills and prompts are never sent anywhere. Zip files are generated on your own device.
- The only network request is for the Google Fonts stylesheet. Remove the `<link>` to Google Fonts if you want zero outside requests; the page will use system fonts.

---

## Contact and requests

Questions, bug reports, feedback, or a skill or prompt you would like to see on the website? Email:

**[sadularachamuditha@gmail.com](mailto:sadularachamuditha@gmail.com)**

To request a new skill or prompt, include:

1. **What it should do** in one or two sentences.
2. **Who it is for** (for example beginners, web developers, students).
3. **An example** of the request you would type and the result you expect.
4. **Whether it is a prompt or a skill.** A prompt is a single reusable instruction. A skill is a longer set of instructions Claude follows for a whole kind of job.

Neuron is free to read, download and share. Thank you for using it.
