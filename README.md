# The Archive

GitHub as a place you can walk through. Every account is a filing cabinet in a dark, endless hall, and its repos are the drawers. (Inspired by the filing cabinet scene in the movie *Soul*.)

**Try it:** https://the-archive-mazens-projects-de6b4d2d.vercel.app

![The Archive title screen](docs/main-menu.png)

![Walking through the hall of cabinets](docs/the-archive.png)

## What it does

- Type any GitHub username and you fly across the hall to their cabinet
- Open a drawer to see that repo's stars, language and description, with a link to it on GitHub
- The cabinets around you are filled with well-known accounts, a different set each time
- Optional: add a GitHub token to go from 60 to 5,000 requests an hour (it stays in your browser)

## Controls

- **WASD** to move, **Shift** to sprint
- **Drag the mouse** to look around
- **Click** a cabinet or press **E** to open it

## How it works

- Runs fully in the browser, no install and no build step
- Three.js draws the hall and the cabinets
- Data comes straight from the GitHub API

## Built with

JavaScript, Three.js, WebGL, GitHub API
