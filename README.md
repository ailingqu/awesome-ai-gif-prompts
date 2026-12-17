# Awesome AI GIF Prompts · 777+ Cases

**English** · [简体中文](README_zh.md)

![prompts](https://img.shields.io/badge/prompts-777-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--17-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated collection of prompts for making **animated GIFs directly with AI** — stickers, reactions, flash cuts, brand reels, ambient loops and pixel art. Our own examples were generated from the exact prompt shown, with no editing; community picks are marked with their source and credited to their creators.

> 🔄 **Updated daily** — 10 new prompts tested by us plus up to 10 credited community picks from X and the web, almost every day. Last update: **2026-12-17**. ⭐ Star or 👀 watch the repo to get new cases.
>
> 🎞️ **Try these prompts online:** paste any prompt into the [ViNano AI GIF Generator](https://vinano.ai/gif-generator) — text or a photo in, looping GIF out, powered by GPT Image 2.6.

<p align="center">
  <img src="gifs/jelly-bear-wobble.gif" alt="Jelly bear wobble" height="150">
  <img src="gifs/flower-macro-flash.gif" alt="Flower macro flash cut" height="150">
  <img src="gifs/window-day-to-night.gif" alt="Reading by the window, day to night" height="150">
  <img src="gifs/pixel-campfire.gif" alt="Pixel art campfire" height="150">
  <img src="gifs/pendulum-swing-trace.gif" alt="Pendulum swing" height="150">
  <img src="gifs/gingerbread-door-wave.gif" alt="Gingerbread house waving" height="150">
  <img src="gifs/sneaker-turntable-spin.gif" alt="Sneaker on a turntable" height="150">
  <img src="gifs/boba-pearls-pour.gif" alt="Milk tea pearls pour" height="150">
  <img src="gifs/fox-headphones-nod.gif" alt="Fox with headphones nodding" height="150">
</p>

## Contents

- [How these GIFs are made](#how-these-gifs-are-made)
- [Stickers & Reactions](#stickers-reactions) · 252 prompts
- [Flash Cuts & Brand Reels](#flash-cuts-brand-reels) · 99 prompts
- [Ambient Loops](#ambient-loops) · 171 prompts
- [Pixel Art & UI Motion](#pixel-art-ui-motion) · 110 prompts
- [Science & Explainers](#science-explainers) · 30 prompts
- [Holidays & Greetings](#holidays-greetings) · 28 prompts
- [Product Showcase](#product-showcase) · 30 prompts
- [Food & Drinks](#food-drinks) · 30 prompts
- [Animated Avatars](#animated-avatars) · 27 prompts
- [Generate them yourself](#generate-them-yourself)

## How these GIFs are made

GPT Image 2.6 can return an animated GIF instead of a still image when you request `output_format: "gif"`. The model decides the frame count, timing and pixel size on its own.

Each prompt in this repo is sent with one extra sentence appended, which asks for a clean loop:

```text
Animate it as a short, smooth, seamlessly looping GIF with clear motion between frames.
```

Since 2026-12-04 our own daily examples are made in Google Flow instead: the same prompt, with the same extra sentence, goes to a video model, and the 4-second clip it returns is converted to a GIF (resized, lower frame rate, compressed — nothing is cropped or retouched). Those entries say so in the line under the GIF, for example `Omni 1.2 Flash (Google Flow, video to GIF)`. A video model returns a wide or tall clip rather than a square sticker, so the same prompt will look different when you run it with GPT Image 2.6.

### Prompt formula

**Subject** (one clear character or object) + **Motion** (1–2 verbs: waving, bouncing, drifting, flickering) + **Style** (flat illustration, chibi sticker, pixel art, photo) + **Background** (plain, high-contrast color for stickers)

### Tips

- One subject and one or two movements. Busy scenes leave less room for clear motion.
- Describe motion with verbs — *wobbling, nodding off, flickering, sliding down* — not adjectives.
- Flat illustration, chibi and pixel art styles survive small GIF sizes far better than photorealism.
- For a sticker set, repeat the exact same character description in every prompt so the pack stays consistent.
- For stickers you plan to cut out, use one flat background color far away from the character's colors.
- For flash cuts, describe each frame as a different shot; for brand reels, lock the logo position and change only the surroundings.
- Long text and complex day-to-night loops are still unreliable — keep text short and let light carry big changes.

## Stickers & Reactions

The 12 newest of 252 prompts in this category. [See all 252 →](categories/stickers.md)

### 1. Snow Angel Bunny

<img src="gifs/snow-angel-bunny-sticker.gif" alt="Snow Angel Bunny" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-16</sub>

**Prompt**

```text
A chubby white bunny lies on its back in fresh snow and sweeps its arms and legs up and down, leaving a snow-angel shape, then giggles, cute chibi sticker style with a thick white outline on a pale blue background, fixed camera, no cuts, no zoom.
```

`bunny` `snow` `sticker` `winter`

### 2. Hedgehog Rolling a Snowball

<img src="gifs/hedgehog-snowball-roll-grow-sticker.gif" alt="Hedgehog Rolling a Snowball" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A chibi sticker of a tiny hedgehog in green mittens pushing a snowball across the frame, the snowball grows bigger until it gently bumps back and the hedgehog peeks around it, flat bold outline illustration on a soft lavender background, fixed camera, no cuts, no zoom.
```

`hedgehog` `snowball` `funny` `sticker`

### 3. Sneezing Duckling

<img src="gifs/duckling-sneeze-scarf-fly-sticker.gif" alt="Sneezing Duckling" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A chibi sticker of a fluffy yellow duckling in an oversized red scarf, it scrunches its face, sneezes hard so the scarf flips up over its head, then shakes it back down, bold outline flat illustration on a pale blue background, fixed camera, no cuts, no zoom.
```

`duckling` `sneeze` `winter` `sticker`

### 4. Cat Typing Furiously

<img src="gifs/cat-paw-keyboard-typing-sticker.gif" alt="Cat Typing Furiously" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A chibi sticker of a round gray cat sitting at a tiny laptop, both front paws hammering the keyboard rapidly with tiny sparks and a sweat drop flying off, flat bold outline illustration on a pale yellow background, fixed camera, no cuts, no zoom.
```

`cat` `typing` `funny` `sticker`

### 5. Shivering Penguin With Cocoa

<img src="gifs/penguin-hot-cocoa-shiver-sticker.gif" alt="Shivering Penguin With Cocoa" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A chibi sticker-style penguin in a red knitted hat holds a steaming mug of hot cocoa with both flippers, shivering side to side and puffing a little cloud of breath, flat pastel illustration on a soft pale blue background, fixed camera, no cuts, no zoom.
```

`penguin` `cocoa` `winter` `sticker`

### 6. Capybara Soaks in a Yuzu Bath

<img src="gifs/capybara-yuzu-bath-sticker.gif" alt="Capybara Soaks in a Yuzu Bath" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A relaxed capybara sticker with a thick white outline sitting in a round wooden tub of steaming water, three yellow yuzu fruits bob slowly on the surface while the capybara closes its eyes and one yuzu balances on its head, wobbling gently. Soft flat illustration on a plain warm beige background, fixed camera, no cuts, no zoom.
```

`capybara` `sticker` `bath` `yuzu` `winter`

### 7. Seal Pup Rolls in the Snow

<img src="gifs/seal-pup-snow-roll-sticker.gif" alt="Seal Pup Rolls in the Snow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A chubby white seal pup sticker with a thick white outline, lying on a patch of snow against a flat pale blue background, it rolls over onto its back, wiggles its flippers happily, then rolls back onto its belly. Cute flat chibi illustration, subject centered, fixed camera, no cuts, no zoom.
```

`seal` `sticker` `chibi` `snow` `cute`

### 8. Raccoon Tangled in Gift Ribbon

<img src="gifs/raccoon-ribbon-tangle-wiggle-sticker.gif" alt="Raccoon Tangled in Gift Ribbon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Round cartoon raccoon sitting in the center of the frame, wrapped up in a long shiny red gift ribbon with a big bow on its head, wiggling side to side to get free until the ribbon loosens and it gives a sheepish grin. Flat sticker style with a thick white outline, soft cream background, fixed camera, no cuts, no zoom.
```

`raccoon` `gift` `ribbon` `christmas` `sticker`

### 9. Otter Ice Skate Spin

<img src="gifs/otter-ice-skate-spin-sticker.gif" alt="Otter Ice Skate Spin" width="360">

<sub>40 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Chubby chibi sea otter in a mustard yellow scarf and tiny white ice skates standing in the center of the frame on a small frozen pond, doing one happy spin on the spot with its arms out, scarf ends fluttering, then stopping with a proud little pose. Flat sticker style with a thick white outline, pale icy blue background, fixed camera, no cuts, no zoom.
```

`otter` `ice skating` `winter` `sticker` `chibi`

### 10. Walrus Mitten Clap

<img src="gifs/walrus-mitten-clap-sticker.gif" alt="Walrus Mitten Clap" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Round cartoon walrus with small ivory tusks wearing teal mittens on its flippers, sitting in the center of the frame and clapping three times with a big happy grin while tiny sparkles pop around it. Soft lavender background, flat sticker illustration with thick white outline, fixed camera, no cuts, no zoom.
```

`sticker` `walrus` `applause` `reaction`

### 11. Polar Bear Cub Sled Slide

<img src="gifs/polar-bear-cub-sled-slide-sticker.gif" alt="Polar Bear Cub Sled Slide" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Chubby chibi polar bear cub in a red knit hat sitting on a small wooden sled in the center of the frame, raising both paws and cheering as the sled glides a little forward over soft snow and settles back. Pale icy blue background with a few snowflakes, flat sticker illustration with thick white outline, fixed camera, no cuts, no zoom.
```

`sticker` `polar-bear` `winter` `cute`

### 12. Octopus Juggling Oranges

<img src="gifs/octopus-juggling-oranges-sticker.gif" alt="Octopus Juggling Oranges" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Chibi pink octopus sticker with a thick white outline, juggling three oranges with its tentacles in a smooth circle and grinning proudly, on a plain lilac background. Flat cartoon style, fixed camera.
```

`octopus` `juggling` `sticker` `cute`

**[See all 252 prompts in this category →](categories/stickers.md)**

## Flash Cuts & Brand Reels

The 12 newest of 99 prompts in this category. [See all 99 →](categories/flash.md)

### 1. ViNano in Cocoa Foam

<img src="gifs/vinano-cocoa-foam-letters.gif" alt="ViNano in Cocoa Foam" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Top-down view of a mug of hot cocoa, marshmallows drift aside and the word "ViNano" gently forms in white foam on the surface while steam rises, warm cafe light, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `cocoa` `winter`

### 2. ViNano Frost Wipe Reveal

<img src="gifs/vinano-frost-wipe-window-reveal.gif" alt="ViNano Frost Wipe Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A frosted window glass fills the frame, a mittened hand wipes across it once, revealing the word "ViNano" glowing in warm golden light behind the glass, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `frost` `winter`

### 3. ViNano Revealed Under Snow

<img src="gifs/vinano-snow-brush-reveal.gif" alt="ViNano Revealed Under Snow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A top-down view of a smooth layer of fresh white snow covering a dark wooden board, a gloved hand sweeps across from left to right and brushes the snow away, revealing the word "ViNano" carved in clean bold letters underneath. Crisp winter daylight, fixed camera, no cuts, no zoom.
```

`brand` `logo reveal` `snow` `text` `winter`

### 4. ViNano Neon Sign Flickers On

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano Neon Sign Flickers On" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 5. ViNano Paper Fold Reveal

<img src="gifs/vinano-paper-fold-reveal.gif" alt="ViNano Paper Fold Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 6. Silver Balloon Thank You

<img src="gifs/silver-balloon-thank-you.gif" alt="Silver Balloon Thank You" width="360">

<sub>30 frames · 480×270 · 3.0s · Gemini</sub>

📌 **Source:** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**Prompt**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 7. Flickering Hebrew Neon Bakery Sign

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="Flickering Hebrew Neon Bakery Sign" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**Prompt**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

### 8. Heisei Era SNS GIF

<img src="gifs/heisei-era-sns-gif.gif" alt="Heisei Era SNS GIF" width="360">

<sub>6 frames · 480×480 · 1.3s · GPT Image 2.6</sub>

📌 **Source:** [@rem_rev on X](https://x.com/rem_rev/status/2118252486360498485)

**Prompt**

```text
平成を象徴する何か。SNS向けのGIF画像を生成して下さい。
```

`heisei` `retro` `nostalgia` `social`

### 9. Orange bear mascot with scarf waves

<img src="gifs/orange-bear-scarf-mascot.gif" alt="Orange bear mascot with scarf waves" width="360">

<sub>12 frames · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **Source:** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**Prompt**

```text
製作一張品牌吉祥物 GIF。角色是一隻圓潤、可愛的橘色小熊，戴著米白色圍巾，站在簡潔的淺色背景前。小熊慢慢揮手，露出友善笑容。保留品牌配色與角色比例，循環播放，背景固定。
```

`mascot` `bear` `brand`

### 10. Round robot mascot welcome wave

<img src="gifs/robot-mascot-welcome-wave.gif" alt="Round robot mascot welcome wave" width="360">

<sub>12 frames · 357×358 · 1.9s · GPT Image 2.6</sub>

📌 **Source:** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**Prompt**

```text
請製作一張 GIF 動畫，一隻圓潤可愛的機器人吉祥物站在畫面中央，先微笑眨眼，再抬起右手向觀眾揮手，最後恢復站立姿勢。使用柔和的藍白配色、簡潔 3D 插畫風格，背景灰白。保持角色造型、配色及身體比例一致，鏡頭固定，製作可以無縫循環的動畫。
```

`mascot` `brand` `3d`

### 11. "ON AIR" neon sign with level meter

<img src="gifs/on-air-neon-meter-pulse.gif" alt=""ON AIR" neon sign with level meter" width="360">

<sub>9 frames · 480×270 · 1.6s · GPT Image 2.6</sub>

📌 **Source:** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/gpt-image-2-6)

**Prompt**

```text
Locked tripod close-up shot through a dark midnight recording studio glass booth window, 16:9 looping animation. Inside the dark acoustic booth, a sleek red neon sign reading 'ON AIR' above a minimal 4-bar digital LED audio level meter pulses in a clean seamless cycle: frame 1 starts at a soft dim crimson resting glow with four low blue meter bars, frames 3 to 6 flare into a bright vermilion neon halo with warm glass reflections while the LED bars jump into yellow and red peaks, and frames 7 to 9 settle smoothly back to the exact dim resting glow and four blue bars of frame 1. Condenser microphone silhouette and studio headphones in foreground stay completely still.
```

`neon` `studio` `text`

### 12. EMBER logo with flickering flame

<img src="gifs/ember-logo-flame-flicker.gif" alt="EMBER logo with flickering flame" width="360">

<sub>8 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/chatgpt-gif)

**Prompt**

```text
Minimalist flat vector brand logo lockup on a solid charcoal-black square background, locked front-on view. Centered copper-orange stylized campfire emblem above clean cream geometric sans-serif all-caps wordmark reading "EMBER". Only the center flame tongue of the copper emblem flickers smoothly upward a few pixels and settles back into its exact starting silhouette on the final frame for a clean loop. Keep the wordmark "EMBER" and side logs completely motionless across every frame, crisp flat colors.
```

`logo` `brand` `flat`

**[See all 99 prompts in this category →](categories/flash.md)**

## Ambient Loops

The 12 newest of 171 prompts in this category. [See all 171 →](categories/loops.md)

### 1. Ice Fishing Hut at Dusk

<img src="gifs/ice-fishing-hut-smoke-loop.gif" alt="Ice Fishing Hut at Dusk" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A small orange ice fishing hut stands on a frozen lake at dusk, thin smoke curls from its chimney and its window glows, light snow drifts down, pine shoreline in the distance, calm flat illustration, fixed camera, no cuts, no zoom.
```

`ice fishing` `lake` `winter` `loop`

### 2. Cable Car over Snowy Peaks

<img src="gifs/cable-car-snow-peaks-loop.gif" alt="Cable Car over Snowy Peaks" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A small red cable car glides slowly along its wire above snowy pine slopes, its window lights glowing and light snow falling, distant blue peaks behind, calm flat illustration, fixed camera, no cuts, no zoom.
```

`cable car` `mountain` `snow` `loop`

### 3. Glowing Jellyfish Pulse

<img src="gifs/jellyfish-lamp-glow-pulse-loop.gif" alt="Glowing Jellyfish Pulse" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A translucent jellyfish with long trailing tentacles pulses gently up and down in the dark ocean, its bell glowing soft violet and cyan in rhythm, tiny plankton specks drifting, minimal elegant illustration, fixed camera, no cuts, no zoom.
```

`jellyfish` `ocean` `glow` `loop`

### 4. Fox With Lantern in Snowfall

<img src="gifs/fox-lantern-snow-walk-loop.gif" alt="Fox With Lantern in Snowfall" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A small orange fox carrying a glowing paper lantern trots in place at the center of a quiet snowy forest at night while soft snowflakes drift down, flat storybook illustration, warm lantern glow against deep blue trees, fixed camera, no cuts, no zoom.
```

`fox` `lantern` `snow` `night` `loop`

### 5. Aurora Over a Frozen Lake Camp

<img src="gifs/aurora-frozen-lake-tent-loop.gif" alt="Aurora Over a Frozen Lake Camp" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A wide night scene of a small glowing orange tent on a frozen lake, with green and violet aurora ribbons slowly waving across a starry sky and their reflection shimmering faintly on the ice. Calm stylized digital painting, fixed camera, no cuts, no zoom.
```

`aurora` `night` `tent` `winter` `cinemagraph`

### 6. Ice Cave Light Ripples

<img src="gifs/ice-cave-light-ripple-loop.gif" alt="Ice Cave Light Ripples" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Wide view inside a glowing blue glacier ice cave, sunlight filtering through the translucent ice ceiling creates slow shimmering ripples of light across the frozen walls, while a few tiny ice crystals float and sparkle in the air. Calm, serene, cinematic, fixed camera, no cuts, no zoom.
```

`ice cave` `glacier` `ambient` `winter` `loop`

### 7. Lantern-Lit Snowy Alley

<img src="gifs/lantern-snowy-alley-loop.gif" alt="Lantern-Lit Snowy Alley" width="360">

<sub>24 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Quiet narrow stone alley at night lined with small wooden shops, warm paper lanterns hanging along the eaves glow and sway slightly while gentle snow falls steadily through the lantern light. Deep blue night tones with warm orange highlights, painterly illustration, tall vertical composition, fixed camera, no cuts, no zoom.
```

`loop` `snow` `night` `lanterns`

### 8. Frozen Waterfall Drip

<img src="gifs/frozen-waterfall-icicle-drip-loop.gif" alt="Frozen Waterfall Drip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Wide shot of a small frozen waterfall in a snowy forest, long blue-white icicles hanging from a rocky ledge, single water drops falling from the icicle tips into a dark half-frozen pool below while light snow drifts down. Quiet blue winter morning, fixed camera, no cuts, no zoom.
```

`winter` `ice` `waterfall` `nature`

### 9. Pine Branch Snowfall

<img src="gifs/winter-pine-branch-snowfall-loop.gif" alt="Pine Branch Snowfall" width="360">

<sub>24 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Close-up of a dark green pine branch heavy with fresh snow, the branch dipping slightly as a clump of snow slides off and falls, light snowflakes drifting down past it against a soft grey-blue sky. Quiet winter mood, fixed camera, no cuts, no zoom.
```

`winter` `snow` `nature` `pine`

### 10. Desert Dunes Wind

<img src="gifs/desert-dunes-wind-loop.gif" alt="Desert Dunes Wind" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Wide calm landscape of orange sand dunes under a soft pink dusk sky, wind lifting thin ribbons of sand off the dune crests while a few small clouds drift slowly. Fixed camera, no cuts, no zoom.
```

`desert` `dunes` `wind` `landscape`

### 11. Snowy Cabin Chimney Smoke

<img src="gifs/snowy-cabin-chimney-smoke.gif" alt="Snowy Cabin Chimney Smoke" width="360">

<sub>16 frames · 309×306 · 2.9s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A small wooden cabin on a snowy hillside at dusk, warm light glowing in the windows and gray smoke drifting from the chimney while light snow falls.
```

`cabin` `snow` `winter` `cozy`

### 12. Paper Plane Looping in the Sky

<img src="gifs/paper-plane-sky-loop.gif" alt="Paper Plane Looping in the Sky" width="360">

<sub>9 frames · 438×388 · 1.6s · GPT Image 2.6</sub>

📌 **Source:** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127033281463964104)

**Prompt**

```text
Create a looping GIF of a paper plane doing a slow loop in the sky. Use flat illustration style, smooth movement, and a seamless loop. Keep the background a plain light-blue sky with two small clouds and the subject consistent throughout.
```

`paper plane` `flat illustration` `sky` `loop`

**[See all 171 prompts in this category →](categories/loops.md)**

## Pixel Art & UI Motion

The 12 newest of 110 prompts in this category. [See all 110 →](categories/pixel-ui.md)

### 1. Pixel Snow Day Weather Icon

<img src="gifs/pixel-snow-day-weather-icon.gif" alt="Pixel Snow Day Weather Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Pixel art weather app icon, a puffy white cloud bobs gently while small square snowflakes fall beneath it and a temperature number blinks, dark blue rounded-square background, fixed camera, no cuts, no zoom.
```

`pixel art` `weather` `icon` `snow`

### 2. Pixel Loot Gift Box

<img src="gifs/pixel-gift-box-loot-open.gif" alt="Pixel Loot Gift Box" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
Pixel art game reward screen, a wrapped gift box shakes twice, its lid bursts open and a golden star and three coins fly upward with sparkles, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `gift` `reward` `game ui`

### 3. Pixel Christmas Tree Blinking

<img src="gifs/pixel-christmas-tree-lights-blink.gif" alt="Pixel Christmas Tree Blinking" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A 16-bit pixel art Christmas tree with red, yellow and blue string lights that blink in alternating patterns, a star on top twinkling, small pixel snow falling on a dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `christmas` `lights` `8-bit`

### 4. Pixel Campfire Marshmallow Roast

<img src="gifs/pixel-campfire-marshmallow-roast.gif" alt="Pixel Campfire Marshmallow Roast" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A 16-bit pixel art scene of a small fox sitting by a crackling campfire in a snowy forest at night, holding a marshmallow on a stick over the flames; the fire flickers, sparks float upward, and the marshmallow slowly turns golden brown. Limited color palette, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel art` `campfire` `fox` `16-bit` `cozy`

### 5. Pixel Heater Warm-Up Meter

<img src="gifs/pixel-heater-warmup-meter.gif" alt="Pixel Heater Warm-Up Meter" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Pixel art scene of a small retro space heater on a wooden floor beside a shivering pixel cat, the heater coils glow from dark red to bright orange while a pixel temperature meter on the right fills up block by block from blue to red, and the cat stops shivering and curls up happily. 16-bit game style, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `heater` `progress bar` `cat` `winter`

### 6. Pixel Snowball Loading Bar

<img src="gifs/pixel-snowball-loading-bar.gif" alt="Pixel Snowball Loading Bar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Pixel art loading screen: a tiny yeti kid in a blue scarf stands on the left, rolls a snowball and throws it to the right, and the snowball lands on a white pixel loading bar that fills up one block further. Dark navy background, 16-bit retro game style, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel-art` `loading` `ui` `winter`

### 7. Pixel Ice Skating Pond

<img src="gifs/pixel-ice-skating-pond-loop.gif" alt="Pixel Ice Skating Pond" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
16-bit pixel art scene of a small frozen pond at night ringed by snowy pine trees, two tiny skaters in red and blue scarves gliding in a circle on the ice, snow falling and lamp posts glowing. Retro game style, fixed camera, no cuts, no zoom.
```

`pixel-art` `winter` `skating` `night`

### 8. Pixel Campfire with a Sleeping Fox

<img src="gifs/pixel-campfire-sleeping-fox.gif" alt="Pixel Campfire with a Sleeping Fox" width="360">

<sub>15 frames · 480×270 · 1.3s · GPT Image 2.6 Sunburst (API)</sub>

📌 **Source:** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**Prompt**

```text
Looping pixel-art animation of a cozy campfire at night under a starry sky, flames flickering, sparks rising, a fox sleeping beside it
```

`pixel-art` `campfire` `fox` `night` `cozy`

### 9. Pixel Japanese Fantasy City

<img src="gifs/pixel-japanese-fantasy-city.gif" alt="Pixel Japanese Fantasy City" width="360">

<sub>80 frames · 480×270 · 8.0s · GPT-6.2 Astra (ChatGPT)</sub>

📌 **Source:** [@leo114119 on X](https://x.com/leo114119/status/2123062551923798110)

**Prompt**

```text
生成一个日式奇幻城市动画 GIF，像素艺术，超精细，超高质量，画面惊艳，整体协调统一且完美
```

`pixel-art` `city` `japanese` `fantasy` `minimal-prompt`

### 10. Obsidian Flame Sword Cursor

<img src="gifs/obsidian-sword-flame-cursor.gif" alt="Obsidian Flame Sword Cursor" width="360">

<sub>14 frames · 480×480 · 1.3s · GPT Image 2.6 Flare (sprite sheet to GIF)</sub>

📌 **Source:** [wuyoscar (after a workflow by @hAru_mAki_ch) on GitHub](https://github.com/wuyoscar/GPT-Image2-Skill/blob/HEAD/skills/gpt-image/references/gallery-gaming.md)

**Prompt**

```text
An animation sprite sheet for a fantasy desktop cursor, inspired by a flaming-sword mouse pointer. Exactly 8 frames in a 4-column by 2-row uniform grid, read left to right then top to bottom. Canvas 2048 by 1024, each cell exactly 512 by 512. Transparent background, no gutters, no borders, no text, no labels. In every cell the same small ornate obsidian sword points diagonally toward the upper-left. Its sharp tip is fixed at cell coordinate (100,100), blade geometry and position identical in every frame. Bright amber and electric-blue flame curls around the blade, progressing smoothly through eight phases and returning to the initial shape at the loop boundary. The blade stays still; only flames, a few sparks and reflected light move. Keep all effects within the middle 360 by 360 pixels of each cell. Crisp illustrated game-UI asset, luminous edges, convincing metallic highlights, strong silhouette, no character, no duplicate swords within a cell. Do not draw checkerboards; use actual transparency.
```

`cursor` `game-ui` `sprite-sheet`

### 11. Pixel Cat Typing in a Rainy Café

<img src="gifs/pixel-headphone-cat-rainy-cafe.gif" alt="Pixel Cat Typing in a Rainy Café" width="360">

<sub>12 frames · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **Source:** [OP響樂生活 on OP響樂生活 myfone blog](https://myfone.blog/tech-news/news6-chatgpt-gif-2611010/)

**Prompt**

```text
請幫我生成一張復古像素風格（Pixel Art）的動態 GIF：畫面中央是一隻戴著耳機的橘貓，坐在雨天的咖啡館窗邊，雙手在筆電上規律敲鍵盤，旁邊有一杯熱咖啡冒著縷縷輕煙，背景窗戶有緩緩流下的雨滴，請確保動畫能流暢循環播放（Seamless loop）。
```

`pixel-art` `cat` `lofi` `rain` `cafe`

### 12. 8-bit Ox Walk Cycle Sprite

<img src="gifs/pixel-ox-walk-cycle.gif" alt="8-bit Ox Walk Cycle Sprite" width="360">

<sub>8 frames · 480×480 · 0.8s · GPT Image 2.6</sub>

📌 **Source:** [Oxen.ai on Oxen.ai Blog](https://ghost.oxen.ai/gpt-image-26/)

**Prompt**

```text
An 8-bit pixel art sprite of a stocky brown ox with a tiny yoke,
walking in place from left to right. Classic side-scrolling game walk
cycle, flat sky blue background, crisp pixels, no blur.
```

`pixel-art` `sprite` `walk-cycle` `game`

**[See all 110 prompts in this category →](categories/pixel-ui.md)**

## Science & Explainers

The 12 newest of 30 prompts in this category. [See all 30 →](categories/explainers.md)

### 1. How the Moon Makes Tides

<img src="gifs/moon-tides-pull-explainer.gif" alt="How the Moon Makes Tides" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Simple flat science diagram, the Moon slowly circles a blue Earth and a light blue ocean bulge stretches toward the Moon and follows it around, small arrows show the pull, clean white background, fixed camera, no cuts, no zoom.
```

`tides` `moon` `science` `diagram`

### 2. Greenhouse Effect

<img src="gifs/greenhouse-effect-heat-trap-explainer.gif" alt="Greenhouse Effect" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A clean flat science diagram of the Earth's surface under a thin atmosphere layer, yellow sunlight arrows pass down through it, red heat arrows rise from the ground and some bounce back down off the layer while the ground glows warmer, no text, fixed camera, no cuts, no zoom.
```

`science` `climate` `diagram` `explainer`

### 3. Day and Night on Earth

<img src="gifs/earth-day-night-terminator-explainer.gif" alt="Day and Night on Earth" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A clean flat educational animation of the Earth rotating slowly in space with the sunlit half bright and the night half dark, a small pin marker on the surface moving from day into night, simple labels "Day" and "Night", fixed camera, no cuts, no zoom.
```

`earth` `rotation` `day night` `science`

### 4. Volcano Cutaway: Magma Rises

<img src="gifs/volcano-magma-chamber-explainer.gif" alt="Volcano Cutaway: Magma Rises" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A clean flat cutaway diagram of a volcano on a light background: an orange magma chamber deep underground glows and pulses, magma rises steadily up the central vent, and small puffs of grey ash drift out of the crater at the top. Simple educational infographic style with no text labels, fixed camera, no cuts, no zoom.
```

> 💡 **Tip:** Asking for "no text labels" keeps the video model from inventing garbled captions on diagrams.

`volcano` `diagram` `science` `cutaway` `education`

### 5. Convection in a Pot of Water

<img src="gifs/heat-convection-pot-explainer.gif" alt="Convection in a Pot of Water" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 6. Lemon Battery Lights an LED

<img src="gifs/lemon-battery-led-explainer.gif" alt="Lemon Battery Lights an LED" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 7. Bee Pollination

<img src="gifs/bee-pollination-flower-explainer.gif" alt="Bee Pollination" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

### 8. How a Snowflake Grows

<img src="gifs/snowflake-hexagon-growth-explainer.gif" alt="How a Snowflake Grows" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat vector science illustration on a dark navy background: a tiny ice dot in the center grows into a six-armed snowflake, each arm extending outward at the same time and sprouting symmetrical side branches. Clean white and icy blue lines, minimal infographic style, fixed camera, no cuts, no zoom.
```

`science` `snowflake` `crystal` `explainer`

### 9. Earth Tilt and Seasons

<img src="gifs/earth-axial-tilt-seasons.gif" alt="Earth Tilt and Seasons" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Simple flat diagram on a dark navy background: a glowing yellow Sun in the center and a tilted Earth circling it on a thin elliptical path, the Earth's axis staying pointed the same way so the lit half shifts between the northern and southern hemispheres. No text labels, fixed camera.
```

`earth` `seasons` `astronomy` `diagram`

### 10. Moon Phases Orbit Explainer

<img src="gifs/moon-phases-orbit-explainer.gif" alt="Moon Phases Orbit Explainer" width="360">

<sub>16 frames · 308×308 · 1.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
Simple flat diagram on a navy background with the Earth in the center and the Moon circling it, the sunlit half of the Moon shifting so its visible shape cycles from new to full and back.
```

`moon` `astronomy` `diagram` `science`

### 11. Magnetic Field Lines Forming

<img src="gifs/magnet-field-lines.gif" alt="Magnetic Field Lines Forming" width="360">

<sub>16 frames · 309×309 · 1.9s · gpt-image-2.6 · generated 2026-11-29</sub>

**Prompt**

```text
Simple science diagram of a red and blue bar magnet on white paper: scattered iron filings slide into curved field lines from pole to pole, and four small compass needles around it turn to point along the lines. Labels "N" and "S" on the ends, clean textbook style.
```

`physics` `magnet` `science` `diagram`

### 12. How a Submarine Dives and Surfaces

<img src="gifs/submarine-dive-surface-explainer.gif" alt="How a Submarine Dives and Surfaces" width="360">

<sub>8 frames · 358×540 · 2.8s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [谭世隆 on Zhihu](https://zhuanlan.zhihu.com/p/2102475589890454799)

**Prompt**

```text
创建一个Gif，用动画的形式描绘潜水艇的上升与下沉的原理
```

`science` `submarine` `buoyancy` `diagram` `chinese`

**[See all 30 prompts in this category →](categories/explainers.md)**

## Holidays & Greetings

The 12 newest of 28 prompts in this category. [See all 28 →](categories/holidays.md)

### 1. Pop-up Holiday Card

<img src="gifs/holiday-popup-card-tree-open.gif" alt="Pop-up Holiday Card" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A red paper greeting card on a wooden table opens by itself and a paper pine tree pops up from the fold, little paper stars spring out around it, warm cozy light, papercraft style, fixed camera, no cuts, no zoom.
```

`holiday card` `pop-up` `christmas` `papercraft`

### 2. Christmas Cracker Pop

<img src="gifs/christmas-cracker-pull-pop.gif" alt="Christmas Cracker Pop" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
Two mittened hands pull a striped red and gold Christmas cracker from both ends until it pops open, sending out a paper crown, tiny stars and confetti over a wooden table, warm flat illustration, fixed camera, no cuts, no zoom.
```

`christmas` `cracker` `confetti` `holiday`

### 3. Gingerbread Man Waving

<img src="gifs/gingerbread-man-wave-greeting.gif" alt="Gingerbread Man Waving" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A smiling gingerbread man with white icing details waves one arm cheerfully and bounces slightly, a small red scarf fluttering, with the words "Happy Holidays" in simple icing-style letters below, flat festive illustration on a warm red background, fixed camera, no cuts, no zoom.
```

`gingerbread` `holiday` `greeting` `christmas`

### 4. Stockings Sway Above the Fireplace

<img src="gifs/stocking-mantel-sway-firelight.gif" alt="Stockings Sway Above the Fireplace" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
Three knitted holiday stockings in red, green and cream hanging in a row from a wooden mantel, swaying slightly from side to side while warm firelight from below flickers across them and a string of small warm lights along the mantel twinkles. Cozy flat illustration, wide frame, fixed camera, no cuts, no zoom.
```

`christmas` `stockings` `fireplace` `cozy` `holiday`

### 5. Gingerbread House Lights Up

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="Gingerbread House Lights Up" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 6. Front Door Wreath Bell Jingle

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="Front Door Wreath Bell Jingle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

### 7. Winter Solstice Tangyuan

<img src="gifs/winter-solstice-tangyuan-bowl.gif" alt="Winter Solstice Tangyuan" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Close-up of a white porcelain bowl of pink and white glutinous rice balls in clear sweet soup on a wooden table, a ceramic spoon slowly lifting one rice ball out of the soup while soft steam rises. Warm winter evening light, fixed camera, no cuts, no zoom.
```

`winter-solstice` `tangyuan` `chinese-festival` `steam`

### 8. Holiday Mailbox Letters

<img src="gifs/red-mailbox-holiday-letters.gif" alt="Holiday Mailbox Letters" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Claymation scene of a small round red mailbox standing in fresh snow, its front flap popping open and three little white envelopes with red wax seals fluttering out and up into the falling snow. Warm cozy holiday lighting, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `mailbox` `claymation`

### 9. Paper Star Lantern Spin

<img src="gifs/paper-star-lantern-glow-spin.gif" alt="Paper Star Lantern Spin" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
A folded white paper star lantern hanging in a dark window, slowly rotating on its string, warm candlelight inside glowing through the paper and casting soft star-shaped shadows on the wall. Winter evening, fixed camera, no cuts, no zoom.
```

`lantern` `star` `holiday` `winter`

### 10. Glass Bauble Sway

<img src="gifs/glass-bauble-branch-sway.gif" alt="Glass Bauble Sway" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Close-up of a single deep red glass bauble hanging from a frosted pine branch, swaying gently side to side, warm string lights blurred into bokeh behind it, a small glint of light sliding across the glass surface. Cozy Christmas mood, fixed camera, no cuts, no zoom.
```

`christmas` `ornament` `bauble` `holiday`

### 11. Christmas Cookie Sprinkles

<img src="gifs/christmas-cookie-sprinkle-shake.gif" alt="Christmas Cookie Sprinkles" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Top-down view of a star-shaped sugar cookie with white icing on a red checkered cloth, colorful sprinkles falling from above and bouncing onto the icing. Fixed camera, no cuts, no zoom.
```

`christmas` `cookie` `baking` `holiday`

### 12. Kinara Candles Glow

<img src="gifs/kinara-candles-glow.gif" alt="Kinara Candles Glow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Flat warm illustration of a wooden candle holder with seven candles, three red, one black and three green, standing on a woven mat; the flames flicker softly and a gentle golden glow pulses on the wall behind. Fixed camera, no cuts, no zoom, no text.
```

`kwanzaa` `candles` `holiday` `warm`

**[See all 28 prompts in this category →](categories/holidays.md)**

## Product Showcase

The 12 newest of 30 prompts in this category. [See all 30 →](categories/product.md)

### 1. Wooden Music Box Opening

<img src="gifs/music-box-lid-open-gears-product.gif" alt="Wooden Music Box Opening" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Product shot of a polished walnut music box on a cream backdrop, its lid slowly lifts open and a small brass cylinder inside starts turning while tiny gold music notes float up, soft studio light, fixed camera, no cuts, no zoom.
```

`music box` `product` `wood` `gift`

### 2. Ski Goggles Lens Shine

<img src="gifs/ski-goggles-lens-reflection-product.gif" alt="Ski Goggles Lens Shine" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A pair of unbranded ski goggles with a mirrored orange lens rests on fresh snow, the reflection of a blue mountain ridge slides across the lens while a few snowflakes drift down, crisp studio product shot, fixed camera, no cuts, no zoom.
```

`product` `ski goggles` `winter` `reflection`

### 3. Sneaker Slow Turntable

<img src="gifs/sneaker-sole-spin-product-shot.gif" alt="Sneaker Slow Turntable" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A single white-and-mint running sneaker floats centered on a seamless light gray studio background and rotates slowly on its vertical axis, soft shadow beneath, clean commercial product lighting, fixed camera, no cuts, no zoom.
```

`sneaker` `product` `turntable` `studio`

### 4. Mechanical Watch Movement Macro

<img src="gifs/mechanical-watch-gears-tick-macro.gif" alt="Mechanical Watch Movement Macro" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A macro product shot of an open mechanical watch movement on a dark slate surface, brass gears turning slowly, the balance wheel swinging back and forth in a steady rhythm, and a small highlight gliding across the polished steel bridges. Studio lighting, shallow depth of field, fixed camera, no cuts, no zoom.
```

`watch` `gears` `macro` `product` `luxury`

### 5. Camera Lens Aperture Blades

<img src="gifs/camera-lens-aperture-blades-close.gif" alt="Camera Lens Aperture Blades" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Front close-up product shot of a black camera lens on a dark grey background, the metal aperture blades inside slowly close from wide open to a small hexagon and then open back up, a soft studio highlight sliding across the front glass. Sleek, minimal, high contrast, fixed camera, no cuts, no zoom.
```

`camera` `lens` `aperture` `product` `tech`

### 6. Gooseneck Kettle Pour-Over

<img src="gifs/gooseneck-kettle-pour-over-drip.gif" alt="Gooseneck Kettle Pour-Over" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Minimal product shot of a matte black gooseneck kettle pouring a thin steady stream of hot water in a slow circle into a white ceramic pour-over dripper on a clear glass carafe, coffee drips into the carafe below and a little steam rises. Warm beige studio background, soft side light, photorealistic, fixed camera, no cuts, no zoom.
```

`product` `coffee` `kettle` `pour-over`

### 7. Aroma Diffuser Mist

<img src="gifs/amber-glass-diffuser-mist.gif" alt="Aroma Diffuser Mist" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Product shot of an amber glass essential oil diffuser with a light wood base on a linen-covered shelf, a soft column of white mist rising and curling from its top while a warm glow pulses in the base. Calm spa mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`product` `diffuser` `home` `mist`

### 8. Knit Beanie Turntable

<img src="gifs/knit-beanie-pompom-turntable.gif" alt="Knit Beanie Turntable" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Clean product shot of a chunky cream knit beanie with a fluffy oatmeal pom-pom slowly rotating on a light grey turntable, the pom-pom bouncing gently with each turn. Soft diffused studio light, plain warm grey background, fixed camera, no cuts, no zoom.
```

`product` `beanie` `knitwear` `turntable`

### 9. Fountain Pen Ink Drop

<img src="gifs/fountain-pen-turntable-ink-drop.gif" alt="Fountain Pen Ink Drop" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Clean product shot of a navy blue fountain pen with a gold nib lying on a slowly rotating white turntable, a single drop of ink forming at the nib tip and falling onto a sheet of cream paper. Soft studio lighting, fixed camera, no cuts, no zoom.
```

`pen` `stationery` `product` `turntable`

### 10. Tumbler Ice Clink

<img src="gifs/insulated-tumbler-ice-clink.gif" alt="Tumbler Ice Clink" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Clean product shot of a sage green stainless steel tumbler on a light stone pedestal, ice cubes dropping into it from above with small water droplets splashing, condensation beads forming on the sides. Studio lighting, fixed camera, no cuts, no zoom.
```

`tumbler` `drinkware` `product` `ice`

### 11. Glass Candle Jar Flicker

<img src="gifs/glass-candle-jar-flicker.gif" alt="Glass Candle Jar Flicker" width="360">

<sub>16 frames · 309×309 · 1.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A frosted amber glass candle jar with a blank cream label on a light oak table, the flame flickering softly and casting a warm glow that pulses on the wall behind it.
```

`candle` `product` `home decor` `warm light`

### 12. Wireless Charger Ring Glow

<img src="gifs/wireless-charger-ring-glow.gif" alt="Wireless Charger Ring Glow" width="360">

<sub>9 frames · 412×414 · 1.6s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A smartphone resting on a round white wireless charging pad on a light oak desk, a soft blue ring of light pulsing around the edge of the pad, clean studio lighting.
```

`charger` `wireless` `tech` `product`

**[See all 30 prompts in this category →](categories/product.md)**

## Food & Drinks

The 12 newest of 30 prompts in this category. [See all 30 →](categories/food.md)

### 1. Chocolate Lava Cake

<img src="gifs/chocolate-lava-cake-spoon-ooze.gif" alt="Chocolate Lava Cake" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Close-up of a chocolate lava cake on a white plate dusted with powdered sugar, a spoon presses into it and warm molten chocolate slowly oozes out onto the plate, soft restaurant light, fixed camera, no cuts, no zoom.
```

`chocolate` `dessert` `food` `lava cake`

### 2. Tea Leaves Unfurling

<img src="gifs/tea-leaves-unfurl-glass-pot.gif" alt="Tea Leaves Unfurling" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Close-up of a clear glass teapot on a wooden table, hot water swirls inside as rolled green tea leaves slowly unfurl and drift down while the water turns pale gold, soft window light, fixed camera, no cuts, no zoom.
```

`tea` `glass` `food` `macro`

### 3. Takoyaki Flip

<img src="gifs/takoyaki-pan-pick-flip.gif" alt="Takoyaki Flip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
Close-up of a round cast iron takoyaki pan where two thin picks flip the golden batter balls one after another, steam rising and batter sizzling, appetizing flat illustration, fixed camera, no cuts, no zoom.
```

`takoyaki` `street food` `sizzle` `cooking`

### 4. Ramen Noodles Lifted With Chopsticks

<img src="gifs/ramen-bowl-steam-noodle-lift.gif" alt="Ramen Noodles Lifted With Chopsticks" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A close-up of a steaming bowl of ramen with a soft egg and green onions, chopsticks lift a bundle of noodles slowly upward while steam curls off the broth, warm moody lighting on a wooden counter, fixed camera, no cuts, no zoom.
```

`ramen` `noodles` `steam` `food`

### 5. Crème Brûlée Spoon Crack

<img src="gifs/creme-brulee-spoon-crack.gif" alt="Crème Brûlée Spoon Crack" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A close-up of a crème brûlée in a white ramekin on a wooden table, a silver spoon taps the caramelized sugar top and it cracks into glossy amber shards, revealing the pale creamy custard underneath. Warm soft light, shallow depth of field, fixed camera, no cuts, no zoom.
```

`dessert` `creme brulee` `food` `close-up` `crack`

### 6. Roasted Sweet Potato Split Open

<img src="gifs/roasted-sweet-potato-split-steam.gif" alt="Roasted Sweet Potato Split Open" width="360">

<sub>32 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a roasted sweet potato with dark caramelized skin resting on brown paper on a wooden table, two hands in grey knit gloves gently break it in half to reveal bright orange fluffy flesh, and a soft swirl of steam rises from the middle. Warm winter street-food mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`sweet potato` `street food` `winter` `steam` `food`

### 7. Mulled Wine Stir

<img src="gifs/mulled-wine-orange-star-anise-stir.gif" alt="Mulled Wine Stir" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Glass mug of deep red mulled wine on a wooden table with an orange slice, a star anise and a cinnamon stick floating on top, a cinnamon stick slowly stirs the drink in a circle and the orange slice turns with the swirl while steam rises. Warm candlelit background with soft bokeh, cozy food photography, fixed camera, no cuts, no zoom.
```

`food` `drink` `winter` `mulled-wine`

### 8. Churros Sugar Dusting

<img src="gifs/churros-cinnamon-sugar-dust.gif" alt="Churros Sugar Dusting" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Three golden ridged churros on brown paper next to a small cup of chocolate sauce, a sprinkle of cinnamon sugar falling from above and settling on the churros in a glittering shower. Warm cafe lighting, close-up, fixed camera, no cuts, no zoom.
```

`food` `churros` `dessert` `sugar`

### 9. Strawberry Daifuku Cut

<img src="gifs/strawberry-daifuku-knife-cut.gif" alt="Strawberry Daifuku Cut" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Close-up of a round white strawberry daifuku on a small black slate plate, a knife slicing slowly down through the middle and the two halves parting to reveal a whole red strawberry wrapped in smooth red bean paste. Soft natural light, fixed camera, no cuts, no zoom.
```

`food` `mochi` `japanese-dessert` `strawberry`

### 10. Cheese Fondue Dip

<img src="gifs/cheese-fondue-bread-dip.gif" alt="Cheese Fondue Dip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Small cast iron fondue pot of bubbling melted cheese, a cube of bread on a long fork dipping in and lifting out with a stretchy cheese string, gentle bubbles popping on the surface. Cozy cabin table, warm light, fixed camera, no cuts, no zoom.
```

`fondue` `cheese` `winter` `food`

### 11. Cinnamon Roll Icing Drizzle

<img src="gifs/cinnamon-roll-icing-drizzle.gif" alt="Cinnamon Roll Icing Drizzle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Fresh cinnamon roll on a small ceramic plate, thick white icing drizzling from a spoon above in a slow ribbon and spreading into the swirls, light steam rising. Warm morning light on a wooden table, fixed camera, no cuts, no zoom.
```

`cinnamon-roll` `pastry` `icing` `food`

### 12. Hot Pot Broth Bubbles

<img src="gifs/hotpot-broth-bubble.gif" alt="Hot Pot Broth Bubbles" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Overhead view of a split hot pot, one side red chili broth and the other clear mushroom broth, both bubbling steadily while chopsticks dip a slice of mushroom in and lift it out. Fixed camera, no cuts, no zoom.
```

`hotpot` `soup` `chinese food` `steam`

**[See all 30 prompts in this category →](categories/food.md)**

## Animated Avatars

The 12 newest of 27 prompts in this category. [See all 27 →](categories/avatars.md)

### 1. Alpaca in a Scarf

<img src="gifs/alpaca-scarf-chew-blink-avatar.gif" alt="Alpaca in a Scarf" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A round avatar portrait of a fluffy cream alpaca wearing a striped red scarf, facing the viewer, it chews slowly, blinks once and wiggles its ears, soft flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`alpaca` `avatar` `blink` `cute`

### 2. Puffin in a Bobble Hat

<img src="gifs/puffin-bobble-hat-blink-avatar.gif" alt="Puffin in a Bobble Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A round avatar portrait of a cheerful puffin wearing a teal knitted bobble hat facing the viewer, it blinks twice and tilts its head so the pom-pom swings, soft flat illustration, centered on a plain peach background, fixed camera, no cuts, no zoom.
```

`puffin` `avatar` `blink` `cute`

### 3. Red Panda Head Tilt Avatar

<img src="gifs/red-panda-blink-head-tilt-avatar.gif" alt="Red Panda Head Tilt Avatar" width="360">

<sub>40 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A round avatar portrait of a fluffy red panda facing the viewer, it blinks slowly and tilts its head gently from side to side with ears twitching, soft pastel flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`red panda` `avatar` `blink` `cute`

### 4. Snowy Owl in a Scarf Avatar

<img src="gifs/snowy-owl-scarf-head-turn-avatar.gif" alt="Snowy Owl in a Scarf Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A round avatar-style portrait of a fluffy snowy owl wearing a mustard yellow knitted scarf, centered on a soft teal background, it slowly tilts its head to one side, blinks its big amber eyes, then tilts back upright while a few snowflakes drift past. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`owl` `avatar` `scarf` `winter` `blink`

### 5. Arctic Hare in a Pom-Pom Hat

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="Arctic Hare in a Pom-Pom Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 6. Lynx Earflap Hat Avatar

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="Lynx Earflap Hat Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 7. Hedgehog Mug Sip Avatar

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="Hedgehog Mug Sip Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 8. Fennec Fox Earmuff Avatar

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="Fennec Fox Earmuff Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

### 9. Hamster Chef Nod Avatar

<img src="gifs/hamster-chef-hat-nod-avatar.gif" alt="Hamster Chef Nod Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Round golden hamster in a tall white chef hat, head and shoulders centered on a warm peach background, nodding happily twice with its cheeks puffing out, the hat wobbling. Soft 3D clay style, fixed camera, no cuts, no zoom.
```

`hamster` `chef` `avatar` `nod`

### 10. Chameleon Color Shift Avatar

<img src="gifs/chameleon-beanie-color-shift-avatar.gif" alt="Chameleon Color Shift Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Cute chibi chameleon wearing a mustard knit beanie, head and shoulders centered on a soft mint background, its skin slowly shifting from green to coral to teal while its big round eyes swivel left and right. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`chameleon` `avatar` `color-shift` `cute`

### 11. Snow Leopard Mitten Wave

<img src="gifs/snow-leopard-mitten-wave-avatar.gif" alt="Snow Leopard Mitten Wave" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Round-faced chibi snow leopard wearing red knitted mittens, waving one paw hello and blinking, with soft snowflakes drifting behind it on a pale blue background. Flat cartoon avatar, fixed camera, no cuts, no zoom.
```

`snow leopard` `avatar` `winter` `wave`

### 12. Koala Headphones Nod

<img src="gifs/koala-headphones-nod-avatar.gif" alt="Koala Headphones Nod" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Cute chibi koala wearing chunky yellow headphones, eyes closed, nodding its head to a beat with a small smile, centered on a mint green circle background. Flat cartoon style, fixed camera, no cuts, no zoom.
```

`koala` `avatar` `music` `cute`

**[See all 27 prompts in this category →](categories/avatars.md)**

## Generate them yourself

Use the [ViNano AI API](https://vinano.ai/api-keys): create an API key, submit a GIF task, then poll its status until the GIF URL comes back (25 credits per GIF).

```bash
# 1. Submit a GIF task — the response contains a task "uuid"
curl -X POST https://vinano.ai/api/async-openai-images \
  -H "Authorization: Bearer $VINANO_API_KEY" \
  -F mode=txt2img -F zeakaiModel=gpt-image-2.6-gif -F model="ViNano AI" \
  -F count=1 -F img_size=1k -F aspectRatio=1:1 \
  -F prompt="A cheerful cartoon cat waving hello. Animate it as a short, smooth, seamlessly looping GIF with clear motion between frames."

# 2. Poll until "completed" is true — the GIF URL is in "generated_images_url"
curl "https://vinano.ai/api/task-status?uuid=<uuid>" \
  -H "Authorization: Bearer $VINANO_API_KEY"
```

Or regenerate every example in this repo with the included script (Node 18+):

```bash
git clone https://github.com/ailingqu/awesome-ai-gif-prompts.git && cd awesome-ai-gif-prompts
cp .env.example .env   # fill in VINANO_API_KEY
npm run generate        # only generates prompts without a GIF
npm run build           # rebuilds README.md and README_zh.md
```

## Sources

Entries without a source line were written and generated by us. Entries marked **Source** were collected from X and the web: the prompt and GIF are shown as posted, credited to the creator with a link to the original post, and all rights stay with them. Creators can ask for changes or removal by opening an issue.

## Contributing

New prompts are welcome! Add an entry to `data/prompts.json`, include the GIF you got, and run `npm run build`. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Prompts and example GIFs: [CC BY 4.0](LICENSE). If this list helps you, a ⭐ helps others find it.
