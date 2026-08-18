# HA Dashboard Templates

Reusable Jinja2 templates for Home Assistant Lovelace dashboards — sensor
counts, markdown cards, and welcome messages — kept here for future reuse
across dashboard builds.

## Attribution

These templates were originally published by
[**EverythingSmartHome**](https://gist.github.com/EverythingSmartHome) as a
public GitHub Gist:

> https://gist.github.com/EverythingSmartHome/13f14c328669f72eee717752069a0398

Saved here as plain files (GitHub's Gists API doesn't support forking with
fine-grained personal access tokens) for personal reference and reuse.
All credit for the original templates goes to the original author.

## Contents

| File | What it does |
|---|---|
| `all-open-windows-and-doors.jinja` | Counts open door/window binary sensors |
| `light-on-count.jinja` | Counts lights on across a list of areas |
| `markdown-to-display-all-open-windows-and-doors.md` | Markdown card showing the open-door/window count |
| `markdown-to-display-light-counts.md` | Markdown card showing the lights-on count |
| `media-player-playing-count.jinja` | Counts media players currently playing in an area |
| `switch-on-count.jinja` | Counts switches on in an area |
| `welcome-message.jinja` | Time-of-day greeting message |
| `welcome-message-with-calendar-event.jinja` | Greeting + next calendar event summary |

## Usage

Each `.jinja` file is a template sensor or markdown-card `content:` value —
paste it into a HA `template:` sensor, or directly into a `markdown` card's
`content:` field, then adjust the entity IDs, area names, and calendar
entity to match your own instance (these use placeholder names from the
original gist, e.g. `kitchen`, `calendar.lewis_s_calendar`).
