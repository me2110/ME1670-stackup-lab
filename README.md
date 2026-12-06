# ME1670 Stack-Up Lab

An interactive companion to the ME1670 A1 follow-up page, *Yoke and V-Block Stack-Up*. Students explore each part with sliders, then check themselves step by step.

Open `index.html` in a browser. It is one self-contained page with no build step. It loads Roboto from Google Fonts and nothing else.

## Levels

| Level | Parts |
|---|---|
| 1. Single parts | Step block, slot to top face, baseline hole spacing, chained hole to edge, tube wall |
| 2. Two parts stacking | Yoke on V-block (walkthrough, 9 dimensions, 4 fits), shaft in a hole, block in a U-channel, three plates in a housing, lid lip in a box |
| 3. GD&T feature control frames | Position RFS, position at MMC with bonus, virtual condition (pin in hole), flatness, perpendicularity |

## Each part has two tabs

- **Explore.** Drag every controlling dimension through its tolerance. The part is drawn with tolerances exaggerated (1×, 10× or 30×), clearance shows green and interference red, and buttons jump to nominal, worst case MMC and worst case LMC.
- **Check yourself.** Pick each dimension's implied datum, say whether a larger value grows or shrinks the clearance, enter its worst case value, then the minimum and maximum clearance, whether every pair assembles, and the corrected nominal where one is asked. Wrong answers get a one-line hint.

Completion ticks are kept in the browser's local storage only. Nothing is reported or recorded.

## Adding a part

Parts live in the `LIB` array in `index.html`. A chain part lists its dimensions (`D(id, label, part, nominal, lower, upper, kind, measured from, choices)`), one or more results with a coefficient per dimension, an optional `fix` answer, a `draw(F, v)` function in model millimetres with y up, and a `view` box. Level 3 parts use the `pos`, `vc` or `form` types.
