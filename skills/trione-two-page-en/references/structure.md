# Layout details

The five rules in SKILL.md say what to do. This page says how to lay it out and how to test it. Follow it for formal proposals, decks, reports and websites. Beginners can skip it.

**Write a one-line delivery list before you start** (for example: index.html + content.html). Skip the home page only when the user clearly asks for a single page.

## 1. Home page: one screen
- One headline that says what the reader gets, at most three big numbers (not on phones), one map or flow that opens the matching cell when tapped, and one or two main buttons.
- **The main action can be completed on the home page**, because many people never open the content page. Examples: send one sentence, cast a vote, or tick the three decisions a meeting must make and copy the agenda.
- No full outline, no details, no wall of cards.
- Both pages read the same data, so the home numbers follow the content page.

## 2. Outline
- Show all sections side by side, each with all of its sub-items below it. Do not show only the current section's sub-items.
- Each cell: small label, headline, one lead sentence, one main visual, 2 to 5 cards. If it does not fit, split it into two cells.

## 3. Three screens

| | Outline | Work area |
|---|---|---|
| Phone upright | On top: sections in a row, sub-items under each | The rest of the screen; previous / page number / next in the bottom row |
| Phone sideways (height 500px or less) | Left column, about 30%, two cells per row, all visible without scrolling | Right side; the home page becomes two columns |
| Computer | On top, horizontal | Main visual on the left, all cards visible on the right |

## 4. How to code it
1. `html,body{height:100%;overflow:hidden}`, each screen `height:100dvh` (with safe-area), work area `flex:1;min-height:0`.
2. Font sizes use `clamp()` with vh, never below 12px, contrast at least 4.5:1. If it still does not fit, split the cell or swipe. Do not shrink further.
3. Card row: `overflow-x:auto;overflow-y:hidden;scroll-snap-type:x mandatory`, with dots below that can be tapped and follow along.
4. An enlarge button at the top right of the work area: `position:fixed;inset:0` plus `requestFullscreen()` (it still works if the browser blocks fullscreen). A shrink button and Esc both go back to the same cell.
5. Links use `#psection-item`, such as `#p2-1`. Do not give an element the same id, or the browser will scroll to it on load. Left and right arrow keys change cells.
6. Escape the user's text before putting it on the page. Never insert it as HTML.

## 5. Testing
Sizes: 390×700, 360×640, 844×360, 740×340, 1366×768, 1920×994. Use Playwright when available. Open the home page and every cell:
- `document.documentElement.scrollHeight <= innerHeight`;
- no visible element goes outside the window;
- every `overflow:hidden` container has `scrollHeight <= clientHeight` (this catches cut-off text; swipeable card rows are the exception);
- every `#p…` link on the home page has a matching cell, the content page links back, and the numbers agree;
- the `.by-trione` credit link is visible and covers nothing;
- no console errors; arrow keys, Esc, enlarge and shrink all work;
- look at one screenshot each for phone upright, phone sideways and computer.

These checks are a simulation. Ask the user to look once on a real phone, upright and sideways.
