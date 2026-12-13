# Orb Drift (Sketch)

A hand-drawn, 3D arcade game that runs entirely in your browser. Glide across a sketched mountain island, collect orbs before time runs out, and chain pickups into big combos. Reach the final level and face the **Jupiter Villain**.

## Preview

<p align="center">
  <img src="game.gif" alt="Orb Drift gameplay preview" width="720">
</p>

## Different interfaces (other branches)

This repo keeps several versions of the game's interface on separate **version control branches**, each with its own look and layout (HUD, menus and styling). The `main` branch holds the default version. To try another one:

```bash
git branch -a                 # list all available branches
git checkout <branch-name>    # switch to the interface you want
```

Or use the branch dropdown at the top of this page on GitHub to browse them.

## Features

- **Orb collecting:** grab orbs before the timer ends.
- **Combo system:** chain pickups within 3 seconds to build up to a **5x** multiplier.
- **5 levels:** a final boss fight with a health bar on Level 5.
- **Jump and shoot:** the shoot ability unlocks at Level 5.
- **Sketchbook art style:** paper textures, ink outlines and hand-drawn UI.
- **Desktop and mobile:** keyboard and mouse, or touch controls with a drag-to-steer ring, a Jump button and a Shoot button.
- **Zero build step:** one HTML file with no dependencies to install.

## Play

Open `sketch_c_f.html` in any modern browser once you download/clone the repo. If you saved the file under another name, open that file instead.

Three.js and the fonts are loaded from CDNs, so you need an internet connection the first time you play.

<!To serve it locally: 

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000`. -->

## Controls

| Action | Keyboard | Mouse | Touch |
| --- | --- | --- | --- |
| Move | `W` `A` `S` `D` or Arrow keys | n/a | Drag to steer |
| Jump | `Space` | n/a | Jump button |
| Shoot (Level 5) | `F` or `Enter` | Left click | Shoot button |

## Tech

- [Three.js](https://threejs.org/) r146 for 3D rendering
- Vanilla JavaScript, HTML and CSS in a single file
- Google Fonts: Architects Daughter and Patrick Hand

## Project structure

```
.
├── sketch_c_F.html   # the whole game (markup, styles and logic)
├── game.gif     # gameplay preview (shown at the top of this README)
└── README.md
```

## Customizing

Gameplay and visual values (such as pixel scale, island size and colors) live in the `SETTINGS` object near the top of the main script. Change them and refresh the page.

## Browser support

Any modern browser with WebGL support (Chrome, Edge, Firefox, Safari), on desktop or mobile.

## License

Add a license of your choice, for example MIT, by creating a `LICENSE` file.


The initial prompts for this game were provided during the ai baithak: https://ai-baithak.com/prompts#part-1 here
