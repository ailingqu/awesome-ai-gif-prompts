# Awesome AI GIF Prompts · 677+ 个案例

[English](README.md) · **简体中文**

![prompts](https://img.shields.io/badge/prompts-677-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--01-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

精选 **AI 直出 GIF 动图** 提示词合集：表情包、反应图、快闪、品牌动效、氛围循环、像素风。自有示例都是用所列提示词原样生成的，未做任何后期修改；社区精选标注了来源并署名作者。

> 🔄 **每日更新**：几乎每天新增 10 条我们实测的提示词，外加最多 10 条标注来源的 X 与网络社区精选，最近更新：**2026-12-01**。点 ⭐ Star 或 👀 Watch 第一时间看到新案例。
>
> 🎞️ **在线试用：** 把任意提示词粘贴到 [ViNano AI GIF Generator](https://vinano.ai/gif-generator)，输入文字或上传照片即可得到循环 GIF（由 GPT Image 2.6 驱动）。

<p align="center">
  <img src="gifs/jelly-bear-wobble.gif" alt="Q 弹果冻熊摇晃" height="150">
  <img src="gifs/flower-macro-flash.gif" alt="花卉微距快闪" height="150">
  <img src="gifs/window-day-to-night.gif" alt="窗边读书·白天到夜晚" height="150">
  <img src="gifs/pixel-campfire.gif" alt="像素风篝火" height="150">
  <img src="gifs/pendulum-swing-trace.gif" alt="单摆来回摆动" height="150">
  <img src="gifs/gingerbread-door-wave.gif" alt="姜饼屋门口挥手的小姜饼人" height="150">
  <img src="gifs/sneaker-turntable-spin.gif" alt="转台上旋转的运动鞋" height="150">
  <img src="gifs/boba-pearls-pour.gif" alt="奶茶加珍珠" height="150">
  <img src="gifs/fox-headphones-nod.gif" alt="戴耳机点头的狐狸头像" height="150">
</p>

## 目录

- [这些 GIF 是怎么生成的](#这些-gif-是怎么生成的)
- [表情包与贴纸](#表情包与贴纸) · 239 条提示词
- [快闪与品牌动效](#快闪与品牌动效) · 94 条提示词
- [氛围循环动画](#氛围循环动画) · 161 条提示词
- [像素风与界面动效](#像素风与界面动效) · 103 条提示词
- [科普讲解动图](#科普讲解动图) · 20 条提示词
- [节日与祝福](#节日与祝福) · 13 条提示词
- [电商与产品展示](#电商与产品展示) · 19 条提示词
- [美食饮品](#美食饮品) · 15 条提示词
- [动态头像](#动态头像) · 13 条提示词
- [自己动手生成](#自己动手生成)

## 这些 GIF 是怎么生成的

在请求里设置 `output_format: "gif"`，GPT Image 2.6 就会直接返回 GIF 动图而不是静态图。帧数、每帧时长和尺寸由模型自行决定。

本仓库的每条提示词在发送时都会追加一句话，要求生成无缝循环：

```text
Animate it as a short, smooth, seamlessly looping GIF with clear motion between frames.
```

### 提示词公式

**主体**（一个清晰的角色或物体）+ **动作**（1–2 个动词：挥手、弹跳、飘动、闪烁）+ **风格**（扁平插画、Q 版贴纸、像素风、摄影）+ **背景**（做贴纸时用纯色、高对比背景）

### 技巧

- 一个主体、一到两个动作。画面越杂，动作越难看清。
- 用动词描述动作，比如“摇晃、打瞌睡、闪烁、滑落”，少用形容词。
- 扁平插画、Q 版、像素风在 GIF 的小尺寸下比写实照片效果好得多。
- 做一套表情包时，每条提示词都复用完全相同的角色描述，整套才会一致。
- 要抠成透明贴纸的，背景用一种和角色颜色完全拉开的纯色。
- 快闪要把每一帧写成不同的镜头；品牌快闪则固定 Logo 的位置和大小，只换周围的场景。
- 长文字和复杂的昼夜循环目前仍不稳定：文字尽量短，大的变化交给光线来表现。

## 表情包与贴纸

这里展示本分类最新的 12 条（共 239 条）。[查看全部 239 条 →](categories/stickers_zh.md)

### 1. 裹成卷饼的猫

<img src="gifs/cat-blanket-burrito-sticker.gif" alt="裹成卷饼的猫" width="360">

<sub>9 帧 · 414×413 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A chubby gray cat rolled up in a cream blanket like a burrito, sticker style with a thick white outline, only its head peeking out as it slowly blinks sleepy eyes.
```

`cat` `blanket` `sleepy` `sticker`

### 2. 被弹出的吐司吓一跳

<img src="gifs/toast-pops-surprised.gif" alt="被弹出的吐司吓一跳" width="360">

<sub>16 帧 · 307×307 · 1.8s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A cheerful retro toaster on a white background; two slices of toast with cartoon faces pop up into the air, look shocked with wide eyes, then drop back down into the slots. Bold outlines, sticker style with white border.
```

`toast` `breakfast` `sticker` `funny`

### 3. 树懒按掉闹钟

<img src="gifs/sloth-alarm-snooze.gif" alt="树懒按掉闹钟" width="360">

<sub>9 帧 · 410×405 · 2.0s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A chubby cartoon sloth in pajamas lies in bed as a red alarm clock rings and shakes; the sloth slowly reaches out, taps the clock silent, and sinks back into the pillow with a happy sigh. Bold outlines, sticker style with white border.
```

`sloth` `morning` `sticker` `sleepy`

### 4. 疯狂敲键盘的猫

<img src="gifs/cat-typing-keyboard-fast.gif" alt="疯狂敲键盘的猫" width="360">

<sub>44 帧 · 360×360 · 3.7s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**提示词**

```text
ものすごい速さでキーボードを打つ猫の、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`cat` `keyboard` `work` `meme` `minimal-prompt`

### 5. 穿花朵玩偶服跳舞的猫

<img src="gifs/flower-costume-cat-dance.gif" alt="穿花朵玩偶服跳舞的猫" width="360">

<sub>65 帧 · 360×360 · 5.4s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**提示词**

```text
花の着ぐるみを着て踊る猫の、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`cat` `dance` `costume` `minimal-prompt` `japanese`

### 6. 西装白猫下班告辞（文字弹出）

<img src="gifs/suit-cat-osakini-shitsurei.gif" alt="西装白猫下班告辞（文字弹出）" width="360">

<sub>16 帧 · 298×318 · 2.3s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asahi_ai_x on X](https://x.com/asahi_ai_x/status/2125397102457168019)

**提示词**

```text
GIFを作って。スーツを着た白い猫が、鞄を持って、会釈して手を振る。画面の下に「お先に失礼します」の日本語の文字が下から弾むように「ぽん」と現れる（文字は大きく太く、一度出たら崩さない）。猫の顔は最初から最後まで同じ顔。背景は白、文字は読みやすい濃い紺色。最後は最初と同じ立ち姿に戻るなめらかなループ。コマ数は多めで。
```

`cat` `office` `caption` `japanese-text` `greeting`

### 7. 白猫“大成功”蓄力大跳

<img src="gifs/white-cat-big-success-jump.gif" alt="白猫“大成功”蓄力大跳" width="360">

<sub>16 帧 · 312×296 · 1.8s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asahi_ai_x on X](https://x.com/asahi_ai_x/status/2125397083486347269)

**提示词**

```text
GIFを作って。白いふわふわの猫のキャラクターが「大成功！」を全身で喜ぶ動き。しゃがんで力をためる→大きくジャンプ（空中でつぶれと伸びを使った誇張した動き）→着地で少しつぶれる→両手を上げて笑顔。ジャンプの瞬間にカラフルな紙吹雪とキラキラが舞う。線ははっきり、色はあざやか、背景は白、文字なし。コマ数は多めで、最初と最後が同じポーズになるなめらかなループ。
```

`cat` `celebration` `squash-and-stretch` `confetti` `japanese`

### 8. 跳舞的猫（官方示例提示词）

<img src="gifs/openai-demo-cat-dancing.gif" alt="跳舞的猫（官方示例提示词）" width="360">

<sub>9 帧 · 412×412 · 1.3s · GPT Image 2.6</sub>

📌 **来源：** [@fatma_zaidi1 on X](https://x.com/fatma_zaidi1/status/2118916305420214294)

**提示词**

```text
make a gif of a cat dancing
```

`cat` `dance` `minimal-prompt`

### 9. 上班族鸽子看股票暴跌哭泣

<img src="gifs/office-pigeon-stock-crash-cry.gif" alt="上班族鸽子看股票暴跌哭泣" width="360">

<sub>15 帧 · 480×480 · 3.7s · GPT Image 2.6</sub>

📌 **来源：** [@aiacademyus on X](https://x.com/aiacademyus/status/2118395609594147237)

**提示词**

```text
Create a single animation sprite sheet for a seamless looping GIF.

A photorealistic gray pigeon works in a cozy miniature office, sitting upright in a brown leather chair at a wooden desk. The pigeon has detailed gray feathers, black-and-white patterned wings, an iridescent green and purple neck, expressive orange eyes, and pink feet. It wears a white office shirt collar, a loosened red tie, and a small blank employee badge.

One foot rests protectively on its last coin beneath the desk. In front of the pigeon, a computer monitor displays a clearly plunging red stock-market line chart. A keyboard, a ceramic pigeon mug, pencils, books, and a trailing green plant sit on the desk. In the background are bookshelves, a globe, a framed bird picture, a window, and a warm desk lamp.

Exactly 6 sequential frames arranged in a precise 3-column by 2-row grid, read left-to-right and then top-to-bottom. Every panel has identical dimensions. Fixed front three-quarter camera, consistent character identity, body proportions, desk, monitor, clothing, lighting, and background in every frame.

Animation sequence:

Frame 1: The pigeon sits upright and looks at the monitor with a quietly hopeful expression, one foot resting on the coin.

Frame 2: The pigeon notices the chart falling and slowly lowers its head, looking worried.

Frame 3: Its orange eyes widen, and its beak opens slightly in shock as it stares at the plunging chart.

Frame 4: Its face crumples, eyes squeeze shut, and its head droops in sadness.

Frame 5: Large cartoon tears stream down both cheeks as the pigeon cries over its last coin.

Frame 6: The pigeon quietly wipes away its tears with one wing while looking toward the monitor. Its expression begins to relax and its posture starts returning toward the first frame.

Clear incremental facial, head, wing, and tear movement between frames. Keep the camera, composition, object placement, and character scale fixed. Make the sixth frame transition smoothly toward the first for a looping animation.

Photorealistic pigeon with subtly anthropomorphic expressions, highly detailed feathers, cinematic warm lighting, cozy miniature office atmosphere, humorous and sympathetic mood, polished digital artwork.

No captions, no words, no numbers, no logos, no watermark, no speech bubbles, no panel labels, no borders, no gutters.
```

`pigeon` `stocks` `crying` `sprite-sheet`

### 10. 锅盖头狗狗蹲马桶刷手机

<img src="gifs/bowl-cut-dog-toilet-scroll.gif" alt="锅盖头狗狗蹲马桶刷手机" width="360">

<sub>7 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@aiacademyus on X](https://x.com/aiacademyus/status/2118929517242978439)

**提示词**

```text
Create a single animation sprite sheet for a seamless looping GIF. A photorealistic brown dog with a bowl-cut hairstyle, a straight fringe across its forehead, sits upright on a white toilet like a human in a clean bathroom with white tiles and a white sink in the background, holding a smartphone in both front paws and looking down at the screen. A small watermark reading 'aioae.us' appears in the bottom-right corner of every panel, applied to each of the 6 frames individually at 70% transparency (30% opacity), identical in size, position, and wording in every frame. Exactly 6 sequential frames arranged in a precise 3-column by 2-row grid, read left-to-right and then top-to-bottom. Every panel has identical dimensions. Fixed front camera, consistent character identity, body proportions, fur, lighting, watermark, and background in every frame. Animation sequence: Frame 1: The dog sits on the toilet holding the phone in both paws, eyes on the screen, neutral expression. Frame 2: The dog scrolls the phone with one paw, head tilting slightly, focused. Frame 3: The dog's eyes widen at something on the screen, mouth opening slightly in surprise. Frame 4: The dog smirks and chuckles, scrolling faster, head bobbing. Frame 5: The dog looks up briefly with an annoyed expression, then glances back down at the phone. Frame 6: The dog settles back into scrolling calmly, expression relaxing, posture returning toward the first frame. Clear incremental head, paw, and facial movement between frames. Keep the camera, composition, and character scale fixed. Make the sixth frame transition smoothly toward the first for a looping animation. Photorealistic dog, highly detailed fur, bright bathroom lighting, deadpan and funny mood, polished digital artwork. No captions, no words, no numbers, no logos, no speech bubbles, no panel labels, no borders, no gutters. The only text in the image is the small 'aioae.us' watermark.
```

`dog` `phone` `sprite-sheet` `funny`

### 11. 银背大猩猩背影扭胯舞

<img src="gifs/silverback-gorilla-hip-dance.gif" alt="银背大猩猩背影扭胯舞" width="360">

<sub>6 帧 · 480×480 · 1.1s · GPT Image 2.6</sub>

📌 **来源：** [@aiacademyus on X](https://x.com/aiacademyus/status/2118926399558013243)

**提示词**

```text
Create a single animation sprite sheet for a seamless looping GIF. A photorealistic large silverback gorilla in a jungle dirt clearing, shot from behind at a low angle, with bamboo and green foliage in the background. The gorilla dances playfully, shaking its hips, tongue sticking out, arms spread wide. A small watermark reading 'aioae.us' appears in the bottom-right corner of every panel, applied to each of the 6 frames individually at 70% transparency (30% opacity), identical in size, position, and wording in every frame. Exactly 6 sequential frames arranged in a precise 3-column by 2-row grid, read left-to-right and then top-to-bottom. Every panel has identical dimensions. Fixed low camera angle, consistent character identity, body proportions, fur, lighting, watermark, and background in every frame. Animation sequence: Frame 1: The gorilla stands calmly facing away, arms relaxed at its sides, tongue in. Frame 2: The gorilla starts swaying its hips gently side to side, arms lifting slightly. Frame 3: The gorilla shakes its hips harder, tongue sticking out, arms spreading wide. Frame 4: The gorilla bounces its hips in a full playful dance, arms out wide, tongue out, head tilted back joyfully. Frame 5: The gorilla shakes its hips to the other side, still grinning with its tongue out. Frame 6: The gorilla slows down, hips settling, tongue going back in, posture returning toward the first frame. Clear incremental hip, arm, and head movement between frames. Keep the camera, composition, and character scale fixed. Make the sixth frame transition smoothly toward the first for a looping animation. Photorealistic gorilla, highly detailed fur, natural jungle lighting, funny and energetic mood, polished digital artwork. No captions, no words, no numbers, no logos, no speech bubbles, no panel labels, no borders, no gutters. The only text in the image is the small 'aioae.us' watermark.
```

`gorilla` `dance` `sprite-sheet` `photoreal`

### 12. 小机器人挥手说辛苦了

<img src="gifs/robot-otsukaresama-wave.gif" alt="小机器人挥手说辛苦了" width="360">

<sub>9 帧 · 480×502 · 1.2s · GPT Image 2.6</sub>

📌 **来源：** [@asahi_ai_x on X](https://x.com/asahi_ai_x/status/2118663182688383267)

**提示词**

```text
GIFを作って。
仕事のSNS投稿で使えるように、小さなロボットのキャラクターが、笑顔で手を振りながら「お疲れさま」と伝える動き。
白い背景で、かわいいフラットなイラスト。文字は入れないで。
```

`robot` `wave` `work`

**[查看本分类全部 239 条 →](categories/stickers_zh.md)**

## 快闪与品牌动效

这里展示本分类最新的 12 条（共 94 条）。[查看全部 94 条 →](categories/flash_zh.md)

### 1. 银色气球字感谢观看

<img src="gifs/silver-balloon-thank-you.gif" alt="银色气球字感谢观看" width="360">

<sub>30 帧 · 480×270 · 3.0s · Gemini</sub>

📌 **来源：** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**提示词**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 2. 面包店希伯来文霓虹招牌闪烁

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="面包店希伯来文霓虹招牌闪烁" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**提示词**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

### 3. 平成时代象征社交动图

<img src="gifs/heisei-era-sns-gif.gif" alt="平成时代象征社交动图" width="360">

<sub>6 帧 · 480×480 · 1.3s · GPT Image 2.6</sub>

📌 **来源：** [@rem_rev on X](https://x.com/rem_rev/status/2118252486360498485)

**提示词**

```text
平成を象徴する何か。SNS向けのGIF画像を生成して下さい。
```

`heisei` `retro` `nostalgia` `social`

### 4. 戴围巾的橘色小熊吉祥物挥手

<img src="gifs/orange-bear-scarf-mascot.gif" alt="戴围巾的橘色小熊吉祥物挥手" width="360">

<sub>12 帧 · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張品牌吉祥物 GIF。角色是一隻圓潤、可愛的橘色小熊，戴著米白色圍巾，站在簡潔的淺色背景前。小熊慢慢揮手，露出友善笑容。保留品牌配色與角色比例，循環播放，背景固定。
```

`mascot` `bear` `brand`

### 5. 圆润机器人吉祥物欢迎挥手

<img src="gifs/robot-mascot-welcome-wave.gif" alt="圆润机器人吉祥物欢迎挥手" width="360">

<sub>12 帧 · 357×358 · 1.9s · GPT Image 2.6</sub>

📌 **来源：** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**提示词**

```text
請製作一張 GIF 動畫，一隻圓潤可愛的機器人吉祥物站在畫面中央，先微笑眨眼，再抬起右手向觀眾揮手，最後恢復站立姿勢。使用柔和的藍白配色、簡潔 3D 插畫風格，背景灰白。保持角色造型、配色及身體比例一致，鏡頭固定，製作可以無縫循環的動畫。
```

`mascot` `brand` `3d`

### 6. “ON AIR”霓虹灯与音量表闪动

<img src="gifs/on-air-neon-meter-pulse.gif" alt="“ON AIR”霓虹灯与音量表闪动" width="360">

<sub>9 帧 · 480×270 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/gpt-image-2-6)

**提示词**

```text
Locked tripod close-up shot through a dark midnight recording studio glass booth window, 16:9 looping animation. Inside the dark acoustic booth, a sleek red neon sign reading 'ON AIR' above a minimal 4-bar digital LED audio level meter pulses in a clean seamless cycle: frame 1 starts at a soft dim crimson resting glow with four low blue meter bars, frames 3 to 6 flare into a bright vermilion neon halo with warm glass reflections while the LED bars jump into yellow and red peaks, and frames 7 to 9 settle smoothly back to the exact dim resting glow and four blue bars of frame 1. Condenser microphone silhouette and studio headphones in foreground stay completely still.
```

`neon` `studio` `text`

### 7. EMBER 标志火焰跳动

<img src="gifs/ember-logo-flame-flicker.gif" alt="EMBER 标志火焰跳动" width="360">

<sub>8 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/chatgpt-gif)

**提示词**

```text
Minimalist flat vector brand logo lockup on a solid charcoal-black square background, locked front-on view. Centered copper-orange stylized campfire emblem above clean cream geometric sans-serif all-caps wordmark reading "EMBER". Only the center flame tongue of the copper emblem flickers smoothly upward a few pixels and settles back into its exact starting silhouette on the final frame for a clean loop. Keep the wordmark "EMBER" and side logs completely motionless across every frame, crisp flat colors.
```

`logo` `brand` `flat`

### 8. 滑板 360 尖翻

<img src="gifs/skateboard-kickflip-360.gif" alt="滑板 360 尖翻" width="360">

<sub>12 帧 · 358×356 · 1.3s · gpt-image-2.6-gif</sub>

📌 **来源：** [@justynclark on X](https://x.com/justynclark/status/2118189691820482677)

**提示词**

```text
Create a GIF of a 360 kickflip on a skateboard
```

`skateboard` `sport` `trick`

### 9. 成语物件猜谜：四个陶瓷摆件轮流弹跳

<img src="gifs/idiom-riddle-ceramic-props.gif" alt="成语物件猜谜：四个陶瓷摆件轮流弹跳" width="360">

<sub>36 帧 · 480×640 · 3.0s · gpt-image-2.6-gif</sub>

📌 **来源：** [@GeekCatX on X](https://x.com/GeekCatX/status/2118160560290480519)

**提示词**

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

### 10. 迷幻风跳舞猫

<img src="gifs/psychedelic-cat-dance.gif" alt="迷幻风跳舞猫" width="360">

<sub>9 帧 · 438×390 · 1.4s · gpt-image-2.6-gif</sub>

📌 **来源：** [@xedrik7 on X](https://x.com/xedrik7/status/2118258491043483978)

**提示词**

```text
psychedelic gif of cat dancing
```

`cat` `psychedelic` `dance`

### 11. 烤鸡晚餐揭盖

<img src="gifs/turkey-dinner-steam.gif" alt="烤鸡晚餐揭盖" width="360">

<sub>16 帧 · 380×252 · 2.9s · gpt-image-2.6 · 生成于 2026-11-17</sub>

**提示词**

```text
A silver dome lid lifts off a golden roast chicken on a platter, a burst of steam rising and a few herb leaves falling onto it. Warm festive food ad style, dark wood background.
```

`dinner` `holiday` `food`

### 12. 爆米花蹦出来

<img src="gifs/popcorn-bowl-pop.gif" alt="爆米花蹦出来" width="360">

<sub>16 帧 · 379×230 · 2.2s · gpt-image-2.6 · 生成于 2026-11-17</sub>

**提示词**

```text
Kernels in a red and white striped bowl burst into fluffy popcorn one by one, some pieces jumping out and tumbling back in. Bold movie-night ad style, deep blue background.
```

`popcorn` `snack` `movie`

**[查看本分类全部 94 条 →](categories/flash_zh.md)**

## 氛围循环动画

这里展示本分类最新的 12 条（共 161 条）。[查看全部 161 条 →](categories/loops_zh.md)

### 1. 雪中小屋炊烟

<img src="gifs/snowy-cabin-chimney-smoke.gif" alt="雪中小屋炊烟" width="360">

<sub>16 帧 · 309×306 · 2.9s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A small wooden cabin on a snowy hillside at dusk, warm light glowing in the windows and gray smoke drifting from the chimney while light snow falls.
```

`cabin` `snow` `winter` `cozy`

### 2. 纸飞机在天空翻圈

<img src="gifs/paper-plane-sky-loop.gif" alt="纸飞机在天空翻圈" width="360">

<sub>9 帧 · 438×388 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127033281463964104)

**提示词**

```text
Create a looping GIF of a paper plane doing a slow loop in the sky. Use flat illustration style, smooth movement, and a seamless loop. Keep the background a plain light-blue sky with two small clouds and the subject consistent throughout.
```

`paper plane` `flat illustration` `sky` `loop`

### 3. 纸船驶过人行道上的雨水坑

<img src="gifs/paper-boat-sidewalk-rain-puddle.gif" alt="纸船驶过人行道上的雨水坑" width="360">

<sub>9 帧 · 384×384 · 1.8s · GPT Image 2.6 Flare (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping animation of a tiny paper boat sailing through a rain puddle on a city sidewalk, ripples spreading, flat illustrated style.
```

`paper-boat` `rain` `puddle` `flat-illustration`

### 4. 水彩橘猫在阳光窗台上眨眼甩尾

<img src="gifs/watercolor-ginger-cat-sunny-windowsill.gif" alt="水彩橘猫在阳光窗台上眨眼甩尾" width="360">

<sub>9 帧 · 432×768 · 1.3s · GPT Image 2.6 Flare (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping animation of a ginger cat on a sunny windowsill, slowly blinking and flicking its tail, watercolor style.
```

`cat` `watercolor` `windowsill` `cozy`

### 5. 雨天窗边的咖啡热气

<img src="gifs/rainy-window-coffee-steam.gif" alt="雨天窗边的咖啡热气" width="360">

<sub>30 帧 · 480×480 · 2.5s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**提示词**

```text
雨の窓辺で、雨粒とコーヒーの湯気だけが動く、落ち着いたイラストの、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`rain` `coffee` `cozy` `lofi` `minimal-prompt`

### 6. 金色云隙中振翅的白鸽

<img src="gifs/golden-cloud-dove-light-rays.gif" alt="金色云隙中振翅的白鸽" width="360">

<sub>9 帧 · 288×288 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@JasonHeatony7 on X](https://x.com/JasonHeatony7/status/2119882262317560298)

**提示词**

```text
A seamless looping GIF of a radiant white dove hovering gently in the center of a soft opening in golden clouds, wings spread wide and moving in slow, calm beats, surrounded by warm beams of heavenly light streaming down onto a still, misty river below. Tiny glowing particles of light drift slowly downward, and the light rays softly pulse brighter and dimmer. Locked camera, no zoom or pan. Minimal, peaceful motion. The dove stays in the same spot and its wings complete one full beat so the first and last frames match perfectly for a seamless loop. The dove keeps the same shape, size, two wings and white feathers throughout; natural, realistic wing movement; no morphing, no extra birds. Serene, holy, reverent atmosphere, realistic 8K detail, vertical 9:16.
```

`dove` `clouds` `light-rays` `serene`

### 7. 指纹隧道里的斑马

<img src="gifs/fingerprint-zebra-tunnel.gif" alt="指纹隧道里的斑马" width="360">

<sub>9 帧 · 480×854 · 1.8s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [@churvikv on X](https://x.com/churvikv/status/2123819465796206817)

**提示词**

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

### 8. 黄雨衣女孩和小象河边散步

<img src="gifs/raincoat-girl-baby-elephant.gif" alt="黄雨衣女孩和小象河边散步" width="360">

<sub>9 帧 · 480×270 · 1.3s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [Karunakar Gautam on Frameloop Research](https://frameloop.ai/research/gpt-image-2-6-vs-2-5-comprehensive-benchmark)

**提示词**

```text
3D animated family-film style. A small girl with curly hair and a yellow raincoat walks beside a friendly baby elephant along a jungle riverbank. The elephant sprays water from its trunk and the girl laughs. Looping side view. (9 frames, 150 ms per frame.)
```

`3d` `animatic` `elephant`

### 9. 紫色灵感火花画出青色圆环

<img src="gifs/purple-spark-cyan-orbit.gif" alt="紫色灵感火花画出青色圆环" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6 Flare</sub>

📌 **来源：** [@vegekyd-sys on GitHub](https://github.com/vegekyd-sys/ai-image-editor/blob/HEAD/evidence/gpt-image26-upgrade/26-flare-gif/receipt.json)

**提示词**

```text
Create a seamless animated GIF of a purple rounded creative spark that gently pulses and traces a cyan circle on a cream background. Fixed camera, one clean object, smooth visible continuous motion. No text.
```

`abstract` `spark` `minimal`

### 10. 夕阳水面：金叶到黑伞小船

<img src="gifs/golden-leaf-sunset-water.gif" alt="夕阳水面：金叶到黑伞小船" width="360">

<sub>9 帧 · 480×854 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@churvikv on X](https://x.com/churvikv/status/2122636815819559091)

**提示词**

```text
A single golden leaf floats gently on calm water, creating soft ripples, with a serene sunset in the background casting warm golden hues across the sky and water, evoking a tranquil and peaceful mood in a minimalist composition.
A surreal scene featuring a small black boat with a billowing gold cloth inside, topped by an open black umbrella, floating on calm golden water with gentle ripples. A single golden leaf drifts nearby, and a large sun sets on the horizon, casting a warm, tranquil glow across the minimalist composition and creating a serene, dreamlike mood.
```

`nature` `water` `sunset` `calm`

### 11. 雨夜街头蜷睡的橘猫

<img src="gifs/street-tabby-cat-sleeping.gif" alt="雨夜街头蜷睡的橘猫" width="360">

<sub>9 帧 · 360×360 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [mileson (SkillU) on GitHub](https://github.com/mileson/awesome-gpt-images-2.6-gif)

**提示词**

```text
A chubby orange-and-white tabby cat, orange head and ears, cream-white chest and front paws, big dark round eyes, standing on its hind legs in the middle of a wet night street, dark asphalt reflecting yellow streetlights, buildings with warm yellow lights on the left, a white car parked on the right, realistic candid phone-video look, dark night tones, 9-frame looping animation. Curled up asleep on the wet street, breathing softly, tail wrapped around its body.
```

`cat` `sleeping` `breathing` `night-street`

### 12. 70 年代复古熔岩灯

<img src="gifs/retro-lava-lamp-glow.gif" alt="70 年代复古熔岩灯" width="360">

<sub>16 帧 · 480×480 · 2.4s · GPT Image 2.6</sub>

📌 **来源：** [Oxen.ai on Oxen.ai Blog](https://ghost.oxen.ai/gpt-image-26/)

**提示词**

```text
A retro 1970s lava lamp on a wooden side table in a dark room. Orange
wax blobs slowly rise, stretch, split and sink through purple liquid.
The lamp glows and casts warm light on the wall. Seamless loop.
```

`lava-lamp` `retro` `ambient` `loop`

**[查看本分类全部 161 条 →](categories/loops_zh.md)**

## 像素风与界面动效

这里展示本分类最新的 12 条（共 103 条）。[查看全部 103 条 →](categories/pixel-ui_zh.md)

### 1. 像素篝火旁熟睡的狐狸

<img src="gifs/pixel-campfire-sleeping-fox.gif" alt="像素篝火旁熟睡的狐狸" width="360">

<sub>15 帧 · 480×270 · 1.3s · GPT Image 2.6 Sunburst (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping pixel-art animation of a cozy campfire at night under a starry sky, flames flickering, sparks rising, a fox sleeping beside it
```

`pixel-art` `campfire` `fox` `night` `cozy`

### 2. 像素风日式奇幻城市

<img src="gifs/pixel-japanese-fantasy-city.gif" alt="像素风日式奇幻城市" width="360">

<sub>80 帧 · 480×270 · 8.0s · GPT-6.2 Astra (ChatGPT)</sub>

📌 **来源：** [@leo114119 on X](https://x.com/leo114119/status/2123062551923798110)

**提示词**

```text
生成一个日式奇幻城市动画 GIF，像素艺术，超精细，超高质量，画面惊艳，整体协调统一且完美
```

`pixel-art` `city` `japanese` `fantasy` `minimal-prompt`

### 3. 黑曜石火焰剑光标

<img src="gifs/obsidian-sword-flame-cursor.gif" alt="黑曜石火焰剑光标" width="360">

<sub>14 帧 · 480×480 · 1.3s · GPT Image 2.6 Flare (sprite sheet to GIF)</sub>

📌 **来源：** [wuyoscar (after a workflow by @hAru_mAki_ch) on GitHub](https://github.com/wuyoscar/GPT-Image2-Skill/blob/HEAD/skills/gpt-image/references/gallery-gaming.md)

**提示词**

```text
An animation sprite sheet for a fantasy desktop cursor, inspired by a flaming-sword mouse pointer. Exactly 8 frames in a 4-column by 2-row uniform grid, read left to right then top to bottom. Canvas 2048 by 1024, each cell exactly 512 by 512. Transparent background, no gutters, no borders, no text, no labels. In every cell the same small ornate obsidian sword points diagonally toward the upper-left. Its sharp tip is fixed at cell coordinate (100,100), blade geometry and position identical in every frame. Bright amber and electric-blue flame curls around the blade, progressing smoothly through eight phases and returning to the initial shape at the loop boundary. The blade stays still; only flames, a few sparks and reflected light move. Keep all effects within the middle 360 by 360 pixels of each cell. Crisp illustrated game-UI asset, luminous edges, convincing metallic highlights, strong silhouette, no character, no duplicate swords within a cell. Do not draw checkerboards; use actual transparency.
```

`cursor` `game-ui` `sprite-sheet`

### 4. 雨天咖啡馆里敲键盘的像素橘猫

<img src="gifs/pixel-headphone-cat-rainy-cafe.gif" alt="雨天咖啡馆里敲键盘的像素橘猫" width="360">

<sub>12 帧 · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [OP響樂生活 on OP響樂生活 myfone blog](https://myfone.blog/tech-news/news6-chatgpt-gif-2611010/)

**提示词**

```text
請幫我生成一張復古像素風格（Pixel Art）的動態 GIF：畫面中央是一隻戴著耳機的橘貓，坐在雨天的咖啡館窗邊，雙手在筆電上規律敲鍵盤，旁邊有一杯熱咖啡冒著縷縷輕煙，背景窗戶有緩緩流下的雨滴，請確保動畫能流暢循環播放（Seamless loop）。
```

`pixel-art` `cat` `lofi` `rain` `cafe`

### 5. 8 位像素小牛行走循环

<img src="gifs/pixel-ox-walk-cycle.gif" alt="8 位像素小牛行走循环" width="360">

<sub>8 帧 · 480×480 · 0.8s · GPT Image 2.6</sub>

📌 **来源：** [Oxen.ai on Oxen.ai Blog](https://ghost.oxen.ai/gpt-image-26/)

**提示词**

```text
An 8-bit pixel art sprite of a stocky brown ox with a tiny yoke,
walking in place from left to right. Classic side-scrolling game walk
cycle, flat sky blue background, crisp pixels, no blur.
```

`pixel-art` `sprite` `walk-cycle` `game`

### 6. 像素勇者挥剑特效

<img src="gifs/pixel-hero-sword-slash.gif" alt="像素勇者挥剑特效" width="360">

<sub>12 帧 · 358×358 · 1.2s · GPT Image 2.6</sub>

📌 **来源：** [@YaReYaRu30Life on X](https://x.com/YaReYaRu30Life/status/2118166505603153922)

**提示词**

```text
GIFを作成。ドット絵の勇者。
剣にエフェクトをつけて振り回す
```

`pixel-art` `hero` `sword` `fx`

### 7. 绿色询价按钮流光

<img src="gifs/green-quote-button-shine.gif" alt="绿色询价按钮流光" width="360">

<sub>8 帧 · 480×238 · 1.1s · GPT Image 2.6</sub>

📌 **来源：** [末松 光太郎 on WizTry Blog](https://wiztrydx.com/blog/chatgpt-images-2-6-kaisetsu/)

**提示词**

```text
ホームページに置くボタンのループGIFを作って。横長の角丸で、緑色のボタンに白い文字で「無料見積りはこちら」。文字の位置は動かさず、光が左から右へ流れて、ボタンが少しだけふくらむ動きにして。背景は白。
```

`button` `ui` `japanese`

### 8. 灯泡图标慢慢亮起

<img src="gifs/lightbulb-icon-glow.gif" alt="灯泡图标慢慢亮起" width="360">

<sub>12 帧 · 308×414 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張極簡扁平插畫 GIF。畫面中央是一個黃色燈泡圖示，燈泡從微暗逐漸亮起，接著恢復原本狀態。背景純白、圖示位置固定，動畫柔和，不要任何文字，無縫循環。
```

`icon` `flat` `education`

### 9. 像素闪电劈落特效

<img src="gifs/pixel-lightning-strike.gif" alt="像素闪电劈落特效" width="360">

<sub>12 帧 · 358×268 · 1.0s · GPT Image 2.6</sub>

📌 **来源：** [@kasperzackgames on GitHub](https://github.com/kasperzackgames/chatgpt-pixel-effects/tree/main/effects/lightning)

**提示词**

```text
Make an animated GIF of a pixel-art lightning strike for a 2D side-view game, rendered as large as you can. 14 frames, about 70 ms per frame. Use fine pixel art: each art pixel is only 2 to 3 image pixels wide, so the bolt has a lot of detail (it spans the full frame height, about 120 art pixels). The camera does not move. The bottom edge of the frame is the ground line, and the bolt hits the ground at the bottom centre, at the same point in every frame. Don't draw the ground itself. Sequence: a thin flickering leader zigzags down from the top edge; the full bolt strikes: a thick jagged white core with an electric blue and violet glow outline and three or four forked branches; one frame where the bolt and a bright white burst at the impact point are at their brightest; the bolt flickers twice, changing its branches each time; at the impact point a burst of electric sparks flies out in arcs and short arcs of electricity crawl sideways along the ground; the bolt vanishes, leaving a glowing blue afterimage that fades; a few sparks and a small curl of dark smoke fade out until the frame is empty. True pixel art: crisp pixels on one even grid, hard edges, no anti-aliasing, no blur, no soft gradients, a limited palette of about 16 colours (white, pale cyan, electric blues, violets, two dark greys for the smoke). Background: flat solid pure green #00FF00 in every frame, nothing else. No text, no borders.
```

`pixel-art` `game-fx` `lightning`

### 10. 像素火柱喷发特效

<img src="gifs/pixel-fire-pillar-burst.gif" alt="像素火柱喷发特效" width="360">

<sub>15 帧 · 265×358 · 1.3s · GPT Image 2.6</sub>

📌 **来源：** [@kasperzackgames on GitHub](https://github.com/kasperzackgames/chatgpt-pixel-effects/tree/main/effects/fire-pillar)

**提示词**

```text
Make an animated GIF of a pixel-art fire pillar erupting from the ground, for a 2D side-view game, in a tall frame (taller than wide), rendered as large as you can. 16 frames, about 80 ms per frame. Use fine pixel art: each art pixel is exactly 2 image pixels wide, so the fire has a lot of detail. The camera does not move. The bottom edge of the frame is the ground line, and the pillar erupts at the bottom centre, at the same point in every frame. Don't draw the ground itself. The tallest flame tips reach about 85 percent of the frame height: always leave empty background above the fire and at both sides, so nothing is ever cut off by the frame edges. Sequence: a small glowing crack and a few embers rising; flames burst upward into a tall roaring column of fire, wider at the base, with swirling tongues of flame, a white-yellow hot core and orange, red and dark red edges; burning chunks and sparks fly out of the top; the column roars for several frames, its flames changing shape every frame; it collapses downward into low flickering flames and puffs of dark smoke; glowing embers drift up and fade until the frame is empty. True pixel art: crisp pixels on one even grid, hard edges, no anti-aliasing, no blur, no soft gradients, a limited palette of about 18 colours (white, yellows, oranges, reds, dark reds and three dark greys for the smoke). Background: flat solid pure magenta #FF00FF in every frame, nothing else. No text, no borders.
```

`pixel-art` `game-fx` `fire-pillar`

### 11. 像素火山喷发特效

<img src="gifs/pixel-volcano-eruption.gif" alt="像素火山喷发特效" width="360">

<sub>16 帧 · 309×308 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [@kasperzackgames on GitHub](https://github.com/kasperzackgames/chatgpt-pixel-effects/tree/main/effects/eruption)

**提示词**

```text
Make an animated GIF of a pixel-art volcano eruption seen from far away, for the background of a 2D side-view game, in a square frame, rendered as large as you can. 16 frames, about 90 ms per frame. Use fine pixel art: each art pixel is exactly 2 image pixels wide. The camera does not move. The crater is at the bottom centre of the frame, at the same point in every frame; don't draw the mountain itself, only what comes out of the crater. Sequence: frames 1 to 4: the crater glows brighter and spits a few sparks; frame 5: a bright burst; frames 6 to 16: a full eruption that loops seamlessly from frame 16 back to frame 6: a fountain of glowing lava shooting straight up from the crater, glowing lava bombs flying out in high arcs and falling back down on both sides, and a thick dark ash column rising above it, its underside lit red and orange by the lava, the top of the ash staying inside the frame. Leave empty background around everything so nothing is cut off by the frame edges. True pixel art: crisp pixels on one even grid, hard edges, no anti-aliasing, no blur, no soft gradients, a limited palette of about 18 colours (white, yellows, oranges, reds, dark reds, and four dark grey-browns for the ash). Background: flat solid pure magenta #FF00FF in every frame, nothing else. No text, no borders.
```

`pixel-art` `game-fx` `eruption`

### 12. 像素能量光束特效

<img src="gifs/pixel-energy-beam-blast.gif" alt="像素能量光束特效" width="360">

<sub>13 帧 · 439×216 · 1.1s · GPT Image 2.6</sub>

📌 **来源：** [@kasperzackgames on GitHub](https://github.com/kasperzackgames/chatgpt-pixel-effects/tree/main/effects/beam)

**提示词**

```text
Make an animated GIF of a pixel-art energy beam for a 2D side-view game, in a wide frame twice as wide as it is tall, rendered as large as you can. 16 frames, about 70 ms per frame. Use fine pixel art: each art pixel is only 2 to 3 image pixels wide. The camera does not move. The beam starts at the left edge at mid-height, at the same point in every frame. Sequence: a small glowing orb of energy charges at the left edge, crackling and growing as sparks are pulled into it; it fires: a thick straight beam with a white core and cyan and electric blue outer layers shoots to the right edge within two frames; the beam holds for several frames, pulsing thicker and thinner, with bright ripples travelling along it, rings around its origin and sparks spraying off its edges; the beam thins to a line and vanishes; small sparks and a fading glow at the origin until the frame is empty. True pixel art: crisp pixels on one even grid, hard edges, no anti-aliasing, no blur, no soft gradients, a limited palette of about 14 colours (white, pale cyan, cyans, electric blues, deep blue). Background: flat solid pure magenta #FF00FF in every frame, nothing else. No text, no borders.
```

`pixel-art` `game-fx` `beam`

**[查看本分类全部 103 条 →](categories/pixel-ui_zh.md)**

## 科普讲解动图

这里展示本分类最新的 12 条（共 20 条）。[查看全部 20 条 →](categories/explainers_zh.md)

### 1. 磁感线形成过程

<img src="gifs/magnet-field-lines.gif" alt="磁感线形成过程" width="360">

<sub>16 帧 · 309×309 · 1.9s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Simple science diagram of a red and blue bar magnet on white paper: scattered iron filings slide into curved field lines from pole to pole, and four small compass needles around it turn to point along the lines. Labels "N" and "S" on the ends, clean textbook style.
```

`physics` `magnet` `science` `diagram`

### 2. 潜水艇上浮与下沉原理动画

<img src="gifs/submarine-dive-surface-explainer.gif" alt="潜水艇上浮与下沉原理动画" width="360">

<sub>8 帧 · 358×540 · 2.8s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [谭世隆 on Zhihu](https://zhuanlan.zhihu.com/p/2102475589890454799)

**提示词**

```text
创建一个Gif，用动画的形式描绘潜水艇的上升与下沉的原理
```

`science` `submarine` `buoyancy` `diagram` `chinese`

### 3. 灯泡光晕明暗呼吸

<img src="gifs/light-bulb-halo-pulse.gif" alt="灯泡光晕明暗呼吸" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [@liangdabiao on GitHub](https://github.com/liangdabiao/whiteboard-teacher-video-motion/blob/HEAD/examples/sample/assets.json)

**提示词**

```text
A single centered minimalist light bulb, its soft golden halo gently pulsing brighter then dimmer, fixed camera, smooth even motion, every detail of the bulb stays identical across frames, ending exactly back at the starting pose for a seamless loop, clean flat pale background, no text, no logo
```

`explainer` `light-bulb` `minimal`

### 4. 烧杯漩涡鲁米诺化学发光

<img src="gifs/luminol-beaker-vortex.gif" alt="烧杯漩涡鲁米诺化学发光" width="360">

<sub>16 帧 · 294×320 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [@ZHENGJUNTING92 on X](https://x.com/ZHENGJUNTING92/status/2118252052556255364)

**提示词**

```text
制作gif
垂直俯拍一个烧杯的杯口，里面的水在旋转形成漩涡，然后滴入液体
C8H7N3O2+H202+NaOH-Na2C8H5N204+N2 1+H20+luminol CL
烧杯中是少量罗丹明B碱性的鲁米诺溶液 和过氧化氢
胶头滴管中是含铁离子溶液 和荧光染料
```

`chemistry` `luminol` `experiment` `science`

### 5. 大阪城建造过程

<img src="gifs/osaka-castle-construction.gif" alt="大阪城建造过程" width="360">

<sub>12 帧 · 358×358 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [@jammaru_lab on X](https://x.com/jammaru_lab/status/2118153279821787623)

**提示词**

```text
大阪城を建築する流れをGIFにして
```

`castle` `construction` `history` `process`

### 6. 水循环科普示意动图

<img src="gifs/water-cycle-classroom-diagram.gif" alt="水循环科普示意动图" width="360">

<sub>96 帧 · 480×270 · 8.0s · GPT Image 2.6</sub>

📌 **来源：** [挖挖Github on 掘金](https://juejin.cn/post/7709418733185892403)

**提示词**

```text
制作一段展示水循环（示意图）的教学 GIF，横版 16:9。整体采用极简扁平化科普示意图风格，用简化几何图形表示水循环。
动画依次表现：海面水汽上升，水汽聚集成云，云下落雨，雨水汇成河流流回海洋。配上清晰、准确、易读的简体中文标签：“蒸发”“凝结”“降水”“径流”，标签靠近对应环节，使用深灰色简洁无衬线字体。
镜头固定，动画节奏缓慢，形状和布局保持稳定；结尾自然回到开头状态，形成无缝循环。整体画面简洁直观，像一张会动的科学课本插图。
```

`water-cycle` `education` `flat-design` `diagram` `chinese-labels`

### 7. 纸质发票经 AI 识别入表（四格流程）

<img src="gifs/invoice-ai-scan-flow.gif" alt="纸质发票经 AI 识别入表（四格流程）" width="360">

<sub>4 帧 · 480×238 · 3.4s · GPT Image 2.6</sub>

📌 **来源：** [末松 光太郎 on WizTry Blog](https://wiztrydx.com/blog/chatgpt-images-2-6-kaisetsu/)

**提示词**

```text
紙の請求書をスマホで撮ると、AIが読み取って、表に入力されるまでの流れを、4コマのループGIFにして。
```

`workflow` `business` `japanese`

### 8. 土壤剖面里种子发芽

<img src="gifs/seed-sprout-soil-cutaway.gif" alt="土壤剖面里种子发芽" width="360">

<sub>12 帧 · 358×358 · 3.1s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張教育用途的 GIF 動畫，呈現一顆種子逐漸發芽，長出嫩芽與兩片小葉子的過程。使用清楚的科普插畫風格，固定土壤剖面與攝影機視角，讓植物生長過程自然銜接，並設計成循環動畫。
```

`science` `plant` `education`

### 9. 年度营收柱状图逐年增长

<img src="gifs/revenue-bar-chart-grow.gif" alt="年度营收柱状图逐年增长" width="360">

<sub>33 帧 · 480×270 · 4.8s · GPT Image 2.6</sub>

📌 **来源：** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**提示词**

```text
請製作一張 16:9 橫式 GIF 動畫，主題為企業年度營收成長。畫面使用暖白色背景、深灰色文字與橘色重點配色，呈現簡潔專業的商業資訊圖表風格。中央有四根長條圖，分別代表 2023、2024、2025、2026 年，數值依序為 100、150、210、300，單位為百萬元。動畫開始時所有長條從零逐漸向上延伸，依照年份由左至右依序完成，最後停留在完整圖表畫面。確保年份、數字與長條高度完全對應，所有文字清晰可讀，鏡頭固定。動畫約 5 秒，不要增加其他數據或裝飾元素。
```

`chart` `business` `data`

### 10. 西西里防御开局动画

<img src="gifs/sicilian-defense-chess.gif" alt="西西里防御开局动画" width="360">

<sub>16 帧 · 288×288 · 3.2s · gpt-image-2.6-gif</sub>

📌 **来源：** [vunderba on Mordenstar](https://imgpb.com/OzSMKJ)

**提示词**

```text
A simple animation of the Sicilian Defense opening on a chess board, flat vector illustration
```

`chess` `opening` `diagram`

### 11. 扬声器声波传播

<img src="gifs/sound-wave-speaker.gif" alt="扬声器声波传播" width="360">

<sub>9 帧 · 436×388 · 1.3s · gpt-image-2.6 · 生成于 2026-11-18</sub>

**提示词**

```text
Side view diagram of a loudspeaker whose cone pushes in and out, sending evenly spaced curved sound waves rippling to the right toward a cartoon ear. Flat educational infographic, light blue background.
```

`sound` `physics` `waves`

### 12. 叶片光合作用示意

<img src="gifs/photosynthesis-leaf-flow.gif" alt="叶片光合作用示意" width="360">

<sub>9 帧 · 439×390 · 1.6s · gpt-image-2.6 · 生成于 2026-11-18</sub>

**提示词**

```text
Simple science diagram of a green leaf: yellow sun rays enter from the top, blue water droplets rise from the stem, and small bubbles labeled O2 float out of the leaf. Clean textbook illustration, white background.
```

`photosynthesis` `biology` `diagram`

**[查看本分类全部 20 条 →](categories/explainers_zh.md)**

## 节日与祝福

这里展示本分类最新的 12 条（共 13 条）。[查看全部 13 条 →](categories/holidays_zh.md)

### 1. 礼花筒喷彩纸

<img src="gifs/party-popper-confetti-burst.gif" alt="礼花筒喷彩纸" width="360">

<sub>16 帧 · 308×308 · 1.9s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A striped paper party popper on a deep navy background bursts open, shooting colorful confetti and curly streamers that drift slowly back down, no text.
```

`new year` `party` `confetti` `celebration`

### 2. 毛绒驯鹿摇铃铛

<img src="gifs/plush-reindeer-bell-jingle.gif" alt="毛绒驯鹿摇铃铛" width="360">

<sub>9 帧 · 414×412 · 1.3s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A plush brown reindeer toy with stubby felt antlers and a red ribbon collar, sitting on a snowy windowsill and shaking its head so the little gold bell swings side to side.
```

`reindeer` `plush` `bell` `christmas`

### 3. 圣诞树顶星星闪烁

<img src="gifs/christmas-tree-star-twinkle.gif" alt="圣诞树顶星星闪烁" width="360">

<sub>9 帧 · 414×413 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A small decorated Christmas tree in a cozy living-room corner, the gold star on top twinkling on and off while round glass ornaments sway gently on the branches.
```

`christmas` `tree` `star` `holiday`

### 4. 光明节烛台依次点亮

<img src="gifs/hanukkah-candles-light-up.gif" alt="光明节烛台依次点亮" width="360">

<sub>16 帧 · 306×308 · 2.9s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A simple brass menorah on a windowsill at night; its candles light up one after another from right to left, each flame flickering gently against a deep blue sky with soft falling snow. Flat illustration style, warm glow, no text.
```

`hanukkah` `menorah` `candles` `holiday`

### 5. 雪花球里的小企鹅

<img src="gifs/snow-globe-penguin-shake.gif" alt="雪花球里的小企鹅" width="360">

<sub>16 帧 · 309×309 · 2.9s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A glass snow globe on a wooden table holds a tiny penguin in a red scarf; snow swirls up around it and slowly settles as the penguin waves one flipper. Soft bokeh fairy lights in the background, cozy winter mood.
```

`snow globe` `penguin` `winter` `christmas`

### 6. 圣诞倒数日历开门

<img src="gifs/advent-calendar-door-pop.gif" alt="圣诞倒数日历开门" width="360">

<sub>16 帧 · 380×252 · 2.9s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A cozy wooden advent calendar on a dark green wall; the small door numbered 1 swings open and a tiny felt star pops out, wobbles, and glows softly while snowflakes drift past. Warm craft style, soft lighting.
```

`advent` `christmas` `december` `calendar`

### 7. 纸艺火鸡开屏

<img src="gifs/paper-turkey-feather-fan.gif" alt="纸艺火鸡开屏" width="360">

<sub>9 帧 · 414×412 · 1.6s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A hand-cut paper craft turkey glued on kraft paper fans its tail of orange, yellow and red paper feathers open and closed, with the hand-lettered word "GRATEFUL" above it. Visible paper texture and soft shadows, cheerful Thanksgiving card style.
```

`thanksgiving` `paper-craft` `turkey` `card`

### 8. 蓝色木门上的花环铃铛

<img src="gifs/cranberry-wreath-door-bell.gif" alt="蓝色木门上的花环铃铛" width="360">

<sub>16 帧 · 298×309 · 2.2s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A round wreath of pine branches and red cranberries hangs on a dark blue front door; a small brass bell tied beneath it swings and rings while tiny gold sparkles drift down past the wreath. Warm porch light, cozy storybook illustration.
```

`christmas` `wreath` `greeting` `winter`

### 9. 复古圣诞舞者与卡通眼镜

<img src="gifs/retro-christmas-dancer-cartoon-glasses.gif" alt="复古圣诞舞者与卡通眼镜" width="360">

<sub>12 帧 · 480×854 · 1.6s · GPT Image 2.6 Sunburst (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping animation. A pretty, stylish young woman with an eye-catching, one-of-a-kind look: a tall, glossy retro pompadour of pastel mint hair fading to silver tips, tiny gold hoop earrings, a dusting of freckles, rosy cheeks and a confident, playful smile. She wears normal-size retro cat-eye novelty glasses with glossy red frames; instead of see-through lenses, each lens shows a big printed cartoon eye with long lashes, and the cartoon pupils glance left and right and blink in a smooth loop. Her outfit is a fitted red velvet Christmas coat with fluffy white fur trim and a wide black belt with a big gold buckle encrusted with sapphires that sparkle and glow as she moves. She dances smoothly and gently: a soft shoulder shimmy, a slight side-to-side sway, and her hands rolling in small circles close to her body, all small, flowing movements. Behind her, on a vibrant blue background, Christmas ornaments, candy canes, wrapped gifts and snowflakes float and drift across the screen in bouncy rows, like the floating graphics of a 1990s dance-pop music video. Playful retro studio-portrait style, bright saturated colors, smooth seamless loop.
```

`christmas` `dance` `retro` `90s` `portrait`

### 10. 3D 礼物盒打开蹦出白色小鬼

<img src="gifs/clay-gift-box-ghost-pop.gif" alt="3D 礼物盒打开蹦出白色小鬼" width="360">

<sub>9 帧 · 414×414 · 1.3s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [谭世隆 on Zhihu](https://zhuanlan.zhihu.com/p/2102475589890454799)

**提示词**

```text
创建一个卡通3D礼物盒打开然后里面有一个白色小鬼跳出来的惊喜gif，宽高比1:1，采用卡通blender3d渲染的圆润质感，有果冻或弹簧般的力学反馈。
```

`gift` `surprise` `3d` `blender` `squash-and-stretch` `chinese`

### 11. 羊毛毡风生日蛋糕与戴帽小猫

<img src="gifs/felt-birthday-cake-kitten.gif" alt="羊毛毡风生日蛋糕与戴帽小猫" width="360">

<sub>16 帧 · 276×346 · 4.0s · GPT Image 2.6</sub>

📌 **来源：** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**提示词**

```text
請製作一張 直式 4:5、約 4 秒的生日祝福 GIF 動畫，採用溫暖可愛的日系羊毛氈 3D 插畫風格。畫面中央是一個精緻的草莓鮮奶油蛋糕，插著三根點燃的粉色蠟燭。蛋糕右側坐著一隻戴生日帽的奶油色小貓，開心地抱著蛋糕，左側擺放粉色禮物盒。背景搭配三角旗幟、發光星星與木質桌面，使用奶油白、蜜桃粉與暖金色調，呈現溫馨療癒的童話氛圍。動畫效果： 蠟燭火焰輕輕搖曳，星星依序閃爍，最後少量粉色彩紙從上方緩緩飄落。保持角色、蛋糕與背景造型一致，鏡頭固定，動作自然流暢，可無縫循環播放。不要加入任何文字。
```

`birthday` `felt` `greeting`

### 12. 冒热气的感恩节南瓜派

<img src="gifs/harvest-pie-steam.gif" alt="冒热气的感恩节南瓜派" width="360">

<sub>9 帧 · 439×390 · 1.6s · gpt-image-2.6 · 生成于 2026-11-18</sub>

**提示词**

```text
A whole pumpkin pie on a checkered cloth with three curls of steam rising and fading, a small hand-lettered card beside it reading "THANK YOU". Soft gouache style, warm orange and brown tones.
```

`thanksgiving` `pie` `thank you`

**[查看本分类全部 13 条 →](categories/holidays_zh.md)**

## 电商与产品展示

这里展示本分类最新的 12 条（共 19 条）。[查看全部 19 条 →](categories/product_zh.md)

### 1. 无线充电座光圈脉动

<img src="gifs/wireless-charger-ring-glow.gif" alt="无线充电座光圈脉动" width="360">

<sub>9 帧 · 412×414 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A smartphone resting on a round white wireless charging pad on a light oak desk, a soft blue ring of light pulsing around the edge of the pad, clean studio lighting.
```

`charger` `wireless` `tech` `product`

### 2. 哑光黑咖啡杯冒热气

<img src="gifs/matte-black-mug-steam.gif" alt="哑光黑咖啡杯冒热气" width="360">

<sub>18 帧 · 438×386 · 4.1s · GPT Image 2.6</sub>

📌 **来源：** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127035059010163064)

**提示词**

```text
A matte black coffee mug on a wooden table, steam rising slowly.
```

`mug` `coffee` `steam` `product`

### 3. 智能音箱光环呼吸

<img src="gifs/smart-speaker-ring-pulse.gif" alt="智能音箱光环呼吸" width="360">

<sub>16 帧 · 309×309 · 1.9s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A tall hexagonal smart speaker made of dark walnut wood with a brass top stands on a light oak shelf; a thin ring of warm amber light around its top pulses and travels in a circle as if listening, then fades back to a soft glow. Minimal Scandinavian interior, product photography, fixed camera.
```

`smart speaker` `tech` `product` `glow`

### 4. 口红旋出展示

<img src="gifs/lipstick-twist-up-product.gif" alt="口红旋出展示" width="360">

<sub>9 帧 · 414×413 · 1.6s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A matte gold lipstick tube stands on a blush pink podium; the cap lifts away and the deep red bullet smoothly twists up, catching a soft highlight. Clean studio product shot, pastel background, fixed camera.
```

`lipstick` `cosmetics` `product` `beauty`

### 5. 双肩包拉链拉开

<img src="gifs/backpack-zipper-reveal.gif" alt="双肩包拉链拉开" width="360">

<sub>9 帧 · 414×413 · 1.4s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A forest green canvas backpack stands upright on a light grey studio floor; its front pocket zipper pull slides across and the pocket opens to reveal a bright orange lining. Clean e-commerce product photography, soft shadow.
```

`backpack` `fashion` `product-shot` `ecommerce`

### 6. 机械键盘按键波浪

<img src="gifs/keyboard-keypress-wave.gif" alt="机械键盘按键波浪" width="360">

<sub>16 帧 · 309×309 · 1.8s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A compact mechanical keyboard with cream and sage green keycaps sits on a light oak desk; the keys press down one after another in a smooth wave from left to right as a soft white backlight follows. Top-down three-quarter studio product shot.
```

`keyboard` `tech` `product-shot` `desk`

### 7. 磨砂香水瓶光带扫过

<img src="gifs/frosted-perfume-light-band.gif" alt="磨砂香水瓶光带扫过" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [Veevid Team on Veevid Blog](https://veevid.ai/blog/gpt-image-2-6-gif)

**提示词**

```text
A frosted glass perfume bottle on a round stone pedestal. The sequence: a soft band of light sweeps slowly across the glass from left to right while tiny dust particles drift upward. Fixed camera, same bottle, same pedestal, warm beige studio background. The last frame transitions smoothly back to the first for a seamless loop. Clean product photography style. No captions, no words, no logos, no borders.
```

`perfume` `light-sweep` `product`

### 8. NIGHT LAB 马克杯热气循环

<img src="gifs/night-lab-mug-steam.gif" alt="NIGHT LAB 马克杯热气循环" width="360">

<sub>6 帧 · 480×480 · 1.2s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [@az9713 on GitHub](https://github.com/az9713/gpt-image-2.6-demo/blob/HEAD/image_26_experiment/requests/22-gif-sunburst-product.json)

**提示词**

```text
Seamless looping product animation. One ivory ceramic mug with a simple teal owl emblem and the exact words NIGHT LAB sits on a walnut desk. Delicate steam curls upward in a small continuous motion. The mug and camera stay absolutely still. Dark navy backdrop, warm amber light. No additional text.
```

`mug` `steam` `product`

### 9. 降噪耳机：喧嚣街头瞬间变白棚

<img src="gifs/noise-cancelling-street-to-studio.gif" alt="降噪耳机：喧嚣街头瞬间变白棚" width="360">

<sub>9 帧 · 358×478 · 2.0s · GPT Image 2.6</sub>

📌 **来源：** [@TanShilong on X](https://x.com/TanShilong/status/2119452466161008908)

**提示词**

```text
生成一个竖版Gif图，使用创意手法体现一个降噪耳机的降噪效果，主体是一个现实风格，苹果摄影风格的一个喧嚣的街头，特写集中在一个欧洲人的面部，侧脸。人物带上耳机之后，瞬间街道内容直接变成纯白色的摄影棚
```

`product` `headphones` `ad` `transformation`

### 10. 石中剑360度旋转

<img src="gifs/sword-in-stone-360-turntable.gif" alt="石中剑360度旋转" width="360">

<sub>12 帧 · 358×346 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [@xikhar on X](https://x.com/xikhar/status/2118407355859878352)

**提示词**

```text
create a gif of a "3d legendary sword in a stone game asset" spinning full 360 degrees
```

`3d` `game-asset` `turntable` `sword`

### 11. 未来摩托车360度展示

<img src="gifs/futuristic-motorbike-360-turntable.gif" alt="未来摩托车360度展示" width="360">

<sub>12 帧 · 358×356 · 1.3s · GPT Image 2.6</sub>

📌 **来源：** [@xikhar on X](https://x.com/xikhar/status/2118407355859878352)

**提示词**

```text
create a gif of a "AAA 3d futuristic motorbike game asset" spinning full 360 degrees
```

`3d` `game-asset` `turntable` `motorbike`

### 12. 3D矮人模型360度旋转

<img src="gifs/dwarf-axe-360-turntable.gif" alt="3D矮人模型360度旋转" width="360">

<sub>12 帧 · 358×358 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [@xikhar on X](https://x.com/xikhar/status/2118407355859878352)

**提示词**

```text
create a gif of a "3d dwarf game model carrying a huge axe on his shoulders" spinning full 360 degrees
```

`3d` `game-asset` `turntable` `dwarf`

**[查看本分类全部 19 条 →](categories/product_zh.md)**

## 美食饮品

这里展示本分类最新的 12 条（共 15 条）。[查看全部 15 条 →](categories/food_zh.md)

### 1. 热红酒冒热气

<img src="gifs/mulled-wine-cinnamon-steam.gif" alt="热红酒冒热气" width="360">

<sub>9 帧 · 414×414 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A clear glass mug of mulled wine with an orange slice and a cinnamon stick, steam curling up from the cup beside a frosty window with snow falling outside.
```

`mulled wine` `winter` `drink` `steam`

### 2. 松饼淋枫糖浆

<img src="gifs/pancake-stack-syrup-drip.gif" alt="松饼淋枫糖浆" width="360">

<sub>9 帧 · 414×400 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A tall stack of fluffy golden pancakes topped with a melting pat of butter on a white plate, amber maple syrup slowly dripping down the sides.
```

`pancake` `syrup` `breakfast` `food`

### 3. 掀开蒸笼看饺子

<img src="gifs/dumplings-steamer-lid-lift.gif" alt="掀开蒸笼看饺子" width="360">

<sub>9 帧 · 411×411 · 1.6s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A bamboo steamer on a dark wooden table; the lid lifts up and a big puff of steam rolls out, revealing six plump pleated dumplings glistening inside. Top-down angle, moody restaurant lighting.
```

`dumplings` `steam` `asian food` `food`

### 4. 热可可里的棉花糖融化

<img src="gifs/hot-chocolate-marshmallow-melt.gif" alt="热可可里的棉花糖融化" width="360">

<sub>16 帧 · 309×309 · 2.9s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A ceramic mug of hot chocolate on a knitted placemat; three marshmallows bob on top and slowly sink and melt into the foam while a curl of steam rises. Close-up, warm cabin light, shallow depth of field.
```

`hot chocolate` `marshmallow` `winter` `drink`

### 5. 冰咖啡倒入奶油

<img src="gifs/iced-coffee-cream-swirl.gif" alt="冰咖啡倒入奶油" width="360">

<sub>9 帧 · 414×414 · 1.6s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Fresh cream is poured into a tall glass of iced coffee, blooming into soft white clouds that swirl around the ice cubes. Side view on a light marble counter, bright natural light, clean cafe photography.
```

`coffee` `drink` `pour` `cafe`

### 6. 掰开酥皮可颂

<img src="gifs/croissant-flaky-pull-apart.gif" alt="掰开酥皮可颂" width="360">

<sub>9 帧 · 414×414 · 1.4s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Two hands slowly pull apart a golden butter croissant above a wooden board, flaky layers stretching open and small crumbs falling. Warm morning bakery light, close-up food photography.
```

`croissant` `bakery` `close-up` `breakfast`

### 7. 霓虹拉面摊前的墨镜黏土猫

<img src="gifs/clay-cat-sunglasses-ramen.gif" alt="霓虹拉面摊前的墨镜黏土猫" width="360">

<sub>30 帧 · 480×270 · 3.0s · Gemini Omni 1.2 Flash</sub>

📌 **来源：** [@hiwise_aigc on X](https://x.com/hiwise_aigc/status/2123826646365188489)

**提示词**

```text
生成一只戴着墨镜的橘猫，坐在霓虹闪烁的街头拉面摊前，用爪子挑起一筷子冒着热气的拉面。镜片上倒映着流动的彩色灯光，整体采用黏土定格动画风格，生成循环播放的 GIF
```

`cat` `ramen` `claymation`

### 8. 窗边爱心拉花热气

<img src="gifs/heart-latte-window-steam.gif" alt="窗边爱心拉花热气" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Veevid Team on Veevid Blog](https://veevid.ai/blog/gpt-image-2-6-gif)

**提示词**

```text
A steaming ceramic coffee cup with heart latte art on a wooden cafe table, soft steam curling upward, warm morning window light, seamless loop
```

`coffee` `steam` `cafe`

### 9. 黏土猫咪咖啡师喝一口

<img src="gifs/clay-cat-barista-sip.gif" alt="黏土猫咪咖啡师喝一口" width="360">

<sub>6 帧 · 480×480 · 1.1s · Codex image generation (sprite sheet to GIF)</sub>

📌 **来源：** [@jkf87 on GitHub](https://github.com/jkf87/gif-maker-skill/blob/HEAD/README.md)

**提示词**

```text
"A cute chubby clay cat barista wearing a tiny green apron" --motion "lifts a coffee cup, takes a sip, closes eyes happily, then returns exactly to the starting pose"
```

`cat` `coffee` `clay` `sprite-sheet`

### 10. 夜晚窗边咖啡杯冒热气

<img src="gifs/coffee-cup-steam-night-window.gif" alt="夜晚窗边咖啡杯冒热气" width="360">

<sub>18 帧 · 438×390 · 4.1s · GPT Image 2.6</sub>

📌 **来源：** [@CoharuCrew on X](https://x.com/CoharuCrew/status/2120758651078005094)

**提示词**

```text
湯気がゆらゆら立つコーヒーカップの、ループするGIFを作って。
もっとゆっくりにして、背景を夜の窓辺にして。
```

`coffee` `steam` `night` `cozy`

### 11. 意式浓缩热气微动图

<img src="gifs/espresso-steam-cinemagraph.gif" alt="意式浓缩热气微动图" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**提示词**

```text
A seamless looping animated GIF, a cinemagraph of one espresso cup on a marble cafe table in warm morning light, photorealistic. The camera stays fixed and the cup and the table never move. Only the steam rises and curls slowly above the cup, and the last frame returns exactly to the first frame. No text anywhere.
```

`coffee` `cinemagraph` `steam` `product`

### 12. 手绘风热咖啡冒热气

<img src="gifs/handdrawn-coffee-steam.gif" alt="手绘风热咖啡冒热气" width="360">

<sub>12 帧 · 358×358 · 2.7s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張溫暖手繪風 GIF。木桌上放著一杯熱咖啡，杯子與背景保持完全靜止，只有白色蒸氣緩慢向上飄動。柔和晨光、咖啡館氛圍，畫面自然循環。
```

`coffee` `hand-drawn` `cozy`

**[查看本分类全部 15 条 →](categories/food_zh.md)**

## 动态头像

这里展示本分类最新的 12 条（共 13 条）。[查看全部 13 条 →](categories/avatars_zh.md)

### 1. 戴耳罩的小羊歪头

<img src="gifs/sheep-earmuffs-head-tilt-avatar.gif" alt="戴耳罩的小羊歪头" width="360">

<sub>8 帧 · 412×410 · 1.1s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A fluffy white sheep with a dark face and fuzzy lavender earmuffs, head-and-shoulders portrait on a pale yellow circle, tilting its head to one side and back.
```

`sheep` `avatar` `earmuffs` `winter`

### 2. 戴毛线帽的北极熊头像

<img src="gifs/polar-bear-cub-beanie-avatar.gif" alt="戴毛线帽的北极熊头像" width="360">

<sub>8 帧 · 412×414 · 1.4s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A round, fluffy polar bear cub wearing a knitted teal beanie with a pom-pom, head-and-shoulders portrait centered on a soft pink circle, blinking slowly and giving a small smile.
```

`polar bear` `avatar` `beanie` `cute`

### 3. 扶眼镜的猫头鹰头像

<img src="gifs/owl-reading-glasses-avatar.gif" alt="扶眼镜的猫头鹰头像" width="360">

<sub>9 帧 · 412×413 · 1.6s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
Round profile avatar of a brown barn owl wearing tiny round reading glasses, centered on a warm mustard background; it pushes the glasses up with one wing tip and gives a slow wise blink. Flat vector style, clean shapes.
```

`owl` `avatar` `glasses` `smart`

### 4. 吹泡泡的六角恐龙头像

<img src="gifs/axolotl-bubble-avatar.gif" alt="吹泡泡的六角恐龙头像" width="360">

<sub>9 帧 · 414×411 · 1.4s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
Round profile avatar of a pink axolotl with frilly gills, head and shoulders centered on a soft teal background; it blinks and blows one small bubble that floats up and pops. Cute 3D clay style, soft studio light.
```

`axolotl` `avatar` `cute` `bubbles`

### 5. 穿卫衣的浣熊歪头

<img src="gifs/raccoon-hoodie-head-tilt.gif" alt="穿卫衣的浣熊歪头" width="360">

<sub>9 帧 · 414×412 · 1.6s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Circular profile avatar of a raccoon in a mustard yellow hoodie, tilting its head curiously to one side and blinking twice. Flat vector illustration, teal background, centered head and shoulders.
```

`avatar` `raccoon` `flat` `hoodie`

### 6. 戴墨镜的刺猬头像

<img src="gifs/hedgehog-sunglasses-avatar.gif" alt="戴墨镜的刺猬头像" width="360">

<sub>9 帧 · 412×414 · 1.4s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Circular profile avatar of a round brown hedgehog wearing small heart-shaped pink sunglasses, lowering them with one paw and winking. Pastel peach background, soft 3D clay style, centered head and shoulders.
```

`avatar` `hedgehog` `3d` `cute`

### 7. 提灯橘猫吉祥物打招呼

<img src="gifs/lantern-cat-mascot-hello.gif" alt="提灯橘猫吉祥物打招呼" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [Linger on Lightlyn Images](https://image.lightlyn.com/gpt-image-2-6?lang=en)

**提示词**

```text
A cheerful round orange cat mascot with a tiny lantern, waving hello and blinking, soft flat illustration style, clean pastel background, gentle seamless loop.
```

`cat` `mascot` `lantern`

### 8. 橙色狐狸品牌吉祥物打招呼

<img src="gifs/fox-brand-mascot-hello.gif" alt="橙色狐狸品牌吉祥物打招呼" width="360">

<sub>17 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Veevid Team on Veevid Blog](https://veevid.ai/blog/gpt-image-2-6-gif)

**提示词**

```text
A cute orange fox brand mascot waving hello and blinking, flat vector sticker style, thick outline, pastel background, seamless loop
```

`fox` `mascot` `wave`

### 9. 陶盆仙人掌吉祥物招手

<img src="gifs/terracotta-cactus-mascot-wave.gif" alt="陶盆仙人掌吉祥物招手" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [Veevid Team on Veevid Blog](https://veevid.ai/blog/gpt-image-2-6-gif)

**提示词**

```text
Create a single animation sprite sheet for a seamless looping GIF. A cheerful cartoon cactus mascot in a small terracotta pot. The sequence: the cactus leans slightly left, raises one arm and waves, smiles and blinks, then leans back to center. Fixed front camera, same character, same pot, plain pastel peach background. Clear incremental arm and body motion; the last frame transitions smoothly back to the first. Flat vector sticker style, thick outline. No captions, no words, no logos, no borders, no gutters.
```

`cactus` `mascot` `wave`

### 10. 青色猫头鹰挥翅

<img src="gifs/teal-owl-wing-wave.gif" alt="青色猫头鹰挥翅" width="360">

<sub>6 帧 · 480×480 · 1.2s · GPT Image 2.6 Flare</sub>

📌 **来源：** [@az9713 on GitHub](https://github.com/az9713/gpt-image-2.6-demo/blob/HEAD/image_26_experiment/requests/21-gif-flare-owl.json)

**提示词**

```text
A seamless looping animation of one adorable rounded teal owl with amber eyes, cream belly and tiny brass spectacles. Front view, fixed camera and scale, dark navy background. The owl blinks once and gently waves its right wing, returning to its starting pose. No text.
```

`owl` `mascot` `wave`

### 11. 橙色小机器人挥手

<img src="gifs/orange-robot-tiny-wave.gif" alt="橙色小机器人挥手" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@morphedai on X](https://x.com/morphedai/status/2122359048293257288)

**提示词**

```text
A friendly small orange robot waves one hand hello. Clean white background, fixed camera, simple rounded 3D illustration. A seamless loop.
```

`robot` `wave` `3d` `mascot`

### 12. 宇航员猫咪眨眼头像

<img src="gifs/astronaut-cat-blink.gif" alt="宇航员猫咪眨眼头像" width="360">

<sub>16 帧 · 306×308 · 2.9s · gpt-image-2.6 · 生成于 2026-11-18</sub>

**提示词**

```text
Circular profile avatar of a grey cat inside a round astronaut helmet, blinking slowly while a tiny star glints across the glass visor. Soft 3D clay style, navy blue background.
```

`avatar` `cat` `space`

**[查看本分类全部 13 条 →](categories/avatars_zh.md)**

## 自己动手生成

使用 [ViNano AI API](https://vinano.ai/api-keys)：先创建 API Key，提交 GIF 生成任务，再轮询任务状态拿到 GIF 地址（每张 25 积分）。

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

或者用仓库自带的脚本重新生成全部示例（需要 Node 18+）：

```bash
git clone https://github.com/ailingqu/awesome-ai-gif-prompts.git && cd awesome-ai-gif-prompts
cp .env.example .env   # fill in VINANO_API_KEY
npm run generate        # only generates prompts without a GIF
npm run build           # rebuilds README.md and README_zh.md
```

## 来源

没有来源标注的条目由我们编写并生成。标有 **来源** 的条目搜集自 X 和其它网站，提示词和 GIF 按原样展示，署名作者并链接到原帖，版权归原作者所有；作者如需修改或删除，请提交 issue。

## 参与贡献

欢迎提交新提示词！在 `data/prompts.json` 里新增一条，附上你生成的 GIF，然后运行 `npm run build`。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

提示词与示例 GIF 采用 [CC BY 4.0](LICENSE)。觉得有用的话，点个 ⭐ 能让更多人看到。
