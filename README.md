# Canvas Studio

A touch-first, installable drawing studio for Android browsers and desktop.

## Features
- Pressure-aware pointer input where supported by the browser and stylus
- Brush, eraser, line, rectangle, ellipse and eyedropper tools
- Brush size, opacity and brush presets
- Color picker and quick palettes
- Multiple layers with visibility and opacity
- Undo/redo history
- Image import and PNG export
- Installable PWA with basic offline shell caching

## Deploy
This is a static web app. Import the GitHub repository into Vercel; no build command or environment variables are required. Output directory is the repository root.

## Run locally
Open `index.html` through a local static server. Service workers require localhost or HTTPS.

## Notes
This is an early foundation, not a feature-complete Procreate clone. Advanced wet-mix brush simulation, non-destructive masks, adjustment layers, animation, PSD/Procreate export and 3D painting are not implemented yet.