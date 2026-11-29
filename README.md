# Living ASCII Portrait

A dependency-free, mobile-first ASCII portrait experience for GitHub Pages.

## Files

- `index.html` — Studio: photo picker, drag-and-drop, cell-size, invert, replay, eye calibration and hideable controls.
- `view-only.html` — clean fullscreen presentation. The visitor taps **Enter with sound** once; the interface then disappears.
- `music.b64` — soundtrack extracted from the reference video you supplied. The page decodes it locally and loops it during the experience.
- `photo.jpg` — optional high-resolution portrait. If absent, a built-in demo face is drawn.

## Add your portrait

Upload a high-resolution, front-facing `photo.jpg` into the repository root, alongside the HTML files. Open Studio, tap **Set eye positions**, then tap the centre of the left eye and the right eye. Those coordinates are saved in the browser and reused by the view-only page on that same device/browser.

For the clearest eyes, use a well-lit, sharp photo with both eyes visible and the face large in frame.

## GitHub Pages

In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`.

- Studio: https://prbcodex.github.io/-ASCII/
- View-only: https://prbcodex.github.io/-ASCII/view-only.html

No external libraries, fonts, APIs or build step are required. Music starts after a tap because mobile browsers block audible autoplay without a user gesture. Reduced-motion preferences are respected.
