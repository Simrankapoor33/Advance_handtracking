# Advance Hand Tracking

Advanced Hand Tracking is a browser-based AR experience built around MediaPipe Hands. It uses your webcam to detect one or two hands in real time and renders neon-style visual effects, gesture feedback, and audio responses on top of the camera feed.

## Features

- Real-time hand landmark tracking with MediaPipe Hands
- Neon AR overlay with custom visual effects on a mirrored camera feed
- Pinch gesture detection for shockwave and particle effects
- Open-hand and fist detection with live HUD feedback
- Two-hand interaction effects, including connecting light paths and audio modulation
- Theme switching for different visual styles such as Sorcerer, Time Stone, Rainbow, Cyberpunk, Lava, Ocean, and Galaxy

## How It Works

The experience starts with a full-screen overlay. After camera access is granted and you click **Enter Experience**, the app initializes:

1. The webcam stream is displayed full screen.
2. MediaPipe detects hand landmarks in the video.
3. The canvases draw particles, ripples, hand outlines, and glow effects.
4. The interface updates gesture state, hand count, spread percentage, and FPS.

## Running The Project

This project is a single-page static app, so the main entry point is [index.html](index.html).

Recommended local workflow:

1. Open the folder in VS Code or your file explorer.
2. Serve the folder with a local web server.
3. Open the app in a browser that supports webcam access.
4. Allow camera permissions and click **Enter Experience**.

If you are using VS Code, a simple option is to install a lightweight static server extension or use any local server you already have.

## Controls

- Click **Enter Experience** to start the camera and audio experience.
- Use the theme buttons at the bottom to switch the visual style.
- Bring one hand into view to see the skeleton, fingertip glow, and open-hand or fist feedback.
- Pinch thumb and index finger together to trigger a shockwave and sound effect.
- Show two hands to activate cross-hand lighting and the hum effect.

## Requirements

- A webcam
- A browser with Web Audio and camera permission support
- Internet access for the MediaPipe CDN scripts referenced in [index.html](index.html)

## Project Structure

- [index.html](index.html) - Main app page, styles, and logic
- [readme.md](readme.md) - Project overview and usage notes

## Notes

- The camera feed is mirrored for a more natural hand-tracking view.
- The app is designed for desktop browsers, but it should still work on supported mobile browsers that allow webcam access.
