# Awesome AI GIF Prompts · 847+ 个案例

[English](README.md) · **简体中文**

![prompts](https://img.shields.io/badge/prompts-847-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--25-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

精选 **AI 直出 GIF 动图** 提示词合集：表情包、反应图、快闪、品牌动效、氛围循环、像素风。自有示例都是用所列提示词原样生成的，未做任何后期修改；社区精选标注了来源并署名作者。

> 🔄 **每日更新**：几乎每天新增 10 条我们实测的提示词，外加最多 10 条标注来源的 X 与网络社区精选，最近更新：**2026-12-25**。点 ⭐ Star 或 👀 Watch 第一时间看到新案例。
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
- [表情包与贴纸](#表情包与贴纸) · 267 条提示词
- [快闪与品牌动效](#快闪与品牌动效) · 104 条提示词
- [氛围循环动画](#氛围循环动画) · 186 条提示词
- [像素风与界面动效](#像素风与界面动效) · 119 条提示词
- [科普讲解动图](#科普讲解动图) · 33 条提示词
- [节日与祝福](#节日与祝福) · 33 条提示词
- [电商与产品展示](#电商与产品展示) · 37 条提示词
- [美食饮品](#美食饮品) · 37 条提示词
- [动态头像](#动态头像) · 31 条提示词
- [自己动手生成](#自己动手生成)

## 这些 GIF 是怎么生成的

在请求里设置 `output_format: "gif"`，GPT Image 2.6 就会直接返回 GIF 动图而不是静态图。帧数、每帧时长和尺寸由模型自行决定。

本仓库的每条提示词在发送时都会追加一句话，要求生成无缝循环：

```text
Animate it as a short, smooth, seamlessly looping GIF with clear motion between frames.
```

2026-12-04 起，自有示例改在 Google Flow 里生成：同一条提示词（同样追加上面那句话）交给视频模型，得到的 4 秒短片再转成 GIF（只缩小尺寸、降低帧率并压缩，不裁剪、不修图）。这类条目在 GIF 下方那一行有标注，例如 `Omni 1.2 Flash (Google Flow, video to GIF)`。视频模型出的是横版或竖版短片，不是方形贴纸，所以同一条提示词用 GPT Image 2.6 生成，观感会不一样。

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

这里展示本分类最新的 12 条（共 267 条）。[查看全部 267 条 →](categories/stickers_zh.md)

### 1. 铁皮机器人摇摆闪灯贴纸

<img src="gifs/tin-robot-waddle-lamp.gif" alt="铁皮机器人摇摆闪灯贴纸" width="360">

<sub>17 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**提示词**

```text
A playful looping sticker of a chunky retro wind-up tin robot with round rivets, a square head and a little antenna, drawn as a glossy flat illustration with a clean thick white die-cut border. The robot waddles from side to side on the spot and the round lamp on its chest blinks on and off, the motion repeating so the last frame flows back into the first for a seamless loop. Fully transparent background with a real alpha channel, no backdrop, no text, no logos, no brand marks.
```

`robot` `tin toy` `light` `sticker`

### 2. 瞌睡茶壶吹出蒸汽泡

<img src="gifs/teapot-snooze-steam-bubble.gif" alt="瞌睡茶壶吹出蒸汽泡" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-teapot-reactions/README.md)

**提示词**

```text
A sleepy butter-yellow teapot with a purple lid on lilac. The lid droops like an eyelid and a single round steam bubble swells above the spout, quietly pops, and the character settles back into its starting pose. Screen-printed sticker with thick outlines, fixed framing, no typography, gentle GIF loop.
```

`teapot` `sleepy` `bubble` `sticker`

### 3. 仙人掌坐着转椅下班

<img src="gifs/desk-cactus-chair-escape.gif" alt="仙人掌坐着转椅下班" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-desk-plant-workday/README.md)

**提示词**

```text
A tiny lilac potted cactus with button eyes in a home office hops into a red rolling desk chair and scoots toward the right. A quick circular wipe returns to the original setup as the pot sits down again. Mint desk, polymer-clay aesthetic, playful lettering-free loop with legible motions.
```

`cactus` `office` `rolling chair` `clay`

### 4. 穿雨靴的邮筒挥信打招呼

<img src="gifs/seafoam-mailbox-envelope-wave.gif" alt="穿雨靴的邮筒挥信打招呼" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-mailbox-hello/README.md)

**提示词**

```text
A squat seafoam mailbox with red gumboots greets the viewer by raising its little hinged flag and waving an envelope like a hand. Put it on a coral background with a dark offset print shadow. The flag and envelope return to rest. Centered looping sticker, linocut texture, no words, static camera.
```

`mailbox` `greeting` `letter` `linocut`

### 5. 小黄茶壶竖起大拇指

<img src="gifs/teapot-mitten-thumbs-up.gif" alt="小黄茶壶竖起大拇指" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-teapot-reactions/README.md)

**提示词**

```text
A butter-yellow teapot character with a purple lid and small mitten hands stands against soft lilac. It lifts one mitten in a decisive thumbs-up as the lid pops once, then lowers the hand and settles. Bold screen-printed edges, a few accent rays, fixed square composition. Seamless sticker loop, no letters.
```

`teapot` `thumbs up` `mitten` `sticker`

### 6. 橙釉陶瓷章鱼伸懒腰

<img src="gifs/ceramic-octopus-stretch-sticker.gif" alt="橙釉陶瓷章鱼伸懒腰" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-ceramic-octopus-stretch/README.md)

**提示词**

```text
A short square animated sticker of a glossy orange ceramic octopus with eight rubber-hose arms on a flat cobalt backdrop. It compresses like an accordion, stretches tall to fan its arms with a delighted expression, then settles into the original crouch. Smooth pose-to-pose motion, centered silhouette, locked camera, clean side light, no lettering. Loop back naturally to the opening pose.
```

`octopus` `ceramic` `stretch` `sticker`

### 7. 举叶欢呼短尾矮袋鼠贴纸

<img src="gifs/quokka-leaf-cheer-bounce-sticker.gif" alt="举叶欢呼短尾矮袋鼠贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Cute flat-illustrated chibi smiling brown quokka holding a fresh green eucalyptus leaf in both paws, centered on a warm solid butter-cream background. It makes one joyful little hop upward while waving the leaf happily overhead, then lands softly back into its starting stance. Clean bold outlines, fixed camera, no cuts, no zoom, no text.
```

`quokka` `sticker` `cheer` `cute` `flat illustration`

### 8. 歌剧舞台鼓气河豚飙高音

<img src="gifs/opera-pufferfish-high-note.gif" alt="歌剧舞台鼓气河豚飙高音" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-opera-pufferfish/README.md)

**提示词**

```text
A lemon-yellow pufferfish floats just above a lilac opera stage, wearing a tiny velvet bow tie. It takes a breath, puffs into a ball, opens its mouth for a silent high note and settles back to its small size. Glossy hand-painted clay, blue spotlight, fixed camera, no typography, loop.
```

`pufferfish` `clay` `opera` `sticker` `funny`

### 9. 冬日袋熊呼出白气贴纸

<img src="gifs/wombat-frosty-breath-puff-sticker.gif" alt="冬日袋熊呼出白气贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Cute flat-vector chibi brown wombat wearing a knitted mustard beanie and red scarf sitting centered on a soft pale-blue solid backdrop; it puffs its cheeks and exhales a small round cloud of frosty white winter breath that drifts upward and fades before the wombat blinks cheerfully. Fixed camera, no cuts, no zoom, no text.
```

`wombat` `winter` `breath` `sticker` `chibi`

### 10. 泳帽小海狮顶彩球回弹

<img src="gifs/sea-lion-beach-ball-bounce.gif" alt="泳帽小海狮顶彩球回弹" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sea-lion-ball-save/README.md)

**提示词**

```text
A round blue sea lion in a tangerine swim cap stands on a pink pool deck. A striped beach ball drops into frame, taps its nose, and rebounds out along the same path while the seal dips and rises. Glossy inflatable toy aesthetic, strong silhouette, no captions, square reaction loop.
```

`sea lion` `beach ball` `toy` `reaction` `sticker`

### 11. 穿雨靴苍鹭雨伞被吹翻

<img src="gifs/heron-umbrella-wind-mishap.gif" alt="穿雨靴苍鹭雨伞被吹翻" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-heron-umbrella-mishap/README.md)

**提示词**

```text
A blue heron wearing yellow rain boots and holding a tiny red umbrella on a mint backdrop. A gust flips the umbrella inside out, the heron freezes in embarrassment for one beat, then flicks it open again and takes the opening stance. Bold cut-paper sticker, fixed framing, no captions, repeating GIF.
```

`heron` `umbrella` `wind` `sticker` `cut-paper`

### 12. 毛衣小獾吹热茶贴纸

<img src="gifs/badger-sweater-tea-blow-sticker.gif" alt="毛衣小獾吹热茶贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A cute flat-illustrated badger wearing round glasses and a knitted red sweater holds a warm ceramic mug with both paws, gently blowing steam away and squinting with a happy smile, centered on a plain warm cream background, fixed camera, no cuts, no zoom.
```

`badger` `tea` `sticker` `cozy` `cute`

**[查看本分类全部 267 条 →](categories/stickers_zh.md)**

## 快闪与品牌动效

这里展示本分类最新的 12 条（共 104 条）。[查看全部 104 条 →](categories/flash_zh.md)

### 1. 彩绘玻璃微光 ViNano

<img src="gifs/vinano-stained-glass-glow-reveal.gif" alt="彩绘玻璃微光 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Ornate geometric stained-glass panel made of cobalt blue, emerald green, and warm amber glass tiles set in a dark wooden frame filling a wide shot. A warm golden backlight sweeps smoothly across the panel from left to right, illuminating crisp bold cream lettering reading "ViNano" in the central medallion before softly dimming back. Fixed front camera, no cuts, no zoom.
```

`brand` `vinano` `stained glass` `reveal` `glow`

### 2. 孔版印刷唱片绿叶节拍器拼贴

<img src="gifs/sound-garden-risograph-collage.gif" alt="孔版印刷唱片绿叶节拍器拼贴" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sound-garden-risograph/README.md)

**提示词**

```text
A screen-printed collage of a lime record, a cobalt ficus leaf and a vermilion metronome, arranged like an art-school editorial on ivory stock. Small blocks slide outward in sequence to reveal the objects, then glide back together. Sharp risograph registration, playful layering, fixed page boundaries, no readable type, looping GIF.
```

`risograph` `collage` `editorial` `flash` `loop`

### 3. 微距柑橘果肉快闪剪辑

<img src="gifs/citrus-macro-editorial-cuts.gif" alt="微距柑橘果肉快闪剪辑" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-citrus-macro-rhythm/README.md)

**提示词**

```text
An editorial rapid-cut GIF of blood-orange pulp, grapefruit membranes and yuzu peel at extreme macro scale. Match each cut along the same diagonal ridge, alternating ruby, blush and ochre in a fixed graphic rhythm. Sharp analog flash and fine film grain. Match the final red frame to the opening; no type.
```

`citrus` `macro` `flash cut` `editorial` `food`

### 4. 火漆印章压出 ViNano 徽章

<img src="gifs/vinano-wax-seal-stamp-reveal.gif" alt="火漆印章压出 ViNano 徽章" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Clean studio macro motion graphic on warm cream cotton paper: a glossy crimson round wax seal sits centered with crisp gold embossed lettering "ViNano" in the middle; a soft diagonal beam of warm golden light sweeps smoothly across the glossy wax surface and makes the embossed letters gleam softly before fading back to start. Fixed overhead camera, no cuts, no zoom.
```

`vinano` `wax seal` `brand` `reveal` `flash`

### 5. 雪花球微光显现 ViNano

<img src="gifs/vinano-snowglobe-shimmer-reveal.gif" alt="雪花球微光显现 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A clear glass snow globe resting on a polished walnut base against a dark cozy backdrop; swirling white snowflakes part gently inside the dome to reveal the clean warm-gold 3D word "ViNano" floating centered inside, soft bokeh lights behind, fixed camera, no cuts, no zoom.
```

`vinano` `snow globe` `text reveal` `winter` `brand`

### 6. 可可奶泡 ViNano

<img src="gifs/vinano-cocoa-foam-letters.gif" alt="可可奶泡 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Top-down view of a mug of hot cocoa, marshmallows drift aside and the word "ViNano" gently forms in white foam on the surface while steam rises, warm cafe light, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `cocoa` `winter`

### 7. ViNano 擦霜显字

<img src="gifs/vinano-frost-wipe-window-reveal.gif" alt="ViNano 擦霜显字" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A frosted window glass fills the frame, a mittened hand wipes across it once, revealing the word "ViNano" glowing in warm golden light behind the glass, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `frost` `winter`

### 8. 扫雪露出 ViNano

<img src="gifs/vinano-snow-brush-reveal.gif" alt="扫雪露出 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A top-down view of a smooth layer of fresh white snow covering a dark wooden board, a gloved hand sweeps across from left to right and brushes the snow away, revealing the word "ViNano" carved in clean bold letters underneath. Crisp winter daylight, fixed camera, no cuts, no zoom.
```

`brand` `logo reveal` `snow` `text` `winter`

### 9. ViNano 霓虹招牌亮起

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano 霓虹招牌亮起" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 10. 纸张折叠揭示 ViNano

<img src="gifs/vinano-paper-fold-reveal.gif" alt="纸张折叠揭示 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 11. 银色气球字感谢观看

<img src="gifs/silver-balloon-thank-you.gif" alt="银色气球字感谢观看" width="360">

<sub>30 帧 · 480×270 · 3.0s · Gemini</sub>

📌 **来源：** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**提示词**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 12. 面包店希伯来文霓虹招牌闪烁

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="面包店希伯来文霓虹招牌闪烁" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**提示词**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

**[查看本分类全部 104 条 →](categories/flash_zh.md)**

## 氛围循环动画

这里展示本分类最新的 12 条（共 186 条）。[查看全部 186 条 →](categories/loops_zh.md)

### 1. 铸造车间浇注铁水与飞溅火花

<img src="gifs/foundry-molten-iron-pour.gif" alt="铸造车间浇注铁水与飞溅火花" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**提示词**

```text
A dark iron foundry: a heavy steel ladle tips and a glowing stream of molten metal pours into a sand mould below, a continuous fountain of bright orange sparks spitting off the falling stream and skittering across the cast-iron floor, heat haze rippling above the metal, deep shadows on the sooty brick walls behind. The pour runs steadily and the shower of sparks keeps cascading, so the last frame flows back into the first for a seamless loop. Gritty industrial realism, hard rim light from the molten glow. No people, no text, no logos, no brand marks, no readable signage.
```

`foundry` `molten metal` `sparks` `industrial`

### 2. 纸雕北极兔抬头看极光

<img src="gifs/arctic-hare-aurora-diorama.gif" alt="纸雕北极兔抬头看极光" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-hare-under-aurora/README.md)

**提示词**

```text
A white arctic hare beside frosted spruce seedlings turns its head upward while a ribbon of green aurora passes behind it. Its ears pick up, relax, then sink back to the first pose as slow snowflakes drift. Tactile paper-layer diorama, purple night, stationary scene, no words, ambient repeat.
```

`hare` `aurora` `snow` `paper art`

### 3. 炉边盖着被子熟睡的毛毡小羊

<img src="gifs/felt-sheep-quilt-stove.gif" alt="炉边盖着被子熟睡的毛毡小羊" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sheep-in-a-cabin/README.md)

**提示词**

```text
A hand-sewn felt sheep sleeps in a wicker chair beneath a teal quilt, beside a small iron stove. Breathe life into the quilt with slow rises and falls and let a warm stove glow flicker gently. Still camera at floor level, real felt texture, no typography, subtle square looping GIF.
```

`felt` `sheep` `stove` `cabin`

### 4. 书桌黄铜太阳系仪循环

<img src="gifs/brass-orrery-study-lamp-loop.gif" alt="书桌黄铜太阳系仪循环" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Miniature antique brass desktop orrery with tiny painted marble planets orbiting steadily around a small glowing brass sun on a dark walnut study desk beside a warm vintage reading lamp, deep twilight library shelves softly blurred behind. Only the brass gear rings and miniature planets turn smoothly while everything else stays still. Fixed wide camera, no cuts, no zoom, no text.
```

`orrery` `brass` `study` `ambient` `loop`

### 5. 晨雾高山红色缆车穿松林

<img src="gifs/alpine-funicular-dawn-fog.gif" alt="晨雾高山红色缆车穿松林" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-red-train-in-fog/README.md)

**提示词**

```text
A little ruby funicular crosses an alpine viaduct at dawn; mist parts as its warm windows pass between two black pines. Let a dense bank of fog obscure the track at the end and reopen onto the starting view. Charcoal and gouache, textured cool palette, no signage, wide locked camera, short loop.
```

`train` `funicular` `alpine` `fog` `gouache`

### 6. 蓝调时刻公交站玻璃雨滴

<img src="gifs/bus-shelter-raindrops-bokeh.gif" alt="蓝调时刻公交站玻璃雨滴" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-raindrops-bus-shelter/README.md)

**提示词**

```text
Blue-hour rain on the slanted glass of an empty bus shelter, lit by distant violet and amber traffic bokeh. Two sharp drops meet and glide down the foreground pane while new beads gather higher up. Stationary composition, no people, signs or lettering, muted photographic palette, looping cinemagraph.
```

`rain` `cinemagraph` `blue hour` `bokeh` `loop`

### 7. 深夜版画工坊滚筒上墨

<img src="gifs/late-night-printmaker-roller.gif" alt="深夜版画工坊滚筒上墨" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-late-night-print-room/README.md)

**提示词**

```text
A quiet illustration of a late-night printmaker in striped sleeves rolling turquoise ink onto a small block at a cluttered desk. The roller rocks forward and back, a warm pendant light stays centered, and a few leaves move behind the studio window. Pastel pencils and blue shadows, fixed frame, no text, loop.
```

`printmaking` `cozy` `studio` `illustration` `loop`

### 8. 水墨丹顶鹤池畔俯身涟漪

<img src="gifs/ink-wash-crane-pond-bow.gif" alt="水墨丹顶鹤池畔俯身涟漪" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-ink-crane-bows/README.md)

**提示词**

```text
A black ink-wash crane with a vermilion crown bows once at a reed-fringed pond, sending one ring of ink outward. The ripples fade into the textured ivory paper as the crane straightens. Reserve empty paper above the bird, retain expressive brush edges, no seals or calligraphy, looping locked scene.
```

`ink wash` `crane` `pond` `ripples` `loop`

### 9. 冬溪木水车缓缓转动循环

<img src="gifs/wooden-waterwheel-frost-stream-loop.gif" alt="冬溪木水车缓缓转动循环" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Cozy hand-painted gouache landscape of a small rustic wooden waterwheel turning steadily beside a mossy stone mill over a clear winter creek, shimmering water droplets dripping off each paddle into gentle ripples below while a few soft snowflakes drift across the cool twilight sky. Fixed wide camera, no cuts, no zoom, no text.
```

`waterwheel` `winter` `creek` `gouache` `loop`

### 10. 核桃壳里打盹的迷你小龙

<img src="gifs/pocket-dragon-walnut-snooze.gif" alt="核桃壳里打盹的迷你小龙" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pocket-dragon-snooze/README.md)

**提示词**

```text
A tiny moss-green dragon sleeps curled inside an empty walnut shell, with both wings folded and one little horn visible. Its side rises and falls and a firefly circles just above it once. Make it feel like a macro photograph of a handmade miniature. No text or camera drift. Short quiet loop.
```

`dragon` `walnut` `miniature` `firefly` `loop`

### 11. 糖果色娃娃机抓月牙玩偶

<img src="gifs/arcade-claw-plush-victory.gif" alt="糖果色娃娃机抓月牙玩偶" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-arcade-claw-victory/README.md)

**提示词**

```text
View a chunky arcade claw through the glass of a miniature candy-colored cabinet. It descends to pick up one plush crescent, carries it toward the prize chute, and reappears overhead for a loop. Peach and blue toy-brick palette, locked front camera, distinct claw motion, blank cabinet panels, no text.
```

`arcade` `claw machine` `plush` `toy` `loop`

### 12. 雪夜温泉漂浮木桶

<img src="gifs/onsen-wooden-bucket-steam-loop.gif" alt="雪夜温泉漂浮木桶" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
An outdoor stone hot spring pool at winter dusk where a small hinoki wooden bucket bobs gently on the dark rippling water, soft white steam curls upward and light snowflakes drift down past snowy rocks, calm painterly illustration, fixed camera, no cuts, no zoom.
```

`onsen` `hot spring` `winter` `steam` `loop`

**[查看本分类全部 186 条 →](categories/loops_zh.md)**

## 像素风与界面动效

这里展示本分类最新的 12 条（共 119 条）。[查看全部 119 条 →](categories/pixel-ui_zh.md)

### 1. 像素留声机音符图标

<img src="gifs/pixel-gramophone-notes-icon.gif" alt="像素留声机音符图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Crisp 16-bit retro pixel art vintage wooden gramophone with a curved brass horn centered on a solid deep indigo background. The black vinyl disc spins gently while two bright golden pixel eighth-notes drift upward out of the brass horn and fade out cleanly. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `gramophone` `music` `ui` `icon`

### 2. 像素橡果盔蘑菇守卫释放孢子

<img src="gifs/pixel-acorn-mushroom-guardian.gif" alt="像素橡果盔蘑菇守卫释放孢子" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-mushroom-guardian/README.md)

**提示词**

```text
A side-on pixel sprite of a squat mushroom guardian wearing an acorn-shell helmet, on a solid midnight field. It crouches, springs upward, releases a ring of three amber spore pixels and lands in its starting stance. Limited jade and gold palette, consistent scale, crisp edges, no game interface, square loop.
```

`pixel art` `sprite` `mushroom` `game` `loop`

### 3. 像素单车信使蹬车循环

<img src="gifs/pixel-bicycle-courier-cycle.gif" alt="像素单车信使蹬车循环" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-courier-cycle/README.md)

**提示词**

```text
A side-view pixel sprite of a teal-clad courier on a small orange bicycle, pedaling in place with a satchel bouncing behind the shoulder. Show a clean leg and wheel cycle on a single solid dark-plum field. Retro handheld game palette, crisp pixels, a fixed center point, no platform, UI or type; loop.
```

`pixel art` `sprite` `bicycle` `courier` `loop`

### 4. 像素软盘保存进度图标

<img src="gifs/pixel-floppy-disk-save-icon.gif" alt="像素软盘保存进度图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Crisp 16-bit pixel art UI icon centered on a solid dark-navy background: a retro teal floppy disk whose silver metal shutter slides open cleanly to the right, a small bright green pixel checkmark flashes above the disk, and the shutter glides smoothly back closed. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `floppy disk` `save` `ui` `icon`

### 5. 16 位像素星光菱晶护盾特效

<img src="gifs/starlight-crystal-shield-sprite.gif" alt="16 位像素星光菱晶护盾特效" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-starlight-shield-loop/README.md)

**提示词**

```text
A small cyan diamond crystal hovers at the center of a dark plum field. Four pixel sparks draw an octagonal ring of starlight around it, flash once, then retract into the diamond. Keep the center locked, sharp 16-bit sprite effect, high-contrast silhouette, seamless looping GIF, no text.
```

`pixel art` `crystal` `shield` `vfx` `sprite`

### 6. 勾选按钮按压撒彩纸微交互

<img src="gifs/confetti-checkmark-button-ui.gif" alt="勾选按钮按压撒彩纸微交互" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-confetti-stamp-feedback/README.md)

**提示词**

```text
A round apricot button with a simple cream checkmark presses inward, rebounds, and sends five flat confetti diamonds outward before they fade. Keep the icon centered and readable, photographed as nothing: this is a flat two-dimensional microinteraction on pale lavender, with no labels. Return to the unpressed button in a loop.
```

`ui` `microinteraction` `button` `checkmark` `confetti`

### 7. 16 位像素赛车起跑红绿灯

<img src="gifs/arcade-start-light-racers.gif" alt="16 位像素赛车起跑红绿灯" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-arcade-start-light/README.md)

**提示词**

```text
A low-resolution arcade starting-light animation: three bright red bulbs above a navy track turn off in order, one lime bulb lights, and two little racers launch from either side. A brisk scan-line wipe resets the scene on the last beat. Original 16-bit pixel art, no lettering, no borrowed game UI.
```

`pixel art` `arcade` `racing` `countdown` `16-bit`

### 8. 像素雷达扫描 UI 图标

<img src="gifs/pixel-radar-sweep-blip-icon.gif" alt="像素雷达扫描 UI 图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Retro 16-bit pixel art UI icon of a round dark-green radar screen centered on a deep navy background; a bright neon-green sweep line rotates steadily clockwise over the grid, lighting up two tiny glowing target blips that softly fade, crisp square pixels, no text, fixed camera, no cuts, no zoom.
```

`pixel art` `radar` `ui` `icon` `retro`

### 9. 像素黄昏温室旋转洒水器

<img src="gifs/pixel-greenhouse-sprinkler.gif" alt="像素黄昏温室旋转洒水器" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-greenhouse-sprinkler/README.md)

**提示词**

```text
A cozy pixel-art greenhouse at dusk: mint roof panes, terra-cotta pots and a tiny sprinkler rotating above a shelf of seedlings. The sprinkler sprays a few bright pixels in two directions and returns to its first angle. Stable scene, limited 16-bit palette, crisp square pixels, no text, seamless loop.
```

`pixel art` `greenhouse` `sprinkler` `16-bit` `loop`

### 10. 像素降雪天气图标

<img src="gifs/pixel-snow-day-weather-icon.gif" alt="像素降雪天气图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Pixel art weather app icon, a puffy white cloud bobs gently while small square snowflakes fall beneath it and a temperature number blinks, dark blue rounded-square background, fixed camera, no cuts, no zoom.
```

`pixel art` `weather` `icon` `snow`

### 11. 像素礼盒开奖

<img src="gifs/pixel-gift-box-loot-open.gif" alt="像素礼盒开奖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
Pixel art game reward screen, a wrapped gift box shakes twice, its lid bursts open and a golden star and three coins fly upward with sparkles, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `gift` `reward` `game ui`

### 12. 像素圣诞树闪灯

<img src="gifs/pixel-christmas-tree-lights-blink.gif" alt="像素圣诞树闪灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A 16-bit pixel art Christmas tree with red, yellow and blue string lights that blink in alternating patterns, a star on top twinkling, small pixel snow falling on a dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `christmas` `lights` `8-bit`

**[查看本分类全部 119 条 →](categories/pixel-ui_zh.md)**

## 科普讲解动图

这里展示本分类最新的 12 条（共 33 条）。[查看全部 33 条 →](categories/explainers_zh.md)

### 1. 定滑轮提重物原理图解

<img src="gifs/fixed-pulley-weight-lift-explainer.gif" alt="定滑轮提重物原理图解" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Clean flat-vector science diagram on a warm off-white paper background showing a brass fixed pulley wheel mounted at the top with a charcoal rope looped over it. As the right side of the rope pulls smoothly downward, the pulley wheel rotates and lifts a coral-red square block straight up on the left, then smoothly lowers it back to the starting height. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `pulley` `diagram` `explainer` `mechanics`

### 2. 牛顿摆动量传递科普图解

<img src="gifs/newton-cradle-momentum-explainer.gif" alt="牛顿摆动量传递科普图解" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Clean flat-vector physics diagram on a solid off-white background: a sleek dark-slate frame holds five identical metallic silver steel spheres hanging in a neat centered row; the leftmost sphere swings down to tap the stationary middle spheres, instantly sending the rightmost sphere swinging outward to the same height and swinging back in steady rhythmic symmetry. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `newton cradle` `momentum` `explainer` `diagram`

### 3. 音叉振动与声波扩散

<img src="gifs/tuning-fork-sound-wave-explainer.gif" alt="音叉振动与声波扩散" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Clean flat vector science diagram on a soft off-white background showing a silver tuning fork centered horizontally; its prongs vibrate rapidly while neat blue-gray concentric compression wave rings ripple outward to both sides, no text labels, fixed camera, no cuts, no zoom.
```

`sound waves` `physics` `explainer` `diagram` `vector`

### 4. 月球引力与潮汐

<img src="gifs/moon-tides-pull-explainer.gif" alt="月球引力与潮汐" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Simple flat science diagram, the Moon slowly circles a blue Earth and a light blue ocean bulge stretches toward the Moon and follows it around, small arrows show the pull, clean white background, fixed camera, no cuts, no zoom.
```

`tides` `moon` `science` `diagram`

### 5. 温室效应示意

<img src="gifs/greenhouse-effect-heat-trap-explainer.gif" alt="温室效应示意" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
A clean flat science diagram of the Earth's surface under a thin atmosphere layer, yellow sunlight arrows pass down through it, red heat arrows rise from the ground and some bounce back down off the layer while the ground glows warmer, no text, fixed camera, no cuts, no zoom.
```

`science` `climate` `diagram` `explainer`

### 6. 地球昼夜交替科普

<img src="gifs/earth-day-night-terminator-explainer.gif" alt="地球昼夜交替科普" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A clean flat educational animation of the Earth rotating slowly in space with the sunlit half bright and the night half dark, a small pin marker on the surface moving from day into night, simple labels "Day" and "Night", fixed camera, no cuts, no zoom.
```

`earth` `rotation` `day night` `science`

### 7. 火山剖面：岩浆上升

<img src="gifs/volcano-magma-chamber-explainer.gif" alt="火山剖面：岩浆上升" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A clean flat cutaway diagram of a volcano on a light background: an orange magma chamber deep underground glows and pulses, magma rises steadily up the central vent, and small puffs of grey ash drift out of the crater at the top. Simple educational infographic style with no text labels, fixed camera, no cuts, no zoom.
```

> 💡 **技巧：** 图解类写明“不要文字标注”，可以避免视频模型生成乱码文字。

`volcano` `diagram` `science` `cutaway` `education`

### 8. 锅中水的热对流

<img src="gifs/heat-convection-pot-explainer.gif" alt="锅中水的热对流" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 9. 柠檬电池点亮小灯

<img src="gifs/lemon-battery-led-explainer.gif" alt="柠檬电池点亮小灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 10. 蜜蜂传粉

<img src="gifs/bee-pollination-flower-explainer.gif" alt="蜜蜂传粉" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

### 11. 雪花的六角生长

<img src="gifs/snowflake-hexagon-growth-explainer.gif" alt="雪花的六角生长" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat vector science illustration on a dark navy background: a tiny ice dot in the center grows into a six-armed snowflake, each arm extending outward at the same time and sprouting symmetrical side branches. Clean white and icy blue lines, minimal infographic style, fixed camera, no cuts, no zoom.
```

`science` `snowflake` `crystal` `explainer`

### 12. 地轴倾斜与四季

<img src="gifs/earth-axial-tilt-seasons.gif" alt="地轴倾斜与四季" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Simple flat diagram on a dark navy background: a glowing yellow Sun in the center and a tilted Earth circling it on a thin elliptical path, the Earth's axis staying pointed the same way so the lit half shifts between the northern and southern hemispheres. No text labels, fixed camera.
```

`earth` `seasons` `astronomy` `diagram`

**[查看本分类全部 33 条 →](categories/explainers_zh.md)**

## 节日与祝福

这里展示本分类最新的 12 条（共 33 条）。[查看全部 33 条 →](categories/holidays_zh.md)

### 1. 红丝带黄铜节日摇铃

<img src="gifs/festive-brass-handbell-ribbon-holiday.gif" alt="红丝带黄铜节日摇铃" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Gleaming small polished brass holiday handbell tied with a crimson velvet ribbon bow hanging centered in front of dark evergreen pine needles and soft warm golden bokeh lights. The brass bell swings gently left and right as two faint golden chime shimmer arcs ripple outward, then settles smoothly back to center. Fixed camera, no cuts, no zoom, no text.
```

`holiday` `bell` `ribbon` `winter` `festive`

### 2. 圣诞树干蛋糕仙女棒星火

<img src="gifs/yule-log-cake-sparkler-holiday.gif" alt="圣诞树干蛋糕仙女棒星火" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Warm storybook illustration on a deep pine-green backdrop: a chocolate frosted yule log cake dusted with powdered sugar and topped with tiny red berries and rosemary sprigs sits centered on a cream plate; a single golden sparkler planted on top crackles gently, showering soft glowing golden sparks that drift outward and fade. Fixed camera, no cuts, no zoom, no text.
```

`yule log` `holiday` `sparkler` `christmas` `cake`

### 3. 月蛾信封展翅吐金色弯月

<img src="gifs/moth-moon-envelope-postcard.gif" alt="月蛾信封展翅吐金色弯月" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-moth-moon-postcard/README.md)

**提示词**

```text
A small lavender luna moth in a navy envelope opens its wings, releases one tiny gold crescent charm, then folds back into the envelope as the charm disappears behind the flap. Flat midnight-blue field, gold-foil accents, paper-cut sticker, fixed camera, no text, seamless short animation.
```

`luna moth` `envelope` `crescent` `paper-cut` `greeting`

### 4. 红丝带雪松果节日挂件

<img src="gifs/pinecone-ribbon-snow-holiday.gif" alt="红丝带雪松果节日挂件" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A frosted golden-brown pinecone ornament tied with a red velvet bow hangs from a spruce twig, gently swaying side to side as soft white snowflakes drift across a deep twilight blue background and tiny warm sparkles glint, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`pinecone` `ornament` `winter` `holiday` `snow`

### 5. 迷你 3D 圣诞树彩灯飘雪

<img src="gifs/miniature-christmas-tree-twinkle.gif" alt="迷你 3D 圣诞树彩灯飘雪" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [SurgePix on GitHub](https://github.com/SurgePix/gpt-image-2-6-gif-prompts#christmas-tree-gif-with-twinkling-lights)

**提示词**

```text
Create a seamlessly looping Christmas greeting GIF of a miniature Christmas tree decorated with red ribbons, golden ornaments, warm string lights, and a gold star on top. Place neatly wrapped red and cream gift boxes around its base on a snowy circular platform. Use a charming handcrafted 3D style, a pure white background, and cozy golden lighting. Keep the camera, tree, ornaments, star, gift boxes, and platform completely still. Animate only the string lights gently twinkling and a few delicate snowflakes drifting down in a repeating pattern. Preserve every decoration's shape and position throughout. Leave clean space above and beside the tree for a greeting to be added later. Make the first and last frames connect smoothly. Keep the image text-free.
```

`christmas` `tree` `twinkle` `snow` `3d`

### 6. 立体圣诞贺卡展开

<img src="gifs/holiday-popup-card-tree-open.gif" alt="立体圣诞贺卡展开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A red paper greeting card on a wooden table opens by itself and a paper pine tree pops up from the fold, little paper stars spring out around it, warm cozy light, papercraft style, fixed camera, no cuts, no zoom.
```

`holiday card` `pop-up` `christmas` `papercraft`

### 7. 圣诞拉炮拉开

<img src="gifs/christmas-cracker-pull-pop.gif" alt="圣诞拉炮拉开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
Two mittened hands pull a striped red and gold Christmas cracker from both ends until it pops open, sending out a paper crown, tiny stars and confetti over a wooden table, warm flat illustration, fixed camera, no cuts, no zoom.
```

`christmas` `cracker` `confetti` `holiday`

### 8. 姜饼人挥手祝福

<img src="gifs/gingerbread-man-wave-greeting.gif" alt="姜饼人挥手祝福" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A smiling gingerbread man with white icing details waves one arm cheerfully and bounces slightly, a small red scarf fluttering, with the words "Happy Holidays" in simple icing-style letters below, flat festive illustration on a warm red background, fixed camera, no cuts, no zoom.
```

`gingerbread` `holiday` `greeting` `christmas`

### 9. 壁炉上的圣诞袜轻摆

<img src="gifs/stocking-mantel-sway-firelight.gif" alt="壁炉上的圣诞袜轻摆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
Three knitted holiday stockings in red, green and cream hanging in a row from a wooden mantel, swaying slightly from side to side while warm firelight from below flickers across them and a string of small warm lights along the mantel twinkles. Cozy flat illustration, wide frame, fixed camera, no cuts, no zoom.
```

`christmas` `stockings` `fireplace` `cozy` `holiday`

### 10. 姜饼屋亮灯

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="姜饼屋亮灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 11. 门上花环铃铛摇响

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="门上花环铃铛摇响" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

### 12. 冬至汤圆

<img src="gifs/winter-solstice-tangyuan-bowl.gif" alt="冬至汤圆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Close-up of a white porcelain bowl of pink and white glutinous rice balls in clear sweet soup on a wooden table, a ceramic spoon slowly lifting one rice ball out of the soup while soft steam rises. Warm winter evening light, fixed camera, no cuts, no zoom.
```

`winter-solstice` `tangyuan` `chinese-festival` `steam`

**[查看本分类全部 33 条 →](categories/holidays_zh.md)**

## 电商与产品展示

这里展示本分类最新的 12 条（共 37 条）。[查看全部 37 条 →](categories/product_zh.md)

### 1. 双镜头反光相机转台展示

<img src="gifs/twin-lens-camera-turntable.gif" alt="双镜头反光相机转台展示" width="360">

<sub>12 帧 · 480×480 · 1.9s · GPT Image 2.6</sub>

📌 **来源：** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**提示词**

```text
A vintage twin-lens reflex camera stands on a seamless light-grey backdrop and rotates a smooth, steady 360-degree turntable around its vertical axis, one full revolution across the loop. It is a boxy black-and-chrome body with two stacked round glass lenses, a knurled focus knob, a brushed-metal winding crank and textured black leatherette panels. Keep the lens rings, engraved dial markings, rivets and leather grain identical in every frame; even studio lighting, fixed camera, no zoom. The last frame flows back into the first. No brand names, no logos, no text.
```

`camera` `turntable` `product` `photography`

### 2. 鼠尾草绿摩卡壶咖啡展示

<img src="gifs/moka-pot-espresso-brew-product.gif" alt="鼠尾草绿摩卡壶咖啡展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Minimalist studio product shot of a matte sage-green octagonal aluminum moka coffee pot with its hinged lid open, centered on a warm travertine stone slab against a soft taupe backdrop. Rich dark espresso wells smoothly up from the center spout as delicate wisps of warm steam curl upward, with clean soft studio rim lighting. Fixed front camera, no cuts, no zoom, no text.
```

`product` `moka pot` `coffee` `espresso` `studio`

### 3. 薄荷绿复古打字机字锤敲击

<img src="gifs/vintage-typewriter-carriage-product.gif" alt="薄荷绿复古打字机字锤敲击" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Minimalist studio product shot on a soft warm-gray seamless backdrop: a compact mint-green mechanical typewriter angled gently in the center; two shiny chrome typebars snap swiftly upward in turn to strike a blank cream sheet of paper while the carriage shifts smoothly one notch to the left and returns cleanly. Fixed camera, no cuts, no zoom, no brand logos or text.
```

`typewriter` `vintage` `product` `mechanical` `studio`

### 4. 红铜珐琅发条螃蟹横行

<img src="gifs/clockwork-crab-tin-walk.gif" alt="红铜珐琅发条螃蟹横行" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-clockwork-crab-walk/README.md)

**提示词**

```text
A toy clockwork crab assembled from copper tin and turquoise enamel takes four sideways steps on a dark blue tabletop. Its little wind-up key turns and alternating leg pairs lift visibly. Use a side silhouette, fixed camera and an invisible moving-belt effect to keep it centered. Clean mechanical loop, no words.
```

`clockwork` `tin toy` `crab` `mechanical` `loop`

### 5. 手摇咖啡磨豆机旋转

<img src="gifs/manual-coffee-grinder-crank-product.gif" alt="手摇咖啡磨豆机旋转" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Minimalist product shot of a matte black and walnut manual coffee grinder centered on a pale stone counter, its top wooden crank handle turning smoothly in steady circles, soft studio side light, no logos or text, fixed camera, no cuts, no zoom.
```

`coffee grinder` `product` `minimal` `studio` `walnut`

### 6. 户外水壶四配色快闪展示

<img src="gifs/trail-bottle-colorway-flash.gif" alt="户外水壶四配色快闪展示" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-trail-bottle-colorways/README.md)

**提示词**

```text
A compact ribbed aluminum trail bottle centered on a stationary plinth. Flash from persimmon to ultramarine to chalk to moss while each background shifts to a complementary flat tone. Keep cap, bottle silhouette, camera, scale and shadows aligned across all cuts. Editorial product GIF, no labels or text, cycle to orange.
```

`product` `bottle` `colorways` `flash` `editorial`

### 7. 海盐手工皂三场景旋转切镜

<img src="gifs/sea-salt-soap-plinth-cuts.gif" alt="海盐手工皂三场景旋转切镜" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-soap-launch-loop/README.md)

**提示词**

```text
A pale blue rectangular bar of unbranded sea-salt soap turns slowly on a sand-colored terrazzo plinth. Cut on the rotation through three matching views: wet blue tiles, frosted glass, then the original terrazzo. Hard directional light brings out salt crystals, tactile premium product styling, clean geometry, no lettering or logos, rhythmically looped.
```

`product` `soap` `turntable` `match cut` `minimal`

### 8. 木质八音盒开盖

<img src="gifs/music-box-lid-open-gears-product.gif" alt="木质八音盒开盖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Product shot of a polished walnut music box on a cream backdrop, its lid slowly lifts open and a small brass cylinder inside starts turning while tiny gold music notes float up, soft studio light, fixed camera, no cuts, no zoom.
```

`music box` `product` `wood` `gift`

### 9. 滑雪镜镜面流光

<img src="gifs/ski-goggles-lens-reflection-product.gif" alt="滑雪镜镜面流光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A pair of unbranded ski goggles with a mirrored orange lens rests on fresh snow, the reflection of a blue mountain ridge slides across the lens while a few snowflakes drift down, crisp studio product shot, fixed camera, no cuts, no zoom.
```

`product` `ski goggles` `winter` `reflection`

### 10. 运动鞋旋转展示

<img src="gifs/sneaker-sole-spin-product-shot.gif" alt="运动鞋旋转展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A single white-and-mint running sneaker floats centered on a seamless light gray studio background and rotates slowly on its vertical axis, soft shadow beneath, clean commercial product lighting, fixed camera, no cuts, no zoom.
```

`sneaker` `product` `turntable` `studio`

### 11. 机械表机芯微距

<img src="gifs/mechanical-watch-gears-tick-macro.gif" alt="机械表机芯微距" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A macro product shot of an open mechanical watch movement on a dark slate surface, brass gears turning slowly, the balance wheel swinging back and forth in a steady rhythm, and a small highlight gliding across the polished steel bridges. Studio lighting, shallow depth of field, fixed camera, no cuts, no zoom.
```

`watch` `gears` `macro` `product` `luxury`

### 12. 镜头光圈叶片开合

<img src="gifs/camera-lens-aperture-blades-close.gif" alt="镜头光圈叶片开合" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Front close-up product shot of a black camera lens on a dark grey background, the metal aperture blades inside slowly close from wide open to a small hexagon and then open back up, a soft studio highlight sliding across the front glass. Sleek, minimal, high contrast, fixed camera, no cuts, no zoom.
```

`camera` `lens` `aperture` `product` `tech`

**[查看本分类全部 37 条 →](categories/product_zh.md)**

## 美食饮品

这里展示本分类最新的 12 条（共 37 条）。[查看全部 37 条 →](categories/food_zh.md)

### 1. 提拉米苏撒可可粉特写

<img src="gifs/tiramisu-cocoa-dusting-food.gif" alt="提拉米苏撒可可粉特写" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Warm close-up studio food shot of a neat square slice of creamy mascarpone tiramisu resting on a matte white porcelain plate on an oak cafe table. A fine brass mesh sifter hovers just above and taps gently, showering a soft cloud of dark cocoa powder evenly onto the cream top before pausing. Fixed camera, no cuts, no zoom, no text.
```

`food` `tiramisu` `dessert` `cocoa` `cafe`

### 2. 黏土小水獭铁锅抛煎饼

<img src="gifs/otter-skillet-pancake-flip.gif" alt="黏土小水獭铁锅抛煎饼" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-otter-pancake-flip/README.md)

**提示词**

```text
A claymation river otter in a blue gingham apron flips a miniature pancake from a cast-iron skillet at a sunflower-yellow breakfast counter. The pancake makes one visible airborne turn, lands back in the pan, and the otter resets its wrist. Stable medium shot, chunky crafted forms, no text, looping GIF.
```

`otter` `claymation` `pancake` `breakfast` `food`

### 3. 酥皮蛋挞焦糖布丁心轻晃

<img src="gifs/egg-tart-custard-wobble-food.gif" alt="酥皮蛋挞焦糖布丁心轻晃" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Appetizing studio macro food shot on a warm terracotta ceramic plate over a pale linen table: a freshly baked golden flaky pastry egg tart with lightly caramelized spots sits centered; the glossy silky yellow custard filling gives two gentle springy wobbles from side to side while a faint wisp of warm steam rises softly above. Fixed camera, no cuts, no zoom, no text.
```

`egg tart` `pastry` `custard` `wobble` `food`

### 4. 鲷鱼烧烤模微开冒热气

<img src="gifs/taiyaki-iron-mold-steam-food.gif" alt="鲷鱼烧烤模微开冒热气" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Cozy close-up studio food shot on a dark wood counter: a black cast-iron fish-shaped taiyaki mold rests centered with a golden-brown crispy taiyaki waffle nestled inside; the top iron lid lifts slightly upward, releasing two delicate curls of warm white steam into the air before settling gently back down. Fixed camera, no cuts, no zoom, no text.
```

`taiyaki` `street food` `steam` `cast iron` `food`

### 5. 深红漆盘热姜茶袅袅升烟

<img src="gifs/ginger-tea-lacquer-steam.gif" alt="深红漆盘热姜茶袅袅升烟" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-ginger-tea-steam/README.md)

**提示词**

```text
A low glass cup of ginger tea on a deep-red lacquer tray, seen from the side in a close studio shot. Two translucent strands of steam slowly uncurl and fade while the cup, sliced ginger and reflected daylight remain still. Cozy shallow depth of field, no text, quiet repeating cinemagraph GIF.
```

`ginger tea` `steam` `cinemagraph` `drink` `cozy`

### 6. 热扭结面包撒海盐

<img src="gifs/pretzel-salt-sprinkle-bake-food.gif" alt="热扭结面包撒海盐" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Close-up of a freshly baked glossy golden-brown soft pretzel resting on a rustic wooden board, coarse white sea salt flakes gently sprinkle down onto its crust while thin wisps of warm steam drift upward, cozy bakery light, fixed camera, no cuts, no zoom.
```

`pretzel` `bakery` `food` `salt` `steam`

### 7. 铁盘摊可丽饼面糊

<img src="gifs/crepe-pan-batter-swirl-food.gif" alt="铁盘摊可丽饼面糊" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Close-up angled view of a dark cast-iron griddle where a wooden T-shaped spreader smoothly circles to swirl golden crepe batter into a thin even round, light wisps of steam rising, warm bistro lighting, fixed camera, no cuts, no zoom.
```

`crepe` `cooking` `food` `steam` `breakfast`

### 8. 熔岩巧克力蛋糕

<img src="gifs/chocolate-lava-cake-spoon-ooze.gif" alt="熔岩巧克力蛋糕" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Close-up of a chocolate lava cake on a white plate dusted with powdered sugar, a spoon presses into it and warm molten chocolate slowly oozes out onto the plate, soft restaurant light, fixed camera, no cuts, no zoom.
```

`chocolate` `dessert` `food` `lava cake`

### 9. 玻璃壶茶叶舒展

<img src="gifs/tea-leaves-unfurl-glass-pot.gif" alt="玻璃壶茶叶舒展" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Close-up of a clear glass teapot on a wooden table, hot water swirls inside as rolled green tea leaves slowly unfurl and drift down while the water turns pale gold, soft window light, fixed camera, no cuts, no zoom.
```

`tea` `glass` `food` `macro`

### 10. 章鱼小丸子翻面

<img src="gifs/takoyaki-pan-pick-flip.gif" alt="章鱼小丸子翻面" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
Close-up of a round cast iron takoyaki pan where two thin picks flip the golden batter balls one after another, steam rising and batter sizzling, appetizing flat illustration, fixed camera, no cuts, no zoom.
```

`takoyaki` `street food` `sizzle` `cooking`

### 11. 筷子挑起拉面

<img src="gifs/ramen-bowl-steam-noodle-lift.gif" alt="筷子挑起拉面" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A close-up of a steaming bowl of ramen with a soft egg and green onions, chopsticks lift a bundle of noodles slowly upward while steam curls off the broth, warm moody lighting on a wooden counter, fixed camera, no cuts, no zoom.
```

`ramen` `noodles` `steam` `food`

### 12. 敲开焦糖布蕾

<img src="gifs/creme-brulee-spoon-crack.gif" alt="敲开焦糖布蕾" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A close-up of a crème brûlée in a white ramekin on a wooden table, a silver spoon taps the caramelized sugar top and it cracks into glossy amber shards, revealing the pale creamy custard underneath. Warm soft light, shallow depth of field, fixed camera, no cuts, no zoom.
```

`dessert` `creme brulee` `food` `close-up` `crack`

**[查看本分类全部 37 条 →](categories/food_zh.md)**

## 动态头像

这里展示本分类最新的 12 条（共 31 条）。[查看全部 31 条 →](categories/avatars_zh.md)

### 1. 酒红贝雷帽马来貘头像

<img src="gifs/tapir-beret-ear-wiggle-avatar.gif" alt="酒红贝雷帽马来貘头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Charming centered illustrated avatar portrait of a cute black-and-white Malayan tapir wearing a soft burgundy wool beret against a pale cream-blue studio backdrop. Its flexible little snout gives a playful wiggle and both rounded ears twitch happily before relaxing back to neutral. Warm flat-gouache illustration style, fixed camera, no cuts, no zoom, no text.
```

`avatar` `tapir` `beret` `ear wiggle` `illustration`

### 2. 姜黄围巾鸭嘴兽头像

<img src="gifs/platypus-knit-scarf-blink-avatar.gif" alt="姜黄围巾鸭嘴兽头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Cozy centered illustrated avatar portrait of a friendly brown platypus wearing a mustard-yellow ribbed knit scarf and tiny round wire glasses, centered inside a wide soft sage-green background. It blinks slowly twice and tilts its head slightly to one side with a gentle smile, then returns to center. Clean storybook gouache texture, fixed camera, no cuts, no zoom, no text.
```

`avatar` `platypus` `scarf` `glasses` `cute`

### 3. 戴贝雷帽龙猫抖耳头像

<img src="gifs/chinchilla-knit-beret-ear-wiggle-avatar.gif" alt="戴贝雷帽龙猫抖耳头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Cute animated avatar portrait framed neatly inside a soft lavender circular badge on a clean solid cream background: a fluffy silver-gray chinchilla wearing a cozy terracotta knit beret and round brass glasses wiggles both round ears playfully twice and gives a warm friendly blink. Fixed camera, no cuts, no zoom, no text.
```

`chinchilla` `beret` `avatar` `cute` `animal`

### 4. 耳罩雪貂动态头像

<img src="gifs/ferret-earmuffs-nose-twitch-avatar.gif" alt="耳罩雪貂动态头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A round avatar portrait of a fluffy white ferret wearing burgundy plush earmuffs, facing forward against a plain soft slate-blue background; it tilts its head slightly, twitches its pink nose twice, and gives a cheerful blink, clean flat illustration, fixed camera, no cuts, no zoom.
```

`ferret` `avatar` `earmuffs` `blink` `cute`

### 5. 围巾羊驼头像

<img src="gifs/alpaca-scarf-chew-blink-avatar.gif" alt="围巾羊驼头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A round avatar portrait of a fluffy cream alpaca wearing a striped red scarf, facing the viewer, it chews slowly, blinks once and wiggles its ears, soft flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`alpaca` `avatar` `blink` `cute`

### 6. 毛球帽海鹦头像

<img src="gifs/puffin-bobble-hat-blink-avatar.gif" alt="毛球帽海鹦头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A round avatar portrait of a cheerful puffin wearing a teal knitted bobble hat facing the viewer, it blinks twice and tilts its head so the pom-pom swings, soft flat illustration, centered on a plain peach background, fixed camera, no cuts, no zoom.
```

`puffin` `avatar` `blink` `cute`

### 7. 小熊猫歪头眨眼头像

<img src="gifs/red-panda-blink-head-tilt-avatar.gif" alt="小熊猫歪头眨眼头像" width="360">

<sub>40 帧 · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A round avatar portrait of a fluffy red panda facing the viewer, it blinks slowly and tilts its head gently from side to side with ears twitching, soft pastel flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`red panda` `avatar` `blink` `cute`

### 8. 围巾雪鸮头像

<img src="gifs/snowy-owl-scarf-head-turn-avatar.gif" alt="围巾雪鸮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A round avatar-style portrait of a fluffy snowy owl wearing a mustard yellow knitted scarf, centered on a soft teal background, it slowly tilts its head to one side, blinks its big amber eyes, then tilts back upright while a few snowflakes drift past. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`owl` `avatar` `scarf` `winter` `blink`

### 9. 戴毛球帽的北极兔

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="戴毛球帽的北极兔" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 10. 戴护耳帽的猞猁头像

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="戴护耳帽的猞猁头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 11. 围巾刺猬喝热饮头像

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="围巾刺猬喝热饮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 12. 耳廓狐耳罩眨眼头像

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="耳廓狐耳罩眨眼头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

**[查看本分类全部 31 条 →](categories/avatars_zh.md)**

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
