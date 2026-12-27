# PRISM Control System

A full-screen Windows dashboard that runs on [Rainmeter](https://www.rainmeter.net/). It replaces the plain desktop with live system, network and security readings, and it is drawn to fit the PC it runs on.

![The PRISM dashboard in its Dusk theme: system health, a world map, and security status](docs/dashboard.jpg)

[Watch a 28-second clip of the themes changing](docs/themes.mp4) (no sound).

> **Status:** this page shows the project. The source code and a download are not here yet.

## What it shows

| Page | What is on it |
| --- | --- |
| Dashboard | System health, processor, memory, graphics and network use, the busiest programs, and security status |
| Today | Weather and five-day forecast, picture of the day, quote of the day, this day in history, and recently played Steam games |
| Analytics | Graphs for processor, memory, network and graphics |
| Systems | Hardware details, storage, power buttons and Windows tools |
| Network | Connection details, live traffic, latency and packet loss |
| Config | Themes, effects, shortcuts and settings |

![The Analytics page with four live graphs](docs/analytics.jpg)

## Eight themes

Themes can follow the time of day, change daily, or stay on one colour. The wallpaper and taskbar can match.

![The dashboard in eight themes: Dusk, Cobalt, Arctic, Aurora, Lagoon, Graphite, Obsidian and Midnight](docs/themes.jpg)

## Extras

- **Music visualiser** that reacts to whatever the PC is playing.
- **Live effects:** snow, rain, Diwali lights and New Year fireworks, chosen by date and local weather or by hand.
- **Gaming mode:** when a game is running, the animations pause and a small overlay shows load and temperatures.

![Rain falling over the dashboard](docs/rain.jpg)

## How it works

1. **A builder draws the skin for each PC.** On first run it makes the artwork, icons and layout for that screen size and the apps installed there. It is written in Python.
2. **A PowerShell collector gathers the readings.** It runs hidden in the background, writes the values to a small text file for Rainmeter to read, and stops when Rainmeter closes.
3. **A C# program draws the motion.** It hands the rotating rings and pulses to the Windows compositor (DirectComposition), so they run at the screen's refresh rate without being redrawn by the program for every frame.

## What is real and what is decoration

- **Security status** comes from Microsoft Defender and Windows Firewall. PRISM is not an antivirus and does no scanning of its own. "Maximum" means its checks found no problem, not that a PC cannot be attacked.
- **The world map is decoration.** Its lines and moving dots follow fixed routes. They are not real attacks or real connections.
- **The numbers under the map are real:** running programs, open TCP connections, data used and Defender's threat history.

## Privacy

The Today page contacts these services: Open-Meteo (weather), BigDataCloud (place names), NASA or Wikimedia (picture of the day), ZenQuotes (quotes) and Wikipedia (history). Weather uses a city you choose, or the Windows location rounded to about a kilometre before it is sent to the weather and place-name services.

## Requirements

Windows 10 or 11, and Rainmeter 4.5 or later. Temperatures and fan speeds are optional and come from [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0).

## Credits

Built by [Amanpreet Singh Matharu](https://amanpreetmatharu.com).

Not connected with other Rainmeter skins that use the name Prism. App icons in the pictures belong to their owners.
