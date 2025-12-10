# Shadow Gestures - Webcam Hand Gesture Project

A webcam-based interactive experience that detects hand gestures to reveal shadow animals.

## How It Works

1. **Start Screen (Spotlight 1A)**: You'll see a glowing spotlight on a black background
2. **Click the lightbulb** in the top right corner to see the gesture icons
3. **Make hand gestures** in front of your webcam to reveal different animals:
   - **Rabbit**: Peace sign (index + middle fingers up)
   - **Elephant**: Thumbs up (thumb extended, other fingers closed)
   - **Butterfly**: Open palm (all fingers extended)
   - **Dog**: Pointing finger (index finger only)
4. **Hold the gesture** for 2 seconds to see the animation (currently only rabbit has animation)

## Gestures Guide

- **Rabbit (Peace Sign)**: ✌️ Index and middle fingers extended
- **Elephant (Thumbs Up)**: 👍 Thumb extended, fist closed
- **Butterfly (Open Palm)**: ✋ All fingers extended
- **Dog (Pointing)**: ☝️ Index finger only extended

## Setup Instructions

1. Place all three files in the same directory:
   - `index.html`
   - `style.css`
   - `script.js`

2. Open `index.html` in a modern web browser (Chrome, Firefox, or Edge recommended)

3. **Allow camera access** when prompted

4. Make sure you have good lighting for better gesture detection

## Requirements

- Modern web browser with webcam support
- Camera permissions enabled
- Good lighting for optimal gesture detection
- Internet connection (for MediaPipe Hands CDN)

## Technical Details

- Uses **MediaPipe Hands** for real-time hand tracking
- Gesture detection based on finger landmark positions
- No server required - runs entirely in the browser
- All Figma assets loaded directly from Figma CDN

## Troubleshooting

- **Camera not working**: Check browser permissions and ensure no other app is using the camera
- **Gestures not detected**: Ensure good lighting and hold your hand clearly in front of the camera
- **Images not loading**: Images are hosted on Figma's CDN and expire after 7 days

## For Claude Code

This project is ready for Claude Code. Simply:
1. Place files in your project directory
2. Run a local server if needed (or open directly in browser)
3. Allow camera permissions when prompted

Enjoy your shadow gesture experience! 🌙✨
