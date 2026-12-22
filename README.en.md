# 無限回廊3D ｜ Infinite Corridor 3D

[日本語](README.md)

A 3D web app for viewing and flying through an endless space of Japanese-style architecture, stretching in every direction, right in your browser.
It runs from a single HTML file (about 14.5 MB) and loads no external files or network resources.

- **Demo**: https://analyst-mm-2749261.github.io/Infinity-Corrider-3D-App/
- **Video**: https://youtu.be/m0Ky8Rm8EIM
- **Technical write-up (Zenn, Japanese)**: https://zenn.dev/hajimeteradio3/articles/1506ff27f6a11a
- **Development series on the fourth model (Zenn, Japanese)**:
  - https://zenn.dev/hajimeteradio3/articles/6651822b1d42a4
- **Introducing（note, Japanese）**：https://note.com/hajimeteradio3/n/na8684f3d50b5
- [YOUTRUST](https://youtrust.jp/users/hiromichi50074684ds)
- [Wantedly](https://www.wantedly.com/id/uzjpctkmwgofnvyq)

## Four models

| Model | Description |
|---|---|
| Whole building (建物全体) | View a Japanese-style building from outside. Switch between five viewpoints, or start an automatic walk-through of its interior (自動巡回). |
| Atrium (吹き抜け) | Tour a huge atrium automatically along prepared flight routes. |
| Infinite space (無限空間) | Fly through an endless, procedurally arranged space, on autopilot or in free flight. Shown at startup. |
| Ripple Corridor (波紋回廊) | Fly through the endless space while shockwaves burst from points in midair and break the surrounding buildings. Supports autopilot and free flight. |

> **About the light effects**: Ripple Corridor contains bright lights in quick succession, such as lightning and shockwave trails. Please take care if you are sensitive to flashing lights. Setting "衝撃波の発生確率" (shockwave probability) to 0% turns these effects off.

## Requirements

- A browser with WebGL 2 support (recent Chrome, Edge, Firefox, or Safari)
- Works on desktop and on smartphones in portrait orientation
- Uses `DecompressionStream` to unpack its data, so older browsers are not supported

## Controls

**Whole building / Atrium**

- Drag: rotate the view
- Right-drag: pan
- Mouse wheel: zoom in and out

**Free flight in Infinite space / Ripple Corridor (desktop)**

- Drag: look around
- W A S D: fly
- E: up / Q: down
- Shift: speed up

**Free flight in Infinite space / Ripple Corridor (smartphone)**

- Stick at the lower left: move
- Drag the screen: look around
- ↑ / ↓ buttons: up / down

## Ripple Corridor settings

Four settings appear when you select Ripple Corridor. They can only be changed before a flight starts.

| Setting | Range | Default | Description |
|---|---|---|---|
| Shockwave probability (衝撃波の発生確率) | 0–100% | 50% | Chance of a shockwave when you enter a new section |
| Trail thickness (軌跡の太さ) | 25–300% | 100% | Thickness of the shockwave trails |
| Lightning spread (稲光の広がり) | 25–300% | 100% | How far the lightning spreads on impact |
| Fragment glow (破片の発光強度) | 0–300% | 100% | Brightness of the light along the edges of flying fragments |

## How to use

- **In the browser**: open the demo URL above.
- **Locally**: download `index.html` and open it in your browser. No server is required.

## About the production

This app was made with AI (OpenAI Codex). Codex created the 3D model in Blender, converted it into the app's data format, and wrote all of the app's code.

## License

Everything in this repository, including the app's program and the 3D data embedded in `index.html`, is released under the [MIT License](LICENSE). The same text is also included as a comment at the top of `index.html`.

three.js r174 (including OrbitControls), which is bundled in `index.html`, is copyrighted by the three.js authors and remains under its own MIT License. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full text.
