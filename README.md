# DC Pulse

**Live demo → [nihaashrivastava.github.io/dc-pulse](https://nihaashrivastava.github.io/dc-pulse)**

An operations dashboard for distribution-center automation programs — the single view I wished existed when I was running automation initiatives across Walmart distribution centers: *is the automation working, what is it worth, and which building needs attention this week?*

> All data in the demo is synthetic. The product thinking comes from real experience; the numbers do not.

## The problem

Automation programs in large DC networks generate enormous operational data but answer leadership's three questions poorly:

1. **Is it working?** Throughput trends live in siloed WMS reports, and the "before vs. after go-live" story takes an analyst a day to assemble.
2. **What is it worth?** Cost-avoidance numbers are scattered across finance decks and get re-litigated in every business review.
3. **Where do I look next?** Per-building performance vs. engineered targets isn't visible in one place, so attention follows the loudest voice instead of the biggest gap.

## Product decisions

| Decision | Why |
|---|---|
| One emphasized line, peers in gray | The question is "did the pilot DC improve after go-live?" — not "compare five DCs." Emphasis encodes the question; a five-color spaghetti chart buries it. |
| Go-live marked directly on the chart | The intervention date *is* the story. Annotating it turns a trend line into a before/after argument. |
| Cost avoidance by initiative, not by month | Leadership funds initiatives, not months. This framing maps spend decisions to returns. |
| Diverging bars vs. target | "Above or below plan" is a polarity question. Centering on target makes the underperformers impossible to miss. |
| Every chart has a table view | Accessibility, and because ops leaders forward numbers, not screenshots. |
| Synthetic data pill in the header | Trust is a product feature. A demo that could be mistaken for real data is a liability. |

## Metric definitions

- **Throughput** — units per labor hour, weekly average per building
- **Cost avoidance** — annualized run-rate savings validated with finance partners, credited to the initiative that produced them
- **Vs. target** — deviation from per-building engineered labor standards, not a network-wide average (buildings differ; targets should too)

## Build notes

Zero-dependency single file: hand-rolled SVG charts, no chart library. Light/dark theme via CSS custom properties, colorblind-validated palette, keyboard-accessible controls, `prefers-reduced-motion` respected, tooltips + crosshair on hover, time-range filters re-render everything.

Built with [Claude Code](https://claude.com/claude-code).

## Roadmap

- [ ] Per-building drill-down view (downtime causes, labor mix)
- [ ] CSV export from table views
- [ ] Alert thresholds — surface a building the week it starts drifting, not the month after

---

*Niharika Shrivastava — Senior Product Manager, Walmart · [Portfolio](https://nihaashrivastava.github.io) · [LinkedIn](https://www.linkedin.com/in/niharika-a-shrivastava/)*
