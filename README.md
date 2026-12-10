# Awesome AI GIF Prompts · 737+ Cases

**English** · [简体中文](README_zh.md)

![prompts](https://img.shields.io/badge/prompts-737-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--10-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated collection of prompts for making **animated GIFs directly with AI** — stickers, reactions, flash cuts, brand reels, ambient loops and pixel art. Our own examples were generated from the exact prompt shown, with no editing; community picks are marked with their source and credited to their creators.

> 🔄 **Updated daily** — 10 new prompts tested by us plus up to 10 credited community picks from X and the web, almost every day. Last update: **2026-12-10**. ⭐ Star or 👀 watch the repo to get new cases.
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
- [Stickers & Reactions](#stickers-reactions) · 245 prompts
- [Flash Cuts & Brand Reels](#flash-cuts-brand-reels) · 96 prompts
- [Ambient Loops](#ambient-loops) · 166 prompts
- [Pixel Art & UI Motion](#pixel-art-ui-motion) · 106 prompts
- [Science & Explainers](#science-explainers) · 26 prompts
- [Holidays & Greetings](#holidays-greetings) · 24 prompts
- [Product Showcase](#product-showcase) · 26 prompts
- [Food & Drinks](#food-drinks) · 25 prompts
- [Animated Avatars](#animated-avatars) · 23 prompts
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

The 12 newest of 245 prompts in this category. [See all 245 →](categories/stickers.md)

### 1. Raccoon Tangled in Gift Ribbon

<img src="gifs/raccoon-ribbon-tangle-wiggle-sticker.gif" alt="Raccoon Tangled in Gift Ribbon" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Round cartoon raccoon sitting in the center of the frame, wrapped up in a long shiny red gift ribbon with a big bow on its head, wiggling side to side to get free until the ribbon loosens and it gives a sheepish grin. Flat sticker style with a thick white outline, soft cream background, fixed camera, no cuts, no zoom.
```

`raccoon` `gift` `ribbon` `christmas` `sticker`

### 2. Otter Ice Skate Spin

<img src="gifs/otter-ice-skate-spin-sticker.gif" alt="Otter Ice Skate Spin" width="360">

<sub>40 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Chubby chibi sea otter in a mustard yellow scarf and tiny white ice skates standing in the center of the frame on a small frozen pond, doing one happy spin on the spot with its arms out, scarf ends fluttering, then stopping with a proud little pose. Flat sticker style with a thick white outline, pale icy blue background, fixed camera, no cuts, no zoom.
```

`otter` `ice skating` `winter` `sticker` `chibi`

### 3. Walrus Mitten Clap

<img src="gifs/walrus-mitten-clap-sticker.gif" alt="Walrus Mitten Clap" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Round cartoon walrus with small ivory tusks wearing teal mittens on its flippers, sitting in the center of the frame and clapping three times with a big happy grin while tiny sparkles pop around it. Soft lavender background, flat sticker illustration with thick white outline, fixed camera, no cuts, no zoom.
```

`sticker` `walrus` `applause` `reaction`

### 4. Polar Bear Cub Sled Slide

<img src="gifs/polar-bear-cub-sled-slide-sticker.gif" alt="Polar Bear Cub Sled Slide" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Chubby chibi polar bear cub in a red knit hat sitting on a small wooden sled in the center of the frame, raising both paws and cheering as the sled glides a little forward over soft snow and settles back. Pale icy blue background with a few snowflakes, flat sticker illustration with thick white outline, fixed camera, no cuts, no zoom.
```

`sticker` `polar-bear` `winter` `cute`

### 5. Octopus Juggling Oranges

<img src="gifs/octopus-juggling-oranges-sticker.gif" alt="Octopus Juggling Oranges" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Chibi pink octopus sticker with a thick white outline, juggling three oranges with its tentacles in a smooth circle and grinning proudly, on a plain lilac background. Flat cartoon style, fixed camera.
```

`octopus` `juggling` `sticker` `cute`

### 6. Sleepy Sloth Coffee Sticker

<img src="gifs/sleepy-sloth-coffee-sticker.gif" alt="Sleepy Sloth Coffee Sticker" width="360">

<sub>16 frames · 307×307 · 2.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
Sticker-style cartoon of a sleepy sloth in pajamas hugging a giant coffee mug on a white background, eyelids drooping shut then snapping open after a sip.
```

`sloth` `coffee` `sleepy` `sticker`

### 7. Cat Blanket Burrito

<img src="gifs/cat-blanket-burrito-sticker.gif" alt="Cat Blanket Burrito" width="360">

<sub>9 frames · 414×413 · 1.6s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A chubby gray cat rolled up in a cream blanket like a burrito, sticker style with a thick white outline, only its head peeking out as it slowly blinks sleepy eyes.
```

`cat` `blanket` `sleepy` `sticker`

### 8. Surprised Toast Pop-Up

<img src="gifs/toast-pops-surprised.gif" alt="Surprised Toast Pop-Up" width="360">

<sub>16 frames · 307×307 · 1.8s · gpt-image-2.6 · generated 2026-11-30</sub>

**Prompt**

```text
A cheerful retro toaster on a white background; two slices of toast with cartoon faces pop up into the air, look shocked with wide eyes, then drop back down into the slots. Bold outlines, sticker style with white border.
```

`toast` `breakfast` `sticker` `funny`

### 9. Sloth Hitting Snooze

<img src="gifs/sloth-alarm-snooze.gif" alt="Sloth Hitting Snooze" width="360">

<sub>9 frames · 410×405 · 2.0s · gpt-image-2.6 · generated 2026-11-29</sub>

**Prompt**

```text
A chubby cartoon sloth in pajamas lies in bed as a red alarm clock rings and shakes; the sloth slowly reaches out, taps the clock silent, and sinks back into the pillow with a happy sigh. Bold outlines, sticker style with white border.
```

`sloth` `morning` `sticker` `sleepy`

### 10. Cat Typing at Furious Speed

<img src="gifs/cat-typing-keyboard-fast.gif" alt="Cat Typing at Furious Speed" width="360">

<sub>44 frames · 360×360 · 3.7s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**Prompt**

```text
ものすごい速さでキーボードを打つ猫の、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`cat` `keyboard` `work` `meme` `minimal-prompt`

### 11. Dancing Cat in a Flower Costume

<img src="gifs/flower-costume-cat-dance.gif" alt="Dancing Cat in a Flower Costume" width="360">

<sub>65 frames · 360×360 · 5.4s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**Prompt**

```text
花の着ぐるみを着て踊る猫の、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`cat` `dance` `costume` `minimal-prompt` `japanese`

### 12. Suit Cat Leaving Work with Pop-in Caption

<img src="gifs/suit-cat-osakini-shitsurei.gif" alt="Suit Cat Leaving Work with Pop-in Caption" width="360">

<sub>16 frames · 298×318 · 2.3s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [@asahi_ai_x on X](https://x.com/asahi_ai_x/status/2125397102457168019)

**Prompt**

```text
GIFを作って。スーツを着た白い猫が、鞄を持って、会釈して手を振る。画面の下に「お先に失礼します」の日本語の文字が下から弾むように「ぽん」と現れる（文字は大きく太く、一度出たら崩さない）。猫の顔は最初から最後まで同じ顔。背景は白、文字は読みやすい濃い紺色。最後は最初と同じ立ち姿に戻るなめらかなループ。コマ数は多めで。
```

`cat` `office` `caption` `japanese-text` `greeting`

**[See all 245 prompts in this category →](categories/stickers.md)**

## Flash Cuts & Brand Reels

The 12 newest of 96 prompts in this category. [See all 96 →](categories/flash.md)

### 1. ViNano Neon Sign Flickers On

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano Neon Sign Flickers On" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 2. ViNano Paper Fold Reveal

<img src="gifs/vinano-paper-fold-reveal.gif" alt="ViNano Paper Fold Reveal" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 3. Silver Balloon Thank You

<img src="gifs/silver-balloon-thank-you.gif" alt="Silver Balloon Thank You" width="360">

<sub>30 frames · 480×270 · 3.0s · Gemini</sub>

📌 **Source:** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**Prompt**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 4. Flickering Hebrew Neon Bakery Sign

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="Flickering Hebrew Neon Bakery Sign" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**Prompt**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

### 5. Heisei Era SNS GIF

<img src="gifs/heisei-era-sns-gif.gif" alt="Heisei Era SNS GIF" width="360">

<sub>6 frames · 480×480 · 1.3s · GPT Image 2.6</sub>

📌 **Source:** [@rem_rev on X](https://x.com/rem_rev/status/2118252486360498485)

**Prompt**

```text
平成を象徴する何か。SNS向けのGIF画像を生成して下さい。
```

`heisei` `retro` `nostalgia` `social`

### 6. Orange bear mascot with scarf waves

<img src="gifs/orange-bear-scarf-mascot.gif" alt="Orange bear mascot with scarf waves" width="360">

<sub>12 frames · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **Source:** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**Prompt**

```text
製作一張品牌吉祥物 GIF。角色是一隻圓潤、可愛的橘色小熊，戴著米白色圍巾，站在簡潔的淺色背景前。小熊慢慢揮手，露出友善笑容。保留品牌配色與角色比例，循環播放，背景固定。
```

`mascot` `bear` `brand`

### 7. Round robot mascot welcome wave

<img src="gifs/robot-mascot-welcome-wave.gif" alt="Round robot mascot welcome wave" width="360">

<sub>12 frames · 357×358 · 1.9s · GPT Image 2.6</sub>

📌 **Source:** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**Prompt**

```text
請製作一張 GIF 動畫，一隻圓潤可愛的機器人吉祥物站在畫面中央，先微笑眨眼，再抬起右手向觀眾揮手，最後恢復站立姿勢。使用柔和的藍白配色、簡潔 3D 插畫風格，背景灰白。保持角色造型、配色及身體比例一致，鏡頭固定，製作可以無縫循環的動畫。
```

`mascot` `brand` `3d`

### 8. "ON AIR" neon sign with level meter

<img src="gifs/on-air-neon-meter-pulse.gif" alt=""ON AIR" neon sign with level meter" width="360">

<sub>9 frames · 480×270 · 1.6s · GPT Image 2.6</sub>

📌 **Source:** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/gpt-image-2-6)

**Prompt**

```text
Locked tripod close-up shot through a dark midnight recording studio glass booth window, 16:9 looping animation. Inside the dark acoustic booth, a sleek red neon sign reading 'ON AIR' above a minimal 4-bar digital LED audio level meter pulses in a clean seamless cycle: frame 1 starts at a soft dim crimson resting glow with four low blue meter bars, frames 3 to 6 flare into a bright vermilion neon halo with warm glass reflections while the LED bars jump into yellow and red peaks, and frames 7 to 9 settle smoothly back to the exact dim resting glow and four blue bars of frame 1. Condenser microphone silhouette and studio headphones in foreground stay completely still.
```

`neon` `studio` `text`

### 9. EMBER logo with flickering flame

<img src="gifs/ember-logo-flame-flicker.gif" alt="EMBER logo with flickering flame" width="360">

<sub>8 frames · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/chatgpt-gif)

**Prompt**

```text
Minimalist flat vector brand logo lockup on a solid charcoal-black square background, locked front-on view. Centered copper-orange stylized campfire emblem above clean cream geometric sans-serif all-caps wordmark reading "EMBER". Only the center flame tongue of the copper emblem flickers smoothly upward a few pixels and settles back into its exact starting silhouette on the final frame for a clean loop. Keep the wordmark "EMBER" and side logs completely motionless across every frame, crisp flat colors.
```

`logo` `brand` `flat`

### 10. 360 kickflip on a skateboard

<img src="gifs/skateboard-kickflip-360.gif" alt="360 kickflip on a skateboard" width="360">

<sub>12 frames · 358×356 · 1.3s · gpt-image-2.6-gif</sub>

📌 **Source:** [@justynclark on X](https://x.com/justynclark/status/2118189691820482677)

**Prompt**

```text
Create a GIF of a 360 kickflip on a skateboard
```

`skateboard` `sport` `trick`

### 11. Idiom riddle: four ceramic props bounce in turn

<img src="gifs/idiom-riddle-ceramic-props.gif" alt="Idiom riddle: four ceramic props bounce in turn" width="360">

<sub>36 frames · 480×640 · 3.0s · gpt-image-2.6-gif</sub>

📌 **Source:** [@GeekCatX on X](https://x.com/GeekCatX/status/2118160560290480519)

**Prompt**

```text
制作一个中国成语物件猜谜 GIF 动图，竖版 3:4，精致可爱的短视频封面风格。

【输出规格】
输出一个可播放的 GIF 动图。
画面尺寸：768×1024 像素。
总时长：3秒，无限循环。
建议帧率：20fps，约60帧。
动画包含4个连续动作段，每段0.75秒，分别对应四件物品。
全程为同一个完整画面，镜头固定，构图固定，没有切镜、推拉、摇移或缩放。
【制作原则：同一母版，局部动画】
先建立一张完整的静态母版，再基于同一母版制作动画。
所有帧保持相同的背景、构图、文字、台面、物件造型、材质、颜色与光照。
只允许当前指定物件进行小幅竖直位移，并同步调整它的局部高光、接触阴影与倒影。
其余三个物件保持静止。
文字必须使用同一份静态图层，在全部帧中重复使用，不要逐帧重新绘制。
【背景】
深蓝色专业摄影棚背景，中心为柔和宝蓝色，向四周自然渐暗为午夜蓝。
背景纯净，具有轻微柔光晕，渐变细腻，没有明显纹理和杂乱装饰。
背景空白区域分布3—5个微小、低亮度的金色光点。
光点沿非常短的闭合轨迹缓慢漂浮，一个循环周期为3秒。
光点不穿过文字或物件，不闪烁、不突然出现或消失，循环结束时回到起始位置。
【文字：全程完全静止】
画面中只允许出现以下两行文字，不增加任何其他文字：
第一行：
物件藏着一个成语

第二行：
你猜出来了吗
第一行位于画面顶部居中，使用明黄色 #FFD54A 的超粗圆体大字，字形饱满圆润，带浅描边和轻微投影。
第二行位于第一行正下方，使用白色粗圆体，字号约为第一行的60%。

两行文字保持足够行距，四周预留安全边距，不贴边、不裁切。
汉字笔画完整，字形标准，清晰易读，无错别字。
在所有帧中，文字的位置、字号、字距、笔画、颜色、描边、阴影与透明度完全一致。
文字不参与弹跳、高光扫动、闪烁或任何其他动画。
【台面与构图】
画面中下部是一条横向浅木纹展示台。
台面干净，木纹细腻，具有柔和、克制的反光。
四件物品集中排列于画面中下部，物件组占画面宽度约85%—90%。
四件物品位于同一前后层级，静止时底部对齐于同一条台面接触基线。
它们具有接近的视觉体量，间距均匀，彼此留出清晰空隙。
不前后错落、不堆叠、不互相遮挡。

采用固定的轻微俯视角度，能够清楚看见杯口和水面，同时保持四件物品横向并排的秩序感。
【四件物品：顺序固定】
从左到右严格依次为：
一辆红色Q版小汽车。
圆润饱满，车身呈中国红，轮子与车窗清晰可辨，具有精致陶瓷玩具质感。

一个装满清水的青花瓷杯。
杯身具有细腻青花纹样，杯口清晰，能够看见透明清水与柔和水面反光。
杯身无文字，水面保持平稳，不溢出、不飞溅。
一匹金色Q版小马。
造型圆润可爱，具有清晰的马头、鬃毛、四肢与尾巴，表面为温润的金色陶瓷釉面。
一条青绿色盘身小龙。
中国传统小龙造型，身体盘曲，龙头微微抬起，龙角、龙须与鳞片适度简化，神态可爱，具有青绿色陶瓷釉面质感。

四件物品保持各自明确的识别特征。
物件表面没有文字、拼音、标签、数字或答案提示。
【动作规则】
所有物件均为刚性的陶瓷摆件，只允许整体轻轻向上移动，再回到原位。
不挤压、不拉伸、不旋转、不左右移动、不改变造型。

弹跳最高点距离原位约为画面高度的1%，动作轻巧、克制。
每个物件必须完整落回原位后，下一个物件才开始动作。
任意时刻，四件物品中最多只有一件正在运动。
当前物件弹起时，一道低强度、柔和的高光缓缓掠过其表面。
高光只作用于当前物件，不影响文字、背景和其他物件。
物件下方的阴影与倒影随高度轻微变化，落地后恢复母版状态。
小汽车轮子不转，小马不迈腿，小龙不摆尾、不转头。

【3秒动作时间线】
0.00—0.75秒：
红色小汽车完成一次轻轻弹起并落回原位。
瓷杯、小马、小龙保持静止。
0.75—1.50秒：
青花瓷杯完成一次轻轻弹起并落回原位。
汽车、小马、小龙保持静止。

1.50—2.25秒：
金色小马完成一次轻轻弹起并落回原位。
汽车、瓷杯、小龙保持静止。
2.25—3.00秒：
青绿色小龙完成一次轻轻弹起并落回原位。
汽车、瓷杯、小马保持静止。

每个0.75秒动作段均遵循：
短暂停住 → 平缓上升 → 平缓落下 → 落定后短暂停住。
上升和下落采用柔和缓入缓出，不突然跳位，不夸张弹震。

【无缝循环】
首帧与末帧完全一致：
四件物品全部落在原位，所有高光、阴影、倒影与背景光点均回到初始状态。
从末帧接回首帧时，没有位置跳变、亮度跳变或颜色闪动。
循环中不出现黑帧、白帧、残影或重影。

【整体质感】
精致可爱的Q版3D陶瓷摆件，圆润、细腻、通透。
以中国红、金色、青绿色和青花蓝点缀深蓝背景，融入克制的中国传统纹样细节。
顶部柔光配合左右轮廓光，物件边缘高光清晰，台面倒影柔和。
整体具有中国文化韵味，适合全年龄观看。
【禁止事项】
不出现成语答案。
不出现额外文字、水印、品牌标志或界面元素。
不出现分镜拼图、四宫格或多画面。
不改变四件物品的数量、顺序、造型、颜色或比例。
不让两个物件同时运动。
不让物件重叠、碰撞、堆叠或横向移位。
不让文字闪烁、变形、位移或重新生成。
不改变相机位置、背景亮度或整体色调。
```

`riddle` `chinese idiom` `3d`

### 12. Psychedelic dancing cat

<img src="gifs/psychedelic-cat-dance.gif" alt="Psychedelic dancing cat" width="360">

<sub>9 frames · 438×390 · 1.4s · gpt-image-2.6-gif</sub>

📌 **Source:** [@xedrik7 on X](https://x.com/xedrik7/status/2118258491043483978)

**Prompt**

```text
psychedelic gif of cat dancing
```

`cat` `psychedelic` `dance`

**[See all 96 prompts in this category →](categories/flash.md)**

## Ambient Loops

The 12 newest of 166 prompts in this category. [See all 166 →](categories/loops.md)

### 1. Ice Cave Light Ripples

<img src="gifs/ice-cave-light-ripple-loop.gif" alt="Ice Cave Light Ripples" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Wide view inside a glowing blue glacier ice cave, sunlight filtering through the translucent ice ceiling creates slow shimmering ripples of light across the frozen walls, while a few tiny ice crystals float and sparkle in the air. Calm, serene, cinematic, fixed camera, no cuts, no zoom.
```

`ice cave` `glacier` `ambient` `winter` `loop`

### 2. Lantern-Lit Snowy Alley

<img src="gifs/lantern-snowy-alley-loop.gif" alt="Lantern-Lit Snowy Alley" width="360">

<sub>24 frames · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Quiet narrow stone alley at night lined with small wooden shops, warm paper lanterns hanging along the eaves glow and sway slightly while gentle snow falls steadily through the lantern light. Deep blue night tones with warm orange highlights, painterly illustration, tall vertical composition, fixed camera, no cuts, no zoom.
```

`loop` `snow` `night` `lanterns`

### 3. Frozen Waterfall Drip

<img src="gifs/frozen-waterfall-icicle-drip-loop.gif" alt="Frozen Waterfall Drip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Wide shot of a small frozen waterfall in a snowy forest, long blue-white icicles hanging from a rocky ledge, single water drops falling from the icicle tips into a dark half-frozen pool below while light snow drifts down. Quiet blue winter morning, fixed camera, no cuts, no zoom.
```

`winter` `ice` `waterfall` `nature`

### 4. Pine Branch Snowfall

<img src="gifs/winter-pine-branch-snowfall-loop.gif" alt="Pine Branch Snowfall" width="360">

<sub>24 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Close-up of a dark green pine branch heavy with fresh snow, the branch dipping slightly as a clump of snow slides off and falls, light snowflakes drifting down past it against a soft grey-blue sky. Quiet winter mood, fixed camera, no cuts, no zoom.
```

`winter` `snow` `nature` `pine`

### 5. Desert Dunes Wind

<img src="gifs/desert-dunes-wind-loop.gif" alt="Desert Dunes Wind" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Wide calm landscape of orange sand dunes under a soft pink dusk sky, wind lifting thin ribbons of sand off the dune crests while a few small clouds drift slowly. Fixed camera, no cuts, no zoom.
```

`desert` `dunes` `wind` `landscape`

### 6. Snowy Cabin Chimney Smoke

<img src="gifs/snowy-cabin-chimney-smoke.gif" alt="Snowy Cabin Chimney Smoke" width="360">

<sub>16 frames · 309×306 · 2.9s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A small wooden cabin on a snowy hillside at dusk, warm light glowing in the windows and gray smoke drifting from the chimney while light snow falls.
```

`cabin` `snow` `winter` `cozy`

### 7. Paper Plane Looping in the Sky

<img src="gifs/paper-plane-sky-loop.gif" alt="Paper Plane Looping in the Sky" width="360">

<sub>9 frames · 438×388 · 1.6s · GPT Image 2.6</sub>

📌 **Source:** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127033281463964104)

**Prompt**

```text
Create a looping GIF of a paper plane doing a slow loop in the sky. Use flat illustration style, smooth movement, and a seamless loop. Keep the background a plain light-blue sky with two small clouds and the subject consistent throughout.
```

`paper plane` `flat illustration` `sky` `loop`

### 8. Paper Boat Sailing Through a Sidewalk Puddle

<img src="gifs/paper-boat-sidewalk-rain-puddle.gif" alt="Paper Boat Sailing Through a Sidewalk Puddle" width="360">

<sub>9 frames · 384×384 · 1.8s · GPT Image 2.6 Flare (API)</sub>

📌 **Source:** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**Prompt**

```text
Looping animation of a tiny paper boat sailing through a rain puddle on a city sidewalk, ripples spreading, flat illustrated style.
```

`paper-boat` `rain` `puddle` `flat-illustration`

### 9. Watercolor Ginger Cat on a Sunny Windowsill

<img src="gifs/watercolor-ginger-cat-sunny-windowsill.gif" alt="Watercolor Ginger Cat on a Sunny Windowsill" width="360">

<sub>9 frames · 432×768 · 1.3s · GPT Image 2.6 Flare (API)</sub>

📌 **Source:** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**Prompt**

```text
Looping animation of a ginger cat on a sunny windowsill, slowly blinking and flicking its tail, watercolor style.
```

`cat` `watercolor` `windowsill` `cozy`

### 10. Rainy Window with Coffee Steam

<img src="gifs/rainy-window-coffee-steam.gif" alt="Rainy Window with Coffee Steam" width="360">

<sub>30 frames · 480×480 · 2.5s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**Prompt**

```text
雨の窓辺で、雨粒とコーヒーの湯気だけが動く、落ち着いたイラストの、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`rain` `coffee` `cozy` `lofi` `minimal-prompt`

### 11. White Dove in Golden Cloud Light

<img src="gifs/golden-cloud-dove-light-rays.gif" alt="White Dove in Golden Cloud Light" width="360">

<sub>9 frames · 288×288 · 1.8s · GPT Image 2.6</sub>

📌 **Source:** [@JasonHeatony7 on X](https://x.com/JasonHeatony7/status/2119882262317560298)

**Prompt**

```text
A seamless looping GIF of a radiant white dove hovering gently in the center of a soft opening in golden clouds, wings spread wide and moving in slow, calm beats, surrounded by warm beams of heavenly light streaming down onto a still, misty river below. Tiny glowing particles of light drift slowly downward, and the light rays softly pulse brighter and dimmer. Locked camera, no zoom or pan. Minimal, peaceful motion. The dove stays in the same spot and its wings complete one full beat so the first and last frames match perfectly for a seamless loop. The dove keeps the same shape, size, two wings and white feathers throughout; natural, realistic wing movement; no morphing, no extra birds. Serene, holy, reverent atmosphere, realistic 8K detail, vertical 9:16.
```

`dove` `clouds` `light-rays` `serene`

### 12. Zebra in a Fingerprint Tunnel

<img src="gifs/fingerprint-zebra-tunnel.gif" alt="Zebra in a Fingerprint Tunnel" width="360">

<sub>9 frames · 480×854 · 1.8s · GPT Image 2.6 Sunburst</sub>

📌 **Source:** [@churvikv on X](https://x.com/churvikv/status/2123819465796206817)

**Prompt**

```text
High-contrast black-and-white conceptual artwork, tall 9:16 vertical composition, mixed-media graphic style. Full bleed edge to edge, no frame, no border, no lettering.
BACKGROUND: a rich matte black surface with a fine pebbled leather grain and subtle diagonal texture, deepening to pure black at the corners and edges.
FINGERPRINT: one enormous white fingerprint fills the frame as the dominant graphic element, its outline a wide oval, slightly tapering toward the top. It is drawn not as solid lines but as hundreds of broken dashed strokes and short parallel bars with softly rounded ends, hand-painted with slight thickness variation, some strokes irregular and chipped. The ridges sweep in long concentric arches and whorls, curving up over the crown and down both sides, with a dense tight cluster of concentric rings in the centre.
TUNNEL: dead centre, the fingerprint ridges part to form a glowing opening — a soft luminous white corridor receding into the distance, its walls a smooth radiant gradient of blurred white and pale grey, brightest at the far end, dissolving into a bright misty haze that halos the centre of the print.
ZEBRA: inside that opening walks a single zebra, seen from directly behind, moving away from the viewer toward the light. Its body is compact and symmetrical, coat a crisp pattern of black and white vertical stripes, a dark mane standing up in a short brush between two rounded ears, a long thin tail hanging straight down the middle of its back, hindquarters rounded and hind hooves faintly visible in the haze. Its silhouette is sharp and dark against the glowing tunnel, its stripes echoing the ridges of the fingerprint around it.
LIGHT: soft white backlight pouring out from the tunnel mouth onto the zebra, rim-lighting its ears and flanks, a gentle glow bleeding into the surrounding ridges.
PALETTE: pure black, charcoal, soft white, pearl grey. Graphic poster feel, minimalist, surreal.
```

`zebra` `surreal` `monochrome`

**[See all 166 prompts in this category →](categories/loops.md)**

## Pixel Art & UI Motion

The 12 newest of 106 prompts in this category. [See all 106 →](categories/pixel-ui.md)

### 1. Pixel Heater Warm-Up Meter

<img src="gifs/pixel-heater-warmup-meter.gif" alt="Pixel Heater Warm-Up Meter" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Pixel art scene of a small retro space heater on a wooden floor beside a shivering pixel cat, the heater coils glow from dark red to bright orange while a pixel temperature meter on the right fills up block by block from blue to red, and the cat stops shivering and curls up happily. 16-bit game style, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `heater` `progress bar` `cat` `winter`

### 2. Pixel Snowball Loading Bar

<img src="gifs/pixel-snowball-loading-bar.gif" alt="Pixel Snowball Loading Bar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Pixel art loading screen: a tiny yeti kid in a blue scarf stands on the left, rolls a snowball and throws it to the right, and the snowball lands on a white pixel loading bar that fills up one block further. Dark navy background, 16-bit retro game style, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel-art` `loading` `ui` `winter`

### 3. Pixel Ice Skating Pond

<img src="gifs/pixel-ice-skating-pond-loop.gif" alt="Pixel Ice Skating Pond" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
16-bit pixel art scene of a small frozen pond at night ringed by snowy pine trees, two tiny skaters in red and blue scarves gliding in a circle on the ice, snow falling and lamp posts glowing. Retro game style, fixed camera, no cuts, no zoom.
```

`pixel-art` `winter` `skating` `night`

### 4. Pixel Campfire with a Sleeping Fox

<img src="gifs/pixel-campfire-sleeping-fox.gif" alt="Pixel Campfire with a Sleeping Fox" width="360">

<sub>15 frames · 480×270 · 1.3s · GPT Image 2.6 Sunburst (API)</sub>

📌 **Source:** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**Prompt**

```text
Looping pixel-art animation of a cozy campfire at night under a starry sky, flames flickering, sparks rising, a fox sleeping beside it
```

`pixel-art` `campfire` `fox` `night` `cozy`

### 5. Pixel Japanese Fantasy City

<img src="gifs/pixel-japanese-fantasy-city.gif" alt="Pixel Japanese Fantasy City" width="360">

<sub>80 frames · 480×270 · 8.0s · GPT-6.2 Astra (ChatGPT)</sub>

📌 **Source:** [@leo114119 on X](https://x.com/leo114119/status/2123062551923798110)

**Prompt**

```text
生成一个日式奇幻城市动画 GIF，像素艺术，超精细，超高质量，画面惊艳，整体协调统一且完美
```

`pixel-art` `city` `japanese` `fantasy` `minimal-prompt`

### 6. Obsidian Flame Sword Cursor

<img src="gifs/obsidian-sword-flame-cursor.gif" alt="Obsidian Flame Sword Cursor" width="360">

<sub>14 frames · 480×480 · 1.3s · GPT Image 2.6 Flare (sprite sheet to GIF)</sub>

📌 **Source:** [wuyoscar (after a workflow by @hAru_mAki_ch) on GitHub](https://github.com/wuyoscar/GPT-Image2-Skill/blob/HEAD/skills/gpt-image/references/gallery-gaming.md)

**Prompt**

```text
An animation sprite sheet for a fantasy desktop cursor, inspired by a flaming-sword mouse pointer. Exactly 8 frames in a 4-column by 2-row uniform grid, read left to right then top to bottom. Canvas 2048 by 1024, each cell exactly 512 by 512. Transparent background, no gutters, no borders, no text, no labels. In every cell the same small ornate obsidian sword points diagonally toward the upper-left. Its sharp tip is fixed at cell coordinate (100,100), blade geometry and position identical in every frame. Bright amber and electric-blue flame curls around the blade, progressing smoothly through eight phases and returning to the initial shape at the loop boundary. The blade stays still; only flames, a few sparks and reflected light move. Keep all effects within the middle 360 by 360 pixels of each cell. Crisp illustrated game-UI asset, luminous edges, convincing metallic highlights, strong silhouette, no character, no duplicate swords within a cell. Do not draw checkerboards; use actual transparency.
```

`cursor` `game-ui` `sprite-sheet`

### 7. Pixel Cat Typing in a Rainy Café

<img src="gifs/pixel-headphone-cat-rainy-cafe.gif" alt="Pixel Cat Typing in a Rainy Café" width="360">

<sub>12 frames · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **Source:** [OP響樂生活 on OP響樂生活 myfone blog](https://myfone.blog/tech-news/news6-chatgpt-gif-2611010/)

**Prompt**

```text
請幫我生成一張復古像素風格（Pixel Art）的動態 GIF：畫面中央是一隻戴著耳機的橘貓，坐在雨天的咖啡館窗邊，雙手在筆電上規律敲鍵盤，旁邊有一杯熱咖啡冒著縷縷輕煙，背景窗戶有緩緩流下的雨滴，請確保動畫能流暢循環播放（Seamless loop）。
```

`pixel-art` `cat` `lofi` `rain` `cafe`

### 8. 8-bit Ox Walk Cycle Sprite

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

### 9. Pixel Hero Sword Slash

<img src="gifs/pixel-hero-sword-slash.gif" alt="Pixel Hero Sword Slash" width="360">

<sub>12 frames · 358×358 · 1.2s · GPT Image 2.6</sub>

📌 **Source:** [@YaReYaRu30Life on X](https://x.com/YaReYaRu30Life/status/2118166505603153922)

**Prompt**

```text
GIFを作成。ドット絵の勇者。
剣にエフェクトをつけて振り回す
```

`pixel-art` `hero` `sword` `fx`

### 10. Green CTA button with light sweep

<img src="gifs/green-quote-button-shine.gif" alt="Green CTA button with light sweep" width="360">

<sub>8 frames · 480×238 · 1.1s · GPT Image 2.6</sub>

📌 **Source:** [末松 光太郎 on WizTry Blog](https://wiztrydx.com/blog/chatgpt-images-2-6-kaisetsu/)

**Prompt**

```text
ホームページに置くボタンのループGIFを作って。横長の角丸で、緑色のボタンに白い文字で「無料見積りはこちら」。文字の位置は動かさず、光が左から右へ流れて、ボタンが少しだけふくらむ動きにして。背景は白。
```

`button` `ui` `japanese`

### 11. Lightbulb icon glows on

<img src="gifs/lightbulb-icon-glow.gif" alt="Lightbulb icon glows on" width="360">

<sub>12 frames · 308×414 · 2.2s · GPT Image 2.6</sub>

📌 **Source:** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**Prompt**

```text
製作一張極簡扁平插畫 GIF。畫面中央是一個黃色燈泡圖示，燈泡從微暗逐漸亮起，接著恢復原本狀態。背景純白、圖示位置固定，動畫柔和，不要任何文字，無縫循環。
```

`icon` `flat` `education`

### 12. Pixel-art lightning strike

<img src="gifs/pixel-lightning-strike.gif" alt="Pixel-art lightning strike" width="360">

<sub>12 frames · 358×268 · 1.0s · GPT Image 2.6</sub>

📌 **Source:** [@kasperzackgames on GitHub](https://github.com/kasperzackgames/chatgpt-pixel-effects/tree/main/effects/lightning)

**Prompt**

```text
Make an animated GIF of a pixel-art lightning strike for a 2D side-view game, rendered as large as you can. 14 frames, about 70 ms per frame. Use fine pixel art: each art pixel is only 2 to 3 image pixels wide, so the bolt has a lot of detail (it spans the full frame height, about 120 art pixels). The camera does not move. The bottom edge of the frame is the ground line, and the bolt hits the ground at the bottom centre, at the same point in every frame. Don't draw the ground itself. Sequence: a thin flickering leader zigzags down from the top edge; the full bolt strikes: a thick jagged white core with an electric blue and violet glow outline and three or four forked branches; one frame where the bolt and a bright white burst at the impact point are at their brightest; the bolt flickers twice, changing its branches each time; at the impact point a burst of electric sparks flies out in arcs and short arcs of electricity crawl sideways along the ground; the bolt vanishes, leaving a glowing blue afterimage that fades; a few sparks and a small curl of dark smoke fade out until the frame is empty. True pixel art: crisp pixels on one even grid, hard edges, no anti-aliasing, no blur, no soft gradients, a limited palette of about 16 colours (white, pale cyan, electric blues, violets, two dark greys for the smoke). Background: flat solid pure green #00FF00 in every frame, nothing else. No text, no borders.
```

`pixel-art` `game-fx` `lightning`

**[See all 106 prompts in this category →](categories/pixel-ui.md)**

## Science & Explainers

The 12 newest of 26 prompts in this category. [See all 26 →](categories/explainers.md)

### 1. Convection in a Pot of Water

<img src="gifs/heat-convection-pot-explainer.gif" alt="Convection in a Pot of Water" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 2. Lemon Battery Lights an LED

<img src="gifs/lemon-battery-led-explainer.gif" alt="Lemon Battery Lights an LED" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 3. Bee Pollination

<img src="gifs/bee-pollination-flower-explainer.gif" alt="Bee Pollination" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

### 4. How a Snowflake Grows

<img src="gifs/snowflake-hexagon-growth-explainer.gif" alt="How a Snowflake Grows" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Flat vector science illustration on a dark navy background: a tiny ice dot in the center grows into a six-armed snowflake, each arm extending outward at the same time and sprouting symmetrical side branches. Clean white and icy blue lines, minimal infographic style, fixed camera, no cuts, no zoom.
```

`science` `snowflake` `crystal` `explainer`

### 5. Earth Tilt and Seasons

<img src="gifs/earth-axial-tilt-seasons.gif" alt="Earth Tilt and Seasons" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Simple flat diagram on a dark navy background: a glowing yellow Sun in the center and a tilted Earth circling it on a thin elliptical path, the Earth's axis staying pointed the same way so the lit half shifts between the northern and southern hemispheres. No text labels, fixed camera.
```

`earth` `seasons` `astronomy` `diagram`

### 6. Moon Phases Orbit Explainer

<img src="gifs/moon-phases-orbit-explainer.gif" alt="Moon Phases Orbit Explainer" width="360">

<sub>16 frames · 308×308 · 1.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
Simple flat diagram on a navy background with the Earth in the center and the Moon circling it, the sunlit half of the Moon shifting so its visible shape cycles from new to full and back.
```

`moon` `astronomy` `diagram` `science`

### 7. Magnetic Field Lines Forming

<img src="gifs/magnet-field-lines.gif" alt="Magnetic Field Lines Forming" width="360">

<sub>16 frames · 309×309 · 1.9s · gpt-image-2.6 · generated 2026-11-29</sub>

**Prompt**

```text
Simple science diagram of a red and blue bar magnet on white paper: scattered iron filings slide into curved field lines from pole to pole, and four small compass needles around it turn to point along the lines. Labels "N" and "S" on the ends, clean textbook style.
```

`physics` `magnet` `science` `diagram`

### 8. How a Submarine Dives and Surfaces

<img src="gifs/submarine-dive-surface-explainer.gif" alt="How a Submarine Dives and Surfaces" width="360">

<sub>8 frames · 358×540 · 2.8s · GPT Image 2.6 (ChatGPT)</sub>

📌 **Source:** [谭世隆 on Zhihu](https://zhuanlan.zhihu.com/p/2102475589890454799)

**Prompt**

```text
创建一个Gif，用动画的形式描绘潜水艇的上升与下沉的原理
```

`science` `submarine` `buoyancy` `diagram` `chinese`

### 9. Light Bulb Halo Pulse

<img src="gifs/light-bulb-halo-pulse.gif" alt="Light Bulb Halo Pulse" width="360">

<sub>9 frames · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **Source:** [@liangdabiao on GitHub](https://github.com/liangdabiao/whiteboard-teacher-video-motion/blob/HEAD/examples/sample/assets.json)

**Prompt**

```text
A single centered minimalist light bulb, its soft golden halo gently pulsing brighter then dimmer, fixed camera, smooth even motion, every detail of the bulb stays identical across frames, ending exactly back at the starting pose for a seamless loop, clean flat pale background, no text, no logo
```

`explainer` `light-bulb` `minimal`

### 10. Luminol Chemiluminescence Vortex

<img src="gifs/luminol-beaker-vortex.gif" alt="Luminol Chemiluminescence Vortex" width="360">

<sub>16 frames · 294×320 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [@ZHENGJUNTING92 on X](https://x.com/ZHENGJUNTING92/status/2118252052556255364)

**Prompt**

```text
制作gif
垂直俯拍一个烧杯的杯口，里面的水在旋转形成漩涡，然后滴入液体
C8H7N3O2+H202+NaOH-Na2C8H5N204+N2 1+H20+luminol CL
烧杯中是少量罗丹明B碱性的鲁米诺溶液 和过氧化氢
胶头滴管中是含铁离子溶液 和荧光染料
```

`chemistry` `luminol` `experiment` `science`

### 11. Osaka Castle Construction Process

<img src="gifs/osaka-castle-construction.gif" alt="Osaka Castle Construction Process" width="360">

<sub>12 frames · 358×358 · 1.4s · GPT Image 2.6</sub>

📌 **Source:** [@jammaru_lab on X](https://x.com/jammaru_lab/status/2118153279821787623)

**Prompt**

```text
大阪城を建築する流れをGIFにして
```

`castle` `construction` `history` `process`

### 12. Water Cycle Classroom Diagram

<img src="gifs/water-cycle-classroom-diagram.gif" alt="Water Cycle Classroom Diagram" width="360">

<sub>96 frames · 480×270 · 8.0s · GPT Image 2.6</sub>

📌 **Source:** [挖挖Github on 掘金](https://juejin.cn/post/7709418733185892403)

**Prompt**

```text
制作一段展示水循环（示意图）的教学 GIF，横版 16:9。整体采用极简扁平化科普示意图风格，用简化几何图形表示水循环。
动画依次表现：海面水汽上升，水汽聚集成云，云下落雨，雨水汇成河流流回海洋。配上清晰、准确、易读的简体中文标签：“蒸发”“凝结”“降水”“径流”，标签靠近对应环节，使用深灰色简洁无衬线字体。
镜头固定，动画节奏缓慢，形状和布局保持稳定；结尾自然回到开头状态，形成无缝循环。整体画面简洁直观，像一张会动的科学课本插图。
```

`water-cycle` `education` `flat-design` `diagram` `chinese-labels`

**[See all 26 prompts in this category →](categories/explainers.md)**

## Holidays & Greetings

The 12 newest of 24 prompts in this category. [See all 24 →](categories/holidays.md)

### 1. Gingerbread House Lights Up

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="Gingerbread House Lights Up" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 2. Front Door Wreath Bell Jingle

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="Front Door Wreath Bell Jingle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

### 3. Winter Solstice Tangyuan

<img src="gifs/winter-solstice-tangyuan-bowl.gif" alt="Winter Solstice Tangyuan" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Close-up of a white porcelain bowl of pink and white glutinous rice balls in clear sweet soup on a wooden table, a ceramic spoon slowly lifting one rice ball out of the soup while soft steam rises. Warm winter evening light, fixed camera, no cuts, no zoom.
```

`winter-solstice` `tangyuan` `chinese-festival` `steam`

### 4. Holiday Mailbox Letters

<img src="gifs/red-mailbox-holiday-letters.gif" alt="Holiday Mailbox Letters" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Claymation scene of a small round red mailbox standing in fresh snow, its front flap popping open and three little white envelopes with red wax seals fluttering out and up into the falling snow. Warm cozy holiday lighting, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `mailbox` `claymation`

### 5. Paper Star Lantern Spin

<img src="gifs/paper-star-lantern-glow-spin.gif" alt="Paper Star Lantern Spin" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
A folded white paper star lantern hanging in a dark window, slowly rotating on its string, warm candlelight inside glowing through the paper and casting soft star-shaped shadows on the wall. Winter evening, fixed camera, no cuts, no zoom.
```

`lantern` `star` `holiday` `winter`

### 6. Glass Bauble Sway

<img src="gifs/glass-bauble-branch-sway.gif" alt="Glass Bauble Sway" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Close-up of a single deep red glass bauble hanging from a frosted pine branch, swaying gently side to side, warm string lights blurred into bokeh behind it, a small glint of light sliding across the glass surface. Cozy Christmas mood, fixed camera, no cuts, no zoom.
```

`christmas` `ornament` `bauble` `holiday`

### 7. Christmas Cookie Sprinkles

<img src="gifs/christmas-cookie-sprinkle-shake.gif" alt="Christmas Cookie Sprinkles" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Top-down view of a star-shaped sugar cookie with white icing on a red checkered cloth, colorful sprinkles falling from above and bouncing onto the icing. Fixed camera, no cuts, no zoom.
```

`christmas` `cookie` `baking` `holiday`

### 8. Kinara Candles Glow

<img src="gifs/kinara-candles-glow.gif" alt="Kinara Candles Glow" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Flat warm illustration of a wooden candle holder with seven candles, three red, one black and three green, standing on a woven mat; the flames flicker softly and a gentle golden glow pulses on the wall behind. Fixed camera, no cuts, no zoom, no text.
```

`kwanzaa` `candles` `holiday` `warm`

### 9. New Year Sparkler Heart

<img src="gifs/new-year-sparkler-heart.gif" alt="New Year Sparkler Heart" width="360">

<sub>9 frames · 414×414 · 1.4s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A gloved hand holding a lit sparkler against a black night sky, tracing a glowing golden heart in the air with bright sparks scattering from the tip.
```

`new year` `sparkler` `heart` `night`

### 10. Clay Snowman Scarf Wave

<img src="gifs/clay-snowman-scarf-wave.gif" alt="Clay Snowman Scarf Wave" width="360">

<sub>16 frames · 309×309 · 2.2s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A round clay snowman with a knitted red scarf and a carrot nose standing on soft snow, lifting one twig arm to wave hello while the scarf tail flutters in a light breeze.
```

`snowman` `clay` `winter` `greeting`

### 11. Paper Snowflake Garland Sway

<img src="gifs/paper-snowflake-garland-sway.gif" alt="Paper Snowflake Garland Sway" width="360">

<sub>16 frames · 307×306 · 1.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A string of white cut-paper snowflakes hanging across a dark blue wall, the garland swaying gently side to side while the snowflakes slowly spin on their threads.
```

`winter` `paper craft` `snowflake` `decoration`

### 12. Party Popper Confetti Burst

<img src="gifs/party-popper-confetti-burst.gif" alt="Party Popper Confetti Burst" width="360">

<sub>16 frames · 308×308 · 1.9s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A striped paper party popper on a deep navy background bursts open, shooting colorful confetti and curly streamers that drift slowly back down, no text.
```

`new year` `party` `confetti` `celebration`

**[See all 24 prompts in this category →](categories/holidays.md)**

## Product Showcase

The 12 newest of 26 prompts in this category. [See all 26 →](categories/product.md)

### 1. Camera Lens Aperture Blades

<img src="gifs/camera-lens-aperture-blades-close.gif" alt="Camera Lens Aperture Blades" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Front close-up product shot of a black camera lens on a dark grey background, the metal aperture blades inside slowly close from wide open to a small hexagon and then open back up, a soft studio highlight sliding across the front glass. Sleek, minimal, high contrast, fixed camera, no cuts, no zoom.
```

`camera` `lens` `aperture` `product` `tech`

### 2. Gooseneck Kettle Pour-Over

<img src="gifs/gooseneck-kettle-pour-over-drip.gif" alt="Gooseneck Kettle Pour-Over" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Minimal product shot of a matte black gooseneck kettle pouring a thin steady stream of hot water in a slow circle into a white ceramic pour-over dripper on a clear glass carafe, coffee drips into the carafe below and a little steam rises. Warm beige studio background, soft side light, photorealistic, fixed camera, no cuts, no zoom.
```

`product` `coffee` `kettle` `pour-over`

### 3. Aroma Diffuser Mist

<img src="gifs/amber-glass-diffuser-mist.gif" alt="Aroma Diffuser Mist" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Product shot of an amber glass essential oil diffuser with a light wood base on a linen-covered shelf, a soft column of white mist rising and curling from its top while a warm glow pulses in the base. Calm spa mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`product` `diffuser` `home` `mist`

### 4. Knit Beanie Turntable

<img src="gifs/knit-beanie-pompom-turntable.gif" alt="Knit Beanie Turntable" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Clean product shot of a chunky cream knit beanie with a fluffy oatmeal pom-pom slowly rotating on a light grey turntable, the pom-pom bouncing gently with each turn. Soft diffused studio light, plain warm grey background, fixed camera, no cuts, no zoom.
```

`product` `beanie` `knitwear` `turntable`

### 5. Fountain Pen Ink Drop

<img src="gifs/fountain-pen-turntable-ink-drop.gif" alt="Fountain Pen Ink Drop" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Clean product shot of a navy blue fountain pen with a gold nib lying on a slowly rotating white turntable, a single drop of ink forming at the nib tip and falling onto a sheet of cream paper. Soft studio lighting, fixed camera, no cuts, no zoom.
```

`pen` `stationery` `product` `turntable`

### 6. Tumbler Ice Clink

<img src="gifs/insulated-tumbler-ice-clink.gif" alt="Tumbler Ice Clink" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Clean product shot of a sage green stainless steel tumbler on a light stone pedestal, ice cubes dropping into it from above with small water droplets splashing, condensation beads forming on the sides. Studio lighting, fixed camera, no cuts, no zoom.
```

`tumbler` `drinkware` `product` `ice`

### 7. Glass Candle Jar Flicker

<img src="gifs/glass-candle-jar-flicker.gif" alt="Glass Candle Jar Flicker" width="360">

<sub>16 frames · 309×309 · 1.9s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A frosted amber glass candle jar with a blank cream label on a light oak table, the flame flickering softly and casting a warm glow that pulses on the wall behind it.
```

`candle` `product` `home decor` `warm light`

### 8. Wireless Charger Ring Glow

<img src="gifs/wireless-charger-ring-glow.gif" alt="Wireless Charger Ring Glow" width="360">

<sub>9 frames · 412×414 · 1.6s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A smartphone resting on a round white wireless charging pad on a light oak desk, a soft blue ring of light pulsing around the edge of the pad, clean studio lighting.
```

`charger` `wireless` `tech` `product`

### 9. Matte Black Mug with Rising Steam

<img src="gifs/matte-black-mug-steam.gif" alt="Matte Black Mug with Rising Steam" width="360">

<sub>18 frames · 438×386 · 4.1s · GPT Image 2.6</sub>

📌 **Source:** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127035059010163064)

**Prompt**

```text
A matte black coffee mug on a wooden table, steam rising slowly.
```

`mug` `coffee` `steam` `product`

### 10. Smart Speaker Light Ring

<img src="gifs/smart-speaker-ring-pulse.gif" alt="Smart Speaker Light Ring" width="360">

<sub>16 frames · 309×309 · 1.9s · gpt-image-2.6 · generated 2026-11-30</sub>

**Prompt**

```text
A tall hexagonal smart speaker made of dark walnut wood with a brass top stands on a light oak shelf; a thin ring of warm amber light around its top pulses and travels in a circle as if listening, then fades back to a soft glow. Minimal Scandinavian interior, product photography, fixed camera.
```

`smart speaker` `tech` `product` `glow`

### 11. Lipstick Twist-Up Reveal

<img src="gifs/lipstick-twist-up-product.gif" alt="Lipstick Twist-Up Reveal" width="360">

<sub>9 frames · 414×413 · 1.6s · gpt-image-2.6 · generated 2026-11-30</sub>

**Prompt**

```text
A matte gold lipstick tube stands on a blush pink podium; the cap lifts away and the deep red bullet smoothly twists up, catching a soft highlight. Clean studio product shot, pastel background, fixed camera.
```

`lipstick` `cosmetics` `product` `beauty`

### 12. Backpack Zipper Opening

<img src="gifs/backpack-zipper-reveal.gif" alt="Backpack Zipper Opening" width="360">

<sub>9 frames · 414×413 · 1.4s · gpt-image-2.6 · generated 2026-11-29</sub>

**Prompt**

```text
A forest green canvas backpack stands upright on a light grey studio floor; its front pocket zipper pull slides across and the pocket opens to reveal a bright orange lining. Clean e-commerce product photography, soft shadow.
```

`backpack` `fashion` `product-shot` `ecommerce`

**[See all 26 prompts in this category →](categories/product.md)**

## Food & Drinks

The 12 newest of 25 prompts in this category. [See all 25 →](categories/food.md)

### 1. Roasted Sweet Potato Split Open

<img src="gifs/roasted-sweet-potato-split-steam.gif" alt="Roasted Sweet Potato Split Open" width="360">

<sub>32 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Close view of a roasted sweet potato with dark caramelized skin resting on brown paper on a wooden table, two hands in grey knit gloves gently break it in half to reveal bright orange fluffy flesh, and a soft swirl of steam rises from the middle. Warm winter street-food mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`sweet potato` `street food` `winter` `steam` `food`

### 2. Mulled Wine Stir

<img src="gifs/mulled-wine-orange-star-anise-stir.gif" alt="Mulled Wine Stir" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Glass mug of deep red mulled wine on a wooden table with an orange slice, a star anise and a cinnamon stick floating on top, a cinnamon stick slowly stirs the drink in a circle and the orange slice turns with the swirl while steam rises. Warm candlelit background with soft bokeh, cozy food photography, fixed camera, no cuts, no zoom.
```

`food` `drink` `winter` `mulled-wine`

### 3. Churros Sugar Dusting

<img src="gifs/churros-cinnamon-sugar-dust.gif" alt="Churros Sugar Dusting" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Three golden ridged churros on brown paper next to a small cup of chocolate sauce, a sprinkle of cinnamon sugar falling from above and settling on the churros in a glittering shower. Warm cafe lighting, close-up, fixed camera, no cuts, no zoom.
```

`food` `churros` `dessert` `sugar`

### 4. Strawberry Daifuku Cut

<img src="gifs/strawberry-daifuku-knife-cut.gif" alt="Strawberry Daifuku Cut" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Close-up of a round white strawberry daifuku on a small black slate plate, a knife slicing slowly down through the middle and the two halves parting to reveal a whole red strawberry wrapped in smooth red bean paste. Soft natural light, fixed camera, no cuts, no zoom.
```

`food` `mochi` `japanese-dessert` `strawberry`

### 5. Cheese Fondue Dip

<img src="gifs/cheese-fondue-bread-dip.gif" alt="Cheese Fondue Dip" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Small cast iron fondue pot of bubbling melted cheese, a cube of bread on a long fork dipping in and lifting out with a stretchy cheese string, gentle bubbles popping on the surface. Cozy cabin table, warm light, fixed camera, no cuts, no zoom.
```

`fondue` `cheese` `winter` `food`

### 6. Cinnamon Roll Icing Drizzle

<img src="gifs/cinnamon-roll-icing-drizzle.gif" alt="Cinnamon Roll Icing Drizzle" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Fresh cinnamon roll on a small ceramic plate, thick white icing drizzling from a spoon above in a slow ribbon and spreading into the swirls, light steam rising. Warm morning light on a wooden table, fixed camera, no cuts, no zoom.
```

`cinnamon-roll` `pastry` `icing` `food`

### 7. Hot Pot Broth Bubbles

<img src="gifs/hotpot-broth-bubble.gif" alt="Hot Pot Broth Bubbles" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Overhead view of a split hot pot, one side red chili broth and the other clear mushroom broth, both bubbling steadily while chopsticks dip a slice of mushroom in and lift it out. Fixed camera, no cuts, no zoom.
```

`hotpot` `soup` `chinese food` `steam`

### 8. Waffle Butter Melt

<img src="gifs/waffle-butter-melt.gif" alt="Waffle Butter Melt" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Close-up of a golden square waffle on a white plate, a cube of butter on top slowly melting and running into the grid pockets while thin steam rises. Soft morning light, fixed camera, no cuts, no zoom.
```

`waffle` `breakfast` `butter` `food`

### 9. Strawberry Chocolate Dip

<img src="gifs/strawberry-chocolate-dip.gif" alt="Strawberry Chocolate Dip" width="360">

<sub>16 frames · 309×309 · 2.2s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A fresh strawberry held by its stem dipping into a bowl of glossy melted dark chocolate, rising back out coated and shiny with a slow drip falling from the tip.
```

`strawberry` `chocolate` `dessert` `close-up`

### 10. Ramen Bowl Chopstick Lift

<img src="gifs/ramen-bowl-chopstick-lift.gif" alt="Ramen Bowl Chopstick Lift" width="360">

<sub>16 frames · 309×299 · 2.2s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
A steaming bowl of ramen with a soft-boiled egg and green onions on a wooden counter, a pair of chopsticks lifting a bundle of noodles up from the broth as steam rises.
```

`ramen` `noodles` `steam` `japanese food`

### 11. Mulled Wine with Cinnamon Steam

<img src="gifs/mulled-wine-cinnamon-steam.gif" alt="Mulled Wine with Cinnamon Steam" width="360">

<sub>9 frames · 414×414 · 1.6s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A clear glass mug of mulled wine with an orange slice and a cinnamon stick, steam curling up from the cup beside a frosty window with snow falling outside.
```

`mulled wine` `winter` `drink` `steam`

### 12. Pancake Stack Syrup Drip

<img src="gifs/pancake-stack-syrup-drip.gif" alt="Pancake Stack Syrup Drip" width="360">

<sub>9 frames · 414×400 · 1.6s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A tall stack of fluffy golden pancakes topped with a melting pat of butter on a white plate, amber maple syrup slowly dripping down the sides.
```

`pancake` `syrup` `breakfast` `food`

**[See all 25 prompts in this category →](categories/food.md)**

## Animated Avatars

The 12 newest of 23 prompts in this category. [See all 23 →](categories/avatars.md)

### 1. Arctic Hare in a Pom-Pom Hat

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="Arctic Hare in a Pom-Pom Hat" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-10</sub>

**Prompt**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 2. Lynx Earflap Hat Avatar

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="Lynx Earflap Hat Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-08</sub>

**Prompt**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 3. Hedgehog Mug Sip Avatar

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="Hedgehog Mug Sip Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-07</sub>

**Prompt**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 4. Fennec Fox Earmuff Avatar

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="Fennec Fox Earmuff Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

### 5. Hamster Chef Nod Avatar

<img src="gifs/hamster-chef-hat-nod-avatar.gif" alt="Hamster Chef Nod Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Round golden hamster in a tall white chef hat, head and shoulders centered on a warm peach background, nodding happily twice with its cheeks puffing out, the hat wobbling. Soft 3D clay style, fixed camera, no cuts, no zoom.
```

`hamster` `chef` `avatar` `nod`

### 6. Chameleon Color Shift Avatar

<img src="gifs/chameleon-beanie-color-shift-avatar.gif" alt="Chameleon Color Shift Avatar" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-06</sub>

**Prompt**

```text
Cute chibi chameleon wearing a mustard knit beanie, head and shoulders centered on a soft mint background, its skin slowly shifting from green to coral to teal while its big round eyes swivel left and right. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`chameleon` `avatar` `color-shift` `cute`

### 7. Snow Leopard Mitten Wave

<img src="gifs/snow-leopard-mitten-wave-avatar.gif" alt="Snow Leopard Mitten Wave" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Round-faced chibi snow leopard wearing red knitted mittens, waving one paw hello and blinking, with soft snowflakes drifting behind it on a pale blue background. Flat cartoon avatar, fixed camera, no cuts, no zoom.
```

`snow leopard` `avatar` `winter` `wave`

### 8. Koala Headphones Nod

<img src="gifs/koala-headphones-nod-avatar.gif" alt="Koala Headphones Nod" width="360">

<sub>40 frames · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · generated 2026-12-04</sub>

**Prompt**

```text
Cute chibi koala wearing chunky yellow headphones, eyes closed, nodding its head to a beat with a small smile, centered on a mint green circle background. Flat cartoon style, fixed camera, no cuts, no zoom.
```

`koala` `avatar` `music` `cute`

### 9. Corgi Beret Artist Avatar

<img src="gifs/corgi-beret-artist-avatar.gif" alt="Corgi Beret Artist Avatar" width="360">

<sub>9 frames · 414×414 · 1.4s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
Circular profile avatar of a corgi wearing a tilted mustard beret on a soft lavender background, head and shoulders framed, ears perking up as it tilts its head and blinks.
```

`corgi` `avatar` `dog` `beret`

### 10. Penguin Scarf Wink Avatar

<img src="gifs/penguin-scarf-wink-avatar.gif" alt="Penguin Scarf Wink Avatar" width="360">

<sub>9 frames · 413×414 · 1.3s · gpt-image-2.6 · generated 2026-12-02</sub>

**Prompt**

```text
Circular profile avatar of a chubby penguin wearing a striped mint scarf on a pale peach background, head and shoulders framed, giving a playful one-eye wink and a small smile.
```

`penguin` `avatar` `wink` `winter`

### 11. Sheep with Earmuffs Head Tilt

<img src="gifs/sheep-earmuffs-head-tilt-avatar.gif" alt="Sheep with Earmuffs Head Tilt" width="360">

<sub>8 frames · 412×410 · 1.1s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A fluffy white sheep with a dark face and fuzzy lavender earmuffs, head-and-shoulders portrait on a pale yellow circle, tilting its head to one side and back.
```

`sheep` `avatar` `earmuffs` `winter`

### 12. Polar Bear Cub in a Beanie

<img src="gifs/polar-bear-cub-beanie-avatar.gif" alt="Polar Bear Cub in a Beanie" width="360">

<sub>8 frames · 412×414 · 1.4s · gpt-image-2.6 · generated 2026-12-01</sub>

**Prompt**

```text
A round, fluffy polar bear cub wearing a knitted teal beanie with a pom-pom, head-and-shoulders portrait centered on a soft pink circle, blinking slowly and giving a small smile.
```

`polar bear` `avatar` `beanie` `cute`

**[See all 23 prompts in this category →](categories/avatars.md)**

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
