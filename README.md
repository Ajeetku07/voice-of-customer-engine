# Voice of Customer Engine

A self-serve tool that turns raw product feedback (app reviews, support tickets, survey comments) into a ranked product backlog, shaped by who you are and what you are trying to achieve.

**Live demo:** https://ajeetku07.github.io/voice-of-customer-engine./ (turn on GitHub Pages first, see below)

## The problem

Product teams collect thousands of reviews and tickets but synthesize them by hand, slowly and inconsistently. The right priority also depends on the decision maker: a founder, a designer and a support lead should not get the same ranking from the same data.

## What it does

- Takes feedback by paste, CSV upload, or a built-in sample (invented reviews of a fictional food delivery app)
- Groups reviews into themes: crashes, payments, pricing, login, UX, missing features, support, notifications, onboarding, privacy. You can add your own themes with keywords.
- Scores each theme on reach, severity, trend over time, confidence and effort
- Ranks with RICE, ICE or custom weights, adjusted by role, main goal and filters (rating, time window, segment, minimum severity)
- Explains every rank in plain language and shows the strongest evidence quotes
- Generates a PRD draft for the selected theme
- Compares against a competitor's feedback to show where their users complain more than yours
- Lets you mark each theme Useful or Wrong, so theme accuracy can be tracked

## How it works

- Theme matching is keyword and lexicon based with rating-aware sentiment and a severity score. It does not use embeddings or an LLM.
- Trend compares a theme's share of mentions in the earliest and latest third of the review dates.
- Impact combines severity with how well the theme fits the chosen goal, a role multiplier and the trend.
- Everything runs in the browser. No data is sent anywhere.

## Run it

Open `index.html` in a browser. No build step, no install.

To use your own data, upload a CSV with a header row. Recognized columns: `review` (or text, content, comment), `rating` (or score, stars), `date`, and `platform` (or segment). Only the text column is required. See `sample-feedback.csv`.

## Limits

- Keyword matching can misfile a review and does not understand sarcasm or new vocabulary. Always read the evidence quotes before acting on a rank.
- The sample data is invented, so its results mean nothing about any real product.
- Effort values are defaults you can edit, not engineering estimates.

## Roadmap

- Embedding-based clustering with LLM-written theme names, to find themes nobody predefined
- Direct import from app stores and helpdesk tools
- Saved workspaces and shared backlogs
- Theme accuracy tracked over time from the Useful / Wrong votes
