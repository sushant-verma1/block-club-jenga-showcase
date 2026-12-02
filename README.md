# Block Club Jenga

![Block Club Jenga banner with an upright wooden block tower on the game's terracotta table](assets/banner.png)

<p align="center">
  <a href="https://block-club-jenga.embarko.app/"><kbd>&nbsp; Play Now · Block Club Jenga &nbsp;</kbd></a>
</p>

Block Club Jenga is a free browser tower game for one player. This 3D Jenga game starts with 54 wooden blocks across 18 levels. Slide one out, stack it on top, and see how many moves you can finish before the tower falls.

## Gameplay

| Desktop browser | Mobile-width browser preview |
| --- | --- |
| <img src="assets/desktop-gameplay.png" width="610" alt="Desktop game table with a freed wooden block held beside the tower, the stability meter, and the Release block control"> | <img src="assets/mobile-gameplay.png" width="185" alt="Narrow mobile layout with a selected block and the Grab and Poke controls beneath the tower"> |

**Slow-motion collapse replay**

![A replay from the live game shows the wooden tower leaning, toppling to the right, and scattering blocks across the table](assets/tower-collapse.gif)

## How to play Jenga online

1. Choose a block below the highest complete level. You can return a block before choosing another.
2. In **Grab** mode, drag the block along its length. If it feels tight, switch to **Poke**, set the strength, and tap the selected block to nudge it.
3. Use **Manual** lift to carry the freed block yourself, or **Assisted** lift to bring it above the tower automatically. Release it so it settles on the tower. It can rest directly on a block you previously placed.
4. Watch the stability readout as the stack settles. If another block falls, the run ends. Select **Watch replay** to see the collapse at one-third speed.

| Input | Controls |
| --- | --- |
| Mouse or touch | Drag along a block to slide it. Drag the table to orbit, then scroll or pinch to zoom. In Manual lift, drag up or down for height and sideways to carry. Use the top-down view to adjust depth, then select **Release block**. |
| Keyboard | Use `[` and `]` to browse eligible blocks and `Space` to select, poke, or release as appropriate. Hold `Q` or `E` to slide in Grab mode, or tap either key to nudge in Poke mode. Use the arrow keys to orbit or aim, `Shift` + `↑` / `↓` to lift or lower, `Z` / `X` to rotate a held block, and `Esc` to return a selected block. |

The game provides mouse and keyboard controls for desktop and a responsive touch interface for mobile. The captures above show the deployed game in a desktop browser and at an emulated phone width.

## Engineering

This wooden block tower game pairs **Three.js and WebGL** rendering with **Rapier 3D** for realistic physics simulation. **HTML, CSS, and JavaScript** power the browser interface and input controls.

| Challenge | Approach |
| --- | --- |
| Making a tall stack respond believably to contact | Rapier simulates each block as a rigid body with gravity, collision, and friction. Blocks can shift against their neighbors as weight moves, and the tower can lean or fall if it loses support. |
| Making precise moves practical on different inputs | Grab and Poke let players choose between a continuous slide and individual nudges. Manual lift gives control over height, while Assisted lift handles the carry above the tower. An overhead view helps with depth and alignment. |
| Replaying the actual fall | The game records recent block positions and orientations and plays them back at reduced speed. An outline identifies the last block the player touched. |

## Feedback

On GitHub, open **Issues → New issue** and choose **Bug report**, **Physics issue**, **Mobile compatibility**, or **Feature request**. Before opening a new issue, check for an existing report and add any new details there. See the [feedback guide](CONTRIBUTING.md) for what to include and the [changelog](CHANGELOG.md) for verified game updates.

The game’s source code is private. This repository is the public showcase and feedback hub for an independent browser game with no affiliation with the official Jenga brand.
