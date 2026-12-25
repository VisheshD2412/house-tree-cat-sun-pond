<h1 align="center">House, tree, cat, sun, pond</h1>

<p align="center">
  <b>A crayon drawing that turns into a living 3D place, right in the browser.</b><br>
  One HTML file. No 3D models, no image files. Every stone, leaf and whisker is made by code.
</p>

<p align="center">
  <img src="docs/preview.webp" width="800" alt="A child's crayon drawing of a house, a tree, a cat, the sun and a pond draws itself, fades into the same scene in 3D, and the day turns to night">
</p>

It started from one sentence: *"A house, a tree, a cat, and the sun, and a small pond. Take it as far as it can possibly go."*

The page first draws those five things in crayon. Then the paper fades and the same scene is there in 3D, with everything in the same spot. The light, the wind in the grass and the cat keep going from there.

## Four seasons

<img src="docs/seasons.jpg" alt="The same scene in spring with pink blossom, summer in green, autumn in orange, and winter under snow with a frozen pond">

## Day and night

<img src="docs/night.jpg" alt="The house at night with lit windows, a full moon and stars">

## The cat

<img src="docs/cat.jpg" alt="A ginger tabby cat with green eyes sitting beside the garden path">

It sits, grooms itself and looks around. In winter it tucks its paws in, and after dark it sleeps.

## What you can do

| Do this | And this happens |
| --- | --- |
| Drag the scene | Look around |
| Scroll or pinch | Zoom in and out |
| Move the slider | Change the time of day; light and shadows follow |
| Pick a season | Blossom, leaves, snow and ice change |
| Tap the cat | It half-closes its eyes at you |
| Tap the pond | Ripples spread |

## Run it

There is no build step. Clone the repo and serve the folder with any static server:

```bash
npx serve
```

Then open the address it prints. You need an internet connection, because three.js and the font load from a CDN, and a browser with WebGL 2.

## Put it online

On [Vercel](https://vercel.com/new), import this repo, choose **Other** as the framework, and leave the build command empty.

## How it's made

- **House:** each stone and roof tile is a separate piece, placed row by row around the door and windows.
- **Tree:** branches grow by recursion, and leaves hang from the tips. Sunlight shines through them.
- **Cat:** one smooth body, blended from simple capsules when the page loads, then posed with a skeleton.
- **Pond:** the scene is rendered a second time from below the water line to get true reflections. Koi swim underneath.
- **Grass:** tens of thousands of blades bend in the wind and part around the cat.
- **Sky:** clouds, stars, sun and moon are all calculated in a shader.
- **Opening drawing:** plain 2D canvas, lined up with the 3D camera so the two match.

Built with [three.js](https://threejs.org), made with [Claude](https://claude.ai).
