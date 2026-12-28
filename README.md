# Dust Particle

Turn an image into an animated field of dust and digits. Dust Particle is a lightweight, browser-based creative tool for making personalized particle-art visuals.

## Features

- **Image-to-particle animation:** watch an uploaded picture assemble from drifting dust.
- **Four visual styles:** warm, original colors, Matrix green, and black and white.
- **Particle text modes:** numbers, “I love you,” or a custom repeating message.
- **Personalized captions:** add multiline text, choose a font, position, size, and color, and insert emoji.
- **Motion and framing controls:** replay, adjust animation speed and detail, rotate, zoom, and choose original, 16:9, 9:16, or square framing.
- **Interactive water effect:** ripple the image with pointer, touch, or hover.
- **Export:** save a high-resolution PNG or record a video where supported.

## Use it

Open the live page:

**https://blackcloudpi.github.io/Dust-Particle/**

1. Select **Choose picture** and pick an image.
2. Choose a color style and particle mode.
3. Adjust detail, speed, framing, and zoom.
4. Add an optional caption and customize its appearance.
5. Use **Replay**, **Save picture**, or **Save video**.

You can also drag and drop an image onto the preview area.

## Run locally

No build step or package installation is required. Download or clone this repository and open `index.html` in a modern browser. An internet connection is needed to load the optional Google Fonts; the app itself is otherwise self-contained.

## Privacy

The image is loaded and processed in the browser. The app does not contain an image-upload endpoint or a server-side image-processing service. Your selected image is not sent to this GitHub repository by the app.

## Browser notes

Use a current version of Chrome, Edge, Firefox, or Safari. Video export depends on browser support for `MediaRecorder` and canvas capture; if it is unavailable, use your device's screen recorder.

## Deployment

This repository is configured to publish the static site with GitHub Pages using the workflow in `.github/workflows/pages.yml`. The published URL is:

https://blackcloudpi.github.io/Dust-Particle/

## License

No open-source license has been added yet. Unless a license is added, the source remains subject to its copyright owner's rights.
