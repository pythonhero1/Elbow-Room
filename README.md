# Elbow Room

A concept website for a made-up Pilates studio, by [Oderinde Stephen](https://oderindestephen.com). The headline breathes: its letters stretch wide on the in-breath and settle on the out-breath.

![The words Make room stretched wide behind a person raising their arms](docs/room.jpg)

[Live site](https://elbow-room-gules.vercel.app) · [Case study and walkthrough](https://elbow-room-gules.vercel.app/case-study/)

## What to try

- **Hold your breath:** the button on the first screen pauses the breathing letters.
- **You were taller this morning:** scroll, and a good stretch pushes the tired office worker out of the picture.
- **Load your springs:** clip on red, blue or yellow springs and the machine slides to match.
- **The hundred:** a giant number counts to 100 as you scroll.
- **Classes:** each colour bar fills to show how long the class is.

| Taller | Springs | The hundred | Phone |
| --- | --- | --- | --- |
| ![An office worker beside a man stretching](docs/taller.jpg) | ![A Pilates machine with springs](docs/springs.jpg) | ![The number 100 over a Pilates class](docs/hundred.jpg) | <img src="docs/phone.jpg" alt="The opening on a phone" width="160"> |

## How it works

- Plain HTML and CSS, with no build step. The breathing, springs and scroll effects use no JavaScript.
- The letters are one variable font, Anybody, with its width animated.
- Scroll effects use CSS scroll timelines. Browsers without them show the finished page.
- The booking form is a demo and sends nothing.
- Checked from 320 to 1920 pixels wide, with no problems found by axe.
- Motion switches off for people who ask for less of it.

## Run it

Open `index.html` in a browser. To put it online, deploy the folder as it is, with no framework or build command.

## Credits

Photos from [Pexels](https://www.pexels.com), some with their backgrounds removed. The people shown are models, not members. Fonts: Anybody and Hanken Grotesk, both under the SIL Open Font License. Elbow Room is not a real studio, and nothing here is medical advice.
