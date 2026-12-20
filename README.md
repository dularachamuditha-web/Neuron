# Neuron — Learn Claude, free

Neuron is a free learning website about Claude. It teaches **prompting** and **making your own skills**, and it ships two ready-made libraries you can use in Claude Code today: a **prompt library** (44 prompts) and a **skill library** (38 skills).

The whole website is **one self-contained HTML file**. There is no build step, no framework, no server and no account. Every lesson, prompt and skill is written inside the file, so you can host it for free, or send the file to a friend and it works for them offline.

> Neuron is an independent learning site and is not affiliated with Anthropic.

---

## Contents

1. [What is on the site](#what-is-on-the-site)
2. [Features](#features)
3. [Quick start](#quick-start)
4. [Host it free on GitHub Pages](#host-it-free-on-github-pages)
5. [Using the libraries](#using-the-libraries)
6. [Project structure](#project-structure)
7. [Add a new prompt](#add-a-new-prompt)
8. [Add a new skill](#add-a-new-skill)
9. [Customize the look](#customize-the-look)
10. [Mobile and browser support](#mobile-and-browser-support)
11. [Privacy and offline use](#privacy-and-offline-use)
12. [Troubleshooting](#troubleshooting)
13. [Contact and requests](#contact-and-requests)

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

## Host it free on GitHub Pages

1. Rename the file to **`index.html`**.
2. Create a free account at [github.com](https://github.com).
3. Click **+**, then **New repository**. Name it (for example `neuron`), choose **Public**, tick **Add a README file**, then **Create repository**.
4. Click **Add file**, then **Upload files**. Drag in `index.html` and **Commit changes**.
5. Open **Settings**, then **Pages**. Set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
6. Wait one to two minutes. Your site is live at:

   `https://YOUR-USERNAME.github.io/neuron/`

**Tips**

- Name the repository exactly `YOUR-USERNAME.github.io` to get the shorter link `https://YOUR-USERNAME.github.io/`.
- To update the site, upload a new `index.html` to the repository and commit. It refreshes in about a minute.
- To use your own domain, enter it under **Settings, Pages, Custom domain** and add the DNS record GitHub shows you.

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

## Project structure

There is only one file, but inside it things are organized like this:

| Part of the file | What it holds |
|---|---|
| `<style>` | All CSS. Colors are variables on `:root`, with dark values for the dark theme. |
| `<nav>` | The floating navigation bar and theme button. |
| `<header class="hero">` | The hero text and the 3D canvas. |
| `<section id="learn">` | The "What you'll learn" cards. |
| `<section id="claude-code-prompting">` | The prompting lesson. |
| `<section id="prompt-library">` | The prompt cards. |
| `<section id="skills">` | The "Make your own skill" lesson. |
| `<section id="free-skills">` | The skill cards. |
| First `<script>` block | Theme, zip builder, carousel, view sheet, copy and download logic, nav effects and the 3D hero. |

Each library card follows the same pattern: a `<div class="fs">` holds a title, a description, chips, buttons and a hidden `<pre class="sk">` containing the full text. The page reads that hidden text to power View, Copy and Download, and it counts the cards automatically.

---

## Add a new prompt

1. Open the file in any text editor.
2. Search for `id="prompt-library"`.
3. Find any card that begins with `<div class="fs">` and copy the whole block, up to its closing `</pre></div>`.
4. Paste it right before the closing `</div></div></section>` of that section.
5. Edit these parts:
   - `<h3>` — the display title, for example `Dependency check`.
   - `<p>` — one sentence describing what the prompt does.
   - The two `<span>` chips — the category and the command, for example `Development` and `/dependency-check`.
   - The text inside `<pre class="sk" hidden>` — the prompt itself.
6. Save and refresh the page. The counter and carousel update on their own.

**Prompt text format**

```
---
name: dependency-check
description: Lists outdated or risky dependencies and how to update them.
argument-hint: [package manager]
---

Check this project's dependencies for outdated or risky packages. Show what to update and how. Options: $ARGUMENTS
```

**Rules for the hidden text**

- Replace `&` with `&amp;`, `<` with `&lt;` and `>` with `&gt;` so the browser does not treat the text as HTML.
- Use lowercase words and hyphens for `name` (no spaces).
- Keep `$ARGUMENTS` where the user's input should go.
- Keep the `---` lines exactly as shown.

---

## Add a new skill

1. Search for `id="free-skills"`.
2. Copy any complete skill card (`<div class="fs">` through its closing `</pre></div>`).
3. Paste it before the closing `</div></div></section>` of that section.
4. Edit the `<h3>` title, the `<p>` description, the chips (feature highlights) and the text inside `<pre class="sk" hidden>`.

**Skill text format**

```
---
name: my-skill-name
description: One or two sentences that say what the skill does and when to use it.
---

(Write the instructions for Claude here: purpose, steps, rules and output format.)
```

**Rules**

- The `name:` line is required. It becomes the folder name in the zip and the command you type, so use lowercase letters and hyphens.
- The `description:` line is required. It is shown in the view sheet and tells Claude when to use the skill.
- Escape `&`, `<` and `>` as in the prompt rules above. Straight quotes are fine.
- Save and refresh. The **Download all** button updates its count and includes the new skill automatically.

**Tip:** write one skill for one job. A focused skill works better than a long, general one.

---

## Customize the look

Colors are CSS variables near the top of the `<style>` block:

| Variable | Used for |
|---|---|
| `--bg` | Page background |
| `--panel`, `--card` | Panels and cards |
| `--text`, `--muted` | Main and secondary text |
| `--accent` | Headings and links (terracotta) |
| `--spark` | The orange used in glows, chips and highlights |
| `--border` | Borders and dividers |

Each variable has a light value on `:root` and a dark value under the dark-theme rules. Change both. The fonts are **Inter** for text and **Source Serif 4** for headings, loaded from Google Fonts with system fallbacks.

To change the orange background glow, search for `orange fade background` in the CSS.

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

## Troubleshooting

| Problem | Fix |
|---|---|
| Page shows a 404 on GitHub Pages | Name the file `index.html`, in lowercase, at the top level of a public repository. |
| An old version still shows | Wait a minute, then hard-refresh (Ctrl+Shift+R, or Cmd+Shift+R on Mac). |
| A new card does not appear | Check that you copied the whole card, including the closing `</pre></div>`, and pasted it inside the correct section. |
| A new skill downloads with the wrong name | Check the `name:` line between the `---` lines of that skill. |
| Text in the view sheet looks cut off or strange | A `<` or `&` in the hidden text was not escaped. Replace them with `&lt;` and `&amp;`. |
| Fonts look different offline | This is normal. The page falls back to system fonts. |
| Animations feel heavy on an old phone | Close other tabs. The page already uses lighter effects on touch devices. |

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
