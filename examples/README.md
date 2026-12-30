# Glitch Run — Scratch Blocks example

This folder contains a Scratch-style Blockly workspace using block types implemented by this repository.

## Visual block viewer

Open the [Glitch Run visual block viewer](https://htmlpreview.github.io/?https://raw.githubusercontent.com/matteogsmith-wq/scratch-blocks/develop/examples/glitch-run-viewer.html) to see and move the blocks in a browser. GitHub's normal file page shows source code, so use this preview link for the visual workspace.

## Workspace

Open [glitch-run-workspace.xml](./glitch-run-workspace.xml). It contains a green-flag event, a forever loop, and four key-press checks that move the sprite in four directions.

## Blocks used

- `event_whenflagclicked`
- `control_forever`
- `control_if`
- `sensing_keypressed`
- `motion_changexby`
- `motion_changeyby`
- `math_number`

This is a block-workspace example for the Scratch Blocks codebase, not a standalone Scratch `.sb3` project. The workspace is intended as a small starting point for building the Glitch Run game.
