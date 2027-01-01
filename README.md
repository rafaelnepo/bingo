# Bingo

A touch-only bingo caller for an iPad connected to a projector. It uses 75 numbers, matching standard B-I-N-G-O cards. The interface is in Brazilian Portuguese.

**Play: https://rafaelnepo.github.io/bingo/**

## Set up the iPad

1. Open the link in Safari, then tap Share → Add to Home Screen.
2. Open Bingo from the Home Screen. It runs full screen, and works without Wi-Fi after the first launch.
3. Hold the iPad in landscape and connect the projector.

## Play

The app opens on a start screen with the Yuba logo. Touch anywhere to begin.

Draw numbers with your own machine or cage. The app shows them; it doesn't pick them.

- Tap each number on the board as it comes out. It opens full screen with the previous six numbers underneath and stays marked on the board. Tap anywhere to go back to the board.
- When someone wins, tap **BINGO!** for the confetti. Tap anywhere to go back.
- To fix a mistake, tap the back arrow, or tap any marked number on the board.
- The menu button (three lines) has new game, six themes, and switches for button sounds, the bingo music and a 16:9 screen format (fits everything into a 16:9 frame with black bars above and below, so a projector zoomed to fill its screen cuts nothing off). Daltônico and Alto contraste use a colour-blind-safe palette.
- The game is saved as you go, so closing the app doesn't lose it.

## Code

Everything is in `index.html`, with no build step. `sw.js` handles offline use; change its cache version with each release. All sounds are synthesised with Web Audio, so there are no audio files. The font is Atkinson Hyperlegible Next, from Google Fonts. Pushing to `main` publishes the site through GitHub Pages.
