# The Round Table: Benjamin Madan's portfolio

My personal portfolio, live at **[bmadann.github.io](https://bmadann.github.io)**.

The home page is a 3D castle hall in the spirit of the Knights of the Round Table. An ornate wooden table, with my name set into it in gold, stands before a roaring fireplace beneath a gilded GitHub crest (click it to visit my GitHub), watched over by four suits of armour, with moonlight falling through a window and royal banners on the walls. Nine magical swords are planted in the table, each tied to an element (wind, fire, water, wood, earth, space, machinery, glass and time). You can walk the camera around the hall, zoom in on anything, and choose a sword to follow it to a different part of the site:

- **Resume** and **LinkedIn**
- **Projects:** one page for each of my GitHub projects, with an explanation of what it does and its source code
- **Class Work:** coursework from my classes, with each piece of code explained section by section

The site is plain HTML, CSS and JavaScript. The hall is rendered with [three.js](https://threejs.org), and every model, texture and effect in it is generated in code.

## Mario Kart out the window

If you look out the hall's window now, there's a whole race going on outside. Down in the moonlit valley is a mini version of Moo Moo Meadows with five karts doing laps, and if you click one of them it takes you to **Evolving the Perfect Lap**, my Mario Kart project. The idea behind it is that I pitted four evolutionary algorithms (a GA, an Evolution Strategy, CMA-ES and Differential Evolution) against each other to see which one could evolve the fastest lap, drifts and mushroom shortcuts included. The project page has the race replay, charts of how each algorithm improved, a 3D replay, and a rundown of how everything works.

The karts outside aren't just driving random loops, either. Four of them are driving the actual laps each algorithm came up with, and the grey one is the "just follow the middle of the road" bot they all beat. All the project's code and results live in [`MarioKart/`](MarioKart). If you rerun the experiments, run `node MarioKart/src/export_hall.mjs` afterwards so the karts outside pick up the new laps.
