# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static HTML/CSS/JS site (no build step, no package manager) replacing a Google Sites page for Cole Abruzi, a 2009-born hockey goaltender. It's a recruiting/portfolio site: profile, stats, schedule, video highlights, and contact info for the athlete, parent, recruiting advisor, and goalie coach.

## Commands

- **Preview locally**: open `index.html` directly, or `python3 -m http.server 8000` and visit `http://localhost:8000`.
- **Deploy**: push to `main` on GitHub; Pages is configured to deploy from branch `main`, root folder. No CI/build step.

There is no linter, test suite, or package.json — it's four static pages plus one shared stylesheet/script.

## Structure

- `index.html` / `videos.html` / `schedule.html` / `stats.html` — the four pages (mirrors the original site's nav: Home, Videos, Schedule, Stats & Accomplishments).
- `assets/css/style.css` — single shared stylesheet (navy/steel-blue/ice-white, red accent). CSS custom properties at the top (`:root`) define the palette and are reused throughout.
- `assets/js/main.js` — two small behaviors only: mobile nav toggle, and highlighting the active nav link based on `location.pathname`.

Each page duplicates the `<header>`/nav and `<footer>` markup inline rather than using includes/templating — intentional, since this is a plain-HTML, no-build-step site. When editing nav links or the header/footer markup, update all four HTML files together.

## Content conventions

- **Stats**: the home page shows only the two most current stat lines (current team + current/most recent HS season) as highlight cards; `stats.html` holds the full season-by-season history table. When a new stat update comes in, update the relevant card(s) in `index.html` and add/update the corresponding row in `stats.html` — keep both in sync rather than letting them diverge.
- **Schedule**: `schedule.html` holds one season's tournament list at a time. Replace wholesale each season rather than accumulating past seasons on the page.
- **Videos**: `videos.html` has one `.video-card` per clip with a `.video-embed` div currently showing a placeholder (no real video links exist yet). To wire up a real clip, replace the placeholder `<div class="video-placeholder">` with an `<iframe>` (YouTube/Hudl embed) — see the comment in `videos.html` for the exact markup.
- Contact info (emails/phone numbers for athlete, parent, recruiting advisor, goalie coach) lives only on `index.html`, in the `#contact` section — intentionally public, since the site's purpose is recruiting contact.
