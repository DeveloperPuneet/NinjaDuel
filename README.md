# Ninja Duel

<p align="center">
  <strong>A fast 1v1 ninja fighting game with one persistent, adaptive Q-learning rival.</strong>
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/DeveloperPuneet/NinjaDuel)](https://github.com/DeveloperPuneet/NinjaDuel/issues)
[![GitHub stars](https://img.shields.io/github/stars/DeveloperPuneet/NinjaDuel)](https://github.com/DeveloperPuneet/NinjaDuel/stargazers)

Ninja Duel is a browser-based 2D fighting game built with HTML, CSS, JavaScript, and the Canvas API. Fight against an AI that starts from pre-trained Q-learning values or one that knows nothing and learns through every match. The project runs entirely in the browser and is installable as a Progressive Web App.

## Screenshots

<p align="center">
  <img src="images/load.png" alt="Ninja Duel opponent selection menu" width="800">
</p>

<p align="center">
  <img src="images/Fight1.png" alt="Ninja Duel combat screenshot" width="800">
</p>

<p align="center">
  <img src="images/Fight2.png" alt="Ninja Duel battle action screenshot" width="800">
</p>

<p align="center">
  <img src="images/details.png" alt="Ninja Duel battle action screenshot" width="800">
</p>

## Features

- Single-player 1v1 combat against one balanced, adaptive Q-learning AI
- Quick slash, heavy slash, kick, dash, and shuriken attacks
- Brief, move-specific attack cooldowns; movement and jumping stay unrestricted
- Blocking, parries, jumping, knockback, hit stun, and rematches
- Persistent AI learning and player-habit tracking between matches
- Local match statistics and AI learning data
- Responsive Canvas rendering and synthetic sound effects
- Offline support through a service worker
- Installable PWA with a landscape layout

## Play

Play online at [DeveloperPuneet.github.io/NinjaDuel](https://developerpuneet.github.io/NinjaDuel/), or serve the repository locally with the instructions below.

The game starts with a single-opponent menu. The adaptive rival starts with basic fighting knowledge, then updates its strategy from match outcomes and the moves it observes you use.

## Browser support

- A modern desktop or mobile browser with Canvas and `localStorage` support
- Keyboard and mouse controls on desktop
- Landscape orientation is preferred for PWA installation
- HTTPS is required for service-worker registration outside of a local development server

### Controls

| Action | Keyboard |
| --- | --- |
| Move | `A` / `D` or Left / Right arrows |
| Jump | `Space`, `W`, or Up arrow |
| Block / parry | `S` or Down arrow |
| Quick slash | `J` or `F` |
| Heavy slash | `K` |
| Kick | `L` |
| Shuriken | `U` or right mouse button |
| Dash strike | `I` |
| Quick attack | Left mouse button |
| Pause / resume | `P` or `Escape` |
| Toggle AI mind view | `B` |
| Toggle analysis screen | `Tab` |
| Reset AI memory | `0` |
| Open opponent menu | `M` |
| Rematch | `R` after a KO |

## Run locally

Ninja Duel has no build step or package dependencies.

```bash
git clone https://github.com/DeveloperPuneet/NinjaDuel.git
cd NinjaDuel
python3 -m http.server 8080
```

Visit `http://localhost:8080`. The service worker is registered only over HTTPS or localhost.

You can also open `index.html` directly, although an HTTP server is recommended for PWA behavior and reliable asset loading.

## Project structure

```text
.
├── index.html          # Game UI, rendering, combat, and Q-learning logic
├── manifest.webmanifest
├── sw.js               # Offline asset cache
├── icon-192.png
├── icon-512.png
├── images/
│   ├── load.png
│   ├── Fight1.png
│   ├── Fight2.png
│   └── details.png
├── LICENSE
├── README.md
└── .github/
    ├── CODEOWNERS
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── SECURITY.md
    ├── SUPPORT.md
    ├── PRIVACY.md
    ├── TERMS.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
```

## How the AI works

The enemy uses a Q-learning state-action table:

1. It observes distance, visible actions, incoming projectiles, health advantage, and recent player habits after a reaction delay.
2. It selects among movement, defense, and attack actions using prior fighting knowledge and a softmax exploration policy.
3. Combat outcomes update state-action values with a temporal-difference learning rule and a visit-adjusted learning rate.
4. Its policy, habits, match record, and learning progress are saved to browser `localStorage`.

There is one balanced difficulty; the AI's reaction delay stays imperfect and consistent while its decisions improve through learning. Existing AI memory is migrated where available. Statistics and learned values remain in the current browser; clearing site data removes them.

## Contributing

Bug reports, feature proposals, documentation improvements, and pull requests are welcome. Please read [CONTRIBUTING.md](.github/CONTRIBUTING.md) before submitting changes and follow the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

- [Report a bug](https://github.com/DeveloperPuneet/NinjaDuel/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/DeveloperPuneet/NinjaDuel/issues/new?template=feature_request.yml)
- [Open a pull request](https://github.com/DeveloperPuneet/NinjaDuel/compare)

## Community

- [Code of Conduct](.github/CODE_OF_CONDUCT.md)
- [Contributing guide](.github/CONTRIBUTING.md)
- [Support](.github/SUPPORT.md)
- [Security policy](.github/SECURITY.md)
- [Privacy policy](.github/PRIVACY.md)
- [Terms of use](.github/TERMS.md)

## License

Ninja Duel is licensed under the [MIT License](LICENSE). You are responsible for complying with the license when using, modifying, or distributing the project.
