# The Stepping Diagram

An interactive, single-file web app for learning the **McCabe–Thiele method** for binary
distillation. Open `index.html` in any browser — no build step, no dependencies, no network
required (web fonts degrade gracefully to system stacks).

## What it does

- **Guided lesson** — 12 steps from the y–x diagram through operating lines, the q line,
  stepping off stages, feed placement, total reflux, the minimum-reflux pinch, Murphree
  efficiency, and the azeotrope ceiling. Each step drives the live diagram.
- **Explore** — full sandbox: relative volatility, feed/distillate/bottoms specs, feed
  quality q, reflux (as R, as R/R<sub>min</sub>, or total), feed-stage placement, Murphree
  and overall tray efficiency, overlays and end-zoom.
- **Worked examples** — loads real specifications, including Ludwig's Example 8-11 at three
  feed conditions, with the handbook's own reported answers alongside for comparison.
- **Check yourself** — eight questions on the parts people get wrong, each answer cited.
- **Sources** — what every claim rests on, and an explicit list of what is *not* from the
  handbooks.

## Engineering basis

All method statements are sourced to **Perry's Chemical Engineers' Handbook, CHAP13:
Distillation** and **Ludwig, *Applied Process Design for Chemical and Petrochemical Plants*,
Vol. 2**, cited inline throughout the interface.

Two things are the app's own, and are flagged as such in the Sources tab:

1. The **azeotropic equilibrium curve** is an illustrative two-parameter van Laar model tuned
   to place the azeotrope near x = 0.89. It reproduces the *shape* of Perry's curve B; it is
   not a fit to any real system's VLE data.
2. The **minimum-reflux search** is a numerical implementation of the construction Perry
   describes in words. Rather than assuming the pinch sits on the q line, it shrinks R until
   an operating line first touches the equilibrium curve anywhere, so it also finds tangent
   pinches — the case Perry explicitly warns about for curves that dip toward the diagonal.

## Validation

Checked against Ludwig's Example 8-11 (benzene–toluene, x<sub>F</sub> 0.50, x<sub>D</sub> 0.95,
x<sub>B</sub> 0.05), computed at α = 2.40:

| Feed | Ludwig R<sub>min</sub> | app R<sub>min</sub> | Ludwig stages | app stages at Ludwig's R |
|---|---|---|---|---|
| q = 1.5 (subcooled) | 0.956 | 0.935 | — | — |
| q = 0 (sat. vapour) | 2.14 | 2.186 | 11 plates at R = 3.21 | 10.6 |
| q = −1.5 (superheated) | 4.84 | 4.650 | 8.5 incl. reboiler at R = 7.26 | 8.5 |

Ludwig's values are read off a printed plot — he notes on the q = 1.5 case that the graph
reads a slope of 0.59 where the arithmetic gives 0.49, "depends much on accuracy of plot"
(Ludwig, Vol.2 pp.47-49). The residual spread is graph-reading, not a disagreement about
the method.

## Scope

A teaching tool for the graphical method. Not a substitute for a validated process simulator,
and the constant-molar-overflow assumption that makes the operating lines straight is only
closely approximated for close-boiling pairs — Perry says so, and the lesson says so too.
