# Product Roadmap & Feature Requests

A single-file, zero-install roadmap board and feature-request system. The Roadmap tab shows delivery status as kanban columns. The Requests tab lets users submit ideas, vote, comment, filter, search, and sort. One HTML file, no backend, no login.

**[Live demo →](https://grahamdeno.github.io/product-roadmap/)** · All data is notional.

![Product Roadmap demo](assets/screenshot.png)

## Why This Exists

Every delivery program has the same two questions arriving from opposite directions. Users ask "what's coming, and where's my request?" The program asks "of everything being asked for, what actually matters most to the people doing the work?" Most programs answer both with a spreadsheet nobody can find and a priority list nobody trusts.

This closes the loop in one place: the roadmap is public, requests enter through a visible front door, and priority signal comes from the users themselves, through votes and discussion rather than whoever emailed loudest. It's the intake-and-transparency layer of a planning pipeline, small enough to stand up in an afternoon.

Two design positions worth noting:

- **The roadmap shows intent, not intake.** Only four statuses appear as columns (planned, in progress, live, under review). Raw "open" requests stay on the Requests board until they've been assessed. A roadmap that displays every incoming idea isn't a roadmap; it's a suggestion box wearing one's clothes.
- **Discussion outweighs silent votes.** The trending sort weights each comment at four votes, because a request people are actively debating is a stronger signal than one collecting quiet upvotes. The weighting is one line of code and clearly commented if your program disagrees.

## The Cross-Reference

The demo dataset isn't random. Its delivery spine (vehicle data cleanup → work order automation → parts forecasting) is the enablement chain from the worked example in my [Delivery Planning Framework](https://github.com/grahamdeno/delivery-planning-framework): the sequence where unglamorous data work goes first because it's what makes the dashboard everyone wants possible. This tool is what that decision looks like published to users, including the fictional shop comment pointing out that the cleanup "unlocks everything else."

## Features

- **Zero install.** One HTML file. Double-click, it runs in any modern browser. No dependencies at all; the styling and logic are self-contained.
- **Roadmap view.** Kanban columns by delivery status, cards sorted by votes within each column, click-through to full detail.
- **Request board.** Submissions with capability-area tagging, per-browser vote toggling, threaded comments, status and area filters, live search, and four sort orders including trending.
- **JSON export.** The full dataset downloads as formatted JSON: the migration path to Dataverse, SharePoint, or any persistent backend is to replace two small functions (`load`/`save`) and feed the export in.
- **Safe rendering.** Every user-originated string is escaped before touching the DOM; vote state is stored separately from item data so imported datasets can't carry double-votes.

## Quick Start

1. Download `index.html` (or clone the repo)
2. Double-click it
3. Replace the notional items: vote a few off, submit your own, or edit the `DEFAULTS` array directly (it's commented)
4. **Export data** gives you the JSON to seed a real backend when the prototype earns one

## Data Model

Each request is one record:

```json
{
  "id": "r3",
  "title": "Vehicle master data cleanup",
  "details": "Correct and standardize vehicle records so automation and reporting run on data the shops can trust.",
  "area": "Platform Foundation",
  "status": "progress",
  "votes": 96,
  "comments": [{ "name": "Central Garage", "text": "...", "date": "2026-07-02" }],
  "created": "2026-04-18"
}
```

Status drives the roadmap column, votes and comments drive the trending sort, and `created` drives newest/oldest. Votes persist per browser via localStorage under a separate key from the items themselves.

## Provenance

All data in this demo is **notional**, drawn from a fictional municipal fleet-maintenance program used consistently across my public repositories. Nothing here is derived from any customer system, program, or work product.

AI-assisted build, human-directed: concept, data model, and design direction are mine; drafting was accelerated with an AI pair, then verified and maintained by hand. The briefing discipline behind that workflow is the subject of my [AI Delivery Toolkit](https://github.com/grahamdeno/ai-delivery-toolkit).

---

*Maintained by [Graham DeNoyer](https://github.com/grahamdeno). Part of a set: [Delivery Planning Framework](https://github.com/grahamdeno/delivery-planning-framework) · [User Engagement Playbook](https://github.com/grahamdeno/user-engagement-playbook) · [Requirements Engineering Framework](https://github.com/grahamdeno/requirements-engineering-framework) · [Decision Communication](https://github.com/grahamdeno/decision-communication) · [AI Delivery Toolkit](https://github.com/grahamdeno/ai-delivery-toolkit) · [Engagement Map](https://github.com/grahamdeno/engagement-map).*
