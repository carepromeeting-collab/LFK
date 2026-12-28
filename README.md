# Numeric 3D Portrait Studio

A mobile-friendly, static portrait experience with numeric 2.5D depth, touch controls and on-device MediaPipe hand tracking.

## Publish on GitHub Pages

1. Create a repository and upload **all contents** of this folder to its root, including `index.html`, `.nojekyll` and the `gesture-assets` folder.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your branch and **/(root)**, then save.
4. Open the HTTPS address shown in Pages after deployment completes.

Keep the directory structure intact. No build step, API key or backend is required. The bundled model and WebAssembly files are served from the same site.

## Controls

- Drag the portrait to move its simulated depth view.
- **Dissolve** and **Restore** scatter and reassemble numeric digits.
- **Camera on** enables hand tracking after browser permission is granted.
- Fist dissolves, thumbs up restores, an open palm moves the view, pointing sweeps digits and a victory sign creates a burst.
- **Portrait 3D** switches to the enhanced photo view. **Numeric 3D** is the default.

Camera access requires HTTPS or localhost and a supported browser. Frames are processed locally in the browser. A phone cannot use the computer's 127.0.0.1 address. WebGL is used for depth rendering, with a 2D fallback when unavailable.

The portrait uses simulated depth from a single photograph. The MediaPipe runtime license is in `gesture-assets/LICENSE.txt`.
