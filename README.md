# Au fil des projets — Maier Jonathan

**[Embarquer dans le portfolio](https://john7440.github.io/portfolio-showcase/)** · [English version](https://john7440.github.io/portfolio-showcase/en/) · [Comment ça marche](https://github.com/john7440/portfolio-showcase/wiki) · [Crédits](CREDITS.md)

Un portfolio interactif à bord d’un train à vapeur, de nuit, à travers une vallée alpine enneigée. Le train s’arrête à une gare par projet : faites défiler la page, partez pour la promenade automatique ou choisissez directement une escale.

![Le train à vapeur sur le viaduc enneigé, devant le village et la forêt](images/readme-viaduct.webp)

## Les escales

- **Distopia** — une application web pour gérer un réseau de cinémas, de la programmation à la réservation des places
- **Tartiflette Express** — un jeu d’arcade alpin, jouable sur ordinateur et sur mobile · [jouer](https://john7440.github.io/tartiflette-express-pages/)
- **Carnet de rando** — un planificateur de randonnées dans les Alpes, propulsé par Claude · [application](https://carnet-de-rando.carnet-de-rando.workers.dev/) · [vitrine](https://github.com/john7440/carnet-de-rando)
- **Refuge LMS** — une plateforme de formation, de suivi des apprentissages et de portfolio · [vitrine](https://github.com/john7440/refuge-lms-showcase)

## Le voyage

- **Partir en voyage**, dans la fenêtre d’embarquement qui s’affiche une fois la scène chargée, lance la promenade et le son
- **Défiler** fait avancer ou reculer le train le long de la voie
- **▷** lance une promenade automatique, qui ralentit à chaque gare
- **Le panneau d’itinéraire** emmène le train directement à l’escale choisie
- **Découvrir ce projet** ouvre la fiche illustrée du projet en gare
- **Le bouton du son** active les bruits du train et la musique. **◎** réduit les mouvements
- **FR / EN** passe d’une langue à l’autre. À la première visite, le site s’affiche en anglais si le navigateur n’est pas en français

## Sous le capot

Le site est réalisé avec **Astro**, **React**, **three.js** (via React Three Fiber) et **GSAP**. Le paysage, le train, les quatre gares et les quelque 2 000 sapins sont entièrement générés en code, sans modèle 3D téléchargé, et le son du train est synthétisé dans le navigateur. Le rendu s’adapte à l’appareil : 60 images par seconde au plus sur ordinateur, 30 images par seconde régulières sur téléphone et tablette. Un ordinateur modeste passe automatiquement en mode léger, avec des ombres simplifiées, et le site s’en souvient à la visite suivante.

Le [wiki](https://github.com/john7440/portfolio-showcase/wiki) explique en détail les technologies, le fonctionnement du voyage, la scène 3D, les performances, le son, l’accessibilité et les deux langues.

Ce dépôt contient la **version compilée** du site, en français à la racine et en anglais dans `en/`, publiée telle quelle sur GitHub Pages.

Créé par Maier Jonathan · [GitHub](https://github.com/john7440)
