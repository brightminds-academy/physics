# Bright Minds Academy: physics moving pages

Free interactive pages for A Level Physics (Cambridge 9702), for students of Bright Minds Academy, Nepal.
They also work for other boards (NEB, CBSE): only the past-paper parts are Cambridge-specific.

Live site: https://brightminds-academy.github.io/physics/
Printed notes link to each page with a QR code, so **never rename or move a live page**. A changed address breaks QR codes that have already been printed.

## What is here

| File | What it is | Syllabus |
|---|---|---|
| `index.html` | Home page listing every page | - |
| `waves-lab.html` | Progressive waves: v = fλ, phase difference, intensity | 7.1, 7.2 |
| `cro-lab.html` | CRO: time-base, y-gain, frequency, amplitude | 7.1 |
| `doppler-lab.html` | Doppler effect, moving source | 7.3 |
| `malus.html` | Malus's law, step-by-step lesson | 7.5 |
| `malus-lab.html` | Malus's law lab | 7.5 |
| `bright-minds-logo.png` | Logo shown at the top of each page | - |

Each page is one self-contained HTML file: inline CSS and JavaScript, no build step, and no libraries except the Google fonts Outfit and Inter.

## How a lab page is laid out (copy an existing lab)

1. **Title and one-line summary**, with the logo at the top.
2. **Moving picture** in the navy stage (`.stage`, background `#12205a`). It plays like a short video, with play/pause and guided steps. **One idea per step**: plain picture first, at most one slider per step, and the formula only after the picture.
3. **"Set up the question" / "Or paste a question"**: students type their own numbers or paste a question, and the page solves it.
4. **Working**: formula, then the numbers, then the answer **with units** (`.work`, `.ans`), set out the way A Level mark schemes expect.
5. **Past-paper questions (Cambridge 9702)**: cards (`.pq`) with the paper reference and the key. Questions from that chapter only.

## Style rules

- Colours: logo blues only. Page `#f3f5fc`, text `#1a1f4d`, accent `#2A2A90` / `#3f51c8`, stage `#12205a`. **No gold.**
- Red (`.err`, `#b3121f`) only for error messages and "Common mistakes" boxes.
- Must work on phones: test at 375 px wide as well as desktop. Use 44 px minimum touch targets and no sideways scrolling.
- Free: no paid AI, no sign-ups, no tracking.
- Plain, short sentences for students whose first language is not English.

## Checking before anything goes live

This site is used by real students, so one wrong line reaches all of them.
- Work out every number with code. Don't copy numbers from memory.
- Zoom in on every drawing and check that it shows the same physics as the text beside it (directions of motion, phase, where compressions are, shape of graphs).
- Check every past-paper question and key against the original paper and mark scheme.
- Test every preset and the solver with known answers.
- Write down what was checked and what could **not** be checked, and tell the teacher before uploading.

## Working on it (for Claude sessions and other helpers)

- Build and test pages outside this folder first. This repository holds **checked pages only**.
- After checking, copy the page in, add it to `index.html`, then commit and push. GitHub Pages publishes from the main branch in a minute or two.
- The teacher keeps a links register by chapter outside this repository. Tell the teacher each new page's full address so it can be added, and so a QR code can go in the notes.
- Don't delete or rename live files. Ask the teacher first.
- The teacher signs in to GitHub themselves. Never type or store passwords or tokens.
- Don't put personal details (emails, names, phone numbers) in pages or commits.

## Coming next

Chapter 8 Superposition: stationary waves, diffraction, two-source interference and the double slit, the diffraction grating. After that, Chapter 11 Particle physics, then A Level Chapters 14 to 16.
