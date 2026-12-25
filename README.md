# Kader Aweye: portfolio

My portfolio website, with three projects you can open and try, built with HTML, CSS and JavaScript. No frameworks, no installs: open `index.html` and everything works.

**Live site:** https://aweye786.github.io/portfolio/

![Square Pac-Man with AI View on](images/pacman.jpg)

## Projects

| Project | What it is | Skills shown |
|---|---|---|
| **Square Pac-Man** (`games/pacman.html`) | Pac-Man where the hero is a square, with arcade-accurate ghost AI, 4 glowing mazes, the arcade's 8 bonus fruits, extra life at 10,000, and an AI View (press V) showing each ghost's target. | JavaScript, Canvas, game AI, reverse-engineered arcade rules, data-driven speed tables, Web Audio |
| **Turbo Racer 3D** (`games/racer.html`) | Arcade racer with a 3D-perspective road and 4 themed tracks (meadow, desert, neon night, snow), traffic and turbo stars. | Perspective maths, Canvas, theming, lighting effects, input handling, touch controls |
| **Job Application Tracker** (`projects/job-tracker/`) | A board for tracking job applications, with follow-up reminders and CSV export. | HTML/CSS, DOM, localStorage, responsive design |

## Also building: Saaxiib

An app being built to help Londoners find people to do real things with, like football, a walk or tea. Made with Muslim Londoners in mind. Everyone is welcome. It uses JavaScript, Node.js and SQLite, with a React Native app for iPhone. It isn't open yet and its code is private for now. I'm happy to show it on a call.

**[See screens and films of Saaxiib](https://aweye786.github.io/portfolio/saaxiib/)**

## Run it locally

1. Download or clone this repository.
2. Double-click `index.html`.

## What I learned

- How a game loop works: update, then draw, 60 times a second
- How to store data in the browser with `localStorage`
- How to make a page work on both desktop and phone
- How to use Git and GitHub to save and share my work

## A note on how this was built

I build with Claude, an AI assistant. I decide what to make and what "done" means, and Claude writes much of the code. I use the projects to learn: I read the code, change things, and fix what I break. I'm happy to explain how any part works.

## Project structure

```
index.html                    Portfolio home page
games/pacman.html             Square Pac-Man
games/racer.html              Turbo Racer 3D
projects/job-tracker/         Job Application Tracker
saaxiib/                      Screens and films of Saaxiib
images/                       Screenshots
```

## Credits

Square Pac-Man's ghost behaviour follows the original 1980 arcade rules as documented by
[The Pac-Man Dossier](https://www.gamedeveloper.com/design/the-pac-man-dossier) (Jamey Pittman) and studied in the
open-source remake [masonicGIT/pacman](https://github.com/masonicGIT/pacman), whose Learn Mode inspired the AI View.
No code was copied; the rules were re-implemented from scratch.

## Contact

- Email: kaderaweye@gmail.com
- GitHub: https://github.com/aweye786
