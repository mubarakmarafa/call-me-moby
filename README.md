# call me moby

hi, i’m moby. i put my portfolio inside a yellow Game Boy Color. there’s a little about me, some work i’m proud of, a talk, an essay and a dog who’d quite like you to throw the ball.

play at [www.callmemoby.design](https://www.callmemoby.design) or [www.callmemoby.dev](https://www.callmemoby.dev). both take you to the same portfolio.

## pick a cartridge

wake the Game Boy, then click a cartridge or drag it into the slot. you can also use the D-pad to choose, A to load and B to eject.

| cartridge | what’s inside |
| --- | --- |
| [moby · `/about`](https://www.callmemoby.design/about) | a little about me and how i got here |
| [Goodnotes Education · `/goodnotes`](https://www.callmemoby.design/goodnotes) | designing Goodnotes Classroom with teachers, from early research to answer clustering and hints |
| [Config · `/config`](https://www.callmemoby.design/config) | my talk with Wendy Liao about designing with AI for the classroom |
| [world-building · `/world-building`](https://www.callmemoby.design/world-building) | a short introduction to [my essay on agentic product design](https://mdesign.substack.com/p/agentic-product-design-is-world-building) |
| [labradoodle · `/labradoodle`](https://www.callmemoby.design/labradoodle) | a game of fetch. tap the floor, drag the ball or press Enter to throw |

prefer a bigger page? tap the reader sticker. the links above open straight into reader mode, where you can switch cartridges on the shelf. to share the Game Boy view, add `?mode=gameboy` to any cartridge link, like [this one](https://www.callmemoby.design/goodnotes?mode=gameboy). Back and Forward remember the view too.

sound starts on. use Select or the sound toggle to mute it. the site follows your system appearance until you choose light or dark in the footer, and respects reduced motion. you’ll find [my CV (PDF)](public/cv/mubarak-marafa-cv.pdf) in the footer too.

## run it locally

with Node.js 22.12+ and npm, run these from the repo root.

```sh
npm ci
npm run dev -- --port 4317 --strictPort
```

open [127.0.0.1:4317](http://127.0.0.1:4317). both dev and preview bind to loopback so only this machine can reach them. keep the dev server off the network and out of tunnels. it serves source files and development tools.

| command | what it does |
| --- | --- |
| `node --test` | run the full suite with Node’s built-in test runner |
| `npm run build` | build the production site in `dist/` |
| `npm run preview` | serve that build locally at the URL Vite prints |

## inside the Game Boy

- Vite serves and bundles the HTML, CSS and JavaScript. [src/main.js](src/main.js) ties the Three.js scene, console controls and GSAP animations together.
- [src/lcd/](src/lcd/) uses [modern-screenshot](https://github.com/qq15725/modern-screenshot) to capture HTML for the LCD shaders. scrolling reuses the texture while the underlying page handles links and scrolling. [DialKit](https://github.com/joshpuckett/dialkit) exposes the screen settings in development.
- [src/reader.js](src/reader.js) builds the reader and cartridge shelf. [src/routes.js](src/routes.js) maps each cartridge and view to a shareable URL. [src/puppy/](src/puppy/) runs fetch in either view.
- [src/audio.js](src/audio.js) handles sound. the site uses Vercel Analytics and includes an analytics notice in the footer.

## deployment

Vercel builds production from GitHub’s `main` branch. [vercel.json](vercel.json) runs `npm run build`, publishes `dist/` and rewrites all five cartridge paths to `/index.html` so direct links and refreshes work.

## credits and licences

both models are licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). the original GLB files are unchanged. the site applies these adaptations at runtime.

- [Game Boy Color](https://sketchfab.com/3d-models/game-boy-color-03c6fe28d45244d2acd55486e3cfee19) by [Wikiti](https://sketchfab.com/wikiti) — recoloured shell, adjusted materials and lighting, replacement screen, bezel wordmark and built-in cartridge removed.
- [Gameboy Cartridge lowpoly](https://sketchfab.com/3d-models/gameboy-cartridge-lowpoly-8b9728eab16c4056ac2636ae7f0f038f) by [Bob](https://sketchfab.com/MeBob) — custom labels, adjusted materials and scaling to fit the slot.

Game Boy and Nintendo branding belong to their respective owners.

### Goodnotes artwork and references

- [Goodnotes Education](https://www.goodnotes.com/learning/education), [Classroom launch announcement](https://www.goodnotes.com/blog/introducing-goodnotes-classroom) and [launch film](https://www.youtube.com/watch?v=X_L8WtTl10c)
- [Generate Hints guide](https://goodnoteseducation.zendesk.com/hc/en-us/articles/13939190825871-Using-Goodnotes-AI-to-generate-hints-for-students) and [Good Future Foundation founding interview](https://www.goodfuture.foundation/podcast/steven-chan-and-minh-tran-preparing-students-for-ai-and-new-technologies)
- [Bett 2026 booth illustrations](https://www.figma.com/design/wlW1i4o01rTTTyxeiCIkxP/Bett-booth-2026?node-id=96-1754) and [Config recording with Wendy Liao](https://www.youtube.com/watch?v=fLF8dwbC74o)
