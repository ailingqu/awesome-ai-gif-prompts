# Awesome AI GIF Prompts · 872+ Cases

**English** · [简体中文](README_zh.md)

![prompts](https://img.shields.io/badge/prompts-872-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--27-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated collection of prompts for making **animated GIFs directly with AI** — stickers, reactions, flash cuts, brand reels, ambient loops and pixel art. Our own examples were generated from the exact prompt shown, with no editing; community picks are marked with their source and credited to their creators.

> 🔄 **Updated daily** — 10 new prompts tested by us plus up to 10 credited community picks from X and the web, almost every day. Last update: **2026-12-27**. ⭐ Star or 👀 watch the repo to get new cases.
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
- [Stickers & Reactions](#stickers-reactions) · 277 prompts
- [Flash Cuts & Brand Reels](#flash-cuts-brand-reels) · 105 prompts
- [Ambient Loops](#ambient-loops) · 193 prompts
- [Pixel Art & UI Motion](#pixel-art-ui-motion) · 121 prompts
- [Science & Explainers](#science-explainers) · 35 prompts
- [Holidays & Greetings](#holidays-greetings) · 34 prompts
- [Product Showcase](#product-showcase) · 38 prompts
- [Food & Drinks](#food-drinks) · 38 prompts
- [Animated Avatars](#animated-avatars) · 31 prompts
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

The 12 newest of 277 prompts in this category. [See all 277 →](categories/stickers.md)

### 1. Fox Playing Peekaboo in a Teal Mug

<img src="gifs/fox-peekaboo-teal-mug.gif" alt="Fox Playing Peekaboo in a Teal Mug" width="360">

<sub>7 frames · 480×480 · 1.1s · GPT Image 2.6 Sunburst</sub>

📌 **Source:** [nanoodle on nanoodle](https://nanoodle.com/guide/examples/one-prompt-looping-gif)

**Prompt**

```text
Seven-frame looping sticker of one orange foxwith pointed ears playing peekaboo in a teal mug. The large plain ceramic mug fills the lower half, fixed in exactly the same spot and size in every frame. 1. Mug alone, fox fully hidden inside. 2. Just ear tips. 3. Eyes peeking over the rim. 4. Full happy face and paws high above the rim. 5. Eyes at rim again. 6. Ear tips only. 7. Empty mug looks exactly like frame one. Fixed camera. Bold ink outlines, flat colors, pale cream background. No text, numbers or decorations.
```

`fox` `peekaboo` `mug` `sticker`

### 2. Tabby Nudges a Cookie off the Table

<img src="gifs/orange-tabby-cookie-nudge.gif" alt="Tabby Nudges a Cookie off the Table" width="360">

<sub>12 frames · 358×358 · 3.0s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [rachel on PhotoGrid](https://www.photogrid.app/blog/gpt-image-2-6/)

**Prompt**

```text
Create a funny, seamless looping GIF of a fluffy, round-faced orange tabby cat sitting at a pale wooden kitchen table.

A small cookie rests near the table’s edge. The cat slowly reaches out with one paw and gently pushes the cookie until it falls.

The cat suddenly freezes, opens its eyes wide, and looks straight at the camera with an innocent expression.

Use soft morning light, realistic fur texture, and a cozy pastel kitchen background.

Keep the cat’s face and body consistent. Use a fixed camera, smooth paw movement, and a natural looping transition. Export as a GIF.
```

`tabby` `cookie` `mischief`

### 3. Yellow Mascot Winks and Gives a Thumbs-Up

<img src="gifs/lemon-yellow-wink-ok.gif" alt="Yellow Mascot Winks and Gives a Thumbs-Up" width="360">

<sub>12 frames · 357×356 · 1.9s · GPT Image 2.6</sub>

📌 **Source:** [AI-Bridge Lab on note](https://note.com/doerstokyo_kb/n/nd71142ba2b9b)

**Prompt**

```text
丸い体の黄色いキャラクターが、親指を立てて「OK!」と笑うループGIFを作ってください。背景は白一色にして、キャラクターだけを動かしてください。1コマ目だけでも「OK」の意味が伝わる絵にしてください。
```

`wink` `ok` `thumbs-up` `mascot`

### 4. Teddy Bear Dips Its Head in Apology

<img src="gifs/plush-bear-apology-nod.gif" alt="Teddy Bear Dips Its Head in Apology" width="360">

<sub>6 frames · 480×480 · 1.2s · GPT Image 2.6 Flare</sub>

📌 **Source:** [さくら on AimanaVo](https://aimanavo.com/c/sakuchan/a/bQHKXODwps0zXg)

**Prompt**

```text
やさしいパステルピンクの無地の背景の中央に、茶色いくまのぬいぐるみが正面を向いて座っている、ループするGIF用の画像を作ってください。
動くのはくまの頭だけで、ぺこりとおじぎをして「ごめんね」と謝る動きにします。体と手足と背景は止めたままです。
前半で頭をゆっくり下げ、後半で同じ速さで元の位置に戻ります。いちばん深く下がっているのは真ん中のコマです。
最後のコマは最初のコマと同じ形にして、切れ目なくループさせます。
文字は入れず、実在のキャラクターには似せません。
```

`teddy` `apology` `bow` `plush`

### 5. Plush Fan Waving Two Glow Sticks

<img src="gifs/plush-fan-twin-glow-sticks.gif" alt="Plush Fan Waving Two Glow Sticks" width="360">

<sub>6 frames · 480×480 · 0.9s · GPT Image 2.6 Flare</sub>

📌 **Source:** [さくら on AimanaVo](https://aimanavo.com/c/sakuchan/a/bQHKXODwps0zXg)

**Prompt**

```text
ピンクの髪のデフォルメした女の子のぬいぐるみが、両手に持った水色のペンライトを左右に振るループGIF。背景はうすい紫のグラデーション。動くのは腕とペンライトだけ。最後のコマは最初と同じ。実在の人物には似せない。文字は入れない。
```

`plush` `glowsticks` `cheer`

### 6. Blue Robot Salutes and Signs OK

<img src="gifs/blue-robot-salute-ok.gif" alt="Blue Robot Salutes and Signs OK" width="360">

<sub>9 frames · 412×412 · 1.3s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [WEEL（ウィール）メディア編集部 on WEEL](https://weel.co.jp/media/innovator/chatgpt-gif/)

**Prompt**

```text
社内チャットで使う「了解です！」のリアクションGIFを作ってください。キャラクターは、丸いフォルムの青いロボットのマスコット。笑顔で敬礼したあと、右手でOKサインを出す動きにしてください。背景は白で、継ぎ目なくループするようにしてください。
```

`robot` `salute` `ok` `japanese`

### 7. Armadillo Hides Its Nose

<img src="gifs/armadillo-shy-curl.gif" alt="Armadillo Hides Its Nose" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-27</sub>

**Prompt**

```text
A tiny three-banded armadillo with a honey-colored shell and blush cheeks stands in profile on a plain sky-blue background. It tucks its snout and tail under the shell and curls into a neat ball. Chunky clay sticker with clean rounded plates, centered with a soft contact shadow. Fixed camera, no cuts, no zoom.
```

`armadillo` `shy` `clay` `curl`

### 8. Tiger Through the Ink Ring

<img src="gifs/ink-ring-tiger-leap.gif" alt="Tiger Through the Ink Ring" width="360">

<sub>12 frames · 480×480 · 1.2s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [GifBunny Team on GifBunny](https://gifbunny.com/blog/how-to-make-gifs-with-chatgpt-images-2-6)

**Prompt**

```text
A powerful original orange tiger painted in expressive Chinese ink and
saturated vermilion watercolor, on warm ivory rice paper. One dramatic
leap cycle: crouch low, leap through a black ink ring with forelegs
stretching far forward, land with a sweeping splash of ink beneath the
paws, then gather back into the original crouch as the ink ring reforms.
Strong readable silhouette, muscular full-body action, brushstroke energy
rather than tiny facial motion. Fixed side three-quarter camera, full
tiger and tail always visible with generous margins. Preserve stripe
identity, four legs and coherent anatomy. Background paper stays still
while the ink effects move. Seamless repeating GIF, no calligraphy, text
or logos.
```

`tiger` `ink` `watercolor` `leap`

### 9. Poolside Lifeguard Cat

<img src="gifs/poolside-lifeguard-cat.gif" alt="Poolside Lifeguard Cat" width="360">

<sub>45 frames · 480×480 · 5.4s · Kandinsky Video 1.1</sub>

📌 **Source:** [ai-forever on GitHub](https://github.com/ai-forever/KandinskyVideo#1-text2video)

**Prompt**

```text
A cat wearing sunglasses and working as a lifeguard at a pool.
```

`cat` `sunglasses` `lifeguard` `pool`

### 10. Panda Walking Solo

<img src="gifs/panda-solo-street-stroll.gif" alt="Panda Walking Solo" width="360">

<sub>8 frames · 480×480 · 2.7s · Text2Video-Zero</sub>

📌 **Source:** [Picsart AI Research on GitHub](https://github.com/Picsart-AI-Research/Text2Video-Zero#text-to-video-1)

**Prompt**

```text
A panda walking alone down the street
```

`panda` `walk` `street`

### 11. Tin Robot with a Blinking Chest Lamp

<img src="gifs/tin-robot-waddle-lamp.gif" alt="Tin Robot with a Blinking Chest Lamp" width="360">

<sub>17 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**Prompt**

```text
A playful looping sticker of a chunky retro wind-up tin robot with round rivets, a square head and a little antenna, drawn as a glossy flat illustration with a clean thick white die-cut border. The robot waddles from side to side on the spot and the round lamp on its chest blinks on and off, the motion repeating so the last frame flows back into the first for a seamless loop. Fully transparent background with a real alpha channel, no backdrop, no text, no logos, no brand marks.
```

`robot` `tin toy` `light` `sticker`

### 12. A Sleepy Teapot Blows a Bubble

<img src="gifs/teapot-snooze-steam-bubble.gif" alt="A Sleepy Teapot Blows a Bubble" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-teapot-reactions/README.md)

**Prompt**

```text
A sleepy butter-yellow teapot with a purple lid on lilac. The lid droops like an eyelid and a single round steam bubble swells above the spout, quietly pops, and the character settles back into its starting pose. Screen-printed sticker with thick outlines, fixed framing, no typography, gentle GIF loop.
```

`teapot` `sleepy` `bubble` `sticker`

**[See all 277 prompts in this category →](categories/stickers.md)**

## Flash Cuts & Brand Reels

The 12 newest of 105 prompts in this category. [See all 105 →](categories/flash.md)

### 1. ViNano Clapperboard Snap

<img src="gifs/vinano-clapperboard-snap.gif" alt="ViNano Clapperboard Snap" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-27</sub>

**Prompt**

```text
A matte black film clapperboard stands centered against a solid butter-yellow studio background. The only lettering is "ViNano" in large clear white type on the stationary board. The raised striped top bar snaps shut once, sending two small white impact lines out from the right corner. Bold graphic poster style. Fixed camera, no cuts, no zoom.
```

`vinano` `cinema` `clapperboard` `snap`

### 2. ViNano Stained Glass Glow Reveal

<img src="gifs/vinano-stained-glass-glow-reveal.gif" alt="ViNano Stained Glass Glow Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Ornate geometric stained-glass panel made of cobalt blue, emerald green, and warm amber glass tiles set in a dark wooden frame filling a wide shot. A warm golden backlight sweeps smoothly across the panel from left to right, illuminating crisp bold cream lettering reading "ViNano" in the central medallion before softly dimming back. Fixed front camera, no cuts, no zoom.
```

`brand` `vinano` `stained glass` `reveal` `glow`

### 3. Risograph Sound Garden Collage

<img src="gifs/sound-garden-risograph-collage.gif" alt="Risograph Sound Garden Collage" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sound-garden-risograph/README.md)

**Prompt**

```text
A screen-printed collage of a lime record, a cobalt ficus leaf and a vermilion metronome, arranged like an art-school editorial on ivory stock. Small blocks slide outward in sequence to reveal the objects, then glide back together. Sharp risograph registration, playful layering, fixed page boundaries, no readable type, looping GIF.
```

`risograph` `collage` `editorial` `flash` `loop`

### 4. Citrus Macro Editorial Flash Cuts

<img src="gifs/citrus-macro-editorial-cuts.gif" alt="Citrus Macro Editorial Flash Cuts" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-citrus-macro-rhythm/README.md)

**Prompt**

```text
An editorial rapid-cut GIF of blood-orange pulp, grapefruit membranes and yuzu peel at extreme macro scale. Match each cut along the same diagonal ridge, alternating ruby, blush and ochre in a fixed graphic rhythm. Sharp analog flash and fine film grain. Match the final red frame to the opening; no type.
```

`citrus` `macro` `flash cut` `editorial` `food`

### 5. ViNano Wax Seal Stamp Reveal

<img src="gifs/vinano-wax-seal-stamp-reveal.gif" alt="ViNano Wax Seal Stamp Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Clean studio macro motion graphic on warm cream cotton paper: a glossy crimson round wax seal sits centered with crisp gold embossed lettering "ViNano" in the middle; a soft diagonal beam of warm golden light sweeps smoothly across the glossy wax surface and makes the embossed letters gleam softly before fading back to start. Fixed overhead camera, no cuts, no zoom.
```

`vinano` `wax seal` `brand` `reveal` `flash`

### 6. ViNano Snow Globe Reveal

<img src="gifs/vinano-snowglobe-shimmer-reveal.gif" alt="ViNano Snow Globe Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A clear glass snow globe resting on a polished walnut base against a dark cozy backdrop; swirling white snowflakes part gently inside the dome to reveal the clean warm-gold 3D word "ViNano" floating centered inside, soft bokeh lights behind, fixed camera, no cuts, no zoom.
```

`vinano` `snow globe` `text reveal` `winter` `brand`

### 7. ViNano in Cocoa Foam

<img src="gifs/vinano-cocoa-foam-letters.gif" alt="ViNano in Cocoa Foam" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Top-down view of a mug of hot cocoa, marshmallows drift aside and the word "ViNano" gently forms in white foam on the surface while steam rises, warm cafe light, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `cocoa` `winter`

### 8. ViNano Frost Wipe Reveal

<img src="gifs/vinano-frost-wipe-window-reveal.gif" alt="ViNano Frost Wipe Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A frosted window glass fills the frame, a mittened hand wipes across it once, revealing the word "ViNano" glowing in warm golden light behind the glass, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `frost` `winter`

### 9. ViNano Revealed Under Snow

<img src="gifs/vinano-snow-brush-reveal.gif" alt="ViNano Revealed Under Snow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A top-down view of a smooth layer of fresh white snow covering a dark wooden board, a gloved hand sweeps across from left to right and brushes the snow away, revealing the word "ViNano" carved in clean bold letters underneath. Crisp winter daylight, fixed camera, no cuts, no zoom.
```

`brand` `logo reveal` `snow` `text` `winter`

### 10. ViNano Neon Sign Flickers On

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano Neon Sign Flickers On" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 11. ViNano Paper Fold Reveal

<img src="gifs/vinano-paper-fold-reveal.gif" alt="ViNano Paper Fold Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 12. Silver Balloon Thank You

<img src="gifs/silver-balloon-thank-you.gif" alt="Silver Balloon Thank You" width="360">

<sub>30 frames · 480×270 · 3.0s · Gemini</sub>

📌 **Source:** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**Prompt**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

**[See all 105 prompts in this category →](categories/flash.md)**

## Ambient Loops

The 12 newest of 193 prompts in this category. [See all 193 →](categories/loops.md)

### 1. Bell Buoy in Winter Swell

<img src="gifs/harbor-bell-buoy-rock.gif" alt="Bell Buoy in Winter Swell" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-27</sub>

**Prompt**

```text
A solitary red bell buoy sits in the middle of a slate-blue winter harbor. A low swell tips the buoy to one side, and the little brass bell inside its open frame swings the opposite way. Distant snow-covered breakwater held still. Wide gouache seascape with crisp red reflections. Fixed camera, no cuts, no zoom.
```

`winter` `harbor` `buoy` `gouache`

### 2. Red Crater on a Ringed Planet

<img src="gifs/ringed-planet-red-crater.gif" alt="Red Crater on a Ringed Planet" width="360">

<sub>16 frames · 480×480 · 1.6s · GPT Image 2.6</sub>

📌 **Source:** [Image-2 Team on Image-2](https://image-2.net/blog/gpt-image-2-6-gif-animation-tutorial/)

**Prompt**

```text
Looping GIF animation of a small cartoon planet with a tilted ring, rotating in place on a deep navy starry background.
Flat illustration. A large red crater-spot on the planet's surface clearly travels from the left edge of the planet to the right edge across the frames, so the rotation is easy to see.
The planet and ring stay centered and the same size.
The last frame matches the first frame so the loop is seamless. No text.
```

`planet` `ring` `space` `illustration`

### 3. Panda Settles on a Log Platform

<img src="gifs/panda-rests-on-logs.gif" alt="Panda Settles on a Log Platform" width="360">

<sub>54 frames · 480×270 · 5.4s · Open-Sora 2.0</sub>

📌 **Source:** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**Prompt**

```text
A panda bear with distinct black patches climbs and rests on a wooden log platform amid lush, natural foliage.
```

`panda` `logs` `forest` `rest`

### 4. Mushroom Disco in the Woods

<img src="gifs/forest-mushroom-disco.gif" alt="Mushroom Disco in the Woods" width="360">

<sub>65 frames · 288×512 · 5.4s · Open-Sora 2.0</sub>

📌 **Source:** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**Prompt**

```text
A group of anthropomorphic mushrooms having a disco party in the middle of a dark enchanted forest, with glowing neon lights and exaggerated dance moves, their smooth textures and reflective surfaces emphasizing a comical 3D look.
```

`forest` `mushrooms` `disco` `glow`

### 5. Chestnut Horse on a Misty Street

<img src="gifs/chestnut-horse-misty-street.gif" alt="Chestnut Horse on a Misty Street" width="360">

<sub>8 frames · 480×480 · 2.7s · Text2Video-Zero</sub>

📌 **Source:** [Picsart AI Research on GitHub](https://github.com/Picsart-AI-Research/Text2Video-Zero#text-to-video-1)

**Prompt**

```text
A horse galloping on a street
```

`horse` `gallop` `street` `mist`

### 6. Sunflowers Seen from Below

<img src="gifs/sunflower-field-low-angle.gif" alt="Sunflowers Seen from Below" width="360">

<sub>16 frames · 480×480 · 2.0s · Open-Sora 1.0</sub>

📌 **Source:** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**Prompt**

```text
The vibrant beauty of a sunflower field. The sunflowers, with their bright yellow petals and dark brown centers, are in full bloom, creating a stunning contrast against the green leaves and stems. The sunflowers are arranged in neat rows, creating a sense of order and symmetry. The sun is shining brightly, casting a warm glow on the flowers and highlighting their intricate details. The video is shot from a low angle, looking up at the sunflowers, which adds a sense of grandeur and awe to the scene. The sunflowers are the main focus of the video, with no other objects or people present. The video is a celebration of nature's beauty and the simple joy of a sunny day in the countryside.
```

`sunflowers` `field` `sunshine` `summer`

### 7. Surf Below the Coastal Cliffs

<img src="gifs/surf-below-coastal-cliffs.gif" alt="Surf Below the Coastal Cliffs" width="360">

<sub>16 frames · 480×480 · 2.0s · Open-Sora 1.0</sub>

📌 **Source:** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**Prompt**

```text
A soaring drone footage captures the majestic beauty of a coastal cliff, its red and yellow stratified rock faces rich in color and against the vibrant turquoise of the sea. Seabirds can be seen taking flight around the cliff's precipices. As the drone slowly moves from different angles, the changing sunlight casts shifting shadows that highlight the rugged textures of the cliff and the surrounding calm sea. The water gently laps at the rock base and the greenery that clings to the top of the cliff, and the scene gives a sense of peaceful isolation at the fringes of the ocean. The video captures the essence of pristine natural beauty untouched by human structures.
```

`coast` `cliffs` `waves` `aerial`

### 8. Molten Metal in the Foundry

<img src="gifs/foundry-molten-iron-pour.gif" alt="Molten Metal in the Foundry" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**Prompt**

```text
A dark iron foundry: a heavy steel ladle tips and a glowing stream of molten metal pours into a sand mould below, a continuous fountain of bright orange sparks spitting off the falling stream and skittering across the cast-iron floor, heat haze rippling above the metal, deep shadows on the sooty brick walls behind. The pour runs steadily and the shower of sparks keeps cascading, so the last frame flows back into the first for a seamless loop. Gritty industrial realism, hard rim light from the molten glow. No people, no text, no logos, no brand marks, no readable signage.
```

`foundry` `molten metal` `sparks` `industrial`

### 9. Arctic Hare Looks Up at the Aurora

<img src="gifs/arctic-hare-aurora-diorama.gif" alt="Arctic Hare Looks Up at the Aurora" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-hare-under-aurora/README.md)

**Prompt**

```text
A white arctic hare beside frosted spruce seedlings turns its head upward while a ribbon of green aurora passes behind it. Its ears pick up, relax, then sink back to the first pose as slow snowflakes drift. Tactile paper-layer diorama, purple night, stationary scene, no words, ambient repeat.
```

`hare` `aurora` `snow` `paper art`

### 10. Felt Sheep by the Stove

<img src="gifs/felt-sheep-quilt-stove.gif" alt="Felt Sheep by the Stove" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sheep-in-a-cabin/README.md)

**Prompt**

```text
A hand-sewn felt sheep sleeps in a wicker chair beneath a teal quilt, beside a small iron stove. Breathe life into the quilt with slow rises and falls and let a warm stove glow flicker gently. Still camera at floor level, real felt texture, no typography, subtle square looping GIF.
```

`felt` `sheep` `stove` `cabin`

### 11. Brass Desk Orrery Study Loop

<img src="gifs/brass-orrery-study-lamp-loop.gif" alt="Brass Desk Orrery Study Loop" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Miniature antique brass desktop orrery with tiny painted marble planets orbiting steadily around a small glowing brass sun on a dark walnut study desk beside a warm vintage reading lamp, deep twilight library shelves softly blurred behind. Only the brass gear rings and miniature planets turn smoothly while everything else stays still. Fixed wide camera, no cuts, no zoom, no text.
```

`orrery` `brass` `study` `ambient` `loop`

### 12. Alpine Ruby Funicular in Fog

<img src="gifs/alpine-funicular-dawn-fog.gif" alt="Alpine Ruby Funicular in Fog" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-red-train-in-fog/README.md)

**Prompt**

```text
A little ruby funicular crosses an alpine viaduct at dawn; mist parts as its warm windows pass between two black pines. Let a dense bank of fog obscure the track at the end and reopen onto the starting view. Charcoal and gouache, textured cool palette, no signage, wide locked camera, short loop.
```

`train` `funicular` `alpine` `fog` `gouache`

**[See all 193 prompts in this category →](categories/loops.md)**

## Pixel Art & UI Motion

The 12 newest of 121 prompts in this category. [See all 121 →](categories/pixel-ui.md)

### 1. Strawberry Hat Hop in a Pixel Garden

<img src="gifs/pixel-strawberry-hat-hop.gif" alt="Strawberry Hat Hop in a Pixel Garden" width="360">

<sub>12 frames · 358×358 · 2.0s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [rachel on PhotoGrid](https://www.photogrid.app/blog/gpt-image-2-6/)

**Prompt**

```text
Create an adorable animated pixel art GIF featuring
an original tiny Japanese kawaii character.

Character:
A chubby little pixel girl with rosy cheeks,
a large strawberry-shaped hat, a butter-yellow
pinafore dress, and tiny brown shoes.

Scene:
A dreamy pastel pink garden with a small white
flower, soft cream-colored ground, and delicate
pixel decorations.

Animation:
The little girl bends her knees, jumps happily
into the air, and lands with a soft bounce.
Her strawberry hat bobs gently, her dress sways,
and the nearby flower wiggles.

Style:
Charming Japanese indie-game pixel art,
crisp 16-bit-inspired pixels, pastel colors,
expressive character animation, and cozy
retro-game aesthetics.

Create a seamless looping animated GIF,
approximately 2 seconds long.

Use 12 distinct animation frames.
Keep the character design consistent.
Fixed camera, square 1:1 composition.

No text, no watermark, no realistic textures.
Deliver an actual animated GIF.
```

`pixel` `strawberry` `jump` `garden`

### 2. Pixel Ball Hits the High Ring

<img src="gifs/pixel-arcade-skeeball.gif" alt="Pixel Ball Hits the High Ring" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-27</sub>

**Prompt**

```text
A straight-on 16-bit arcade ball ramp fills a dark violet cabinet. One lime ball rolls up the center lane, hops off the lip and drops neatly through the small top ring. The rim flashes yellow on contact. Symmetrical stepped scoring rings, chunky pixels, no lettering or scores. Fixed camera, no cuts, no zoom.
```

`pixel` `arcade` `ball` `ramp`

### 3. Pixel Brass Gramophone Music Icon

<img src="gifs/pixel-gramophone-notes-icon.gif" alt="Pixel Brass Gramophone Music Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Crisp 16-bit retro pixel art vintage wooden gramophone with a curved brass horn centered on a solid deep indigo background. The black vinyl disc spins gently while two bright golden pixel eighth-notes drift upward out of the brass horn and fade out cleanly. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `gramophone` `music` `ui` `icon`

### 4. Pixel Acorn Mushroom Guardian

<img src="gifs/pixel-acorn-mushroom-guardian.gif" alt="Pixel Acorn Mushroom Guardian" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-mushroom-guardian/README.md)

**Prompt**

```text
A side-on pixel sprite of a squat mushroom guardian wearing an acorn-shell helmet, on a solid midnight field. It crouches, springs upward, releases a ring of three amber spore pixels and lands in its starting stance. Limited jade and gold palette, consistent scale, crisp edges, no game interface, square loop.
```

`pixel art` `sprite` `mushroom` `game` `loop`

### 5. Pixel Bicycle Courier Pedaling

<img src="gifs/pixel-bicycle-courier-cycle.gif" alt="Pixel Bicycle Courier Pedaling" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-courier-cycle/README.md)

**Prompt**

```text
A side-view pixel sprite of a teal-clad courier on a small orange bicycle, pedaling in place with a satchel bouncing behind the shoulder. Show a clean leg and wheel cycle on a single solid dark-plum field. Retro handheld game palette, crisp pixels, a fixed center point, no platform, UI or type; loop.
```

`pixel art` `sprite` `bicycle` `courier` `loop`

### 6. Pixel Floppy Disk Save Icon

<img src="gifs/pixel-floppy-disk-save-icon.gif" alt="Pixel Floppy Disk Save Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Crisp 16-bit pixel art UI icon centered on a solid dark-navy background: a retro teal floppy disk whose silver metal shutter slides open cleanly to the right, a small bright green pixel checkmark flashes above the disk, and the shutter glides smoothly back closed. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `floppy disk` `save` `ui` `icon`

### 7. Starlight Crystal Shield Sprite

<img src="gifs/starlight-crystal-shield-sprite.gif" alt="Starlight Crystal Shield Sprite" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-starlight-shield-loop/README.md)

**Prompt**

```text
A small cyan diamond crystal hovers at the center of a dark plum field. Four pixel sparks draw an octagonal ring of starlight around it, flash once, then retract into the diamond. Keep the center locked, sharp 16-bit sprite effect, high-contrast silhouette, seamless looping GIF, no text.
```

`pixel art` `crystal` `shield` `vfx` `sprite`

### 8. Confetti Checkmark Button Feedback

<img src="gifs/confetti-checkmark-button-ui.gif" alt="Confetti Checkmark Button Feedback" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-confetti-stamp-feedback/README.md)

**Prompt**

```text
A round apricot button with a simple cream checkmark presses inward, rebounds, and sends five flat confetti diamonds outward before they fade. Keep the icon centered and readable, photographed as nothing: this is a flat two-dimensional microinteraction on pale lavender, with no labels. Return to the unpressed button in a loop.
```

`ui` `microinteraction` `button` `checkmark` `confetti`

### 9. Arcade Starting Lights Countdown

<img src="gifs/arcade-start-light-racers.gif" alt="Arcade Starting Lights Countdown" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-arcade-start-light/README.md)

**Prompt**

```text
A low-resolution arcade starting-light animation: three bright red bulbs above a navy track turn off in order, one lime bulb lights, and two little racers launch from either side. A brisk scan-line wipe resets the scene on the last beat. Original 16-bit pixel art, no lettering, no borrowed game UI.
```

`pixel art` `arcade` `racing` `countdown` `16-bit`

### 10. Pixel Radar Sweep Icon

<img src="gifs/pixel-radar-sweep-blip-icon.gif" alt="Pixel Radar Sweep Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Retro 16-bit pixel art UI icon of a round dark-green radar screen centered on a deep navy background; a bright neon-green sweep line rotates steadily clockwise over the grid, lighting up two tiny glowing target blips that softly fade, crisp square pixels, no text, fixed camera, no cuts, no zoom.
```

`pixel art` `radar` `ui` `icon` `retro`

### 11. Pixel Greenhouse Sprinkler

<img src="gifs/pixel-greenhouse-sprinkler.gif" alt="Pixel Greenhouse Sprinkler" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-greenhouse-sprinkler/README.md)

**Prompt**

```text
A cozy pixel-art greenhouse at dusk: mint roof panes, terra-cotta pots and a tiny sprinkler rotating above a shelf of seedlings. The sprinkler sprays a few bright pixels in two directions and returns to its first angle. Stable scene, limited 16-bit palette, crisp square pixels, no text, seamless loop.
```

`pixel art` `greenhouse` `sprinkler` `16-bit` `loop`

### 12. Pixel Snow Day Weather Icon

<img src="gifs/pixel-snow-day-weather-icon.gif" alt="Pixel Snow Day Weather Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Pixel art weather app icon, a puffy white cloud bobs gently while small square snowflakes fall beneath it and a temperature number blinks, dark blue rounded-square background, fixed camera, no cuts, no zoom.
```

`pixel art` `weather` `icon` `snow`

**[See all 121 prompts in this category →](categories/pixel-ui.md)**

## Science & Explainers

The 12 newest of 35 prompts in this category. [See all 35 →](categories/explainers.md)

### 1. Scan a QR Code in Three Steps

<img src="gifs/phone-qr-scan-steps.gif" alt="Scan a QR Code in Three Steps" width="360">

<sub>3 frames · 480×482 · 2.7s · GPT Image 2.6</sub>

📌 **Source:** [AI-Bridge Lab on note](https://note.com/doerstokyo_kb/n/nd71142ba2b9b)

**Prompt**

```text
スマートフォンでQRコードを読み取る手順を、3コマのループGIFにしてください。1コマ目はカメラアプリを開く場面、2コマ目はQRコードにカメラを向ける場面、3コマ目は画面にリンクが表示される場面です。シンプルなフラットイラストにして、各コマの左上に「1」「2」「3」の番号を入れてください。
```

`phone` `qr` `tutorial` `diagram`

### 2. Expense Claim in Four Steps

<img src="gifs/expense-claim-paper-trail.gif" alt="Expense Claim in Four Steps" width="360">

<sub>9 frames · 480×158 · 2.5s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [WEEL（ウィール）メディア編集部 on WEEL](https://weel.co.jp/media/innovator/chatgpt-gif/)

**Prompt**

```text
新人研修で使う、経費精算の流れを説明する動く図解GIFを作ってください。「申請」→「上長承認」→「経理確認」→「振込」の4ステップを左から右に並べ、矢印に沿って書類のアイコンが順番に進んでいくアニメーションにしてください。各ステップの文字は日本語で正確に表示し、背景は白のフラットデザインにしてください。
```

`expenses` `document` `workflow` `japanese`

### 3. Fixed Pulley Weight Lift Explainer

<img src="gifs/fixed-pulley-weight-lift-explainer.gif" alt="Fixed Pulley Weight Lift Explainer" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Clean flat-vector science diagram on a warm off-white paper background showing a brass fixed pulley wheel mounted at the top with a charcoal rope looped over it. As the right side of the rope pulls smoothly downward, the pulley wheel rotates and lifts a coral-red square block straight up on the left, then smoothly lowers it back to the starting height. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `pulley` `diagram` `explainer` `mechanics`

### 4. Newton's Cradle Momentum Transfer

<img src="gifs/newton-cradle-momentum-explainer.gif" alt="Newton's Cradle Momentum Transfer" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Clean flat-vector physics diagram on a solid off-white background: a sleek dark-slate frame holds five identical metallic silver steel spheres hanging in a neat centered row; the leftmost sphere swings down to tap the stationary middle spheres, instantly sending the rightmost sphere swinging outward to the same height and swinging back in steady rhythmic symmetry. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `newton cradle` `momentum` `explainer` `diagram`

### 5. Tuning Fork Sound Waves

<img src="gifs/tuning-fork-sound-wave-explainer.gif" alt="Tuning Fork Sound Waves" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Clean flat vector science diagram on a soft off-white background showing a silver tuning fork centered horizontally; its prongs vibrate rapidly while neat blue-gray concentric compression wave rings ripple outward to both sides, no text labels, fixed camera, no cuts, no zoom.
```

`sound waves` `physics` `explainer` `diagram` `vector`

### 6. How the Moon Makes Tides

<img src="gifs/moon-tides-pull-explainer.gif" alt="How the Moon Makes Tides" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Simple flat science diagram, the Moon slowly circles a blue Earth and a light blue ocean bulge stretches toward the Moon and follows it around, small arrows show the pull, clean white background, fixed camera, no cuts, no zoom.
```

`tides` `moon` `science` `diagram`

### 7. Greenhouse Effect

<img src="gifs/greenhouse-effect-heat-trap-explainer.gif" alt="Greenhouse Effect" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A clean flat science diagram of the Earth's surface under a thin atmosphere layer, yellow sunlight arrows pass down through it, red heat arrows rise from the ground and some bounce back down off the layer while the ground glows warmer, no text, fixed camera, no cuts, no zoom.
```

`science` `climate` `diagram` `explainer`

### 8. Day and Night on Earth

<img src="gifs/earth-day-night-terminator-explainer.gif" alt="Day and Night on Earth" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A clean flat educational animation of the Earth rotating slowly in space with the sunlit half bright and the night half dark, a small pin marker on the surface moving from day into night, simple labels "Day" and "Night", fixed camera, no cuts, no zoom.
```

`earth` `rotation` `day night` `science`

### 9. Volcano Cutaway: Magma Rises

<img src="gifs/volcano-magma-chamber-explainer.gif" alt="Volcano Cutaway: Magma Rises" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A clean flat cutaway diagram of a volcano on a light background: an orange magma chamber deep underground glows and pulses, magma rises steadily up the central vent, and small puffs of grey ash drift out of the crater at the top. Simple educational infographic style with no text labels, fixed camera, no cuts, no zoom.
```

> 💡 **Tip:** Asking for "no text labels" keeps the video model from inventing garbled captions on diagrams.

`volcano` `diagram` `science` `cutaway` `education`

### 10. Convection in a Pot of Water

<img src="gifs/heat-convection-pot-explainer.gif" alt="Convection in a Pot of Water" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 11. Lemon Battery Lights an LED

<img src="gifs/lemon-battery-led-explainer.gif" alt="Lemon Battery Lights an LED" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 12. Bee Pollination

<img src="gifs/bee-pollination-flower-explainer.gif" alt="Bee Pollination" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

**[See all 35 prompts in this category →](categories/explainers.md)**

## Holidays & Greetings

The 12 newest of 34 prompts in this category. [See all 34 →](categories/holidays.md)

### 1. Midnight Party Blower

<img src="gifs/midnight-paper-party-blower.gif" alt="Midnight Party Blower" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-27</sub>

**Prompt**

```text
A striped gold and coral paper party blower lies sideways on a midnight-blue New Year table sprinkled with tiny foil stars. Its tightly curled paper tongue unfurls to the right and rolls itself back up. Overhead stop-motion cut paper, plenty of empty space on both sides. Fixed camera, no cuts, no zoom.
```

`new-year` `party` `paper` `stars`

### 2. Festive Brass Handbell & Ribbon

<img src="gifs/festive-brass-handbell-ribbon-holiday.gif" alt="Festive Brass Handbell & Ribbon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Gleaming small polished brass holiday handbell tied with a crimson velvet ribbon bow hanging centered in front of dark evergreen pine needles and soft warm golden bokeh lights. The brass bell swings gently left and right as two faint golden chime shimmer arcs ripple outward, then settles smoothly back to center. Fixed camera, no cuts, no zoom, no text.
```

`holiday` `bell` `ribbon` `winter` `festive`

### 3. Yule Log Cake Sparkler Glow

<img src="gifs/yule-log-cake-sparkler-holiday.gif" alt="Yule Log Cake Sparkler Glow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Warm storybook illustration on a deep pine-green backdrop: a chocolate frosted yule log cake dusted with powdered sugar and topped with tiny red berries and rosemary sprigs sits centered on a cream plate; a single golden sparkler planted on top crackles gently, showering soft glowing golden sparks that drift outward and fade. Fixed camera, no cuts, no zoom, no text.
```

`yule log` `holiday` `sparkler` `christmas` `cake`

### 4. Luna Moth Moon Envelope

<img src="gifs/moth-moon-envelope-postcard.gif" alt="Luna Moth Moon Envelope" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-moth-moon-postcard/README.md)

**Prompt**

```text
A small lavender luna moth in a navy envelope opens its wings, releases one tiny gold crescent charm, then folds back into the envelope as the charm disappears behind the flap. Flat midnight-blue field, gold-foil accents, paper-cut sticker, fixed camera, no text, seamless short animation.
```

`luna moth` `envelope` `crescent` `paper-cut` `greeting`

### 5. Frosted Pinecone Holiday Ornament

<img src="gifs/pinecone-ribbon-snow-holiday.gif" alt="Frosted Pinecone Holiday Ornament" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A frosted golden-brown pinecone ornament tied with a red velvet bow hangs from a spruce twig, gently swaying side to side as soft white snowflakes drift across a deep twilight blue background and tiny warm sparkles glint, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`pinecone` `ornament` `winter` `holiday` `snow`

### 6. Miniature Christmas Tree Twinkle

<img src="gifs/miniature-christmas-tree-twinkle.gif" alt="Miniature Christmas Tree Twinkle" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [SurgePix on GitHub](https://github.com/SurgePix/gpt-image-2-6-gif-prompts#christmas-tree-gif-with-twinkling-lights)

**Prompt**

```text
Create a seamlessly looping Christmas greeting GIF of a miniature Christmas tree decorated with red ribbons, golden ornaments, warm string lights, and a gold star on top. Place neatly wrapped red and cream gift boxes around its base on a snowy circular platform. Use a charming handcrafted 3D style, a pure white background, and cozy golden lighting. Keep the camera, tree, ornaments, star, gift boxes, and platform completely still. Animate only the string lights gently twinkling and a few delicate snowflakes drifting down in a repeating pattern. Preserve every decoration's shape and position throughout. Leave clean space above and beside the tree for a greeting to be added later. Make the first and last frames connect smoothly. Keep the image text-free.
```

`christmas` `tree` `twinkle` `snow` `3d`

### 7. Pop-up Holiday Card

<img src="gifs/holiday-popup-card-tree-open.gif" alt="Pop-up Holiday Card" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A red paper greeting card on a wooden table opens by itself and a paper pine tree pops up from the fold, little paper stars spring out around it, warm cozy light, papercraft style, fixed camera, no cuts, no zoom.
```

`holiday card` `pop-up` `christmas` `papercraft`

### 8. Christmas Cracker Pop

<img src="gifs/christmas-cracker-pull-pop.gif" alt="Christmas Cracker Pop" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
Two mittened hands pull a striped red and gold Christmas cracker from both ends until it pops open, sending out a paper crown, tiny stars and confetti over a wooden table, warm flat illustration, fixed camera, no cuts, no zoom.
```

`christmas` `cracker` `confetti` `holiday`

### 9. Gingerbread Man Waving

<img src="gifs/gingerbread-man-wave-greeting.gif" alt="Gingerbread Man Waving" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A smiling gingerbread man with white icing details waves one arm cheerfully and bounces slightly, a small red scarf fluttering, with the words "Happy Holidays" in simple icing-style letters below, flat festive illustration on a warm red background, fixed camera, no cuts, no zoom.
```

`gingerbread` `holiday` `greeting` `christmas`

### 10. Stockings Sway Above the Fireplace

<img src="gifs/stocking-mantel-sway-firelight.gif" alt="Stockings Sway Above the Fireplace" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
Three knitted holiday stockings in red, green and cream hanging in a row from a wooden mantel, swaying slightly from side to side while warm firelight from below flickers across them and a string of small warm lights along the mantel twinkles. Cozy flat illustration, wide frame, fixed camera, no cuts, no zoom.
```

`christmas` `stockings` `fireplace` `cozy` `holiday`

### 11. Gingerbread House Lights Up

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="Gingerbread House Lights Up" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 12. Front Door Wreath Bell Jingle

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="Front Door Wreath Bell Jingle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

**[See all 34 prompts in this category →](categories/holidays.md)**

## Product Showcase

The 12 newest of 38 prompts in this category. [See all 38 →](categories/product.md)

### 1. Black Gift Box with a Bouncing Gold Bow

<img src="gifs/gold-bow-lid-bounce.gif" alt="Black Gift Box with a Bouncing Gold Bow" width="360">

<sub>9 frames · 480×378 · 1.8s · GPT Image 2.6 Sunburst</sub>

📌 **Source:** [Sameer Sohail on OpenArt](https://openart.ai/blog/gpt-image-2-6-prompt-guide/)

**Prompt**

```text
SCENE: A plain cream background with a soft shadow under the gift box.

SUBJECT: A square black gift box with a matte finish and a separate lid. A wide gold satin ribbon wraps around the box and ties into a large, shiny bow on top of the lid.

MOTION: The lid lifts a little, then drops back onto the box with a small bounce, and the bow wobbles as it lands. The movement ends the way it starts, so the loop repeats without a jump. The box base and the background stay still.

ART STYLE: Clean product photography. Soft studio light from the upper left, a slight top-down angle, and the box in the center of the frame.

CONSTRAINTS: One gift box only. The lid stays closed enough to hide what is inside. No text, logos, or extra decorations.
```

`gift` `box` `bow` `ribbon`

### 2. Twin-Lens Reflex Camera Turntable

<img src="gifs/twin-lens-camera-turntable.gif" alt="Twin-Lens Reflex Camera Turntable" width="360">

<sub>12 frames · 480×480 · 1.9s · GPT Image 2.6</sub>

📌 **Source:** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**Prompt**

```text
A vintage twin-lens reflex camera stands on a seamless light-grey backdrop and rotates a smooth, steady 360-degree turntable around its vertical axis, one full revolution across the loop. It is a boxy black-and-chrome body with two stacked round glass lenses, a knurled focus knob, a brushed-metal winding crank and textured black leatherette panels. Keep the lens rings, engraved dial markings, rivets and leather grain identical in every frame; even studio lighting, fixed camera, no zoom. The last frame flows back into the first. No brand names, no logos, no text.
```

`camera` `turntable` `product` `photography`

### 3. Sage Moka Pot Espresso Brew

<img src="gifs/moka-pot-espresso-brew-product.gif" alt="Sage Moka Pot Espresso Brew" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Minimalist studio product shot of a matte sage-green octagonal aluminum moka coffee pot with its hinged lid open, centered on a warm travertine stone slab against a soft taupe backdrop. Rich dark espresso wells smoothly up from the center spout as delicate wisps of warm steam curl upward, with clean soft studio rim lighting. Fixed front camera, no cuts, no zoom, no text.
```

`product` `moka pot` `coffee` `espresso` `studio`

### 4. Mint Vintage Typewriter Carriage

<img src="gifs/vintage-typewriter-carriage-product.gif" alt="Mint Vintage Typewriter Carriage" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Minimalist studio product shot on a soft warm-gray seamless backdrop: a compact mint-green mechanical typewriter angled gently in the center; two shiny chrome typebars snap swiftly upward in turn to strike a blank cream sheet of paper while the carriage shifts smoothly one notch to the left and returns cleanly. Fixed camera, no cuts, no zoom, no brand logos or text.
```

`typewriter` `vintage` `product` `mechanical` `studio`

### 5. Clockwork Tin Crab Walk

<img src="gifs/clockwork-crab-tin-walk.gif" alt="Clockwork Tin Crab Walk" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-clockwork-crab-walk/README.md)

**Prompt**

```text
A toy clockwork crab assembled from copper tin and turquoise enamel takes four sideways steps on a dark blue tabletop. Its little wind-up key turns and alternating leg pairs lift visibly. Use a side silhouette, fixed camera and an invisible moving-belt effect to keep it centered. Clean mechanical loop, no words.
```

`clockwork` `tin toy` `crab` `mechanical` `loop`

### 6. Manual Coffee Grinder Crank

<img src="gifs/manual-coffee-grinder-crank-product.gif" alt="Manual Coffee Grinder Crank" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Minimalist product shot of a matte black and walnut manual coffee grinder centered on a pale stone counter, its top wooden crank handle turning smoothly in steady circles, soft studio side light, no logos or text, fixed camera, no cuts, no zoom.
```

`coffee grinder` `product` `minimal` `studio` `walnut`

### 7. Trail Bottle Colorways Flash

<img src="gifs/trail-bottle-colorway-flash.gif" alt="Trail Bottle Colorways Flash" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-trail-bottle-colorways/README.md)

**Prompt**

```text
A compact ribbed aluminum trail bottle centered on a stationary plinth. Flash from persimmon to ultramarine to chalk to moss while each background shifts to a complementary flat tone. Keep cap, bottle silhouette, camera, scale and shadows aligned across all cuts. Editorial product GIF, no labels or text, cycle to orange.
```

`product` `bottle` `colorways` `flash` `editorial`

### 8. Sea Salt Soap Launch Loop

<img src="gifs/sea-salt-soap-plinth-cuts.gif" alt="Sea Salt Soap Launch Loop" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-soap-launch-loop/README.md)

**Prompt**

```text
A pale blue rectangular bar of unbranded sea-salt soap turns slowly on a sand-colored terrazzo plinth. Cut on the rotation through three matching views: wet blue tiles, frosted glass, then the original terrazzo. Hard directional light brings out salt crystals, tactile premium product styling, clean geometry, no lettering or logos, rhythmically looped.
```

`product` `soap` `turntable` `match cut` `minimal`

### 9. Wooden Music Box Opening

<img src="gifs/music-box-lid-open-gears-product.gif" alt="Wooden Music Box Opening" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Product shot of a polished walnut music box on a cream backdrop, its lid slowly lifts open and a small brass cylinder inside starts turning while tiny gold music notes float up, soft studio light, fixed camera, no cuts, no zoom.
```

`music box` `product` `wood` `gift`

### 10. Ski Goggles Lens Shine

<img src="gifs/ski-goggles-lens-reflection-product.gif" alt="Ski Goggles Lens Shine" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A pair of unbranded ski goggles with a mirrored orange lens rests on fresh snow, the reflection of a blue mountain ridge slides across the lens while a few snowflakes drift down, crisp studio product shot, fixed camera, no cuts, no zoom.
```

`product` `ski goggles` `winter` `reflection`

### 11. Sneaker Slow Turntable

<img src="gifs/sneaker-sole-spin-product-shot.gif" alt="Sneaker Slow Turntable" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A single white-and-mint running sneaker floats centered on a seamless light gray studio background and rotates slowly on its vertical axis, soft shadow beneath, clean commercial product lighting, fixed camera, no cuts, no zoom.
```

`sneaker` `product` `turntable` `studio`

### 12. Mechanical Watch Movement Macro

<img src="gifs/mechanical-watch-gears-tick-macro.gif" alt="Mechanical Watch Movement Macro" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A macro product shot of an open mechanical watch movement on a dark slate surface, brass gears turning slowly, the balance wheel swinging back and forth in a steady rhythm, and a small highlight gliding across the polished steel bridges. Studio lighting, shallow depth of field, fixed camera, no cuts, no zoom.
```

`watch` `gears` `macro` `product` `luxury`

**[See all 38 prompts in this category →](categories/product.md)**

## Food & Drinks

The 12 newest of 38 prompts in this category. [See all 38 →](categories/food.md)

### 1. Grapefruit on a Glass Juicer

<img src="gifs/pink-grapefruit-juicer.gif" alt="Grapefruit on a Glass Juicer" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-27</sub>

**Prompt**

```text
A single pink grapefruit half rests cut side down on the ribbed cone of a clear glass citrus juicer. The fruit twists a quarter turn and two rivulets of pink juice run down the glass into the trough. Bright side view on a sunlit blush counter, tight food photograph with the whole juicer in frame. No hands. Fixed camera, no cuts, no zoom.
```

`grapefruit` `juicer` `citrus` `breakfast`

### 2. Tiramisu Cocoa Powder Dusting

<img src="gifs/tiramisu-cocoa-dusting-food.gif" alt="Tiramisu Cocoa Powder Dusting" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Warm close-up studio food shot of a neat square slice of creamy mascarpone tiramisu resting on a matte white porcelain plate on an oak cafe table. A fine brass mesh sifter hovers just above and taps gently, showering a soft cloud of dark cocoa powder evenly onto the cream top before pausing. Fixed camera, no cuts, no zoom, no text.
```

`food` `tiramisu` `dessert` `cocoa` `cafe`

### 3. Claymation Otter Pancake Flip

<img src="gifs/otter-skillet-pancake-flip.gif" alt="Claymation Otter Pancake Flip" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-otter-pancake-flip/README.md)

**Prompt**

```text
A claymation river otter in a blue gingham apron flips a miniature pancake from a cast-iron skillet at a sunflower-yellow breakfast counter. The pancake makes one visible airborne turn, lands back in the pan, and the otter resets its wrist. Stable medium shot, chunky crafted forms, no text, looping GIF.
```

`otter` `claymation` `pancake` `breakfast` `food`

### 4. Flaky Egg Tart Custard Wobble

<img src="gifs/egg-tart-custard-wobble-food.gif" alt="Flaky Egg Tart Custard Wobble" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Appetizing studio macro food shot on a warm terracotta ceramic plate over a pale linen table: a freshly baked golden flaky pastry egg tart with lightly caramelized spots sits centered; the glossy silky yellow custard filling gives two gentle springy wobbles from side to side while a faint wisp of warm steam rises softly above. Fixed camera, no cuts, no zoom, no text.
```

`egg tart` `pastry` `custard` `wobble` `food`

### 5. Taiyaki Iron Mold Steam

<img src="gifs/taiyaki-iron-mold-steam-food.gif" alt="Taiyaki Iron Mold Steam" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Cozy close-up studio food shot on a dark wood counter: a black cast-iron fish-shaped taiyaki mold rests centered with a golden-brown crispy taiyaki waffle nestled inside; the top iron lid lifts slightly upward, releasing two delicate curls of warm white steam into the air before settling gently back down. Fixed camera, no cuts, no zoom, no text.
```

`taiyaki` `street food` `steam` `cast iron` `food`

### 6. Ginger Tea Steam Cinemagraph

<img src="gifs/ginger-tea-lacquer-steam.gif" alt="Ginger Tea Steam Cinemagraph" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-ginger-tea-steam/README.md)

**Prompt**

```text
A low glass cup of ginger tea on a deep-red lacquer tray, seen from the side in a close studio shot. Two translucent strands of steam slowly uncurl and fade while the cup, sliced ginger and reflected daylight remain still. Cozy shallow depth of field, no text, quiet repeating cinemagraph GIF.
```

`ginger tea` `steam` `cinemagraph` `drink` `cozy`

### 7. Warm Pretzel Sea Salt Sprinkle

<img src="gifs/pretzel-salt-sprinkle-bake-food.gif" alt="Warm Pretzel Sea Salt Sprinkle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Close-up of a freshly baked glossy golden-brown soft pretzel resting on a rustic wooden board, coarse white sea salt flakes gently sprinkle down onto its crust while thin wisps of warm steam drift upward, cozy bakery light, fixed camera, no cuts, no zoom.
```

`pretzel` `bakery` `food` `salt` `steam`

### 8. Crepe Batter Swirl on Griddle

<img src="gifs/crepe-pan-batter-swirl-food.gif" alt="Crepe Batter Swirl on Griddle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Close-up angled view of a dark cast-iron griddle where a wooden T-shaped spreader smoothly circles to swirl golden crepe batter into a thin even round, light wisps of steam rising, warm bistro lighting, fixed camera, no cuts, no zoom.
```

`crepe` `cooking` `food` `steam` `breakfast`

### 9. Chocolate Lava Cake

<img src="gifs/chocolate-lava-cake-spoon-ooze.gif" alt="Chocolate Lava Cake" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Close-up of a chocolate lava cake on a white plate dusted with powdered sugar, a spoon presses into it and warm molten chocolate slowly oozes out onto the plate, soft restaurant light, fixed camera, no cuts, no zoom.
```

`chocolate` `dessert` `food` `lava cake`

### 10. Tea Leaves Unfurling

<img src="gifs/tea-leaves-unfurl-glass-pot.gif" alt="Tea Leaves Unfurling" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Close-up of a clear glass teapot on a wooden table, hot water swirls inside as rolled green tea leaves slowly unfurl and drift down while the water turns pale gold, soft window light, fixed camera, no cuts, no zoom.
```

`tea` `glass` `food` `macro`

### 11. Takoyaki Flip

<img src="gifs/takoyaki-pan-pick-flip.gif" alt="Takoyaki Flip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
Close-up of a round cast iron takoyaki pan where two thin picks flip the golden batter balls one after another, steam rising and batter sizzling, appetizing flat illustration, fixed camera, no cuts, no zoom.
```

`takoyaki` `street food` `sizzle` `cooking`

### 12. Ramen Noodles Lifted With Chopsticks

<img src="gifs/ramen-bowl-steam-noodle-lift.gif" alt="Ramen Noodles Lifted With Chopsticks" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A close-up of a steaming bowl of ramen with a soft egg and green onions, chopsticks lift a bundle of noodles slowly upward while steam curls off the broth, warm moody lighting on a wooden counter, fixed camera, no cuts, no zoom.
```

`ramen` `noodles` `steam` `food`

**[See all 38 prompts in this category →](categories/food.md)**

## Animated Avatars

The 12 newest of 31 prompts in this category. [See all 31 →](categories/avatars.md)

### 1. Wool Beret Tapir Avatar

<img src="gifs/tapir-beret-ear-wiggle-avatar.gif" alt="Wool Beret Tapir Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Charming centered illustrated avatar portrait of a cute black-and-white Malayan tapir wearing a soft burgundy wool beret against a pale cream-blue studio backdrop. Its flexible little snout gives a playful wiggle and both rounded ears twitch happily before relaxing back to neutral. Warm flat-gouache illustration style, fixed camera, no cuts, no zoom, no text.
```

`avatar` `tapir` `beret` `ear wiggle` `illustration`

### 2. Knit Scarf Platypus Avatar

<img src="gifs/platypus-knit-scarf-blink-avatar.gif" alt="Knit Scarf Platypus Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-23</sub>

**Prompt**

```text
Cozy centered illustrated avatar portrait of a friendly brown platypus wearing a mustard-yellow ribbed knit scarf and tiny round wire glasses, centered inside a wide soft sage-green background. It blinks slowly twice and tilts its head slightly to one side with a gentle smile, then returns to center. Clean storybook gouache texture, fixed camera, no cuts, no zoom, no text.
```

`avatar` `platypus` `scarf` `glasses` `cute`

### 3. Chinchilla Knit Beret Avatar

<img src="gifs/chinchilla-knit-beret-ear-wiggle-avatar.gif" alt="Chinchilla Knit Beret Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Cute animated avatar portrait framed neatly inside a soft lavender circular badge on a clean solid cream background: a fluffy silver-gray chinchilla wearing a cozy terracotta knit beret and round brass glasses wiggles both round ears playfully twice and gives a warm friendly blink. Fixed camera, no cuts, no zoom, no text.
```

`chinchilla` `beret` `avatar` `cute` `animal`

### 4. Snowy Ferret in Earmuffs

<img src="gifs/ferret-earmuffs-nose-twitch-avatar.gif" alt="Snowy Ferret in Earmuffs" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A round avatar portrait of a fluffy white ferret wearing burgundy plush earmuffs, facing forward against a plain soft slate-blue background; it tilts its head slightly, twitches its pink nose twice, and gives a cheerful blink, clean flat illustration, fixed camera, no cuts, no zoom.
```

`ferret` `avatar` `earmuffs` `blink` `cute`

### 5. Alpaca in a Scarf

<img src="gifs/alpaca-scarf-chew-blink-avatar.gif" alt="Alpaca in a Scarf" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A round avatar portrait of a fluffy cream alpaca wearing a striped red scarf, facing the viewer, it chews slowly, blinks once and wiggles its ears, soft flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`alpaca` `avatar` `blink` `cute`

### 6. Puffin in a Bobble Hat

<img src="gifs/puffin-bobble-hat-blink-avatar.gif" alt="Puffin in a Bobble Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A round avatar portrait of a cheerful puffin wearing a teal knitted bobble hat facing the viewer, it blinks twice and tilts its head so the pom-pom swings, soft flat illustration, centered on a plain peach background, fixed camera, no cuts, no zoom.
```

`puffin` `avatar` `blink` `cute`

### 7. Red Panda Head Tilt Avatar

<img src="gifs/red-panda-blink-head-tilt-avatar.gif" alt="Red Panda Head Tilt Avatar" width="360">

<sub>40 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A round avatar portrait of a fluffy red panda facing the viewer, it blinks slowly and tilts its head gently from side to side with ears twitching, soft pastel flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`red panda` `avatar` `blink` `cute`

### 8. Snowy Owl in a Scarf Avatar

<img src="gifs/snowy-owl-scarf-head-turn-avatar.gif" alt="Snowy Owl in a Scarf Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A round avatar-style portrait of a fluffy snowy owl wearing a mustard yellow knitted scarf, centered on a soft teal background, it slowly tilts its head to one side, blinks its big amber eyes, then tilts back upright while a few snowflakes drift past. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`owl` `avatar` `scarf` `winter` `blink`

### 9. Arctic Hare in a Pom-Pom Hat

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="Arctic Hare in a Pom-Pom Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 10. Lynx Earflap Hat Avatar

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="Lynx Earflap Hat Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 11. Hedgehog Mug Sip Avatar

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="Hedgehog Mug Sip Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 12. Fennec Fox Earmuff Avatar

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="Fennec Fox Earmuff Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

**[See all 31 prompts in this category →](categories/avatars.md)**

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
