# Awesome AI GIF Prompts · 817+ Cases

**English** · [简体中文](README_zh.md)

![prompts](https://img.shields.io/badge/prompts-817-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--20-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated collection of prompts for making **animated GIFs directly with AI** — stickers, reactions, flash cuts, brand reels, ambient loops and pixel art. Our own examples were generated from the exact prompt shown, with no editing; community picks are marked with their source and credited to their creators.

> 🔄 **Updated daily** — 10 new prompts tested by us plus up to 10 credited community picks from X and the web, almost every day. Last update: **2026-12-20**. ⭐ Star or 👀 watch the repo to get new cases.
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
- [Stickers & Reactions](#stickers-reactions) · 259 prompts
- [Flash Cuts & Brand Reels](#flash-cuts-brand-reels) · 101 prompts
- [Ambient Loops](#ambient-loops) · 178 prompts
- [Pixel Art & UI Motion](#pixel-art-ui-motion) · 116 prompts
- [Science & Explainers](#science-explainers) · 32 prompts
- [Holidays & Greetings](#holidays-greetings) · 32 prompts
- [Product Showcase](#product-showcase) · 35 prompts
- [Food & Drinks](#food-drinks) · 35 prompts
- [Animated Avatars](#animated-avatars) · 29 prompts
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

The 12 newest of 259 prompts in this category. [See all 259 →](categories/stickers.md)

### 1. Wombat Frosty Breath Puff

<img src="gifs/wombat-frosty-breath-puff-sticker.gif" alt="Wombat Frosty Breath Puff" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Cute flat-vector chibi brown wombat wearing a knitted mustard beanie and red scarf sitting centered on a soft pale-blue solid backdrop; it puffs its cheeks and exhales a small round cloud of frosty white winter breath that drifts upward and fades before the wombat blinks cheerfully. Fixed camera, no cuts, no zoom, no text.
```

`wombat` `winter` `breath` `sticker` `chibi`

### 2. Sea Lion Beach Ball Bounce

<img src="gifs/sea-lion-beach-ball-bounce.gif" alt="Sea Lion Beach Ball Bounce" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sea-lion-ball-save/README.md)

**Prompt**

```text
A round blue sea lion in a tangerine swim cap stands on a pink pool deck. A striped beach ball drops into frame, taps its nose, and rebounds out along the same path while the seal dips and rises. Glossy inflatable toy aesthetic, strong silhouette, no captions, square reaction loop.
```

`sea lion` `beach ball` `toy` `reaction` `sticker`

### 3. Heron Umbrella Wind Mishap

<img src="gifs/heron-umbrella-wind-mishap.gif" alt="Heron Umbrella Wind Mishap" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-heron-umbrella-mishap/README.md)

**Prompt**

```text
A blue heron wearing yellow rain boots and holding a tiny red umbrella on a mint backdrop. A gust flips the umbrella inside out, the heron freezes in embarrassment for one beat, then flicks it open again and takes the opening stance. Bold cut-paper sticker, fixed framing, no captions, repeating GIF.
```

`heron` `umbrella` `wind` `sticker` `cut-paper`

### 4. Badger Blowing on Hot Tea

<img src="gifs/badger-sweater-tea-blow-sticker.gif" alt="Badger Blowing on Hot Tea" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A cute flat-illustrated badger wearing round glasses and a knitted red sweater holds a warm ceramic mug with both paws, gently blowing steam away and squinting with a happy smile, centered on a plain warm cream background, fixed camera, no cuts, no zoom.
```

`badger` `tea` `sticker` `cozy` `cute`

### 5. Bunny Tossing Its Ears (Not Listening)

<img src="gifs/bunny-ears-toss-not-listening.gif" alt="Bunny Tossing Its Ears (Not Listening)" width="360">

<sub>16 frames · 384×384 · 1.6s · GPT Image 2.6</sub>

📌 **Source:** [@@PixVerse_JP on X](https://x.com/PixVerse_JP/status/2129093459827126292)

**Prompt**

```text
実際に動くリアクションGIFを制作してください。短く、インパクトがあり、繰り返し楽しめるループ形式のミームにしてください。

登場するキャラクターは【好きな動物を入力】の赤ちゃん1匹だけ。その動物らしい顔立ち、鼻、目、毛色、左右2つの耳を自然に再現してください。ふわふわで柔らかく、細部まで写実的に描写された毛並みと、丸みのある愛らしい体型。背景は継ぎ目のない、淡いオフホワイトのスタジオ背景。柔らかな拡散光を使い、構図は極めてシンプルにしてください。

正面向きのバストアップで、左右の前足が両方見えるようにしてください。耳が飛んでいくための余白を、頭上と画面左側に十分に確保してください。カメラは固定し、動物の顔立ちや体型を一貫させてください。服、文字、透かし、場面転換は不要です。

ギャグのテーマは「聞きたくない」。動物が、取り外し可能なぬいぐるみのパーツのように、両耳を落ち着いて取り外し、ポイッと放り投げます。現実にはありえない、遊び心のある漫画的なギャグとして表現してください。けが、痛み、傷口、出血は一切描写しないでください。

全16フレームで、以下の順序を明確に表現してください。

フレーム1〜3：
両耳が付いた状態で正面を向き、無表情で少し冷めた表情を見せます。片方の前足を頭に向かって上げます。

フレーム4〜6：
上げた前足で両耳をまとめてつかみ、同時に持ち上げて取り外します。耳を外した頭は、全面が毛で覆われた、なめらかで丸い形になります。耳や耳の付け根は一切残さないでください。

フレーム7〜10：
前足を外側へ勢いよく振り、取り外した2つの耳パーツを画面左上へ放り投げます。2つの耳はそれぞれ別々に回転しながら宙を飛びます。耳の周囲に、黒い手描き風の短い曲線の動線を2〜3本添えてください。

フレーム11〜14：
耳パーツが画面の外へ消え、前足を下ろします。動物は耳のない丸い頭のまま、落ち着いた満足げな表情を見せます。

フレーム15〜16：
耳のない、コミカルな姿をそのままキープします。

ループの再開時は、最初の「耳が付いた状態」へ直接切り替え、テンポよく繰り返すミームにしてください。

取り外した耳は、元の動物の耳と形、毛並み、色を一致させてください。もう片方の前足は胸元に置いたままにしてください。

耳の動きがはっきり読み取れ、頭から完全に離れたことがわかるようにしてください。耳を折りたたむだけの表現、耳が飛んでいる間に新しい耳が生える表現、人間の手の追加、別の動物への変形は禁止です。

写実的で愛らしい毛並みに、最小限の漫画的な動線を組み合わせてください。全フレームを通して、明るさとオフホワイトの背景を一定に保ってください。
```

`reaction` `bunny` `not listening` `meme` `16 frames`

### 6. Raccoon Fixes the Radio

<img src="gifs/raccoon-retro-radio-repair.gif" alt="Raccoon Fixes the Radio" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-raccoon-radio-repair/README.md)

**Prompt**

```text
A tiny raccoon mechanic in red overalls flips two toggles on a retro tabletop radio; the amber dial flickers, a spring pops up, and the raccoon catches it and resets. Risograph grain with violet shadows and acid-yellow highlights. Static square framing, one readable burst of activity, no lettering, short looping GIF.
```

`raccoon` `radio` `risograph` `retro` `sticker`

### 7. Felted Meerkat Double Take

<img src="gifs/meerkat-burrow-double-take.gif" alt="Felted Meerkat Double Take" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-meerkat-double-take/README.md)

**Prompt**

```text
A felted meerkat with a turquoise scarf peers from a terracotta burrow against a peach studio background. Its ears perk, it glances right, then snaps its gaze back with wide eyes before relaxing into the opening pose. Handcrafted wool fibers, medium close-up, no question marks or captions, short looping reaction GIF.
```

`meerkat` `felt` `reaction` `double take` `sticker`

### 8. Snow Angel Bunny

<img src="gifs/snow-angel-bunny-sticker.gif" alt="Snow Angel Bunny" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-16</sub>

**Prompt**

```text
A chubby white bunny lies on its back in fresh snow and sweeps its arms and legs up and down, leaving a snow-angel shape, then giggles, cute chibi sticker style with a thick white outline on a pale blue background, fixed camera, no cuts, no zoom.
```

`bunny` `snow` `sticker` `winter`

### 9. Hedgehog Rolling a Snowball

<img src="gifs/hedgehog-snowball-roll-grow-sticker.gif" alt="Hedgehog Rolling a Snowball" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A chibi sticker of a tiny hedgehog in green mittens pushing a snowball across the frame, the snowball grows bigger until it gently bumps back and the hedgehog peeks around it, flat bold outline illustration on a soft lavender background, fixed camera, no cuts, no zoom.
```

`hedgehog` `snowball` `funny` `sticker`

### 10. Sneezing Duckling

<img src="gifs/duckling-sneeze-scarf-fly-sticker.gif" alt="Sneezing Duckling" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A chibi sticker of a fluffy yellow duckling in an oversized red scarf, it scrunches its face, sneezes hard so the scarf flips up over its head, then shakes it back down, bold outline flat illustration on a pale blue background, fixed camera, no cuts, no zoom.
```

`duckling` `sneeze` `winter` `sticker`

### 11. Cat Typing Furiously

<img src="gifs/cat-paw-keyboard-typing-sticker.gif" alt="Cat Typing Furiously" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A chibi sticker of a round gray cat sitting at a tiny laptop, both front paws hammering the keyboard rapidly with tiny sparks and a sweat drop flying off, flat bold outline illustration on a pale yellow background, fixed camera, no cuts, no zoom.
```

`cat` `typing` `funny` `sticker`

### 12. Shivering Penguin With Cocoa

<img src="gifs/penguin-hot-cocoa-shiver-sticker.gif" alt="Shivering Penguin With Cocoa" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A chibi sticker-style penguin in a red knitted hat holds a steaming mug of hot cocoa with both flippers, shivering side to side and puffing a little cloud of breath, flat pastel illustration on a soft pale blue background, fixed camera, no cuts, no zoom.
```

`penguin` `cocoa` `winter` `sticker`

**[See all 259 prompts in this category →](categories/stickers.md)**

## Flash Cuts & Brand Reels

The 12 newest of 101 prompts in this category. [See all 101 →](categories/flash.md)

### 1. ViNano Wax Seal Stamp Reveal

<img src="gifs/vinano-wax-seal-stamp-reveal.gif" alt="ViNano Wax Seal Stamp Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Clean studio macro motion graphic on warm cream cotton paper: a glossy crimson round wax seal sits centered with crisp gold embossed lettering "ViNano" in the middle; a soft diagonal beam of warm golden light sweeps smoothly across the glossy wax surface and makes the embossed letters gleam softly before fading back to start. Fixed overhead camera, no cuts, no zoom.
```

`vinano` `wax seal` `brand` `reveal` `flash`

### 2. ViNano Snow Globe Reveal

<img src="gifs/vinano-snowglobe-shimmer-reveal.gif" alt="ViNano Snow Globe Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A clear glass snow globe resting on a polished walnut base against a dark cozy backdrop; swirling white snowflakes part gently inside the dome to reveal the clean warm-gold 3D word "ViNano" floating centered inside, soft bokeh lights behind, fixed camera, no cuts, no zoom.
```

`vinano` `snow globe` `text reveal` `winter` `brand`

### 3. ViNano in Cocoa Foam

<img src="gifs/vinano-cocoa-foam-letters.gif" alt="ViNano in Cocoa Foam" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Top-down view of a mug of hot cocoa, marshmallows drift aside and the word "ViNano" gently forms in white foam on the surface while steam rises, warm cafe light, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `cocoa` `winter`

### 4. ViNano Frost Wipe Reveal

<img src="gifs/vinano-frost-wipe-window-reveal.gif" alt="ViNano Frost Wipe Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A frosted window glass fills the frame, a mittened hand wipes across it once, revealing the word "ViNano" glowing in warm golden light behind the glass, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `frost` `winter`

### 5. ViNano Revealed Under Snow

<img src="gifs/vinano-snow-brush-reveal.gif" alt="ViNano Revealed Under Snow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A top-down view of a smooth layer of fresh white snow covering a dark wooden board, a gloved hand sweeps across from left to right and brushes the snow away, revealing the word "ViNano" carved in clean bold letters underneath. Crisp winter daylight, fixed camera, no cuts, no zoom.
```

`brand` `logo reveal` `snow` `text` `winter`

### 6. ViNano Neon Sign Flickers On

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano Neon Sign Flickers On" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 7. ViNano Paper Fold Reveal

<img src="gifs/vinano-paper-fold-reveal.gif" alt="ViNano Paper Fold Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 8. Silver Balloon Thank You

<img src="gifs/silver-balloon-thank-you.gif" alt="Silver Balloon Thank You" width="360">

<sub>30 frames · 480×270 · 3.0s · Gemini</sub>

📌 **Source:** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**Prompt**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 9. Flickering Hebrew Neon Bakery Sign

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="Flickering Hebrew Neon Bakery Sign" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**Prompt**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

### 10. Heisei Era SNS GIF

<img src="gifs/heisei-era-sns-gif.gif" alt="Heisei Era SNS GIF" width="360">

<sub>6 frames · 480×480 · 1.3s · GPT Image 2.6</sub>

📌 **Source:** [@rem_rev on X](https://x.com/rem_rev/status/2118252486360498485)

**Prompt**

```text
平成を象徴する何か。SNS向けのGIF画像を生成して下さい。
```

`heisei` `retro` `nostalgia` `social`

### 11. Orange bear mascot with scarf waves

<img src="gifs/orange-bear-scarf-mascot.gif" alt="Orange bear mascot with scarf waves" width="360">

<sub>12 frames · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **Source:** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**Prompt**

```text
製作一張品牌吉祥物 GIF。角色是一隻圓潤、可愛的橘色小熊，戴著米白色圍巾，站在簡潔的淺色背景前。小熊慢慢揮手，露出友善笑容。保留品牌配色與角色比例，循環播放，背景固定。
```

`mascot` `bear` `brand`

### 12. Round robot mascot welcome wave

<img src="gifs/robot-mascot-welcome-wave.gif" alt="Round robot mascot welcome wave" width="360">

<sub>12 frames · 357×358 · 1.9s · GPT Image 2.6</sub>

📌 **Source:** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**Prompt**

```text
請製作一張 GIF 動畫，一隻圓潤可愛的機器人吉祥物站在畫面中央，先微笑眨眼，再抬起右手向觀眾揮手，最後恢復站立姿勢。使用柔和的藍白配色、簡潔 3D 插畫風格，背景灰白。保持角色造型、配色及身體比例一致，鏡頭固定，製作可以無縫循環的動畫。
```

`mascot` `brand` `3d`

**[See all 101 prompts in this category →](categories/flash.md)**

## Ambient Loops

The 12 newest of 178 prompts in this category. [See all 178 →](categories/loops.md)

### 1. Wooden Waterwheel Frost Stream

<img src="gifs/wooden-waterwheel-frost-stream-loop.gif" alt="Wooden Waterwheel Frost Stream" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Cozy hand-painted gouache landscape of a small rustic wooden waterwheel turning steadily beside a mossy stone mill over a clear winter creek, shimmering water droplets dripping off each paddle into gentle ripples below while a few soft snowflakes drift across the cool twilight sky. Fixed wide camera, no cuts, no zoom, no text.
```

`waterwheel` `winter` `creek` `gouache` `loop`

### 2. Pocket Dragon Walnut Snooze

<img src="gifs/pocket-dragon-walnut-snooze.gif" alt="Pocket Dragon Walnut Snooze" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pocket-dragon-snooze/README.md)

**Prompt**

```text
A tiny moss-green dragon sleeps curled inside an empty walnut shell, with both wings folded and one little horn visible. Its side rises and falls and a firefly circles just above it once. Make it feel like a macro photograph of a handmade miniature. No text or camera drift. Short quiet loop.
```

`dragon` `walnut` `miniature` `firefly` `loop`

### 3. Arcade Claw Plush Pickup

<img src="gifs/arcade-claw-plush-victory.gif" alt="Arcade Claw Plush Pickup" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-arcade-claw-victory/README.md)

**Prompt**

```text
View a chunky arcade claw through the glass of a miniature candy-colored cabinet. It descends to pick up one plush crescent, carries it toward the prize chute, and reappears overhead for a loop. Peach and blue toy-brick palette, locked front camera, distinct claw motion, blank cabinet panels, no text.
```

`arcade` `claw machine` `plush` `toy` `loop`

### 4. Snowy Onsen Wooden Bucket

<img src="gifs/onsen-wooden-bucket-steam-loop.gif" alt="Snowy Onsen Wooden Bucket" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
An outdoor stone hot spring pool at winter dusk where a small hinoki wooden bucket bobs gently on the dark rippling water, soft white steam curls upward and light snowflakes drift down past snowy rocks, calm painterly illustration, fixed camera, no cuts, no zoom.
```

`onsen` `hot spring` `winter` `steam` `loop`

### 5. Sketchbook Bicycle Comes Alive

<img src="gifs/sketchbook-bicycle-doodle-ride.gif" alt="Sketchbook Bicycle Comes Alive" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sketchbook-bicycle/README.md)

**Prompt**

```text
A sketchbook close-up with a simple cobalt pen doodle of a tiny bicycle. The wheels start spinning and a pennant flutters, then the bicycle rides in one small circle on the page and returns to its original outline. Keep the paper and camera fixed, no hands or text, whimsical looping animation.
```

`sketchbook` `doodle` `bicycle` `pen` `loop`

### 6. Desert Greenhouse Dawn to Night

<img src="gifs/desert-greenhouse-day-night.gif" alt="Desert Greenhouse Dawn to Night" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-greenhouse-day-to-night/README.md)

**Prompt**

```text
Seen from outside, a tiny steel-framed desert greenhouse holds several tall cacti. Pink dawn sweeps into turquoise afternoon glass, then deep violet night with a single interior grow lamp and back to dawn. Fixed wide composition and architecture, softly textured gouache, smooth light changes in a brief ambient loop, no text.
```

`greenhouse` `desert` `day to night` `gouache` `loop`

### 7. Observatory Through Four Skies

<img src="gifs/observatory-four-skies-loop.gif" alt="Observatory Through Four Skies" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-observatory-weather-cycle/README.md)

**Prompt**

```text
A small red-domed observatory on a rocky bluff against a locked circular composition, illustrated as colored pencil over paper. Clouds give way to a shower, dawn rainbow, clear starry sky and then back to drifting clouds. Preserve the building and horizon in every frame. Soft weather transitions in a short square loop.
```

`observatory` `weather` `colored pencil` `loop`

### 8. Ice Fishing Hut at Dusk

<img src="gifs/ice-fishing-hut-smoke-loop.gif" alt="Ice Fishing Hut at Dusk" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A small orange ice fishing hut stands on a frozen lake at dusk, thin smoke curls from its chimney and its window glows, light snow drifts down, pine shoreline in the distance, calm flat illustration, fixed camera, no cuts, no zoom.
```

`ice fishing` `lake` `winter` `loop`

### 9. Cable Car over Snowy Peaks

<img src="gifs/cable-car-snow-peaks-loop.gif" alt="Cable Car over Snowy Peaks" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A small red cable car glides slowly along its wire above snowy pine slopes, its window lights glowing and light snow falling, distant blue peaks behind, calm flat illustration, fixed camera, no cuts, no zoom.
```

`cable car` `mountain` `snow` `loop`

### 10. Glowing Jellyfish Pulse

<img src="gifs/jellyfish-lamp-glow-pulse-loop.gif" alt="Glowing Jellyfish Pulse" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A translucent jellyfish with long trailing tentacles pulses gently up and down in the dark ocean, its bell glowing soft violet and cyan in rhythm, tiny plankton specks drifting, minimal elegant illustration, fixed camera, no cuts, no zoom.
```

`jellyfish` `ocean` `glow` `loop`

### 11. Fox With Lantern in Snowfall

<img src="gifs/fox-lantern-snow-walk-loop.gif" alt="Fox With Lantern in Snowfall" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A small orange fox carrying a glowing paper lantern trots in place at the center of a quiet snowy forest at night while soft snowflakes drift down, flat storybook illustration, warm lantern glow against deep blue trees, fixed camera, no cuts, no zoom.
```

`fox` `lantern` `snow` `night` `loop`

### 12. Aurora Over a Frozen Lake Camp

<img src="gifs/aurora-frozen-lake-tent-loop.gif" alt="Aurora Over a Frozen Lake Camp" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A wide night scene of a small glowing orange tent on a frozen lake, with green and violet aurora ribbons slowly waving across a starry sky and their reflection shimmering faintly on the ice. Calm stylized digital painting, fixed camera, no cuts, no zoom.
```

`aurora` `night` `tent` `winter` `cinemagraph`

**[See all 178 prompts in this category →](categories/loops.md)**

## Pixel Art & UI Motion

The 12 newest of 116 prompts in this category. [See all 116 →](categories/pixel-ui.md)

### 1. Pixel Floppy Disk Save Icon

<img src="gifs/pixel-floppy-disk-save-icon.gif" alt="Pixel Floppy Disk Save Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Crisp 16-bit pixel art UI icon centered on a solid dark-navy background: a retro teal floppy disk whose silver metal shutter slides open cleanly to the right, a small bright green pixel checkmark flashes above the disk, and the shutter glides smoothly back closed. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `floppy disk` `save` `ui` `icon`

### 2. Starlight Crystal Shield Sprite

<img src="gifs/starlight-crystal-shield-sprite.gif" alt="Starlight Crystal Shield Sprite" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-starlight-shield-loop/README.md)

**Prompt**

```text
A small cyan diamond crystal hovers at the center of a dark plum field. Four pixel sparks draw an octagonal ring of starlight around it, flash once, then retract into the diamond. Keep the center locked, sharp 16-bit sprite effect, high-contrast silhouette, seamless looping GIF, no text.
```

`pixel art` `crystal` `shield` `vfx` `sprite`

### 3. Confetti Checkmark Button Feedback

<img src="gifs/confetti-checkmark-button-ui.gif" alt="Confetti Checkmark Button Feedback" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-confetti-stamp-feedback/README.md)

**Prompt**

```text
A round apricot button with a simple cream checkmark presses inward, rebounds, and sends five flat confetti diamonds outward before they fade. Keep the icon centered and readable, photographed as nothing: this is a flat two-dimensional microinteraction on pale lavender, with no labels. Return to the unpressed button in a loop.
```

`ui` `microinteraction` `button` `checkmark` `confetti`

### 4. Arcade Starting Lights Countdown

<img src="gifs/arcade-start-light-racers.gif" alt="Arcade Starting Lights Countdown" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-arcade-start-light/README.md)

**Prompt**

```text
A low-resolution arcade starting-light animation: three bright red bulbs above a navy track turn off in order, one lime bulb lights, and two little racers launch from either side. A brisk scan-line wipe resets the scene on the last beat. Original 16-bit pixel art, no lettering, no borrowed game UI.
```

`pixel art` `arcade` `racing` `countdown` `16-bit`

### 5. Pixel Radar Sweep Icon

<img src="gifs/pixel-radar-sweep-blip-icon.gif" alt="Pixel Radar Sweep Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Retro 16-bit pixel art UI icon of a round dark-green radar screen centered on a deep navy background; a bright neon-green sweep line rotates steadily clockwise over the grid, lighting up two tiny glowing target blips that softly fade, crisp square pixels, no text, fixed camera, no cuts, no zoom.
```

`pixel art` `radar` `ui` `icon` `retro`

### 6. Pixel Greenhouse Sprinkler

<img src="gifs/pixel-greenhouse-sprinkler.gif" alt="Pixel Greenhouse Sprinkler" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-greenhouse-sprinkler/README.md)

**Prompt**

```text
A cozy pixel-art greenhouse at dusk: mint roof panes, terra-cotta pots and a tiny sprinkler rotating above a shelf of seedlings. The sprinkler sprays a few bright pixels in two directions and returns to its first angle. Stable scene, limited 16-bit palette, crisp square pixels, no text, seamless loop.
```

`pixel art` `greenhouse` `sprinkler` `16-bit` `loop`

### 7. Pixel Snow Day Weather Icon

<img src="gifs/pixel-snow-day-weather-icon.gif" alt="Pixel Snow Day Weather Icon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Pixel art weather app icon, a puffy white cloud bobs gently while small square snowflakes fall beneath it and a temperature number blinks, dark blue rounded-square background, fixed camera, no cuts, no zoom.
```

`pixel art` `weather` `icon` `snow`

### 8. Pixel Loot Gift Box

<img src="gifs/pixel-gift-box-loot-open.gif" alt="Pixel Loot Gift Box" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
Pixel art game reward screen, a wrapped gift box shakes twice, its lid bursts open and a golden star and three coins fly upward with sparkles, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `gift` `reward` `game ui`

### 9. Pixel Christmas Tree Blinking

<img src="gifs/pixel-christmas-tree-lights-blink.gif" alt="Pixel Christmas Tree Blinking" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A 16-bit pixel art Christmas tree with red, yellow and blue string lights that blink in alternating patterns, a star on top twinkling, small pixel snow falling on a dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `christmas` `lights` `8-bit`

### 10. Pixel Campfire Marshmallow Roast

<img src="gifs/pixel-campfire-marshmallow-roast.gif" alt="Pixel Campfire Marshmallow Roast" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A 16-bit pixel art scene of a small fox sitting by a crackling campfire in a snowy forest at night, holding a marshmallow on a stick over the flames; the fire flickers, sparks float upward, and the marshmallow slowly turns golden brown. Limited color palette, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel art` `campfire` `fox` `16-bit` `cozy`

### 11. Pixel Heater Warm-Up Meter

<img src="gifs/pixel-heater-warmup-meter.gif" alt="Pixel Heater Warm-Up Meter" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Pixel art scene of a small retro space heater on a wooden floor beside a shivering pixel cat, the heater coils glow from dark red to bright orange while a pixel temperature meter on the right fills up block by block from blue to red, and the cat stops shivering and curls up happily. 16-bit game style, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `heater` `progress bar` `cat` `winter`

### 12. Pixel Snowball Loading Bar

<img src="gifs/pixel-snowball-loading-bar.gif" alt="Pixel Snowball Loading Bar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Pixel art loading screen: a tiny yeti kid in a blue scarf stands on the left, rolls a snowball and throws it to the right, and the snowball lands on a white pixel loading bar that fills up one block further. Dark navy background, 16-bit retro game style, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel-art` `loading` `ui` `winter`

**[See all 116 prompts in this category →](categories/pixel-ui.md)**

## Science & Explainers

The 12 newest of 32 prompts in this category. [See all 32 →](categories/explainers.md)

### 1. Newton's Cradle Momentum Transfer

<img src="gifs/newton-cradle-momentum-explainer.gif" alt="Newton's Cradle Momentum Transfer" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Clean flat-vector physics diagram on a solid off-white background: a sleek dark-slate frame holds five identical metallic silver steel spheres hanging in a neat centered row; the leftmost sphere swings down to tap the stationary middle spheres, instantly sending the rightmost sphere swinging outward to the same height and swinging back in steady rhythmic symmetry. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `newton cradle` `momentum` `explainer` `diagram`

### 2. Tuning Fork Sound Waves

<img src="gifs/tuning-fork-sound-wave-explainer.gif" alt="Tuning Fork Sound Waves" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Clean flat vector science diagram on a soft off-white background showing a silver tuning fork centered horizontally; its prongs vibrate rapidly while neat blue-gray concentric compression wave rings ripple outward to both sides, no text labels, fixed camera, no cuts, no zoom.
```

`sound waves` `physics` `explainer` `diagram` `vector`

### 3. How the Moon Makes Tides

<img src="gifs/moon-tides-pull-explainer.gif" alt="How the Moon Makes Tides" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Simple flat science diagram, the Moon slowly circles a blue Earth and a light blue ocean bulge stretches toward the Moon and follows it around, small arrows show the pull, clean white background, fixed camera, no cuts, no zoom.
```

`tides` `moon` `science` `diagram`

### 4. Greenhouse Effect

<img src="gifs/greenhouse-effect-heat-trap-explainer.gif" alt="Greenhouse Effect" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
A clean flat science diagram of the Earth's surface under a thin atmosphere layer, yellow sunlight arrows pass down through it, red heat arrows rise from the ground and some bounce back down off the layer while the ground glows warmer, no text, fixed camera, no cuts, no zoom.
```

`science` `climate` `diagram` `explainer`

### 5. Day and Night on Earth

<img src="gifs/earth-day-night-terminator-explainer.gif" alt="Day and Night on Earth" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A clean flat educational animation of the Earth rotating slowly in space with the sunlit half bright and the night half dark, a small pin marker on the surface moving from day into night, simple labels "Day" and "Night", fixed camera, no cuts, no zoom.
```

`earth` `rotation` `day night` `science`

### 6. Volcano Cutaway: Magma Rises

<img src="gifs/volcano-magma-chamber-explainer.gif" alt="Volcano Cutaway: Magma Rises" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A clean flat cutaway diagram of a volcano on a light background: an orange magma chamber deep underground glows and pulses, magma rises steadily up the central vent, and small puffs of grey ash drift out of the crater at the top. Simple educational infographic style with no text labels, fixed camera, no cuts, no zoom.
```

> 💡 **Tip:** Asking for "no text labels" keeps the video model from inventing garbled captions on diagrams.

`volcano` `diagram` `science` `cutaway` `education`

### 7. Convection in a Pot of Water

<img src="gifs/heat-convection-pot-explainer.gif" alt="Convection in a Pot of Water" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 8. Lemon Battery Lights an LED

<img src="gifs/lemon-battery-led-explainer.gif" alt="Lemon Battery Lights an LED" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 9. Bee Pollination

<img src="gifs/bee-pollination-flower-explainer.gif" alt="Bee Pollination" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

### 10. How a Snowflake Grows

<img src="gifs/snowflake-hexagon-growth-explainer.gif" alt="How a Snowflake Grows" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat vector science illustration on a dark navy background: a tiny ice dot in the center grows into a six-armed snowflake, each arm extending outward at the same time and sprouting symmetrical side branches. Clean white and icy blue lines, minimal infographic style, fixed camera, no cuts, no zoom.
```

`science` `snowflake` `crystal` `explainer`

### 11. Earth Tilt and Seasons

<img src="gifs/earth-axial-tilt-seasons.gif" alt="Earth Tilt and Seasons" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Simple flat diagram on a dark navy background: a glowing yellow Sun in the center and a tilted Earth circling it on a thin elliptical path, the Earth's axis staying pointed the same way so the lit half shifts between the northern and southern hemispheres. No text labels, fixed camera.
```

`earth` `seasons` `astronomy` `diagram`

### 12. Moon Phases Orbit Explainer

<img src="gifs/moon-phases-orbit-explainer.gif" alt="Moon Phases Orbit Explainer" width="360">

<sub>16 frames · 308×308 · 1.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
Simple flat diagram on a navy background with the Earth in the center and the Moon circling it, the sunlit half of the Moon shifting so its visible shape cycles from new to full and back.
```

`moon` `astronomy` `diagram` `science`

**[See all 32 prompts in this category →](categories/explainers.md)**

## Holidays & Greetings

The 12 newest of 32 prompts in this category. [See all 32 →](categories/holidays.md)

### 1. Yule Log Cake Sparkler Glow

<img src="gifs/yule-log-cake-sparkler-holiday.gif" alt="Yule Log Cake Sparkler Glow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Warm storybook illustration on a deep pine-green backdrop: a chocolate frosted yule log cake dusted with powdered sugar and topped with tiny red berries and rosemary sprigs sits centered on a cream plate; a single golden sparkler planted on top crackles gently, showering soft glowing golden sparks that drift outward and fade. Fixed camera, no cuts, no zoom, no text.
```

`yule log` `holiday` `sparkler` `christmas` `cake`

### 2. Luna Moth Moon Envelope

<img src="gifs/moth-moon-envelope-postcard.gif" alt="Luna Moth Moon Envelope" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-moth-moon-postcard/README.md)

**Prompt**

```text
A small lavender luna moth in a navy envelope opens its wings, releases one tiny gold crescent charm, then folds back into the envelope as the charm disappears behind the flap. Flat midnight-blue field, gold-foil accents, paper-cut sticker, fixed camera, no text, seamless short animation.
```

`luna moth` `envelope` `crescent` `paper-cut` `greeting`

### 3. Frosted Pinecone Holiday Ornament

<img src="gifs/pinecone-ribbon-snow-holiday.gif" alt="Frosted Pinecone Holiday Ornament" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A frosted golden-brown pinecone ornament tied with a red velvet bow hangs from a spruce twig, gently swaying side to side as soft white snowflakes drift across a deep twilight blue background and tiny warm sparkles glint, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`pinecone` `ornament` `winter` `holiday` `snow`

### 4. Miniature Christmas Tree Twinkle

<img src="gifs/miniature-christmas-tree-twinkle.gif" alt="Miniature Christmas Tree Twinkle" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [SurgePix on GitHub](https://github.com/SurgePix/gpt-image-2-6-gif-prompts#christmas-tree-gif-with-twinkling-lights)

**Prompt**

```text
Create a seamlessly looping Christmas greeting GIF of a miniature Christmas tree decorated with red ribbons, golden ornaments, warm string lights, and a gold star on top. Place neatly wrapped red and cream gift boxes around its base on a snowy circular platform. Use a charming handcrafted 3D style, a pure white background, and cozy golden lighting. Keep the camera, tree, ornaments, star, gift boxes, and platform completely still. Animate only the string lights gently twinkling and a few delicate snowflakes drifting down in a repeating pattern. Preserve every decoration's shape and position throughout. Leave clean space above and beside the tree for a greeting to be added later. Make the first and last frames connect smoothly. Keep the image text-free.
```

`christmas` `tree` `twinkle` `snow` `3d`

### 5. Pop-up Holiday Card

<img src="gifs/holiday-popup-card-tree-open.gif" alt="Pop-up Holiday Card" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A red paper greeting card on a wooden table opens by itself and a paper pine tree pops up from the fold, little paper stars spring out around it, warm cozy light, papercraft style, fixed camera, no cuts, no zoom.
```

`holiday card` `pop-up` `christmas` `papercraft`

### 6. Christmas Cracker Pop

<img src="gifs/christmas-cracker-pull-pop.gif" alt="Christmas Cracker Pop" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-13</sub>

**Prompt**

```text
Two mittened hands pull a striped red and gold Christmas cracker from both ends until it pops open, sending out a paper crown, tiny stars and confetti over a wooden table, warm flat illustration, fixed camera, no cuts, no zoom.
```

`christmas` `cracker` `confetti` `holiday`

### 7. Gingerbread Man Waving

<img src="gifs/gingerbread-man-wave-greeting.gif" alt="Gingerbread Man Waving" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A smiling gingerbread man with white icing details waves one arm cheerfully and bounces slightly, a small red scarf fluttering, with the words "Happy Holidays" in simple icing-style letters below, flat festive illustration on a warm red background, fixed camera, no cuts, no zoom.
```

`gingerbread` `holiday` `greeting` `christmas`

### 8. Stockings Sway Above the Fireplace

<img src="gifs/stocking-mantel-sway-firelight.gif" alt="Stockings Sway Above the Fireplace" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
Three knitted holiday stockings in red, green and cream hanging in a row from a wooden mantel, swaying slightly from side to side while warm firelight from below flickers across them and a string of small warm lights along the mantel twinkles. Cozy flat illustration, wide frame, fixed camera, no cuts, no zoom.
```

`christmas` `stockings` `fireplace` `cozy` `holiday`

### 9. Gingerbread House Lights Up

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="Gingerbread House Lights Up" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 10. Front Door Wreath Bell Jingle

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="Front Door Wreath Bell Jingle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

### 11. Winter Solstice Tangyuan

<img src="gifs/winter-solstice-tangyuan-bowl.gif" alt="Winter Solstice Tangyuan" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Close-up of a white porcelain bowl of pink and white glutinous rice balls in clear sweet soup on a wooden table, a ceramic spoon slowly lifting one rice ball out of the soup while soft steam rises. Warm winter evening light, fixed camera, no cuts, no zoom.
```

`winter-solstice` `tangyuan` `chinese-festival` `steam`

### 12. Holiday Mailbox Letters

<img src="gifs/red-mailbox-holiday-letters.gif" alt="Holiday Mailbox Letters" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Claymation scene of a small round red mailbox standing in fresh snow, its front flap popping open and three little white envelopes with red wax seals fluttering out and up into the falling snow. Warm cozy holiday lighting, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `mailbox` `claymation`

**[See all 32 prompts in this category →](categories/holidays.md)**

## Product Showcase

The 12 newest of 35 prompts in this category. [See all 35 →](categories/product.md)

### 1. Mint Vintage Typewriter Carriage

<img src="gifs/vintage-typewriter-carriage-product.gif" alt="Mint Vintage Typewriter Carriage" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Minimalist studio product shot on a soft warm-gray seamless backdrop: a compact mint-green mechanical typewriter angled gently in the center; two shiny chrome typebars snap swiftly upward in turn to strike a blank cream sheet of paper while the carriage shifts smoothly one notch to the left and returns cleanly. Fixed camera, no cuts, no zoom, no brand logos or text.
```

`typewriter` `vintage` `product` `mechanical` `studio`

### 2. Clockwork Tin Crab Walk

<img src="gifs/clockwork-crab-tin-walk.gif" alt="Clockwork Tin Crab Walk" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-clockwork-crab-walk/README.md)

**Prompt**

```text
A toy clockwork crab assembled from copper tin and turquoise enamel takes four sideways steps on a dark blue tabletop. Its little wind-up key turns and alternating leg pairs lift visibly. Use a side silhouette, fixed camera and an invisible moving-belt effect to keep it centered. Clean mechanical loop, no words.
```

`clockwork` `tin toy` `crab` `mechanical` `loop`

### 3. Manual Coffee Grinder Crank

<img src="gifs/manual-coffee-grinder-crank-product.gif" alt="Manual Coffee Grinder Crank" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Minimalist product shot of a matte black and walnut manual coffee grinder centered on a pale stone counter, its top wooden crank handle turning smoothly in steady circles, soft studio side light, no logos or text, fixed camera, no cuts, no zoom.
```

`coffee grinder` `product` `minimal` `studio` `walnut`

### 4. Trail Bottle Colorways Flash

<img src="gifs/trail-bottle-colorway-flash.gif" alt="Trail Bottle Colorways Flash" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-trail-bottle-colorways/README.md)

**Prompt**

```text
A compact ribbed aluminum trail bottle centered on a stationary plinth. Flash from persimmon to ultramarine to chalk to moss while each background shifts to a complementary flat tone. Keep cap, bottle silhouette, camera, scale and shadows aligned across all cuts. Editorial product GIF, no labels or text, cycle to orange.
```

`product` `bottle` `colorways` `flash` `editorial`

### 5. Sea Salt Soap Launch Loop

<img src="gifs/sea-salt-soap-plinth-cuts.gif" alt="Sea Salt Soap Launch Loop" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-soap-launch-loop/README.md)

**Prompt**

```text
A pale blue rectangular bar of unbranded sea-salt soap turns slowly on a sand-colored terrazzo plinth. Cut on the rotation through three matching views: wet blue tiles, frosted glass, then the original terrazzo. Hard directional light brings out salt crystals, tactile premium product styling, clean geometry, no lettering or logos, rhythmically looped.
```

`product` `soap` `turntable` `match cut` `minimal`

### 6. Wooden Music Box Opening

<img src="gifs/music-box-lid-open-gears-product.gif" alt="Wooden Music Box Opening" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Product shot of a polished walnut music box on a cream backdrop, its lid slowly lifts open and a small brass cylinder inside starts turning while tiny gold music notes float up, soft studio light, fixed camera, no cuts, no zoom.
```

`music box` `product` `wood` `gift`

### 7. Ski Goggles Lens Shine

<img src="gifs/ski-goggles-lens-reflection-product.gif" alt="Ski Goggles Lens Shine" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A pair of unbranded ski goggles with a mirrored orange lens rests on fresh snow, the reflection of a blue mountain ridge slides across the lens while a few snowflakes drift down, crisp studio product shot, fixed camera, no cuts, no zoom.
```

`product` `ski goggles` `winter` `reflection`

### 8. Sneaker Slow Turntable

<img src="gifs/sneaker-sole-spin-product-shot.gif" alt="Sneaker Slow Turntable" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A single white-and-mint running sneaker floats centered on a seamless light gray studio background and rotates slowly on its vertical axis, soft shadow beneath, clean commercial product lighting, fixed camera, no cuts, no zoom.
```

`sneaker` `product` `turntable` `studio`

### 9. Mechanical Watch Movement Macro

<img src="gifs/mechanical-watch-gears-tick-macro.gif" alt="Mechanical Watch Movement Macro" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A macro product shot of an open mechanical watch movement on a dark slate surface, brass gears turning slowly, the balance wheel swinging back and forth in a steady rhythm, and a small highlight gliding across the polished steel bridges. Studio lighting, shallow depth of field, fixed camera, no cuts, no zoom.
```

`watch` `gears` `macro` `product` `luxury`

### 10. Camera Lens Aperture Blades

<img src="gifs/camera-lens-aperture-blades-close.gif" alt="Camera Lens Aperture Blades" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Front close-up product shot of a black camera lens on a dark grey background, the metal aperture blades inside slowly close from wide open to a small hexagon and then open back up, a soft studio highlight sliding across the front glass. Sleek, minimal, high contrast, fixed camera, no cuts, no zoom.
```

`camera` `lens` `aperture` `product` `tech`

### 11. Gooseneck Kettle Pour-Over

<img src="gifs/gooseneck-kettle-pour-over-drip.gif" alt="Gooseneck Kettle Pour-Over" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Minimal product shot of a matte black gooseneck kettle pouring a thin steady stream of hot water in a slow circle into a white ceramic pour-over dripper on a clear glass carafe, coffee drips into the carafe below and a little steam rises. Warm beige studio background, soft side light, photorealistic, fixed camera, no cuts, no zoom.
```

`product` `coffee` `kettle` `pour-over`

### 12. Aroma Diffuser Mist

<img src="gifs/amber-glass-diffuser-mist.gif" alt="Aroma Diffuser Mist" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Product shot of an amber glass essential oil diffuser with a light wood base on a linen-covered shelf, a soft column of white mist rising and curling from its top while a warm glow pulses in the base. Calm spa mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`product` `diffuser` `home` `mist`

**[See all 35 prompts in this category →](categories/product.md)**

## Food & Drinks

The 12 newest of 35 prompts in this category. [See all 35 →](categories/food.md)

### 1. Flaky Egg Tart Custard Wobble

<img src="gifs/egg-tart-custard-wobble-food.gif" alt="Flaky Egg Tart Custard Wobble" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Appetizing studio macro food shot on a warm terracotta ceramic plate over a pale linen table: a freshly baked golden flaky pastry egg tart with lightly caramelized spots sits centered; the glossy silky yellow custard filling gives two gentle springy wobbles from side to side while a faint wisp of warm steam rises softly above. Fixed camera, no cuts, no zoom, no text.
```

`egg tart` `pastry` `custard` `wobble` `food`

### 2. Taiyaki Iron Mold Steam

<img src="gifs/taiyaki-iron-mold-steam-food.gif" alt="Taiyaki Iron Mold Steam" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Cozy close-up studio food shot on a dark wood counter: a black cast-iron fish-shaped taiyaki mold rests centered with a golden-brown crispy taiyaki waffle nestled inside; the top iron lid lifts slightly upward, releasing two delicate curls of warm white steam into the air before settling gently back down. Fixed camera, no cuts, no zoom, no text.
```

`taiyaki` `street food` `steam` `cast iron` `food`

### 3. Ginger Tea Steam Cinemagraph

<img src="gifs/ginger-tea-lacquer-steam.gif" alt="Ginger Tea Steam Cinemagraph" width="360">

<sub>9 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-ginger-tea-steam/README.md)

**Prompt**

```text
A low glass cup of ginger tea on a deep-red lacquer tray, seen from the side in a close studio shot. Two translucent strands of steam slowly uncurl and fade while the cup, sliced ginger and reflected daylight remain still. Cozy shallow depth of field, no text, quiet repeating cinemagraph GIF.
```

`ginger tea` `steam` `cinemagraph` `drink` `cozy`

### 4. Warm Pretzel Sea Salt Sprinkle

<img src="gifs/pretzel-salt-sprinkle-bake-food.gif" alt="Warm Pretzel Sea Salt Sprinkle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Close-up of a freshly baked glossy golden-brown soft pretzel resting on a rustic wooden board, coarse white sea salt flakes gently sprinkle down onto its crust while thin wisps of warm steam drift upward, cozy bakery light, fixed camera, no cuts, no zoom.
```

`pretzel` `bakery` `food` `salt` `steam`

### 5. Crepe Batter Swirl on Griddle

<img src="gifs/crepe-pan-batter-swirl-food.gif" alt="Crepe Batter Swirl on Griddle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
Close-up angled view of a dark cast-iron griddle where a wooden T-shaped spreader smoothly circles to swirl golden crepe batter into a thin even round, light wisps of steam rising, warm bistro lighting, fixed camera, no cuts, no zoom.
```

`crepe` `cooking` `food` `steam` `breakfast`

### 6. Chocolate Lava Cake

<img src="gifs/chocolate-lava-cake-spoon-ooze.gif" alt="Chocolate Lava Cake" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Close-up of a chocolate lava cake on a white plate dusted with powdered sugar, a spoon presses into it and warm molten chocolate slowly oozes out onto the plate, soft restaurant light, fixed camera, no cuts, no zoom.
```

`chocolate` `dessert` `food` `lava cake`

### 7. Tea Leaves Unfurling

<img src="gifs/tea-leaves-unfurl-glass-pot.gif" alt="Tea Leaves Unfurling" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
Close-up of a clear glass teapot on a wooden table, hot water swirls inside as rolled green tea leaves slowly unfurl and drift down while the water turns pale gold, soft window light, fixed camera, no cuts, no zoom.
```

`tea` `glass` `food` `macro`

### 8. Takoyaki Flip

<img src="gifs/takoyaki-pan-pick-flip.gif" alt="Takoyaki Flip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
Close-up of a round cast iron takoyaki pan where two thin picks flip the golden batter balls one after another, steam rising and batter sizzling, appetizing flat illustration, fixed camera, no cuts, no zoom.
```

`takoyaki` `street food` `sizzle` `cooking`

### 9. Ramen Noodles Lifted With Chopsticks

<img src="gifs/ramen-bowl-steam-noodle-lift.gif" alt="Ramen Noodles Lifted With Chopsticks" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A close-up of a steaming bowl of ramen with a soft egg and green onions, chopsticks lift a bundle of noodles slowly upward while steam curls off the broth, warm moody lighting on a wooden counter, fixed camera, no cuts, no zoom.
```

`ramen` `noodles` `steam` `food`

### 10. Crème Brûlée Spoon Crack

<img src="gifs/creme-brulee-spoon-crack.gif" alt="Crème Brûlée Spoon Crack" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A close-up of a crème brûlée in a white ramekin on a wooden table, a silver spoon taps the caramelized sugar top and it cracks into glossy amber shards, revealing the pale creamy custard underneath. Warm soft light, shallow depth of field, fixed camera, no cuts, no zoom.
```

`dessert` `creme brulee` `food` `close-up` `crack`

### 11. Roasted Sweet Potato Split Open

<img src="gifs/roasted-sweet-potato-split-steam.gif" alt="Roasted Sweet Potato Split Open" width="360">

<sub>32 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a roasted sweet potato with dark caramelized skin resting on brown paper on a wooden table, two hands in grey knit gloves gently break it in half to reveal bright orange fluffy flesh, and a soft swirl of steam rises from the middle. Warm winter street-food mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`sweet potato` `street food` `winter` `steam` `food`

### 12. Mulled Wine Stir

<img src="gifs/mulled-wine-orange-star-anise-stir.gif" alt="Mulled Wine Stir" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Glass mug of deep red mulled wine on a wooden table with an orange slice, a star anise and a cinnamon stick floating on top, a cinnamon stick slowly stirs the drink in a circle and the orange slice turns with the swirl while steam rises. Warm candlelit background with soft bokeh, cozy food photography, fixed camera, no cuts, no zoom.
```

`food` `drink` `winter` `mulled-wine`

**[See all 35 prompts in this category →](categories/food.md)**

## Animated Avatars

The 12 newest of 29 prompts in this category. [See all 29 →](categories/avatars.md)

### 1. Chinchilla Knit Beret Avatar

<img src="gifs/chinchilla-knit-beret-ear-wiggle-avatar.gif" alt="Chinchilla Knit Beret Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-20</sub>

**Prompt**

```text
Cute animated avatar portrait framed neatly inside a soft lavender circular badge on a clean solid cream background: a fluffy silver-gray chinchilla wearing a cozy terracotta knit beret and round brass glasses wiggles both round ears playfully twice and gives a warm friendly blink. Fixed camera, no cuts, no zoom, no text.
```

`chinchilla` `beret` `avatar` `cute` `animal`

### 2. Snowy Ferret in Earmuffs

<img src="gifs/ferret-earmuffs-nose-twitch-avatar.gif" alt="Snowy Ferret in Earmuffs" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-19</sub>

**Prompt**

```text
A round avatar portrait of a fluffy white ferret wearing burgundy plush earmuffs, facing forward against a plain soft slate-blue background; it tilts its head slightly, twitches its pink nose twice, and gives a cheerful blink, clean flat illustration, fixed camera, no cuts, no zoom.
```

`ferret` `avatar` `earmuffs` `blink` `cute`

### 3. Alpaca in a Scarf

<img src="gifs/alpaca-scarf-chew-blink-avatar.gif" alt="Alpaca in a Scarf" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-17</sub>

**Prompt**

```text
A round avatar portrait of a fluffy cream alpaca wearing a striped red scarf, facing the viewer, it chews slowly, blinks once and wiggles its ears, soft flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`alpaca` `avatar` `blink` `cute`

### 4. Puffin in a Bobble Hat

<img src="gifs/puffin-bobble-hat-blink-avatar.gif" alt="Puffin in a Bobble Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-14</sub>

**Prompt**

```text
A round avatar portrait of a cheerful puffin wearing a teal knitted bobble hat facing the viewer, it blinks twice and tilts its head so the pom-pom swings, soft flat illustration, centered on a plain peach background, fixed camera, no cuts, no zoom.
```

`puffin` `avatar` `blink` `cute`

### 5. Red Panda Head Tilt Avatar

<img src="gifs/red-panda-blink-head-tilt-avatar.gif" alt="Red Panda Head Tilt Avatar" width="360">

<sub>40 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-12</sub>

**Prompt**

```text
A round avatar portrait of a fluffy red panda facing the viewer, it blinks slowly and tilts its head gently from side to side with ears twitching, soft pastel flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`red panda` `avatar` `blink` `cute`

### 6. Snowy Owl in a Scarf Avatar

<img src="gifs/snowy-owl-scarf-head-turn-avatar.gif" alt="Snowy Owl in a Scarf Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-11</sub>

**Prompt**

```text
A round avatar-style portrait of a fluffy snowy owl wearing a mustard yellow knitted scarf, centered on a soft teal background, it slowly tilts its head to one side, blinks its big amber eyes, then tilts back upright while a few snowflakes drift past. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`owl` `avatar` `scarf` `winter` `blink`

### 7. Arctic Hare in a Pom-Pom Hat

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="Arctic Hare in a Pom-Pom Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 8. Lynx Earflap Hat Avatar

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="Lynx Earflap Hat Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 9. Hedgehog Mug Sip Avatar

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="Hedgehog Mug Sip Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 10. Fennec Fox Earmuff Avatar

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="Fennec Fox Earmuff Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

### 11. Hamster Chef Nod Avatar

<img src="gifs/hamster-chef-hat-nod-avatar.gif" alt="Hamster Chef Nod Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Round golden hamster in a tall white chef hat, head and shoulders centered on a warm peach background, nodding happily twice with its cheeks puffing out, the hat wobbling. Soft 3D clay style, fixed camera, no cuts, no zoom.
```

`hamster` `chef` `avatar` `nod`

### 12. Chameleon Color Shift Avatar

<img src="gifs/chameleon-beanie-color-shift-avatar.gif" alt="Chameleon Color Shift Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Cute chibi chameleon wearing a mustard knit beanie, head and shoulders centered on a soft mint background, its skin slowly shifting from green to coral to teal while its big round eyes swivel left and right. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`chameleon` `avatar` `color-shift` `cute`

**[See all 29 prompts in this category →](categories/avatars.md)**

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
