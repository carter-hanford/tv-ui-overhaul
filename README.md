[![](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![](https://img.shields.io/badge/Android%20TV-launcher-3DDC84.svg?logo=android&logoColor=white)](#for-engineers)
[![](https://img.shields.io/badge/dependencies-0-6E56CF.svg)](#for-engineers)
[![](https://img.shields.io/badge/built%20with-Claude%20Code-D97757.svg)](https://github.com/anthropics/claude-code)
[![](https://img.shields.io/badge/release-v1-brightgreen.svg)](https://github.com/carter-hanford/tv-ui-overhaul)

![](assets/tv-ui-overhaul.gif)

*The whole thing in under 30 seconds. [Watch the MP4](assets/tv-ui-overhaul.mp4) for full quality.*

# TV Home Screen

My TV's home screen was so bloated with ads that it got slow. Sponsored rows, recommendation tiles, full-screen promos for shows I'd never watch, and every click had a little lag to it. I wanted the opposite: a home screen that's fast, quiet, and actually useful when nothing is playing.

So instead of putting up with it, I took control of it with software. I designed my own from scratch and built it with my AI agent team. It replaces the stock Google TV home screen on a budget TCL TV in my living room. It shows the time, the weather, what's playing, tonight's games and how my home server is doing, and it gets out of the way the second I open an app.

## How it works, in 8 pictures

### 1. Home is a dashboard, not an app grid
A big clock, the weather, an hourly forecast, now playing, the robot vacuum and tonight's games. No dead space, and nothing jumps around when something changes.

![](screenshots/01-home.png)

### 2. The hub shows my home server at a glance
Every service with its status and a restart button, plus disk, CPU temperature and battery gauges, a 24 hour chart and an event log.

![](screenshots/02-hub.png)

### 3. Apps are flat color and type
No logos. Each card is the app's brand color with its name set in big type. Focus is a gradient ring you can see from the couch.

![](screenshots/03-apps-focus.png)

### 4. One tab bar runs everything
Home, apps, games, music, weather, hub and settings, all one press of the remote or controller away.

![](screenshots/04-apps-tabbar-focus.png)

### 5. Games stream from my PC
Pick a game and the launcher queues it on the PC and opens the stream. Come back to the home screen and it closes the game on the PC.

![](screenshots/05-games.png)

### 6. Music comes from my own server
Crates and albums from my media server, not a streaming service's front page.

![](screenshots/06-music.png)

### 7. Weather uses color for everything
Yellow sun, blue rain, temperatures colored by value. The radar is drawn in house from raw reflectivity data instead of a stock radar image.

![](screenshots/07-weather.png)

### 8. Fourteen themes, one of them festive
The whole interface takes its colors from the theme. The Christmas one adds snow that falls over everything, and an idle screen with a dancing snowman.

![](screenshots/08-settings.png)

## What it fixes

| What bugged me about the stock home screen | What this one does |
|---|---|
| Ads and promos everywhere | None. Not one sponsored tile |
| Slow to move around on budget hardware | Focus moves the moment you press a button |
| Blank and useless when nothing is playing | An ambient dashboard worth leaving on |
| Too bright for a dark living room | Dark only, built for the couch |
| Fake loading tiles and placeholder text | If the data isn't real yet, it isn't shown |

## The rules I designed it around

- **Speed first.** It had to feel instant on a cheap TV, so focus moves on the same frame you press the button and only light animations are allowed.
- **Readable from ten feet away.** Big type, big targets, dark backgrounds.
- **Nothing fake.** No placeholder text, no hint text, no made up data.
- **Color means something.** Every color on screen tells you something about what it's on.
- **It should look good doing nothing.** The home screen is the screen, not a menu you pass through.

The look borrows from the Xbox 360 dashboard: big type, tiles and tabs across the top.

## For engineers

- **Plain Android, zero dependencies.** Java 17 with Android Views and custom drawing. No Compose, no Flutter, no React Native, and no third party libraries. About 70 source files.
- **Taking over the Home button.** Google TV won't let a third party app be the real default home screen, so an AccessibilityService catches the Home button and the controller's PS button and swaps in this launcher. It only listens for window changes from the stock launcher.
- **Built for a weak chip.** Only transform and opacity animate, nothing redraws the whole screen, and state lives in preferences because the launcher gets pushed out of memory while a streaming app runs. Release builds are shrunk with R8 for a faster cold start.
- **Remote and controller input.** It handles a D-pad remote and a PlayStation controller, whose D-pad arrives as a hat axis instead of key events. Short sound ticks stand in for vibration, since TV remotes can't vibrate.
- **Snow that costs almost nothing.** 150 flakes drawn from a dozen pre-rendered sprites, nothing allocated while it runs, and it freezes whenever it can't be seen.
- **Opening apps.** Apps zoom out of their tile in about 170 ms.
- **What it can't do.** A third party launcher loses Google's cross-app "continue watching" row. That's tied to Google's backend.

Runs on Android 11 and up (built against SDK 35). Sideloaded over ADB, not on the Play Store.

## Related

[claude-code-team-playbook](https://github.com/carter-hanford/claude-code-team-playbook) is how I run the AI agent team that built this. [engineering-agent-dossier](https://github.com/carter-hanford/engineering-agent-dossier) is the rulebook those agents follow on bigger projects.

## About

Built by [Carter Hanford](https://www.linkedin.com/in/carter-hanford), a Product Owner in St. Louis.

## License

MIT. See [LICENSE](LICENSE).
