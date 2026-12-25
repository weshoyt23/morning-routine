# Morning routine

A phone-first web app that guides one person through a four-step sobriety morning: read, meditate, plan the day, pray.

<p>
  <img src="docs/home-light.png" width="260" alt="The app in light mode, with two of four steps done and the sun partly risen">
  <img src="docs/home-dark.png" width="260" alt="The same screen in dark mode">
  <img src="docs/share-image.png" width="260" alt="The picture the app makes of a day's meditation and action list">
</p>

*The entries shown are samples.*

## Why I made it

My mornings follow the same order: a reading from the Big Book of Alcoholics Anonymous, a meditation on a passage, a short list of what I'll do that day, and a prayer. I wanted all of it in one calm place on my phone, and an easy way to send the day to people I trust.

## What it does

- **Four steps, one screen.** Each step has a Done tick, and the sun in the header moves as steps are finished.
- **A meditation space.** Use the AA Daily Reflection or a passage from any book, with room for your own thoughts.
- **A daily action list** to add to and check off.
- **A standing prayer** that carries over each day, plus space for today's additions.
- **Share as image.** Turns the day into a single picture that opens right in a text thread. You choose which sections go in.
- **A week view** showing how many steps were finished each day.

## Design decisions

- **Private by default.** There is no account, server or analytics. Entries are saved only in the browser on that device, and each day is erased after 30 days.
- **A picture, not a PDF.** The people receiving it are reading a text message, so it should open without a tap into another app.
- **Links, not copies.** AA literature is linked on aa.org rather than reproduced.
- **Calm, readable type.** Outfit for headings and controls, Source Serif 4 for reading and writing, with light and dark color themes.
- **Easy to use half awake.** Large tap targets, visible keyboard focus, labeled controls and support for reduced motion.

## How it's built

Plain HTML, CSS and JavaScript in one file, with no framework or build step. It uses `localStorage` for entries, Canvas to draw the share image, the Web Share API to send it, and a web app manifest so it can be added to a phone's Home Screen.

To run it, download the repository and open `index.html` in a browser.

## Credits

Concept, product direction and design decisions by Wesley McDaniel. Code written with Claude, Anthropic's AI assistant.

This is a personal project. It is not affiliated with or endorsed by Alcoholics Anonymous.
