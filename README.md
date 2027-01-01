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
| `stationary-lab.html` | Stationary waves: superposition, nodes and antinodes, strings, air columns, microwaves | 8.1 |
| `diffraction-lab.html` | Diffraction at a gap and round an edge | 8.2 |
| `double-slit-lab.html` | Two-source interference, coherence, double slit λ = ax/D | 8.3 |
| `grating-lab.html` | Diffraction grating d sin θ = nλ | 8.4 |
| `nucleus-lab.html` | α-particle scattering, nuclear atom, isotopes, the unit u | 11.1 |
| `decay-lab.html` | α, β⁻, β⁺ and γ decay, equations, decay chains, energy spectra | 11.1 |
| `quark-lab.html` | Quarks, antiquarks, hadrons, leptons, quark change in β-decay | 11.2 |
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

## Chapter 8 Superposition (live since 1 Jan 2027)

`stationary-lab.html`, `diffraction-lab.html`, `double-slit-lab.html`, `grating-lab.html`. Each has guided steps, slow motion (½ and ¼ speed), "What to understand" and "What questions usually ask" under every step, a solver, and past-paper questions.
Second-checked on 1 Jan 2027 (77 past-paper questions: no wrong key found; faults in the solvers and the question reader fixed and retested).

Motion already fixed in these pages:
- Stationary waves: the wave reflecting at the fixed end is shown; an up pulse and a down pulse cancel; more loops now vibrate faster in the right proportion.
- Diffraction: a wave bending round a single edge (the exact solution, not a drawing).
- Double slit: light waves now move through both slits and build the fringes; sound and microwave versions added.

## Chapter 11 Particle physics (live since 1 Jan 2027)

`nucleus-lab.html`, `decay-lab.html`, `quark-lab.html`, laid out like the Chapter 8 pages. Second-checked on 1 Jan 2027: 104 past-paper questions, no wrong answer found; faults in the question readers, the solvers and some drawings fixed and retested. The fixes made after the second check were checked by their author only.

## Still to fix or add in the motion

Chapter 8 pages
- [ ] Stationary waves: show the real experiments: string with a vibration generator, and a tube with a loudspeaker.
- [ ] Stationary waves: a graph of amplitude against distance along the tube (asked in past papers).
- [ ] Diffraction: show the wave that the barrier reflects.
- [ ] Double slit: real fringes get dimmer away from the centre; ours are all equally bright.
- [ ] Double slit: one slit dimmer than the other, so bright fringes get darker and dark fringes get brighter (asked in past papers).
- [ ] Grating: white light splitting into spectra (asked in past papers). Needs real colours, so the teacher must first allow an exception to the blues-only rule.

Older live pages (waves, CRO, Doppler, Malus)
- [x] Add slow motion, and the "What to understand" and "What questions usually ask" boxes.
- [x] Waves, CRO and Doppler labs: add guided steps like the Chapter 8 pages.
- [x] Some drawings still use yellow or orange (points, labels, light beams). Change them to logo blues.

All pages
- [x] Chapter 7 and 8 solvers: the working now shows a typed number with all its figures (up to 10). Calculated answers stay at 3 significant figures.
- [ ] Nucleus and decay labs: a typed number in powers of ten with 6 or more figures is still cut to 5 figures in the working (the answer uses the full value).
- [ ] Test on real phones, including a slow one: so far only phone-size screens on a computer were tested.
- [ ] No voice yet: students must read the text.
- [ ] No score or progress: the questions show answers but do not mark the student.

Tick a line only after the change has been tested.

## Coming next

A Level Chapters 14 to 16.
