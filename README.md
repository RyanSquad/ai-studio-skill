# Scrolltide AI Studio

**A free Claude skill for websites that do something when you scroll.**

Ask Claude for a landing page and you usually get a document: sections stacked, things fading in.
The pages people share have one moment the scroll performs: a camera that moves as you scroll, a scene
that parts, a route that draws itself. This skill builds those, starting from the **complete source of
real, shipped Scrolltide builds**, not a description of one.

<p align="center">
  <img src="docs/free-builds.gif" alt="Six of the free builds running: NAÏADE's jewellery scroll film, Étale's perfume film, Heliotrope's dithered marble bust, SELENE's earthrise, Otis's stretchable face and Glacier's poster hero" width="100%">
</p>

<p align="center"><sub>Six of the twelve builds that ship free with the skill. Top: NAÏADE, Étale. Middle: Heliotrope, SELENE. Bottom: Otis, Glacier.</sub></p>

## What Claude does with it

1. **Settles the brief** and names the page's scroll moment in one sentence.
2. **Picks a starting build** from the free shelf, the closest in scroll moment and shape.
3. **Gets that build running first**: the real source, its assets downloaded into your project.
4. **Makes it yours**: your words, your palette and type in Scrolltide's house style, your media.
5. **Checks it down the whole scroll**: screenshots at 0, 25, 50, 75 and 100% on a desktop and a
   phone, plus a report on errors, sideways scroll, fonts, video and hotlinked assets, then fixes
   what it finds.
6. **Hands over** the project, the shots, and what to replace before you ship.

It can also write a prompt instead of code: the full source of a build with your brand already in it,
ready for Lovable, Bolt, v0, Cursor or Windsurf.

## What's inside

- **Twelve free builds** (`library/`): the complete source of real projects, byte-identical to the
  Scrolltide library. A 481-frame scroll film storefront, a three.js perfume film with nothing
  pre-rendered, a six-layer parallax expedition site, a stretchable WebGL face, a dithered marble
  bust, a living lake painting, five cinematic heroes and a WebGL contact footer.
- **The house style** (`house-style.md`): grounds, accent, type, shape, motion and scroll lengths,
  **measured from 317 published Scrolltide builds**, not made up.
- **Scroll patterns** (`patterns/`): working vanilla code for the single scroll loop, frame-sequence
  films with speed ramps, layered stages, self-drawing paths, sideways reels, type moves, reveals and
  video heroes.
- **Checkpoint screenshots** (`scripts/scrollshot.mjs`): Node + Playwright. It flags a pinned stage
  that stops moving between checkpoints, so a broken scroll scene can't pass on a good first screen.
- **Hand-off notes** (`handoff.md`): full-source prompts for other AI builders.

## Install

**Claude Code, as a plugin**

```
/plugin marketplace add scrolltide/ai-studio-skill
/plugin install ai-studio@scrolltide
```

Added another Scrolltide skill already? Skip the first line: every Scrolltide skill shares one marketplace.

**Claude Code, by hand.** Copy `skills/scrolltide-ai-studio` into
`~/.claude/skills/` (every project) or `.claude/skills/` (one project).

**Claude.ai and the desktop app.** Download
[scrolltide-ai-studio.zip](https://github.com/scrolltide/ai-studio-skill/releases/latest/download/scrolltide-ai-studio.zip),
then Customize → Skills → Upload a skill. Code execution needs to be on.

**For the screenshots**, once per project:

```
npm i -D playwright && npx playwright install chromium
```

## Try it

- *"Build a landing page for a watchmaker in Geneva. Scrolling should move the camera from the
  workshop bench into the movement."*
- *"A one-page site for a trail-running race, with the course drawing itself as you scroll."*
- *"Make my portfolio hero feel less like a template."*
- *"Write a Lovable prompt for a scroll storefront for my ceramics studio."*

## The free shelf

| Build | Scroll moment | Page |
|---|---|---|
| NAÏADE | A 481-frame film played by the scrollbar, product cards on the holds | [scrolltide.co/templates/naiade](https://www.scrolltide.co/templates/naiade?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| SELENE | Six layers part to an earthrise; a route draws itself; a reel slides past | [scrolltide.co/templates/selene](https://www.scrolltide.co/templates/selene?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Étale | One three.js camera move: a scallop opens on caustic water, the camera dives through the surface | [scrolltide.co/templates/etale](https://www.scrolltide.co/templates/etale?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Otis | Grab a cartoon face and pull it like taffy (WebGL2) | [scrolltide.co/templates/otis](https://www.scrolltide.co/templates/otis?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Heliotrope | A marble bust printed live as a dither, turning to follow your cursor (WebGL2) | [scrolltide.co/templates/heliotrope](https://www.scrolltide.co/templates/heliotrope?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| saanjh | A painted dusk lake whose water ripples under the cursor and mirrors the palace (WebGL2) | [scrolltide.co/templates/saanjh](https://www.scrolltide.co/templates/saanjh?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Visor | Giant type split around a headset film, fanned cards | [scrolltide.co/templates/visor](https://www.scrolltide.co/templates/visor?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Fluxora | Ember agency hero, one italic serif word | [scrolltide.co/templates/fluxora](https://www.scrolltide.co/templates/fluxora?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Aurora | Dark film hero, copy anchored bottom-left | [scrolltide.co/templates/aurora](https://www.scrolltide.co/templates/aurora?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Monsoon | Bright misty film, dark type, frosted nav | [scrolltide.co/templates/monsoon](https://www.scrolltide.co/templates/monsoon?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Glacier | Exhibition-poster hero with a glass dock | [scrolltide.co/templates/glacier](https://www.scrolltide.co/templates/glacier?utm_source=github&utm_medium=readme&utm_campaign=ai-studio) |
| Drop a Line | WebGL mesh-gradient contact footer | [scrolltide.co/sections](https://www.scrolltide.co/sections?utm_source=github&utm_medium=readme&utm_campaign=ai-studio#s-drop-a-line) |

## The full library

The twelve builds in this skill are a free sample of the
[Scrolltide library](https://www.scrolltide.co/?utm_source=github&utm_medium=readme&utm_campaign=ai-studio&utm_content=full-library):
700+ builds, every one written the same way. A Yearly or Lifetime plan unlocks all of it:

- **200+ complete websites**: scroll films, parallax stages and WebGL heroes, each the full source in
  one prompt, ready for Claude Code, Lovable, Bolt, v0 or Cursor
- **40+ sections**: footers, pricing, features, contact and calls to action
- **160+ interactive components, 270+ animated shaders and 30+ app screens**
- **The [Scrolltide MCP](https://www.scrolltide.co/mcp?utm_source=github&utm_medium=readme&utm_campaign=ai-studio&utm_content=full-library)**,
  so Claude can search the whole library and pull any build straight into your project (this skill
  uses it as soon as it's connected)
- **Use them in your own and your clients' sites**

Monthly unlocks the core library: 150+ of the websites and every section.

**[See the plans →](https://www.scrolltide.co/pricing?utm_source=github&utm_medium=readme&utm_campaign=ai-studio&utm_content=full-library)**

## Other free Scrolltide skills

| Skill | For |
|---|---|
| [Components](https://github.com/scrolltide/components-skill) | Interactive components that feel physical |
| [Shaders](https://github.com/scrolltide/shaders-skill) | Animated WebGL backgrounds as single-file React components |
| [Sections](https://github.com/scrolltide/sections-skill) | Footers, pricing and other sections that drop into any site |
| [UI](https://github.com/scrolltide/ui-skill) | Dashboards and app screens with data that adds up |

## Maintaining

```
node tools/check.mjs && node tools/pack.mjs   # checks the repo, then writes dist/scrolltide-ai-studio.zip
```

The free builds are synced from the Scrolltide library by Scrolltide's own tooling and verified
against `tools/library.lock.json` by `tools/check.mjs`.

## Licence

The skill's instructions, house style, patterns and scripts are MIT. The library builds and the
assets they download are © Scrolltide: use them for your own and your clients' websites, but don't
redistribute them as templates. Details in [LICENSE](LICENSE).
