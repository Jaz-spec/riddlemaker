# Product Requirements Document: Riddle App

## Overview

A lightweight, single-page web app that serves users a random riddle at the click of a button. No accounts, no backend — just fast, fun brain teasers.

## Problem Statement

People want a quick, zero-friction way to challenge themselves or others with riddles. Existing trivia/riddle apps are bloated with ads, accounts, and unnecessary complexity.

## Goals

- Deliver a simple, delightful riddle experience in the browser
- Zero setup for the user — open the page and start
- Fully static — no server, no database, no external dependencies

## Target Audience

Anyone looking for a quick mental challenge: casual browsers, teachers, parents, party hosts.

## Core Features

### 1. Random Riddle Display
- User clicks a button and receives a random riddle
- Riddles do not repeat until all have been shown (or pool is exhausted)
- Each riddle has a **question** and a hidden **answer**

### 2. Reveal Answer
- Answer is hidden by default
- User clicks a "Show Answer" button (or similar interaction) to reveal it

### 3. Next Riddle
- A clear "Next Riddle" button fetches another random riddle
- Replaces the current riddle on screen

## User Flow

1. User opens the app
2. A welcome state or first riddle is displayed
3. User reads the riddle
4. User clicks to reveal the answer
5. User clicks to get the next riddle
6. Repeat

## Technical Constraints

| Constraint | Detail |
|---|---|
| Stack | HTML, CSS, vanilla JS only |
| External libs | None allowed |
| Data source | Local — riddles stored in a static file (RIDDLES.md or JS array) |
| Hosting | Must work as a static site (open `index.html` in a browser) |

## Data Format

Riddles are stored in `RIDDLES.md` with a consistent, parseable structure:

```
## Riddle 1
**Q:** What has keys but no locks?
**A:** A piano.

## Riddle 2
**Q:** What runs but never walks?
**A:** Water.
```

The app reads or embeds this data and selects from it at random.

## UI Requirements

- Clean, centered layout
- Readable typography
- Riddle question prominently displayed
- Answer hidden until user interaction
- Clear, obvious buttons
- Mobile-friendly / responsive
- Minimal color palette — keep it simple

## Out of Scope (v1)

- User accounts / auth
- Backend / API
- Riddle submission by users
- Difficulty levels or categories
- Score tracking
- Animations beyond basic transitions

## Success Criteria

- App loads instantly from a local `index.html`
- User can cycle through riddles without errors
- Answer reveal works reliably
- Works on desktop and mobile browsers
- Codebase is clean, readable, and passes code review

## Artifacts

| Artifact | Owner |
|---|---|
| `index.html` | frontend-dev |
| `style.css` | frontend-dev |
| `app.js` | frontend-dev |
| `RIDDLES.md` | riddle-maker |
| `CLAUDE.md` | frontend-dev |
| `README.md` | frontend-dev |
