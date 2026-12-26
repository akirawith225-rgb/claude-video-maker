# 🎬 Video Maker Skill

A Claude skill that turns your idea into a short film, with code.

## Showcase: Midnight at the Toy Shop

A 1-minute 1930s rubber-hose Christmas cartoon made with this skill.

![Midnight at the Toy Shop preview](toy-shop.gif)

[▶ Watch the full video](Midnight_at_the_Toy_Shop.mp4)

## What it can do

- **99 art styles** from Lemo-Opuscar: [browse the style gallery](https://lemomo-ai.github.io/lemo-opuscar/)
- **3D films with Blender**, rendered on your own computer
- Ideas and scripts, or use your own script
- Landscape, portrait and your choice of resolution
- Optional narration, music and captions
- Titles, hashtags and thumbnails for posting

## How it runs

It uses **Claude's workspace** to run the code and render your film.
No setup on your device is needed for this.

You can also render on your own device: the skill prepares the files for you.
Blender videos need a computer with Blender and FFmpeg.

## How to use

1. Download `video-maker.skill`
2. Add it as a skill in Claude (depends on your plan and organization)
3. Ask: "Make me a 30-second Christmas cartoon"
4. Pick a style, or take the suggested one

## Good to know

- Of the 99 styles, only the 1930s cartoon has been tested with this skill.
  Some styles need extra tools, such as an image generator.
- The Blender script was tested with Blender's Python module (Cycles, CPU),
  not yet in the Blender app.
- Long videos can use a lot of your Claude usage limit.

## Credits

- [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) by Lemomo: film styles and engine
- [Kokoro ONNX](https://github.com/thewh1teagle/kokoro-onnx): narrator voice
- [Blender](https://www.blender.org): 3D rendering

Other tools are listed in the skill's `references/tools.md`.
Their files are not included, and each has its own license.

## License

MIT, see [LICENSE](LICENSE).
