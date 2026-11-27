# Petals & Popcorn

> Status: Complete static site — live demo available.

Petals & Popcorn is a small promotional website with a hero image, short video clips, and ticket information. It is built with plain HTML and CSS and needs no framework or build step.

## Live demo

[View the live site](https://petals-popcorn.vercel.app)

## Architecture

```mermaid
flowchart LR
  Browser --> index[index.html]
  Browser --> ticket[ticket.html]
  index --> hero[hero.jpg]
  index --> clips[MP4 demo clips]
  ticket --> info[Ticket details]
```

## Files

- `index.html` — main landing page
- `ticket.html` — ticket information page
- `hero.jpg` — hero image
- two local MP4 clip files used by the landing page

## Running locally

Open `index.html` directly, or serve the folder with any static file server.

Built by [Aaron James](https://www.linkedin.com/in/aaron-james-9703a6388/).
