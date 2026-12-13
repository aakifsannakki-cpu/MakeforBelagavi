# Interactive 3D Textile Wastewater Treatment Plant

A browser-based Three.js model intended for demonstration and GitHub Pages.

## Included process line

1. Wastewater collection
2. Preliminary screening
3. Equalization tank
4. Electrocoagulation (visible sacrificial Fe / Al plate pack)
5. Flocculation
6. Settling / clarification
7. Pressure media filtration (gravel, sand and carbon layers shown)
8. Treated-water collection

The model includes moving coloured flow particles in the connecting pipes, rising bubbles in the EC reactor, rotating mixers, settling flocs, stage labels, process notes, and a manual 360-degree camera.

## Open locally

The page loads Three.js as ES modules from jsDelivr, so an internet connection is required.

Recommended: run a local web server from this folder rather than opening the HTML as a `file://` URL.

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish using GitHub Pages

1. Create a GitHub repository (for example, `textile-wastewater-3d`).
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site; open the Pages URL shown in Settings → Pages.

No build step is required. Keep the internet connection on because Three.js is loaded from jsDelivr.

## Controls

- Left mouse drag: rotate the camera around the whole plant.
- Mouse wheel / trackpad scroll: zoom.
- Right mouse drag: pan.
- Touch drag: rotate; pinch: zoom.
- **Reset view** restores the overview.
- **Pause flow** pauses / resumes process animation.
- **Labels** hides / shows the in-scene stage labels.
- Select a stage card at the bottom to update the explanation panel.

Auto-rotation is intentionally disabled: the model only rotates when the viewer interacts.

## Technical note

This is an illustrative process visualization, not a validated engineering design. The apparent colour change is illustrative. Actual treatment performance must be confirmed using representative wastewater tests and operating trials. Electrocoagulation does not substantially remove dissolved salts such as sodium chloride and sodium sulphate.
