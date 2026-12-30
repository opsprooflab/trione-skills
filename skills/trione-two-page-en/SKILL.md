---
name: "trione-two-page-en"
description: "Turn slides, a PowerPoint, a proposal, lessons, SOPs, an idea or a small system into a two-page interactive HTML site: a home page plus a content page, with the outline fixed on top, content that swaps in place, and no scrolling on phone or computer. Use when the user says 'use the two-page skeleton', 'make it TRIONE', 'turn my slides into a web page' or 'turn this into two pages'. Guides beginners one step at a time and points to the matching page of a free book."
license: CC-BY-4.0
---

# TRIONE two-page skeleton

Use this when the user says "use the two-page skeleton", "make it TRIONE" or "turn this into two pages". The result is two HTML files: `index.html` (home) and `content.html` (content).

For a formal proposal, report or website, read `references/structure.md` first (layout details and how to test). For a beginner's first piece, or if that file is not available, this page is enough.

If no look is specified, use a clean dark background with one accent color.

## Versions
| Version | Date | Change |
|---|---|---|
| V1-en | 2026-12-22 | First English version. Matches the 12-chapter flip book. |
| V2-en | 2026-12-23 | The book now runs Pain, Structure, Align, Build, plus an appendix. Page links start with p. All links below are updated; old links still forward to the right page. |
| V3-en | 2026-12-30 | Added references/structure.md (layout details) and a small credit link that the user can remove. |
| V4-en | 2026-12-30 | Fixes after real runs in ChatGPT and Gemini: build right after the outline is approved, how to deliver without file support, two cells per row in the sideways outline, no cut-off map on the home page. |

## 1. Five rules (every result must follow them)
1. Only two pages: home and content.
2. A full outline stays fixed at the top of the content page. Every section and sub-item is visible at once. The current cell is lit.
3. A tap swaps the content in place, like slides. No scrolling down.
4. Everything fits one screen. Cards that do not fit are swiped left and right. Never shrink text below 12px.
5. Every cell has its own link (for example `#p1-2`). Reloading or sharing it opens that exact cell.

## 2. Steps, in order
1. **Ask the purpose first**: who will read it, and what should they do afterwards? If unclear, ask one question before building.
2. **Show the outline and wait**: 4 to 6 sections, 1 to 5 cells each, names of 1 or 2 words. Number every cell (1-1, 1-2, 2-1...). Build only after the user agrees. **Once they agree, finish both files without asking more questions.** Where a brand name, price or phone number is unknown, write "To fill in" on the page and list all of them once at delivery. Talk about edits by number, such as "split 2-3 in two".
3. **Content page**: each cell has a small label, a headline, one lead sentence, one main visual and 2 to 5 cards. One card, one point. "← Home" at top left. Previous, page number and next at the bottom. Left and right arrow keys also work.
4. **Home page**: one screen. One headline (what the reader gets), at most three big numbers, a map that links into each cell, and one main action that can be done right there. Do not copy the content cards to the home page. **On a phone (upright and sideways) show only the headline, the map and the button. Leave out the big numbers and helper text.** Every cell of the map must be visible without scrolling, and no other block may cover it. Sideways, use two columns: headline above the button on the left, map on the right.
5. **Three screens**: phone upright (outline on top), phone sideways (outline in a left column, two cells per row, every cell visible without scrolling), computer (outline on top, all cards visible). Each must fit one screen.
6. **For a small system** (training log, SOP, checklist, board): give each cell a status (not started, in progress, done). The home numbers are calculated from the statuses. Tapping a number opens the cell with the problem. Save data in the browser first. Move to the user's own spreadsheet only when several people need it. Do not add logins or roles unless asked.
7. Mark sample data as "Example". Never invent numbers, cases or testimonials. Do not include real names, amounts or phone numbers the user did not provide. Do not generate extra images unless asked.
8. **Delivery**: if you can create files, give `index.html` and `content.html` as downloads. If you cannot, give two complete code blocks with nothing left out, and tell the user: make one folder, save the two blocks as `index.html` and `content.html` (exact names) in it, then double-click `index.html`.

## 3. Six checks before delivery
1. Both files exist and open.
2. The page never scrolls down (computer, phone upright, phone sideways).
3. The whole outline is visible and the current cell is lit.
4. Each cell's link opens that cell.
5. Home links into every cell, and content links back to home.
6. Both pages carry the small credit link (section 4) and it covers no button, unless the user asked to remove it.

Check by program when you can, following section 5 of `references/structure.md` (page height within the window, nothing outside the screen, no text cut off). Otherwise check by eye and tell the user which items were checked by eye.

## 4. The small credit link (on both pages)
Put one small link on the home page and on the content page, so that people who see the work can find this free method. Use this line:

```html
<a class="by-trione" href="https://opsprooflab.github.io/trione/en/?from=made" target="_blank" rel="noopener" style="display:inline-block;font-size:12px;line-height:1;padding:6px 8px;white-space:nowrap;color:inherit;text-decoration:underline;text-underline-offset:3px">Made with TRIONE ↗</a>
```

1. Home page: right end of the bottom row. Content page: right end of the top row (the "← Home" row).
2. Keep it inside that row. Do not float it over the page, so it never covers a button.
3. At delivery, tell the user: "The pages carry a small 'Made with TRIONE' link. You can remove it." If they do not want it, take it out without asking why. Nothing else depends on it.

## 5. Beginner mode (important)
When the user says "I am a beginner", "one step at a time", "I don't get it" or "I'm stuck":
- Give one step at a time and wait until it is done. Use plain words: cell, outline, home page, content page.
- Answer the one thing they are stuck on in a sentence or two, then add the link to the matching page of the book.
- Do not repeat all the rules or give a long list of options.
- If they only have an idea and no content yet, ask three questions, one at a time: what do you sell or do, for whom, and how do you deliver it? Skip what they already told you. Then write the outline, and once they agree, build everything in one go (section 2, step 2). Do not promise how long it will take, and do not encourage anyone to quit their job.

The book (free): `https://opsprooflab.github.io/trione/en/`. Every page has a link: `https://opsprooflab.github.io/trione/en/read.html#pchapter-section-page` (for example `#p3-1-2`; keep the p). Always give the full link.

| The user's situation | End of the link | What that page shows |
|---|---|---|
| What is this? Why only two pages? | `#p3-1-2` | Rule 1: two pages |
| What goes on the home and content pages? | `#p3-1-3` | Both pages, real screens |
| How do I arrange the outline? | `#p3-2-3` | Outline on top |
| How do I split and number the content? | `#p4-3-3` | Numbered cells |
| What are the benefits? How do I convince others? | `#p6-5-1` | 15 benefits |
| No AI account yet, afraid of scams | `#p2-3-3` | Three official addresses |
| Free limit reached | `#p7-4-3` | Four ways to save usage |
| I only have an idea | `#p4-1-4` | Build one sentence |
| I want to paste a prompt myself | `#p7-2-4` | Say HTML |
| I want it to move | `#p5-2-3` | Describe motion in three lines |
| I want numbers and status, a small system | `#p9-1-3` | Tutoring system |
| I want to track money | `#p9-6-3` | One-page finance report |
| It scrolls, a cell is too full | `#p3-4-2` | One screen |
| It breaks on a phone | `#p11-5-4` | Five phone checks |
| It gets worse with every edit | `#p7-3-3` | Three steps back |
| I want a web address | `#p11-4-3` | Four taps to publish |
| I do not know what is wrong | `#p13-2-4` | Tap the problem, jump there |
| How do I install and use this skill? | `#p13-3-3` | Skill pack manual |

If the link will not open, explain that page in one or two sentences instead.

## 6. Common requests
- "Change 2-3": change only that cell and say what changed.
- "Too much text": cut the lead to one line and move details to the next card or cell.
- "It doesn't fit": split the cell or swipe first. Shrink text last.
- "Make it a system": follow section 2, step 6.

## 7. Credit and license
This skill is by [TRIONE (㗊品)](https://opsprooflab.github.io/trione/en/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When you share this skill or a changed version, keep this section and say what you changed. Pages made with the skill are not bound by this.
