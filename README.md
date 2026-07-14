# DP Game Changer

A command-center app to track & monitor order entry, incoming email tasks, and meetings; built in a single day of AI-assisted iteration. One page runs the intake workflow: a themed task board fed by real email patterns, plus a live KPI dashboard for the order-entry desk.

**This repo contains the demo build.** Every school, contact, order number, dollar amount, and email quote has been fictionalized. The production version runs privately against real Gmail and Google Calendar data.

## What it does

**Board**
- **Incoming Handbills** - direct order submissions from sales reps, auto-titled `date - school - order type`, with rep-prefixed ticket IDs (HG-, MF-, CI-, CT-)
- **Action Items** - forwarded "please enter this" requests, with order details extracted from the email body and a link back to the source thread
- **Customer To-Do** - customer requests that need action (refunds, invoice revisions, tracking, documentation), governed by intake rules: actionable emails only, answered emails get no card, unanswered-for-1-hour gets logged, rep-owned asks stay with the rep
- **Meetings** - synced from Google Calendar, read-only, past meetings auto-hide
- **Art instructions** ride as child tasks linked to their parent handbill (drag-and-drop to link, completing the parent completes the child), or wait in an Unmatched shelf
- Priority tiers with a business-specific hierarchy: MUST > RUSH > MUST/RUSH > Basic
- Editable order number, learning category field, split read-only Intake Summary vs. editable Working Notes
- Done tray with a 21-working-day auto-archive rule

**KPI Dashboard**
- Live board status, open-task breakdown, MUST/RUSH gauge with flagged IDs
- Tasks-completed tracking with a real timestamp log and weekly trend chart (no per-day quota on purpose: intake volume is seasonal and is not the entry team's scoreboard)
- Suggested due date computed at 15 business days, ERP rollout countdown
- Export-to-PDF reports with preset and custom date ranges

## Before and after

| Before | After |
|---|---|
| ![Before: Jira board + separate dashboard](assets/before.png) | ![After: DP Game Changer](assets/after.png) |

*(Drop screenshots into `assets/` as `before.png` and `after.png`. The "before" was a Jira intake board plus a separate real-time dashboard; the "after" is this single page.)*

## Design

Visual language borrowed with love from a certain game show: sunburst hero, badge lockup, podiums-and-cream palette in matte warm-black dark mode and cream light mode, with the company's circular logo mark front and center. Every scrollbar, pill, and glow runs on theme tokens.

## Running it

It is one self-contained HTML file. Open `index.html` in a browser. State persists in localStorage.

The production roadmap moves state to a small Node server with a JSON store, hosted on Railway behind a password page, with a Gmail inbox watcher applying the intake rules on a 15-minute loop, live calendar sync, and an AI ask-bar answering against the board.

## How it was built

Iterated in one day with an AI assistant (Claude) reading real inbox and calendar patterns, proposing structure, and shipping ~7 revisions against live feedback. The hard part was never the code; it was the rules: what counts as actionable, who owns a task, what a summary should actually say.
