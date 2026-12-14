# 無限回廊3D ｜ Infinite Corridor 3D

[日本語](README.md)

A 3D web app for viewing and flying through an endless space of Japanese-style architecture, stretching in every direction, right in your browser.
It runs from a single HTML file (about 13.7 MB) and loads no external files or network resources.

- **Demo**: https://analyst-mm-2749261.github.io/<REPO_NAME>/
- **Video**: https://youtu.be/xE0PnzXJgpQ
- **Technical write-up (Zenn, Japanese)**: https://zenn.dev/hajimeteradio3/articles/1506ff27f6a11a

## Three models

| Model | Description |
|---|---|
| Whole building (建物全体) | View a Japanese-style building from outside. Switch between five viewpoints, or start an automatic walk-through of its interior (自動巡回). |
| Atrium (吹き抜け) | Tour a huge atrium automatically along prepared flight routes. |
| Infinite space (無限空間) | Fly through an endless, procedurally arranged space, on autopilot or in free flight. Shown at startup. |

## Requirements

- A browser with WebGL 2 support (recent Chrome, Edge, Firefox, or Safari)
- Works on desktop and on smartphones in portrait orientation
- Uses `DecompressionStream` to unpack its data, so older browsers are not supported

## Controls

**Whole building / Atrium**

- Drag: rotate the view
- Right-drag: pan
- Mouse wheel: zoom in and out

**Free flight in the infinite space (desktop)**

- Drag: look around
- W A S D: fly
- E: up / Q: down
- Shift: speed up

**Free flight in the infinite space (smartphone)**

- Stick at the lower left: move
- Drag the screen: look around
- ↑ / ↓ buttons: up / down

## How to use

- **In the browser**: open the demo URL above.
- **Locally**: download `index.html` and open it in your browser. No server is required.

## Publishing with GitHub Pages

1. Open **Settings** → **Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a few minutes, the app is available at `https://analyst-mm-2749261.github.io/<REPO_NAME>/`.

## About the production

This app was made with AI (OpenAI Codex). Codex created the 3D model in Blender, converted it into the app's data format, and wrote all of the app's code.

## License

Everything in this repository, including the app's program and the 3D data embedded in `index.html`, is released under the [MIT License](LICENSE). The same text is also included as a comment at the top of `index.html`.

three.js r174 (including OrbitControls), which is bundled in `index.html`, is copyrighted by the three.js authors and remains under its own MIT License. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full text.
