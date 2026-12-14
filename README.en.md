# Au fil des projets — Maier Jonathan

[Français](README.md) · **English**

**[Board the portfolio](https://john7440.github.io/portfolio-showcase/en/)** · [How it works](https://github.com/john7440/portfolio-showcase/wiki/English) · [Credits (in French)](CREDITS.md)

An interactive portfolio aboard a steam train, at night, through a snowy Alpine valley. The train stops at one station per project: scroll the page, set off on the automatic ride or go straight to a stop. *Au fil des projets* means “Along the projects”.

![The steam train on the snowy viaduct, in front of the village and the forest](images/readme-viaduct.webp)

## The stops

- **Distopia** — a web application to run a network of cinemas, from scheduling to seat booking
- **Tartiflette Express** — an Alpine arcade game, playable on a computer or a phone · [play](https://john7440.github.io/tartiflette-express-pages/)
- **Carnet de rando** — a hiking planner for the Alps, powered by Claude · [app](https://carnet-de-rando.carnet-de-rando.workers.dev/) · [showcase](https://github.com/john7440/carnet-de-rando)
- **Refuge LMS** — a platform for training, learning follow-up and portfolios · [showcase](https://github.com/john7440/refuge-lms-showcase)

## The journey

- **Set off**, in the boarding window that appears once the scene has loaded, starts the ride and the sound
- **Scrolling** moves the train forwards or backwards along the line
- **▷** starts an automatic ride, which slows down at each station
- **The route panel** takes the train straight to the chosen stop
- **Discover this project** opens the illustrated project page at the station
- **The sound button** turns on the train sounds and the music. **◎** reduces motion
- **FR / EN** switches language. On a first visit, the site opens in English when the browser is not set to French

## Under the hood

The site is built with **Astro**, **React**, **three.js** (through React Three Fiber) and **GSAP**. The landscape, the train, the four stations and the 2,000 or so fir trees are generated entirely in code, with no 3D model downloaded, and the train sound is synthesised in the browser. Rendering adapts to the device: at most 60 frames per second on a computer, a steady 30 on phones and tablets. A modest computer switches to a light mode on its own, with simpler shadows, and the site remembers it on the next visit.

The [wiki](https://github.com/john7440/portfolio-showcase/wiki/English) explains the technologies, how the journey works, the 3D scene, performance, sound, accessibility and the two languages in detail.

This repository holds the **built version** of the site, French at the root and English in `en/`, published as is on GitHub Pages.

Made by Maier Jonathan · [GitHub](https://github.com/john7440)
