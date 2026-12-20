# Becoming

A vision board you can act on. Choose what matters, collect images and words, design a board, then track the steps that get you there.

Becoming is a static web app in plain HTML, CSS and JavaScript. It has no build step, no dependencies, no account and no server. Everything you add stays in your own browser.

![The board editor](docs/design.png)

## The five steps

1. **Discover**: name your vision, pick a time frame and choose the areas of life to focus on, including your own.
2. **Goals**: add goals under each area, with priorities and target dates.
3. **Inspiration**: upload, drop or paste images; add affirmations, quotes and words; link them to goals.
4. **Design**: start from one of six templates, then drag, resize, rotate, restyle and layer anything on the board. Undo and redo included.
5. **Action**: break goals into milestones and watch progress build.

You can keep several boards, download any of them as PNG or PDF, and back everything up to a file.

| Discover | Action |
| --- | --- |
| ![Discover](docs/discover.png) | ![Action](docs/action.png) |

## Run it

Open `index.html` in a browser. For local development, a small server behaves most like the real site:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy it

**GitHub Pages**

1. Push this folder to a GitHub repository, with `index.html` at the top level.
2. In the repository, open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

The site address appears on the same page after a minute or two.

**Render**

Create a new **Blueprint** from the repository. The included `render.yaml` sets up the static site. To do it by hand, create a **Static Site** with an empty build command and `.` as the publish directory.

## How it is put together

| File | What it does |
| --- | --- |
| `js/store.js` | Data model, autosave to localStorage, image compression, backup and restore |
| `js/render.js` | Draws a board onto a canvas; holds palettes, fonts, frames and backgrounds |
| `js/templates.js` | Turns goals, images and words into a layout for any board shape |
| `js/export.js` | PNG and PDF downloads, including a small PDF writer |
| `js/ui.js` | Shared pieces: toasts, dialogs, event delegation, the moon |
| `js/steps.js` | Discover, Goals, Inspiration and Action |
| `js/editor.js` | The drag-and-drop editor |
| `js/app.js` | Navigation, boards and start-up |

Three ideas explain most of the code:

- **One renderer.** The editor, template thumbnails, preview, PNG and PDF all call `drawBoard()`, so the export always matches the screen. The editor places invisible, focusable elements over the canvas to handle mouse, touch and keyboard.
- **The board refers to content, it does not copy it.** A canvas element stores "goal 123", not its text. Rename a goal in step 2 and the board updates; edit it on the board and the goal updates.
- **Images are stored apart from everything else.** Each has its own localStorage key, so autosaving a sentence never rewrites your photos.

### Add a template

Write a layout function in `js/templates.js` that returns a list of elements, then register it in `B.TEMPLATES` with a palette, font pair and background. It appears in the editor automatically.

## Good to know

- Boards live in one browser on one device. Clearing browsing data deletes them, so use **My boards**, then **Back up all**.
- Browsers allow about 5 MB of localStorage per site. Photos are shrunk to 1000 px before saving, which usually leaves room for a few dozen. Becoming tells you when space runs out.
- On the board editor, arrow keys move the selected element (hold Shift for bigger steps), Delete removes it, Ctrl/Cmd+Z undoes and Ctrl/Cmd+D duplicates.
- HEIC photos only open in browsers that support them, such as Safari. Save them as JPG elsewhere.

## Licence

Code: [MIT](LICENSE). Fonts: SIL Open Font License, see [assets/fonts/LICENSES.md](assets/fonts/LICENSES.md).
