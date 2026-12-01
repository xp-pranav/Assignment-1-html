# PS4 - Bouncing Sphere Animation

## Overview
A pure CSS keyframe animation demonstrating two opposing bouncing spheres on a full-viewport stage.

## Features
- Full-screen yellow stage (`#F5D042`) centered with Flexbox.
- Two circular spheres (`145px × 145px` on desktop, `100px × 100px` on screens `<= 600px`) with drop shadows:
  - **Sphere One** (`#02343f`): Animates downward (`0` to `420px`) via `@keyframes firstBounce`.
  - **Sphere Two** (`#331b3f`): Animates upward (`420px` to `0`) via `@keyframes secondBounce`.
- Both animations run for `2.5s` with `ease-in-out`, `infinite`, and `alternate` direction.
- Includes `@media (prefers-reduced-motion: reduce)` support to disable animations for accessibility.

## File Structure
```text
ps4/
├── index.html                  # Animation stage and two sphere elements
├── style.css                   # Keyframes, responsive breakpoints, and reduced-motion support
├── bouncing-sphere-output.mov  # Screen recording of the animation output
└── README.md                   # Problem statement documentation
```

## How to Run
Open `index.html` directly in any web browser.

## Output
- Screen recording: [bouncing-sphere-output.mov](./bouncing-sphere-output.mov)
