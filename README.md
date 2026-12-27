# MCU Chronicles

![MCU Chronicles: Know what to watch first. Every time.](docs/showcase/hero.png)

**A fan-made web app that puts all 39 Marvel Cinematic Universe films in story order and shows what to watch before each one.**

[Open the app](https://mcuall.netlify.app/) · [Watch the demo](#demo)

## About

The MCU was not released in the order its story happens. A new viewer has 39 films to choose from and no easy way to tell which ones a film depends on.

MCU Chronicles sorts every film by story date, lists what to watch before each one, and keeps track of what you have seen. Each film you finish unlocks the suits that debut in it.

**Who it is for:** New viewers who want a starting point, and fans planning a rewatch.

## Features

### A scroll-driven opening

Scrolling flies an armored hero down to a rooftop while the story is introduced.

- Video frames follow your scroll position
- Ends on a button to continue your next film

<img src="docs/showcase/first-flight.png" alt="A scroll-driven opening" width="720">

### Every film in story order

One timeline, from 1943 to the Multiverse, sorted by when events happen.

- Switch to release order in one click
- Reverse the order or filter by phase
- Watched films are marked in gold

<img src="docs/showcase/story-order.png" alt="Every film in story order" width="720">

### Search films, actors, characters

Type an actor's name to see only their films, still in story order.

- Results update as you type
- Hide the films you have already seen

<img src="docs/showcase/search.png" alt="Search films, actors, characters" width="720">

### Know what to watch first

Each film page lists the films to see before it and how many you have left.

- Story, cast, trailer and why it matters
- Shows which Infinity Stones appear
- Links to the films that follow on

<img src="docs/showcase/watch-first.png" alt="Know what to watch first" width="720">

### Every film unlocks a suit

Mark a film as watched and its suits open in the Suit Vault.

- 56 suits, levelled up hero by hero
- Ranks rise as the collection grows
- Original AI-generated fan designs

<img src="docs/showcase/suit-vault.png" alt="Every film unlocks a suit" width="720">

### Progress you power up

Hold the reactor to charge it and reveal films watched, hours left and what is next.

- Progress is saved in your browser
- No account needed

<img src="docs/showcase/arc-reactor.png" alt="Progress you power up" width="720">

## How it works

1. **Pick a film:** Start at the top of the timeline
2. **Check what comes first:** See the films it builds on
3. **Mark it watched:** One tap, saved in your browser
4. **Unlock its suits:** Grow your vault and your rank

## Built with

| Tool | What it does here |
|---|---|
| React 18 | Builds the timeline, film pages, reactor and vault |
| React Router | Moves between film and suit pages without a reload |
| Vite | Bundles the app for release |
| Service worker and manifest | Make the site installable as an app |
| Local storage | Remembers watched films without an account |
| TMDB | Supplies the posters, images and cast data |
| Netlify | Hosts the live site |

## Credits

This is a fan-made project. It is not affiliated with Marvel Studios or Disney. Posters, images and cast data come from [TMDB](https://www.themoviedb.org/). The hero footage and suit art are AI-generated fan art.

## Author

Jai Doshi

## Demo

[![Watch the MCU Chronicles demo](docs/showcase/demo-thumb.png)](docs/showcase/demo.mp4)

Click the picture to play the video.
