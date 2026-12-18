# Design System Doctor

**See your design system as a whole, then learn what to improve.**

Design systems usually live in a pile of files: color variables here, spacing there, type and dark mode somewhere else. Design System Doctor brings them together into one 3D shape, so you can:

1. **See the whole system at once**, not a bunch of separate files.
2. **Build a mental map** of how colors, modes, spacing, type and radius relate.
3. **Get suggestions** on what's missing or off, and how to fix it.
4. **Try a fix before you commit to it**, and see the score and contrast change.

**[Open Design System Doctor →](https://raghurai.github.io/design-system-doctor/)**

[![Watch the 24-second launch video](docs/launch-thumbnail.jpg)](docs/launch-video.mp4)

*Watch the 24-second launch video (click the image).*

![The color space view with the token library on the left and the checkup report on the right, scoring 62 out of 100](docs/color-space.png)

---

## Three minutes

Not long ago I was asked to explain our design system in three minutes.

It should have been easy. I knew the system well. But every way I tried to show it fell apart. A swatch grid showed colors without showing how they related. A token table was accurate and impossible to take in at a glance. Spacing, type, radius, light mode and dark mode each lived in a different place, and the system only made sense if you already held all of it in your head.

That's when it clicked. A design system isn't a list. It has a **shape**: colors that cluster or leave gaps, ramps that climb smoothly or stumble, scales that step evenly or drift. Lists hide that shape. You can only see it when you put the values in space.

So I built Design System Doctor.

## What you see

Drop in your tokens and the system turns into something you can walk around.

**Color space.** Every color sits in OKLCH, a perceptual color space. Height is lightness, distance from the center is chroma, and the angle is hue. Clusters, gaps and near-duplicates become visible right away.

**Color ramps.** Each color family becomes a row of towers whose heights follow perceptual lightness. A good ramp reads as a smooth slope. A step that's out of order is buried in a token list and impossible to miss here.

![Color families as rows of towers, with height showing lightness](docs/color-ramps.png)

**Mode shift.** Each semantic token appears once per mode, joined by a line. Light and dark backgrounds trace long vertical paths as their lightness flips. A token that never moves stands out immediately, sometimes because it's intentional and sometimes because nobody remembered to set its dark value.

![Semantic tokens moving between Light and Dark modes](docs/mode-shift.png)

**Spacing, type scale, radius and shadows.** Spacing becomes bars, with values off the 4px grid highlighted. Font sizes become a staircase of real text, with the ratio between each step shown and uneven steps outlined. Each corner radius is drawn on a real tile, so you can feel the difference between 8 and 12. Each shadow is drawn on the same card, lightest to deepest, so you can see whether every step lifts a little more than the last.

Every view opens with a short explanation of what it shows and what good looks like. The theme button switches the app between light and dark and remembers your choice.

![Font sizes as a staircase of real text, with the ratio between steps labeled](docs/type-scale.png)

## Visual discipline

Seeing the shape changes how you take care of a system. A ramp that stumbles, two colors only a hair apart, a spacing value someone added under deadline: these are easy to wave through in a spreadsheet and hard to ignore once they're in front of you.

Design System Doctor points them out, marks them with an orange **!** right on the shape, and suggests a fix for each one:

- Near-duplicate colors (ΔE in OKLab under 0.015)
- Color ramps whose lightness steps out of order
- Spacing values off the 4px grid, and tokens that share a value
- Type scales that drift from a consistent ratio, with the closest named interval
- Semantic tokens that keep the same value in every mode
- Missing pieces: no red, green or amber for errors, success and warnings; ramps much shorter than the rest; big jumps in the spacing scale; too few type sizes; no dark mode

Each finding comes with a concrete suggestion, such as the lightness a ramp step should move to, the grid value to round a spacing token to, or the sizes a steady type scale would use. Hover a marked token in any view to see its suggestion there.

## The checkup

<img src="docs/checkup-report.png" alt="The checkup report: 62 out of 100, Needs treatment, with color findings that each end with a What to do" width="320" align="right">

Drop in your tokens and you also get a checkup report: a score out of 100, a one-line verdict, and the findings counted by area (color, semantic modes, spacing, type scale). The sample export scores 62 and comes back as *Needs treatment*, with six findings.

Every finding is written in plain language and ends with a **What to do**: delete the near-duplicate and point it at the other token, make `red 600` darker so it sits between its neighbors, round `spacing.card-inset` to 32px, or use the exact sizes a steady scale would. If you'd rather not read the whole list, press **Review findings** and go through the findings one at a time.

It's meant for audits, for design and engineering reviews, and for the next time someone gives you three minutes.

<br clear="right">

## Try the fix first

When the app can work out a fix, the finding has a **Preview fix** button. It shows the new value and the new score before anything changes. In the sample, making `red 600` darker takes the score from 62 to 69.

![Previewing a fix for red 600: the score goes from 62 to 69, with Apply to copy and Cancel buttons](docs/fix-preview.png)

**Apply to copy** adds the fix to a working copy, and **Undo** takes it back. Your files are never changed. **Export changes** downloads `token-changes.json`, a list of each token's file, collection, mode, old value and new value, so you can make the same edits at the source. The working copy lasts only for the session, so export before you reload.

## Simulate and trace

**Color simulator.** Change a base color and see a sample button, its contrast in every mode, and the tokens that point to that color. **Find AA color** adjusts the color until the button text passes. In the sample, the dark mode button goes from 3.28:1 to 4.53:1.

![The color simulator comparing a button before and after, with contrast in light and dark mode and the affected tokens](docs/color-simulator.png)

**Dependencies.** Pick a token to see what it points to and what uses it.

**Contrast.** Check any text and surface pair against WCAG AA: 4.5:1 for normal text, 3:1 for large text.

**Playground.** Map your tokens onto a sample form, and compare the original with your working copy.

**Version history.** Save a snapshot in your browser, then compare it with a later version to see what was added, removed or changed.

## Present it

Press **Present** to walk through your system as slides, one view at a time, ending on its score and top findings. Use Back and Next or the arrow keys, or press Play to let it run.

## Bring your own system

1. In Figma, open **Variables**.
2. Right-click a collection and choose **Export modes**. Export every collection, including primitives, so aliases between collections resolve.
3. Open [Design System Doctor](https://raghurai.github.io/design-system-doctor/) and drop all the files onto the page (JSON or ZIP).

Collections appear in the left panel. Any collection with more than one mode gets a mode picker and shows up in Mode shift.

Nothing is uploaded. Files are read in your browser, and your last session is kept in local storage so it's there when you return.

**Does it read Figma variables directly?** Not yet. Today it reads exported JSON, which works on every Figma plan without signing in. A companion Figma plugin and live sync for Enterprise teams are on the roadmap.

### Other formats

You can also drop or paste W3C Design Tokens (DTCG), Style Dictionary, Tokens Studio, flat JSON, or CSS custom properties. Aliases such as `{color.blue.500}` and `var(--color-blue-500)` are resolved. For Figma number variables, scopes decide whether a value is spacing, radius or type, and names are used as a fallback.

Want to try it first? Click **Try the sample export** in the app, or use the files in [`samples`](samples). They include a few deliberate flaws so you can watch the checks catch them.

## Getting around

- Drag to orbit, scroll or pinch to zoom, shift-drag to pan
- Hover a token for details, click to inspect it
- `Ctrl K` or `Cmd K` jumps to token search
- With the canvas focused, arrow keys orbit, `+` and `-` zoom, and `Esc` closes the pinned tooltip

## Run it locally

Design System Doctor is a single HTML file with no build step.

```sh
git clone https://github.com/raghurai/design-system-doctor.git
cd design-system-doctor
python3 -m http.server 8000
```

Open http://localhost:8000. It loads [three.js](https://threejs.org) r128 and [JSZip](https://stuk.github.io/jszip/) 3.10.1 from cdnjs, and Inter from Google Fonts.

## What's next

- A companion Figma plugin that exports every collection and mode in one click
- Live sync through the Figma Variables REST API for Enterprise plans

If you try it on your own system, I'd love to hear what shape it turned out to be. Issues and ideas are welcome.

## The app's own design system

An earlier version of the app's tokens and components is documented on a design canvas: [Design System Doctor design system](https://claude.ai/artifact/JtJie3zfAMswXoiVYtieFb). The source boards are in [`design/`](design/). They predate the current interface, so some details differ.

## License

[MIT](LICENSE) © 2026 Raghurai Kulkarni
