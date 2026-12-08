# Missed It

**Instant replays for the moment you looked away.**

**Vercel deployment:** [missed-it-cricket-replay.vercel.app](https://missed-it-cricket-replay.vercel.app/)

Missed It is a second-screen companion concept for cricket fans who follow a match while doing something else. When the crowd reacts and you look up too late, tap **“What was that?!”** to catch up with an animated replay and a short explanation of why the moment matters to the chase.

## The idea

Live cricket is full of moments that are easy to miss: a six while you are getting a drink, a wicket during a conversation, or a tense run-out when you glance away. Traditional highlight packages arrive later and can be hard to follow while a match is still moving.

Missed It is designed to make catching up immediate and contextual:

- **One-tap catch-up:** open the latest big moment from the prominent replay button.
- **Visual ball-path replays:** follow an illustrated shot or dismissal on a simple field map.
- **The stakes, not just the play:** see the score, balls remaining, wickets down, crowd reaction and an excitement score alongside each highlight.
- **A live moment feed:** browse big events, filter by team, or save replays for later.

## Prototype features

This repository contains the single-page browser app in [`index.html`](./index.html). Its Vercel deployment URL is [missed-it-cricket-replay.vercel.app](https://missed-it-cricket-replay.vercel.app/).

- A scripted T20 chase between fictional teams: Harbor Hawks and Desert Kings.
- A score, target, required runs and chase-progress bar that update as the demo plays.
- A simulated feed of boundaries, wickets and run-outs, with ball-path SVG replays.
- A replay sheet with playback, scrubbing and save controls.
- Team and feed filters, plus a fast-play option.
- Short automatic context captions. If an environment provides the optional `claude.use` integration, the prototype can request AI-written captions and importance scores; otherwise it uses local fallback captions.
- Responsive styling, keyboard-accessible controls and reduced-motion support.

The prototype does **not** connect to a real match or provide broadcast footage. Match events are pre-scripted, and the field graphics are illustrations generated from the demo's ball-by-ball data.

## Run it locally

No build step or package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
   - In VS Code, you can open the file and use **Open with Live Server** if that extension is installed.
   - Or open `index.html` directly from File Explorer.
3. Select **⏩ Fast** if you want to speed up the demo.
4. Select **Start the live match**. Highlights appear as the scripted chase progresses.
5. Select a highlight to watch its replay. Use the slider to scrub, **☆ Save** to bookmark it, or **What was that?!** to open the latest highlight.
6. Use **I support** and **Show** to filter the feed.

The “live match” button starts the local simulation; it does not fetch live scores or require an account.

## Deployment

The app is a static site for Vercel. It has no build step, backend, or package dependencies. If the GitHub repository is connected to the Vercel project, pushing a commit can trigger a new deployment.

## Product direction

The prototype explores whether an instant, explainable replay can help fans rejoin a live match without making them watch the whole broadcast. A production version could connect to licensed, low-latency ball-by-ball data and deliver verified event summaries, configurable team alerts and shareable replays. Any real-time data, AI-generated explanation or video integration would need appropriate data rights, reliability checks and clear labeling.
