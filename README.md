# 🌷 Opal Tulips

**Four tulips drawn with light on a black background, blooming in shimmering opal colours, written entirely in letters.**

Stems are drawn upwards in a thin line of light. Each tulip begins as a closed bud whose petals are traced as glowing outlines, then fill with colour and open. Once they're in bloom, opal colours (pink, lavender, sky blue, aqua and peach) drift slowly across the petals, the flowers sway and breathe, and sparkles twinkle around them. Every frame is printed onto a grid of monospace letters, in one Python file.

<p align="center">
  <img src="assets/preview.webp" width="360" alt="Animated preview of the opal tulips: stems drawn in light, petals traced as outlines, filling with opal colour and opening">
</p>

<p align="center"><sub>Preview at reduced size and frame rate. The real render is 1440×2560 at 30 FPS.</sub></p>

## The 15-second loop

| Stems | Buds | Outline | Fill | Bloom | Shimmer |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="assets/1-stems.png" width="130" alt="Stems drawn upwards in light"> | <img src="assets/2-buds.png" width="130" alt="Closed buds appearing on the stems"> | <img src="assets/3-outline.png" width="130" alt="Petals traced as glowing outlines"> | <img src="assets/4-fill.png" width="130" alt="Petals filling with opal colour"> | <img src="assets/5-bloom.png" width="130" alt="All four tulips in full bloom"> | <img src="assets/6-shimmer.png" width="130" alt="Opal colours shifting across the petals"> |
| Stems are drawn upwards in light | Closed buds appear | Petals are traced as glowing outlines | The petals fill with colour and open | All four tulips are in bloom | Opal colours drift across the petals |

The first 4 seconds draw the stems, leaves and petals and open the flowers. In the 11-second loop the opal colours make one full turn across the petals, a soft band of light sweeps over them twice, and the tulips sway and breathe.

## Written in words

Look closely and the picture is made of words. The petals are written in **opaltulippetalbloom**, the stamens in **pollen**, the stems in **stem** and the leaves in **leaf**. Sparkles use `*`, `+` and `·`, and the edges of every shape are traced with characters such as `/ \ | ( ) < >` chosen to match their direction.

<p align="center">
  <img src="assets/closeup-pollen.png" width="420" alt="Close-up of the yellow stamens written in the word pollen, surrounded by petals written in opaltulippetalbloom">
  <img src="assets/closeup-petal.png" width="420" alt="Close-up of a petal written in the word opaltulippetalbloom">
</p>

<p align="center"><sub>Close-ups at full resolution: the stamens in the middle of a tulip (left) and the surface of a petal (right).</sub></p>

## Features

- **Made of letters.** Each frame is a grid of around 30,000 monospace characters.
- **Drawn with light.** Stems grow upwards with a bright head, and every petal is first traced as a glowing outline before it fills in.
- **Opening buds.** 33 petals across four tulips start closed and open one after another.
- **Opal colours.** A five-colour opal palette drifts across the petals, with a pearly sheen, fine veins, ruffled edges and a bright rim on every petal.
- **Alive.** The tulips sway and nod, each petal gently breathes, and the glow slowly pulses.
- **Sparkles and light sweeps.** 86 twinkling sparkles on and around the flowers, and a soft band of light that sweeps across them.
- **Live preview and video export.** Watch it in a window, or save an MP4 that's ready for Instagram, TikTok or YouTube Shorts.
- **Fast.** Frames are rendered in parallel on up to 6 CPU cores.

## Requirements

- Python 3 (tested with Python 3.13)
- [NumPy](https://numpy.org/), [pygame-ce](https://pyga.me/) and [imageio with ffmpeg](https://imageio.readthedocs.io/)

## Setup

```bash
py -m pip install numpy pygame-ce "imageio[ffmpeg]"
```

Or install from the requirements file:

```bash
py -m pip install -r requirements.txt
```

> On macOS or Linux, use `python3` in place of `py`.

## Live preview

```bash
py python/opal_tulips.py
```

The window opens straight away and shows a progress bar while frames are prepared. Playback starts once enough frames are ready to play smoothly.

| Key | Action |
| --- | --- |
| `Space` | Pause or resume |
| `R` | Restart from the beginning |
| `S` | Record a lossless video |
| `Shift` + `S` | Record a video for social media |
| `Esc` | Quit |

## Record the video

```bash
py python/opal_tulips.py --export social
```

This renders the full 15-second loop without opening a window and saves it to `video/opal_tulips.mp4`. The first frame takes 15 to 30 seconds, so give it a moment.

| Option | What it does |
| --- | --- |
| `--export social` | H.264 MP4 (yuv420p, CRF 18, fast start), plays everywhere and is ready to upload |
| `--export lossless` | Lossless H.264 RGB MP4 for editing, saved as `video/opal_tulips_lossless.mp4` |
| `--scale 2` | Render at 4K (2160×3840). Any value from 0.2 to 4 works. The default is 1.333 (1440×2560). |

For example, a 4K social video:

```bash
py python/opal_tulips.py --export social --scale 2
```

## How it works

1. **Build the flowers.** Each petal, stem and leaf is a smooth spline patch built from a handful of points, turned into a detailed surface with its own colours, veins and streaks.
2. **Animate them.** For each moment in time the script works out how far each stem has grown, how much of each petal has been outlined and filled, how open each flower is, and how the tulips sway and breathe.
3. **Colour and light.** The petals take their colour from the drifting opal palette, with a pearly sheen, shading, a bright rim and soft shadows where petals overlap.
4. **Add the extras.** Sparkles, the sweeping band of light and a bloom pass that makes bright areas glow.
5. **Turn it into letters.** The image is sampled cell by cell. Each cell gets a letter from the word for what's there (petal, pollen, stem or leaf), or an edge character that matches the shape, tinted with the colour underneath.
6. **Play or save.** Frames are rendered in parallel worker processes, then shown in the pygame window or written to MP4 with ffmpeg.

## Make it your own

All the settings are plain constants at the top of `python/opal_tulips.py`. A few worth playing with:

| Setting | What it changes |
| --- | --- |
| `USERNAME` | The signature in the bottom-left corner |
| `WORDS` | The word each part is written in. Try your own, like a name. |
| `OPAL_COLORS` | The five colours of the opal palette |
| `OPAL_TURNS` | How many times the colours go round per loop |
| `OPAL_SHEEN`, `RIM_LIGHT` | Strength of the pearly sheen and the bright petal rims |
| `BACKGROUND` | Background colour |
| `SPARKLES`, `AIR_SPARKLES` | How many sparkles on the flowers and in the air |
| `CHAR_SIZE` | Letter size. Smaller means more letters and more detail. |
| `INTRO_SECONDS`, `LOOP_SECONDS`, `FPS` | Length and frame rate of the animation |

## Project structure

```
opal-tulips/
├── python/
│   └── opal_tulips.py   # the whole animation: tulips, opal colours, letters, preview, export
├── assets/              # images used in this README
├── video/               # exported videos are saved here (not committed)
├── requirements.txt
├── LICENSE
└── README.md
```

## Notes

- The messages the script prints in the terminal are in Turkish.
- Exported videos go to the `video/` folder next to `python/`, which `.gitignore` keeps out of the repository.

## License

Released under the [MIT License](LICENSE). You're free to use, change and share this project, including in your own work, as long as you keep the copyright notice.
