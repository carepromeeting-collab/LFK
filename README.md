# Numeric 3D Portrait Studio

Static, mobile-friendly color numeric portrait with a perspective 3D relief mesh, touch controls and local hand tracking.

## Publish on GitHub Pages

1. Extract this ZIP. Upload **all contents** to the root of your repository, including `index.html`, `.nojekyll` and the entire `gesture-assets` folder.
2. Open **Settings → Pages**. Select **Deploy from a branch**, your branch and **/(root)**, then save.
3. Open the **published HTTPS URL** shown in Pages on your phone. It usually looks like `https://username.github.io/repository/`.

The repository file preview at github.com cannot run this website. No build step, API key or external model service is required.

## Camera on a phone

- Open the published Pages URL directly in Chrome or Safari.
- Tap **Camera on** and grant camera permission.
- If permission was denied, allow Camera in the browser's site settings and try again. Close other camera apps if the camera is busy.
- Camera frames are processed locally on the device. The model and WebAssembly files must remain in `gesture-assets`.

## Controls

- Move your hand left or right to turn the portrait. An open palm works well.
- Pinch thumb and index finger with the other fingers extended to zoom.
- Fist dissolves, thumbs up restores, pointing turns and bursts, and a victory sign creates a burst.
- Drag the portrait or use **Turn left**, **Center** and **Turn right** without a camera.

The 3D surface is a perspective relief reconstructed from one photo. It supports turning within a limited range. Unseen sides and a full 360-degree model require additional views or a 3D scan. A compatibility renderer is used if WebGL is unavailable.

MediaPipe's license is included in `gesture-assets/LICENSE.txt`.
