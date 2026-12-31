<div align="center">

<img src="docs/img/readme-banner.jpg" alt="Rivetfist: Rise of Heroes key art: the game logo between the four playable fighters in a burning foundry" width="100%">

# Rivetfist: Rise of Heroes

**A cross-platform 3D arcade fighting game built with Unity 6 and C#.**

[![Release](https://img.shields.io/github/v/release/arafathaquebiswas/rivetfist?style=flat-square&label=release&color=E8590C)](https://github.com/arafathaquebiswas/rivetfist/releases/tag/v0.3.0)
![Status: publicly available](https://img.shields.io/badge/status-publicly_available-2B8A3E?style=flat-square)
![Unity 6](https://img.shields.io/badge/Unity-6000.3-222C37?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/language-C%23-512BD4?style=flat-square)
![Platforms: Web, Android, macOS, Linux](https://img.shields.io/badge/platforms-Web_%7C_Android_%7C_macOS_%7C_Linux-495057?style=flat-square)
![Google Play: in review](https://img.shields.io/badge/Google_Play-closed_test_in_review-F08C00?style=flat-square)

### [Play Online](https://arafathaquebiswas.github.io/rivetfist/play/index.html) &nbsp;·&nbsp; [Download](https://github.com/arafathaquebiswas/rivetfist/releases/tag/v0.3.0) &nbsp;·&nbsp; [Website](https://arafathaquebiswas.github.io/rivetfist/) &nbsp;·&nbsp; [Case Study](https://arafathaquebiswas.vercel.app/projects/rivetfist)

Also on [itch.io](https://arafathaquebiswas.itch.io/rivetfist) and [Game Jolt](https://gamejolt.com/games/rivetfist/1142789)

</div>

---

## About the game

Rivetfist: Rise of Heroes is an action-packed, side-scrolling brawler featuring four playable fighters, ten story chapters, 40 story levels, nine additional levels, and challenging boss battles.

Designed for Android, desktop and web browsers, Rivetfist delivers an immersive gameplay experience without advertisements or mandatory account registration.

**Created & Developed by Arafat Biswas.**

> [!NOTE]
> This repository holds the game's website and released builds. The source code is kept in a private repository.

**Contents:** [Trailer](#trailer) · [Screenshots](#screenshots) · [Key features](#key-features) · [Fighters](#fighters) · [Installation](#installation) · [Controls](#controls) · [Platforms and testing](#platform-availability-and-testing) · [Technology](#technology) · [Roadmap](#roadmap) · [Documentation](#documentation) · [Developer](#developer) · [Licensing](#copyright-and-licensing)

## Trailer

<div align="center">

<a href="https://arafathaquebiswas.github.io/rivetfist/img/trailer.mp4"><img src="docs/img/trailer-thumb.jpg" alt="Play the official Rivetfist trailer" width="80%"></a>

Official trailer, 76 seconds with sound. All footage was recorded in the game, played by an automated player.

</div>

## Screenshots

| | |
|:---:|:---:|
| <img src="docs/img/chapter-1.jpg" alt="Kael lands a ten-hit combo in the abandoned city"><br>**Chapter 1:** Abandoned City | <img src="docs/img/chapter-4.jpg" alt="Idris fights in the tropical jungle"><br>**Chapter 4:** Tropical Jungle |
| <img src="docs/img/chapter-7.jpg" alt="Brom fights guards in the research laboratory"><br>**Chapter 7:** Research Laboratory | <img src="docs/img/boss.jpg" alt="Boss fight against Warden Krull, with a red ring that marks the attack"><br>**Boss battle:** Warden Krull |
| <img src="docs/img/desert.jpg" alt="Rin drives a buggy through the desert"><br>**Vehicle level:** desert buggy | <img src="docs/img/boat.jpg" alt="Kael steers an armed speedboat at night"><br>**Vehicle level:** speedboat |

## Key features

| Feature | Details |
|---|---|
| **Four playable fighters** | Each has a distinct style, special move and ultimate move |
| **49 levels** | 40 story levels, plus 9 bonus, secret and challenge levels |
| **Ten story chapters** | From an abandoned city to the final stronghold, each ending in a chapter boss |
| **Combat** | Combos, launchers, throws, finishers, dodges, timed blocks and counters |
| **Enemies and bosses** | 23 kinds of regular enemy, 10 mini-bosses and 10 chapter bosses, with a visible warning before every attack |
| **Progression** | Experience, skill tree, upgrades, shop, trophies and achievements |
| **Game modes** | Story, Arcade, Survival, Endless, Boss Challenge, Time Attack, Daily Challenge and Training |
| **Accessibility** | Four difficulty levels, subtitles, high contrast, reduced motion, adjustable touch buttons and a left-handed layout |
| **Respect for players** | No advertisements, purchases, accounts or data collection |
| **Offline play** | Installed versions work without an internet connection |

## Fighters

| Fighter | Style | Strengths | Weakness |
|---|---|---|---|
| **Kael Mercer** | Frontier Kickboxing | Even stats, wide special move | No extreme advantage |
| **Rin Tesso** | Wire-Dance | Speed, combos, critical hits | Low health |
| **Brom Harrow** | Foundry Wrestling | Health, damage, throws | Slow attacks and movement |
| **Idris Quill** | Measured Hand | Reach, energy, counters | Weak when rushed |

## Installation

The browser version needs no installation: [play online](https://arafathaquebiswas.github.io/rivetfist/play/index.html).

| System | Download | How to start |
|---|---|---|
| **Android** 7.1 or later, 64-bit | [APK, 38 MB](https://github.com/arafathaquebiswas/rivetfist/releases/download/v0.3.0/Rivetfist-0.3.0.apk) | Open the file and allow your browser or file manager to install apps |
| **macOS** | [ZIP, 67 MB](https://github.com/arafathaquebiswas/rivetfist/releases/download/v0.3.0/Rivetfist-0.3.0-mac.zip) | Extract and open the app. macOS blocks it the first time: go to **System Settings > Privacy & Security** and choose **Open Anyway** |
| **Linux**, 64-bit | [ZIP, 45 MB](https://github.com/arafathaquebiswas/rivetfist/releases/download/v0.3.0/Rivetfist-0.3.0-linux.zip) | Extract, then run `chmod +x Rivetfist.x86_64` and `./Rivetfist.x86_64` |
| **Windows** | No native version yet | Play online in a current browser |

To check a download, compare it with [SHA256SUMS](https://github.com/arafathaquebiswas/rivetfist/releases/download/v0.3.0/SHA256SUMS).

## Controls

| Action | Keyboard | Controller | Touch |
|---|---|---|---|
| Move | `W` `A` `S` `D` | Left stick | Left thumb stick |
| Sprint | `Shift` | LT | Push the stick to its edge |
| Punch, kick | `J`, `K` | X, Y | Punch, Kick |
| Jump | `Space` | A | Jump |
| Block | Hold `L` | Hold LB | Hold Block |
| Dodge | `O` | B | Dodge |
| Special, ultimate | `U`, `I` | RB, RT | Special, Ultra |
| Throw, pick up, use | `E` | D-pad up | Silver button |
| Switch fighter | `Tab` | D-pad right | Switch |
| Pause | `P` | Start | Pause button |

**Try this:** punch, punch, kick for a finisher. Block at the last moment, then punch to counter.

## Platform availability and testing

Status on 31 December 2026, version 0.3.0.

| Platform | Availability | Testing |
|---|---|---|
| **Web browser** | Published | Tested in Chrome and Safari on macOS. Not yet tested in Firefox or Edge |
| **macOS** | Published | Tested on a MacBook Air with M2. Not yet tested on an Intel Mac |
| **Android** (APK) | Published | Not yet tested on a physical device |
| **Linux** | Published | Not yet tested on a real computer |
| **Google Play** | Pending: closed test in review, not publicly released | Google's review has not finished |
| **Windows** (native) | Not available | Use the browser version |
| **iOS** | Not supported | Not applicable |

**Automated testing:** separate test suites cover the game rules, saved data, screens, modes and boss fights. An automated player has completed all 49 levels on Easy, using the same inputs as a person. Controller support was checked with a simulated controller, not yet with a physical one.

**Performance:** about 59 frames per second in the game's own benchmark of three levels, measured as a macOS app on a MacBook Air M2 with the frame rate capped at 60.

## Technology

| Area | Technology |
|---|---|
| Engine | Unity 6 (6000.3) with the Universal Render Pipeline |
| Language | C# |
| Input | Unity Input System: keyboard, touch and controller |
| Interface | Unity UI and TextMesh Pro |
| Web version | WebGL 2 and WebAssembly, about 13 MB to download |
| Content | Characters, scenery, effects, sound and music generated by the project's own code |
| Testing | Unity Test Framework, in edit mode and play mode |
| Distribution | GitHub Releases and GitHub Pages |

### System architecture

```mermaid
flowchart LR
    I["Input<br/>keyboard, touch, controller"] --> G
    D["Content data<br/>levels, enemies, fighters, attacks"] --> G
    subgraph Game["One Unity 6 project"]
        G["Game layer<br/>combat, enemy AI, level flow"] --> C["Core rules in plain C#<br/>score, progression, saves"]
        G --> P["Presentation<br/>rendering, effects, sound, interface"]
    end
    T["Automated tests"] -.-> G
    T -.-> C
    Game --> B["Web, Android, macOS, Linux"]
```

- **Separate rules:** scoring, saves and progression can be tested without running the game.
- **Data-driven content:** one scene builds every level from its description, so a new level needs data instead of a new scene.
- **Fair crowds:** a token system limits how many enemies can attack at once, and difficulty sets the limit.
- **Safe saves:** versioned files with a checksum, an automatic backup and migration from older versions.

The [case study](https://arafathaquebiswas.vercel.app/projects/rivetfist) covers the design decisions in more detail.

## Roadmap

| Milestone | Status |
|---|---|
| Ten chapters, four fighters and all game modes | Complete |
| Public release for web, Android, macOS and Linux | Complete (0.3.0) |
| Google Play closed test | In review |
| Testing on physical Android devices and real controllers | Planned |
| Balancing based on player feedback | Planned |
| Google Play public release | Planned, after the closed test |
| Native Windows version | Planned |
| More fighters, recorded voices, online leaderboards | Under consideration |

## Documentation

| Document | Content |
|---|---|
| [Release notes](RELEASE_NOTES.md) | What is in this version, and its known limits |
| [Version history](https://arafathaquebiswas.github.io/rivetfist/#versions) | Changes in every version |
| [Privacy policy](https://arafathaquebiswas.github.io/rivetfist/privacy.html) | The game collects no data |
| [Terms of use](https://arafathaquebiswas.github.io/rivetfist/terms.html) | What you may do with the game |
| [Credits and licences](https://arafathaquebiswas.github.io/rivetfist/credits.html) | Third-party components and full development credits |

**Found a problem?** [Open an issue](https://github.com/arafathaquebiswas/rivetfist/issues) with your device, the version shown in the menu, the level and what happened.

## Developer

**Arafat Biswas**<br>
Creator & Developer of Rivetfist: Rise of Heroes

[Portfolio](https://arafathaquebiswas.vercel.app/) · [Project case study](https://arafathaquebiswas.vercel.app/projects/rivetfist) · [GitHub](https://github.com/arafathaquebiswas)

## Copyright and licensing

Copyright © 2026 Arafat Biswas. All rights reserved.

You may download and play the game under its [terms of use](https://arafathaquebiswas.github.io/rivetfist/terms.html). Third-party components remain subject to their respective licences, listed in the [credits](https://arafathaquebiswas.github.io/rivetfist/credits.html). Unity is a trademark of Unity Technologies, which is not affiliated with this game.

**Development disclosure:** the code, 3D models, animation, sound, music, artwork and text were produced with AI assistance, under the direction of Arafat Biswas. Details are in the [credits](https://arafathaquebiswas.github.io/rivetfist/credits.html).
