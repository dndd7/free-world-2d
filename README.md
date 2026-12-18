# Free World 2D

A freeform 2D physics sandbox built with [Matter.js](https://brm.io/matter-js/).
Draw a track, drop in a ball or a box, lock down whatever should stay fixed,
give the ball a spin, and hit Play to watch real rigid-body physics take over.

## Controls

Tools live in the palette on the left; **Play/Stop**, Undo/Redo, Clear, Export,
Import, Grid and Help are in the panel at the top right. On narrow screens both
collapse to icons. Mouse, touch and pen all work.

| Tool | What it does |
| --- | --- |
| **Select** | Click an object to select it; drag to move it |
| **Draw** | Click-drag to freehand a track/line — becomes a chain of thin rigid segments (open path, not filled) |
| **Plank** | Click-drag to lay down a straight plank — quick ramps, shelves and walls |
| **Ball** | Click the canvas to place a ball |
| **Box** | Click the canvas to place a box |
| **Triangle** | Click the canvas to place a right-angled wedge (rotate it from the bottom bar) |
| **Goal** | Click the canvas to place a goal zone; it lights up when anything free-moving (not locked) touches it during Play, and resets on Stop |
| **Wheel** | Click the canvas to place a wheel. Select it to switch its **Motor** on, which makes the drive keys turn it |
| **Pin** | Click one object, then another. The first is fixed to the second at a point (at its centre for a wheel or ball) but can still turn about it, which is what keeps a wheel on a car. Pinned objects move and rotate together while you edit, and a pin can be selected and deleted |
| **Car** | Places a ready-made car: a body with a motor-driven wheel pinned at each end |
| **Bottom bar** | Appears when an object is selected: pick its **Surface**, **Lock**/Unlock it, rotate it in 15° steps, or delete it (the Delete key works too) |
| **Right-click** | Toggle lock on the object under the cursor (locked objects show a padlock while editing and stay fixed during simulation). On a touch screen use the Lock button in the bottom bar |
| **Undo / Redo** | Step back and forward through your edits (Ctrl+Z, Ctrl+Y or Ctrl+Shift+Z; Cmd on a Mac). History lasts for the current visit |
| **Examples** | A gallery of ready-made designs with a preview of each: **First slide**, **Zig-zag**, **Ice run**, **Bounce pad**, **Funnel**, **Knock-down**, **Roller coaster** and **Peg board**. Pick one and press Play to watch it work, then change something (each card suggests what to try). Loading is a single Undo step, and you're asked before it replaces what's on the canvas. Designs are about 500px wide, so on a phone part of one may be off-screen. The designs live in [`examples/`](examples/) as ordinary scene files, so you can also **Import** any of them directly, and adding a file there adds a card (see [`examples/README.md`](examples/README.md)) |
| **Demo** | An automatic walkthrough (about 40 seconds): a cursor builds a slide, locks it, drops a ball, spins it, adds a goal and presses Play, with captions at every step. Esc or Skip stops it. Your own scene is set aside and put back afterwards, or you can **Keep this scene** (Undo brings yours back). New visitors with an empty canvas are offered it once |
| **Grid** | Show or hide a background grid (40px squares, brighter every 200px) as a guide for lining things up; the setting is remembered |
| **? Help** | Opens a panel describing what each button does |
| Drag a selected ball's blue handle | Set its initial spin direction/speed |
| **Play / Stop** | Play captures the current layout, applies each ball's spin, and runs the simulation; Stop restores everything back to how you left it |
| **Clear** | Remove everything from the canvas |
| **Export** | Download the current scene as `free-world-2d-scene.json` (shapes, positions, locks, ball spin) |
| **Import** | Load a previously exported scene file, replacing whatever is on the canvas |

Everything is paused (no gravity/motion) while editing — objects only start
moving once you press Play.

### Autosave

Your scene is saved in the browser after every change and restored when you reopen
the page. It is stored per browser and per device (`localStorage`), so clearing site
data removes it and another device starts empty — use **Export**/**Import** to keep a
copy or move a scene. Nothing is sent to a server.

### Driving

Press **Play** with a motor-driven wheel on the canvas, then hold **→** or **D** to
drive forward and **←** or **A** to reverse. Letting go holds the wheels. On a touch
screen, large floating arrows appear at the bottom corners instead. The view follows
the car as it goes, and returns to the editing view when you press Stop.

How it is built: a wheel is a circle pinned to the car body at its axle. The pin keeps it
exactly on the axle (it stays within a hundredth of a pixel, even on a 45° hill) while
leaving it free to spin. The motor pushes each driven wheel toward a target speed, but
never harder than a torque limit, so a steep hill can stall a weak car instead of the
wheel simply forcing its way up. Parts pinned together don't collide with each other.
Pins are saved in Export and Import, autosave and Undo. The **Hill climb** example is a
car on a road with a hill.

### Surfaces

Every object except a goal zone has a surface material, set from the bottom bar:

| Surface | Effect |
| --- | --- |
| Normal | Default friction and bounce for that shape |
| Ice | Frictionless — anything touching it slides |
| Rubber | Very bouncy |
| Sticky | Grips hard, braking sliding things quickly |

A material works whether the object is locked or free, and applies to contacts
with any other object (Ice beats Sticky; the bouncier surface of a pair always wins).

## Development

```bash
npm install
npm run dev      # start the dev server
npm run build    # type-check and produce a production build in dist/
npm test         # run the unit tests (scene model, physics rules, demo layout, example gallery, undo history, storage)
```

This is a static site — `npm run build` output can be hosted anywhere. A
GitHub Actions workflow (`.github/workflows/deploy.yml`) is included to
auto-deploy `dist/` to GitHub Pages on every push to `master` (running the tests
first, so a failing test blocks the deploy); enable Pages for the repo
(Settings → Pages → Source: GitHub Actions) to use it.

## Contributing

Bug reports, ideas and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
for how to run the project, how the code is laid out, and what to check before opening a
pull request.

## Security

To report a vulnerability, please follow [SECURITY.md](SECURITY.md) rather than opening a
public issue. The checks that run on this repo:

- **Dependency audit** — `npm audit --audit-level=high` runs on every push, on pull
  requests and weekly (`.github/workflows/security.yml`); run it locally with `npm audit`.
- **Code scanning** — CodeQL analyses the TypeScript on the same schedule.
- **Dependency updates** — Dependabot opens weekly pull requests for npm packages and
  GitHub Actions (`.github/dependabot.yml`), and GitHub's secret scanning and push
  protection are enabled for the repo.
- **Pinned actions** — every GitHub Action in the workflows is pinned to an exact
  commit (with its version in a comment), so a moved or compromised tag can't change
  what runs. Dependabot keeps the pins current through its weekly pull requests.
- The app is fully client-side: it makes no network requests and keeps its data in
  the browser. Imported scene files are validated before use.

## License

MIT — see [LICENSE](LICENSE).
