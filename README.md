# Memory Card Game 🃏

A lightweight, progressively challenging memory matching game built with pure HTML, CSS, and JavaScript. Deployable as a single file!

[![Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://your-username.github.io/memory-game/) 
![Size](https://img.shields.io/github/size/your-username/repo/index.html?label=File%20Size)
![License](https://img.shields.io/badge/License-MIT-blue)

<div align="center">
  <img src="https://i.imgur.com/JKQ4WzD.gif" width="300" alt="Game Demo">
</div>

## Features ✨

- **Progressive Difficulty**: Starts at 2x2, advances to 6x6
- **Mobile-Friendly**: Responsive design with touch support
- **No Dependencies**: Pure vanilla JS (under 25KB)
- **Accessible**: ARIA labels and keyboard-navigable
- **Modern UI**: Clean animations and minimal design

## How to Play 🎮

1. Click cards to flip them
2. Find matching pairs
3. Complete a level to unlock the next
4. Reach the final 6x6 grid to win!

## Deploy Instantly 🚀

1. Copy the `index.html` file
2. Upload to GitHub Pages/Vercel/Netlify
3. Play immediately!


## Customization 🛠️

Edit these variables in the CSS to reskin:
```css
:root {
  --primary: #3498db; /* Card color */
  --secondary: #2980b9; /* Flipped card */
  --success: #27ae60; /* Matched pairs */
}
