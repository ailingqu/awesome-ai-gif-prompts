# Awesome AI GIF Prompts · 889+ 个案例

[English](README.md) · **简体中文**

![prompts](https://img.shields.io/badge/prompts-889-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--28-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

精选 **AI 直出 GIF 动图** 提示词合集：表情包、反应图、快闪、品牌动效、氛围循环、像素风。自有示例都是用所列提示词原样生成的，未做任何后期修改；社区精选标注了来源并署名作者。

> 🔄 **每日更新**：几乎每天新增 10 条我们实测的提示词，外加最多 10 条标注来源的 X 与网络社区精选，最近更新：**2026-12-28**。点 ⭐ Star 或 👀 Watch 第一时间看到新案例。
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
- [表情包与贴纸](#表情包与贴纸) · 284 条提示词
- [快闪与品牌动效](#快闪与品牌动效) · 106 条提示词
- [氛围循环动画](#氛围循环动画) · 196 条提示词
- [像素风与界面动效](#像素风与界面动效) · 122 条提示词
- [科普讲解动图](#科普讲解动图) · 35 条提示词
- [节日与祝福](#节日与祝福) · 35 条提示词
- [电商与产品展示](#电商与产品展示) · 39 条提示词
- [美食饮品](#美食饮品) · 40 条提示词
- [动态头像](#动态头像) · 32 条提示词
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

这里展示本分类最新的 12 条（共 284 条）。[查看全部 284 条 →](categories/stickers_zh.md)

### 1. 星星蝴蝶结小团子挥手

<img src="gifs/star-bow-fluffy-wave.gif" alt="星星蝴蝶结小团子挥手" width="360">

<sub>12 帧 · 309×414 · 1.7s · GPT Image 2.6</sub>

📌 **来源：** [Mezi. on note](https://note.com/mezi_creator/n/n4cfe6b87bd3b)

**提示词**

```text
【丸い耳と大きな瞳が特徴】の【ふわふわした小さな動物キャラクター】が、【可愛く手を振る】GIFアニメーションを作ってください。
キャラクターの顔・色・体型・デザインは、すべてのコマで統一してください。
指定した動作や表情がわかりやすく伝わるようにしてください。
背景はシンプルにして、短い動きが自然につながるループGIFにしてください。
手足や顔が不自然に変形しないように注意してください。
```

`fluffy` `wave` `bow` `star`

### 2. 系领带的仙人掌开会点头

<img src="gifs/office-cactus-tie-nod.gif" alt="系领带的仙人掌开会点头" width="360">

<sub>8 帧 · 439×438 · 2.0s · GPT Image 2.6</sub>

📌 **来源：** [StudyAI on Habr](https://habr.com/ru/companies/study_ai/articles/1106702/)

**提示词**

```text
Создай зацикленный GIF: маленький круглый кактус в терракотовом горшке. 
На передней стенке горшка закреплён узкий синий галстук, будто растение собралось на деловую встречу. 
Надписей нет. Минималистичная реалистичная предметная сцена на светлом столе, мягкий дневной свет. 
Единственное движение: верхушка кактуса очень немного склоняется вперёд и возвращается, как усталый кивок. 
Горшок, галстук и основание растения неподвижны, колючки не исчезают и не удлиняются. 
Без лица и человеческих конечностей. Камера зафиксирована. 
Короткий плавный цикл около двух секунд, без рывка и задержки на стыке. 
Выдай анимированный GIF.
```

`cactus` `tie` `meeting` `nod`

### 3. 小纸箱里的胖猫动了动耳朵

<img src="gifs/snug-box-ear-twitch.gif" alt="小纸箱里的胖猫动了动耳朵" width="360">

<sub>8 帧 · 439×440 · 2.0s · GPT Image 2.6</sub>

📌 **来源：** [StudyAI on Habr](https://habr.com/ru/companies/study_ai/articles/1106702/)

**提示词**

```text
Создай зацикленный GIF: очень упитанный полосатый кот с абсолютно серьёзной мордой сидит в явно маленькой картонной коробке. 
Бока нависают над краями, но кот выглядит довольным своим выбором. Реалистичная шерсть, простой светлый фон, мягкий дневной свет, квадратная композиция. 
Всё неподвижно, кроме одного уха: оно слегка отклоняется назад и возвращается в исходное положение. Один небольшой жест за цикл около двух секунд. 
Коробка не деформируется, кот не меняет позу и размер, камера неподвижна. 
Переход к следующему повтору без скачка. Верни анимированный файл GIF, без текста.
```

`tabby` `box` `ear` `twitch`

### 4. 橘猫戴上墨镜进入周五模式

<img src="gifs/friday-mode-office-shades.gif" alt="橘猫戴上墨镜进入周五模式" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [RouteMux on RouteMux Docs](https://routemux.com/docs/images/gpt-image-2-6)

**提示词**

```text
Create a square looping reaction GIF meme. An original chubby orange office cat in a
tiny loose blue necktie sits at a desk. The cat lowers black sunglasses over its
eyes, makes a tiny satisfied head nod, then lifts the glasses and returns to its
initial pose. Bold sticker-like 2D illustration with thick clean outlines, warm
peach background, centered composition, fixed camera. The large dark caption FRIDAY
MODE is fixed across the top, exactly those words, crisp and motionless in every
frame. Only the glasses, one paw and head move. Seamless loop. No other text, logos
or watermarks.
```

`office` `friday` `sunglasses` `tabby`

### 5. 企鹅程序员又发现一只虫

<img src="gifs/penguin-one-more-bug.gif" alt="企鹅程序员又发现一只虫" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [RouteMux on RouteMux Docs](https://routemux.com/docs/images/gpt-image-2-6)

**提示词**

```text
Create a square looping reaction GIF meme. An original small round penguin wearing
round glasses sits at a laptop, looking pleased. One tiny lime-green cartoon bug
pops up beside the laptop; the penguin slowly side-eyes it, then the bug ducks away
and the penguin returns to the initial pose. Clean bold 2D comic illustration, navy
outlines, pale blue background, centered composition, fixed camera. Across the top,
large dark lettering reads exactly ONE MORE BUG and remains completely still and
readable in every frame. One character, one small bug, subtle motion, seamless loop.
No other text, logos or watermarks.
```

`penguin` `laptop` `bug` `coding`

### 6. 咖啡机器人缓缓开机

<img src="gifs/coffee-robot-loading.gif" alt="咖啡机器人缓缓开机" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [RouteMux on RouteMux Docs](https://routemux.com/docs/images/gpt-image-2-6)

**提示词**

```text
Create a looping reaction GIF meme. A sleepy round purple robot holding a
coffee mug slowly opens its eyes, lifts the mug a little, and returns to the
starting pose. Minimal flat illustration on a pale lavender background,
fixed camera. The caption LOADING stays completely still and readable
throughout. Smooth seamless loop, consistent character.
```

`robot` `coffee` `loading` `wakeup`

### 7. 小狐狸举爪庆祝上线

<img src="gifs/fox-laptop-ship-it.gif" alt="小狐狸举爪庆祝上线" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [RouteMux on RouteMux Docs](https://routemux.com/docs/images/gpt-image-2-6)

**提示词**

```text
Create a looping reaction GIF meme. A cheerful small orange fox at a laptop
raises both paws in a tiny celebration, blinks, then returns to its starting
pose. Clean flat illustration, cream background, fixed camera. The bold dark
caption SHIP IT stays completely still and readable throughout. Seamless
loop, consistent character.
```

`fox` `code` `laptop` `celebration`

### 8. 蓝绿色马克杯里捉迷藏的小狐狸

<img src="gifs/fox-peekaboo-teal-mug.gif" alt="蓝绿色马克杯里捉迷藏的小狐狸" width="360">

<sub>7 帧 · 480×480 · 1.1s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [nanoodle on nanoodle](https://nanoodle.com/guide/examples/one-prompt-looping-gif)

**提示词**

```text
Seven-frame looping sticker of one orange foxwith pointed ears playing peekaboo in a teal mug. The large plain ceramic mug fills the lower half, fixed in exactly the same spot and size in every frame. 1. Mug alone, fox fully hidden inside. 2. Just ear tips. 3. Eyes peeking over the rim. 4. Full happy face and paws high above the rim. 5. Eyes at rim again. 6. Ear tips only. 7. Empty mug looks exactly like frame one. Fixed camera. Bold ink outlines, flat colors, pale cream background. No text, numbers or decorations.
```

`fox` `peekaboo` `mug` `sticker`

### 9. 橘猫把饼干推下桌

<img src="gifs/orange-tabby-cookie-nudge.gif" alt="橘猫把饼干推下桌" width="360">

<sub>12 帧 · 358×358 · 3.0s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [rachel on PhotoGrid](https://www.photogrid.app/blog/gpt-image-2-6/)

**提示词**

```text
Create a funny, seamless looping GIF of a fluffy, round-faced orange tabby cat sitting at a pale wooden kitchen table.

A small cookie rests near the table’s edge. The cat slowly reaches out with one paw and gently pushes the cookie until it falls.

The cat suddenly freezes, opens its eyes wide, and looks straight at the camera with an innocent expression.

Use soft morning light, realistic fur texture, and a cozy pastel kitchen background.

Keep the cat’s face and body consistent. Use a fixed camera, smooth paw movement, and a natural looping transition. Export as a GIF.
```

`tabby` `cookie` `mischief`

### 10. 小黄球眨眼点赞

<img src="gifs/lemon-yellow-wink-ok.gif" alt="小黄球眨眼点赞" width="360">

<sub>12 帧 · 357×356 · 1.9s · GPT Image 2.6</sub>

📌 **来源：** [AI-Bridge Lab on note](https://note.com/doerstokyo_kb/n/nd71142ba2b9b)

**提示词**

```text
丸い体の黄色いキャラクターが、親指を立てて「OK!」と笑うループGIFを作ってください。背景は白一色にして、キャラクターだけを動かしてください。1コマ目だけでも「OK」の意味が伝わる絵にしてください。
```

`wink` `ok` `thumbs-up` `mascot`

### 11. 泰迪熊低头致歉

<img src="gifs/plush-bear-apology-nod.gif" alt="泰迪熊低头致歉" width="360">

<sub>6 帧 · 480×480 · 1.2s · GPT Image 2.6 Flare</sub>

📌 **来源：** [さくら on AimanaVo](https://aimanavo.com/c/sakuchan/a/bQHKXODwps0zXg)

**提示词**

```text
やさしいパステルピンクの無地の背景の中央に、茶色いくまのぬいぐるみが正面を向いて座っている、ループするGIF用の画像を作ってください。
動くのはくまの頭だけで、ぺこりとおじぎをして「ごめんね」と謝る動きにします。体と手足と背景は止めたままです。
前半で頭をゆっくり下げ、後半で同じ速さで元の位置に戻ります。いちばん深く下がっているのは真ん中のコマです。
最後のコマは最初のコマと同じ形にして、切れ目なくループさせます。
文字は入れず、実在のキャラクターには似せません。
```

`teddy` `apology` `bow` `plush`

### 12. 粉发玩偶挥舞双荧光棒

<img src="gifs/plush-fan-twin-glow-sticks.gif" alt="粉发玩偶挥舞双荧光棒" width="360">

<sub>6 帧 · 480×480 · 0.9s · GPT Image 2.6 Flare</sub>

📌 **来源：** [さくら on AimanaVo](https://aimanavo.com/c/sakuchan/a/bQHKXODwps0zXg)

**提示词**

```text
ピンクの髪のデフォルメした女の子のぬいぐるみが、両手に持った水色のペンライトを左右に振るループGIF。背景はうすい紫のグラデーション。動くのは腕とペンライトだけ。最後のコマは最初と同じ。実在の人物には似せない。文字は入れない。
```

`plush` `glowsticks` `cheer`

**[查看本分类全部 284 条 →](categories/stickers_zh.md)**

## 快闪与品牌动效

这里展示本分类最新的 12 条（共 106 条）。[查看全部 106 条 →](categories/flash_zh.md)

### 1. ViNano 灯牌跑马灯

<img src="gifs/vinano-marquee-chase.gif" alt="ViNano 灯牌跑马灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
A horizontal red theater marquee hangs in the middle of a midnight blue wall. The only text is "ViNano" in large, crisp ivory letters. A ripple of light travels around the border of round golden bulbs while the letters remain fixed. Straight-on graphic poster composition, entire sign visible. Fixed camera, no cuts, no zoom.
```

`vinano` `theater` `marquee` `bulbs`

### 2. ViNano 场记板合拍

<img src="gifs/vinano-clapperboard-snap.gif" alt="ViNano 场记板合拍" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-27</sub>

**提示词**

```text
A matte black film clapperboard stands centered against a solid butter-yellow studio background. The only lettering is "ViNano" in large clear white type on the stationary board. The raised striped top bar snaps shut once, sending two small white impact lines out from the right corner. Bold graphic poster style. Fixed camera, no cuts, no zoom.
```

`vinano` `cinema` `clapperboard` `snap`

### 3. 彩绘玻璃微光 ViNano

<img src="gifs/vinano-stained-glass-glow-reveal.gif" alt="彩绘玻璃微光 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Ornate geometric stained-glass panel made of cobalt blue, emerald green, and warm amber glass tiles set in a dark wooden frame filling a wide shot. A warm golden backlight sweeps smoothly across the panel from left to right, illuminating crisp bold cream lettering reading "ViNano" in the central medallion before softly dimming back. Fixed front camera, no cuts, no zoom.
```

`brand` `vinano` `stained glass` `reveal` `glow`

### 4. 孔版印刷唱片绿叶节拍器拼贴

<img src="gifs/sound-garden-risograph-collage.gif" alt="孔版印刷唱片绿叶节拍器拼贴" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sound-garden-risograph/README.md)

**提示词**

```text
A screen-printed collage of a lime record, a cobalt ficus leaf and a vermilion metronome, arranged like an art-school editorial on ivory stock. Small blocks slide outward in sequence to reveal the objects, then glide back together. Sharp risograph registration, playful layering, fixed page boundaries, no readable type, looping GIF.
```

`risograph` `collage` `editorial` `flash` `loop`

### 5. 微距柑橘果肉快闪剪辑

<img src="gifs/citrus-macro-editorial-cuts.gif" alt="微距柑橘果肉快闪剪辑" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-citrus-macro-rhythm/README.md)

**提示词**

```text
An editorial rapid-cut GIF of blood-orange pulp, grapefruit membranes and yuzu peel at extreme macro scale. Match each cut along the same diagonal ridge, alternating ruby, blush and ochre in a fixed graphic rhythm. Sharp analog flash and fine film grain. Match the final red frame to the opening; no type.
```

`citrus` `macro` `flash cut` `editorial` `food`

### 6. 火漆印章压出 ViNano 徽章

<img src="gifs/vinano-wax-seal-stamp-reveal.gif" alt="火漆印章压出 ViNano 徽章" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Clean studio macro motion graphic on warm cream cotton paper: a glossy crimson round wax seal sits centered with crisp gold embossed lettering "ViNano" in the middle; a soft diagonal beam of warm golden light sweeps smoothly across the glossy wax surface and makes the embossed letters gleam softly before fading back to start. Fixed overhead camera, no cuts, no zoom.
```

`vinano` `wax seal` `brand` `reveal` `flash`

### 7. 雪花球微光显现 ViNano

<img src="gifs/vinano-snowglobe-shimmer-reveal.gif" alt="雪花球微光显现 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A clear glass snow globe resting on a polished walnut base against a dark cozy backdrop; swirling white snowflakes part gently inside the dome to reveal the clean warm-gold 3D word "ViNano" floating centered inside, soft bokeh lights behind, fixed camera, no cuts, no zoom.
```

`vinano` `snow globe` `text reveal` `winter` `brand`

### 8. 可可奶泡 ViNano

<img src="gifs/vinano-cocoa-foam-letters.gif" alt="可可奶泡 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Top-down view of a mug of hot cocoa, marshmallows drift aside and the word "ViNano" gently forms in white foam on the surface while steam rises, warm cafe light, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `cocoa` `winter`

### 9. ViNano 擦霜显字

<img src="gifs/vinano-frost-wipe-window-reveal.gif" alt="ViNano 擦霜显字" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A frosted window glass fills the frame, a mittened hand wipes across it once, revealing the word "ViNano" glowing in warm golden light behind the glass, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `frost` `winter`

### 10. 扫雪露出 ViNano

<img src="gifs/vinano-snow-brush-reveal.gif" alt="扫雪露出 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A top-down view of a smooth layer of fresh white snow covering a dark wooden board, a gloved hand sweeps across from left to right and brushes the snow away, revealing the word "ViNano" carved in clean bold letters underneath. Crisp winter daylight, fixed camera, no cuts, no zoom.
```

`brand` `logo reveal` `snow` `text` `winter`

### 11. ViNano 霓虹招牌亮起

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano 霓虹招牌亮起" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 12. 纸张折叠揭示 ViNano

<img src="gifs/vinano-paper-fold-reveal.gif" alt="纸张折叠揭示 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

**[查看本分类全部 106 条 →](categories/flash_zh.md)**

## 氛围循环动画

这里展示本分类最新的 12 条（共 196 条）。[查看全部 196 条 →](categories/loops_zh.md)

### 1. 花园里笑着蹦跳的小猫

<img src="gifs/laughing-kitten-garden-hop.gif" alt="花园里笑着蹦跳的小猫" width="360">

<sub>9 帧 · 414×406 · 1.1s · GPT Image 2.6</sub>

📌 **来源：** [Raika & Rei｜AIと仲良くなるための等身大ログ on note](https://note.com/raikaandrei/n/n925bba75d590)

**提示词**

```text
猫が笑いながら飛び跳ねる、ループするGIFを作って
```

`kitten` `jump` `garden` `laughter`

### 2. 蜂鸟悬停采蜜

<img src="gifs/hummingbird-sage-hover.gif" alt="蜂鸟悬停采蜜" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
A jewel-green hummingbird hovers in profile just left of a single scarlet sage blossom against a smooth dark olive background. Its wings beat in translucent arcs as it leans forward to sip nectar, then draws back. Slow-motion wildlife photography, full bird visible with room for its wings. Fixed camera, no cuts, no zoom.
```

`hummingbird` `flower` `wildlife` `hover`

### 3. 暮风吹起晾衣绳上的床单

<img src="gifs/sundown-linen-breeze.gif" alt="暮风吹起晾衣绳上的床单" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
A square saffron bedsheet hangs by two wooden pegs from a horizontal clothesline against a pale lavender evening sky. A breeze lifts the loose lower hem in a slow rolling wave and lets it fall. Wide side view, both pegs steady, fine paper grain and long violet shadows in a gouache painting. Fixed camera, no cuts, no zoom.
```

`laundry` `cloth` `breeze` `gouache`

### 4. 冬港钟形浮标

<img src="gifs/harbor-bell-buoy-rock.gif" alt="冬港钟形浮标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-27</sub>

**提示词**

```text
A solitary red bell buoy sits in the middle of a slate-blue winter harbor. A low swell tips the buoy to one side, and the little brass bell inside its open frame swings the opposite way. Distant snow-covered breakwater held still. Wide gouache seascape with crisp red reflections. Fixed camera, no cuts, no zoom.
```

`winter` `harbor` `buoy` `gouache`

### 5. 带环行星上的红色陨坑

<img src="gifs/ringed-planet-red-crater.gif" alt="带环行星上的红色陨坑" width="360">

<sub>16 帧 · 480×480 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [Image-2 Team on Image-2](https://image-2.net/blog/gpt-image-2-6-gif-animation-tutorial/)

**提示词**

```text
Looping GIF animation of a small cartoon planet with a tilted ring, rotating in place on a deep navy starry background.
Flat illustration. A large red crater-spot on the planet's surface clearly travels from the left edge of the planet to the right edge across the frames, so the rotation is easy to see.
The planet and ring stay centered and the same size.
The last frame matches the first frame so the loop is seamless. No text.
```

`planet` `ring` `space` `illustration`

### 6. 熊猫趴上原木台

<img src="gifs/panda-rests-on-logs.gif" alt="熊猫趴上原木台" width="360">

<sub>54 帧 · 480×270 · 5.4s · Open-Sora 2.0</sub>

📌 **来源：** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**提示词**

```text
A panda bear with distinct black patches climbs and rests on a wooden log platform amid lush, natural foliage.
```

`panda` `logs` `forest` `rest`

### 7. 林间蘑菇舞会

<img src="gifs/forest-mushroom-disco.gif" alt="林间蘑菇舞会" width="360">

<sub>65 帧 · 288×512 · 5.4s · Open-Sora 2.0</sub>

📌 **来源：** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**提示词**

```text
A group of anthropomorphic mushrooms having a disco party in the middle of a dark enchanted forest, with glowing neon lights and exaggerated dance moves, their smooth textures and reflective surfaces emphasizing a comical 3D look.
```

`forest` `mushrooms` `disco` `glow`

### 8. 雾街上的栗色奔马

<img src="gifs/chestnut-horse-misty-street.gif" alt="雾街上的栗色奔马" width="360">

<sub>8 帧 · 480×480 · 2.7s · Text2Video-Zero</sub>

📌 **来源：** [Picsart AI Research on GitHub](https://github.com/Picsart-AI-Research/Text2Video-Zero#text-to-video-1)

**提示词**

```text
A horse galloping on a street
```

`horse` `gallop` `street` `mist`

### 9. 仰望向日葵花田

<img src="gifs/sunflower-field-low-angle.gif" alt="仰望向日葵花田" width="360">

<sub>16 帧 · 480×480 · 2.0s · Open-Sora 1.0</sub>

📌 **来源：** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**提示词**

```text
The vibrant beauty of a sunflower field. The sunflowers, with their bright yellow petals and dark brown centers, are in full bloom, creating a stunning contrast against the green leaves and stems. The sunflowers are arranged in neat rows, creating a sense of order and symmetry. The sun is shining brightly, casting a warm glow on the flowers and highlighting their intricate details. The video is shot from a low angle, looking up at the sunflowers, which adds a sense of grandeur and awe to the scene. The sunflowers are the main focus of the video, with no other objects or people present. The video is a celebration of nature's beauty and the simple joy of a sunny day in the countryside.
```

`sunflowers` `field` `sunshine` `summer`

### 10. 海崖下涌起的白浪

<img src="gifs/surf-below-coastal-cliffs.gif" alt="海崖下涌起的白浪" width="360">

<sub>16 帧 · 480×480 · 2.0s · Open-Sora 1.0</sub>

📌 **来源：** [HPC-AI Tech on GitHub](https://github.com/hpcaitech/Open-Sora#-latest-demo)

**提示词**

```text
A soaring drone footage captures the majestic beauty of a coastal cliff, its red and yellow stratified rock faces rich in color and against the vibrant turquoise of the sea. Seabirds can be seen taking flight around the cliff's precipices. As the drone slowly moves from different angles, the changing sunlight casts shifting shadows that highlight the rugged textures of the cliff and the surrounding calm sea. The water gently laps at the rock base and the greenery that clings to the top of the cliff, and the scene gives a sense of peaceful isolation at the fringes of the ocean. The video captures the essence of pristine natural beauty untouched by human structures.
```

`coast` `cliffs` `waves` `aerial`

### 11. 铸造车间浇注铁水与飞溅火花

<img src="gifs/foundry-molten-iron-pour.gif" alt="铸造车间浇注铁水与飞溅火花" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**提示词**

```text
A dark iron foundry: a heavy steel ladle tips and a glowing stream of molten metal pours into a sand mould below, a continuous fountain of bright orange sparks spitting off the falling stream and skittering across the cast-iron floor, heat haze rippling above the metal, deep shadows on the sooty brick walls behind. The pour runs steadily and the shower of sparks keeps cascading, so the last frame flows back into the first for a seamless loop. Gritty industrial realism, hard rim light from the molten glow. No people, no text, no logos, no brand marks, no readable signage.
```

`foundry` `molten metal` `sparks` `industrial`

### 12. 纸雕北极兔抬头看极光

<img src="gifs/arctic-hare-aurora-diorama.gif" alt="纸雕北极兔抬头看极光" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Raphael on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-hare-under-aurora/README.md)

**提示词**

```text
A white arctic hare beside frosted spruce seedlings turns its head upward while a ribbon of green aurora passes behind it. Its ears pick up, relax, then sink back to the first pose as slow snowflakes drift. Tactile paper-layer diorama, purple night, stationary scene, no words, ambient repeat.
```

`hare` `aurora` `snow` `paper art`

**[查看本分类全部 196 条 →](categories/loops_zh.md)**

## 像素风与界面动效

这里展示本分类最新的 12 条（共 122 条）。[查看全部 122 条 →](categories/pixel-ui_zh.md)

### 1. 像素夜归单轨列车

<img src="gifs/pixel-midnight-monorail.gif" alt="像素夜归单轨列车" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
A short silver monorail with glowing amber windows glides from left to right along an elevated rail across a snowy midnight town. Its warm reflection travels across the canal below. Flat side view, chunky 16-bit pixels, dark indigo rooftops and a small crescent moon, broad panorama. Fixed camera, no cuts, no zoom.
```

`monorail` `pixel` `night` `canal`

### 2. 像素花园里的草莓帽跳跃

<img src="gifs/pixel-strawberry-hat-hop.gif" alt="像素花园里的草莓帽跳跃" width="360">

<sub>12 帧 · 358×358 · 2.0s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [rachel on PhotoGrid](https://www.photogrid.app/blog/gpt-image-2-6/)

**提示词**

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

### 3. 像素滚球入环

<img src="gifs/pixel-arcade-skeeball.gif" alt="像素滚球入环" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-27</sub>

**提示词**

```text
A straight-on 16-bit arcade ball ramp fills a dark violet cabinet. One lime ball rolls up the center lane, hops off the lip and drops neatly through the small top ring. The rim flashes yellow on contact. Symmetrical stepped scoring rings, chunky pixels, no lettering or scores. Fixed camera, no cuts, no zoom.
```

`pixel` `arcade` `ball` `ramp`

### 4. 像素留声机音符图标

<img src="gifs/pixel-gramophone-notes-icon.gif" alt="像素留声机音符图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Crisp 16-bit retro pixel art vintage wooden gramophone with a curved brass horn centered on a solid deep indigo background. The black vinyl disc spins gently while two bright golden pixel eighth-notes drift upward out of the brass horn and fade out cleanly. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `gramophone` `music` `ui` `icon`

### 5. 像素橡果盔蘑菇守卫释放孢子

<img src="gifs/pixel-acorn-mushroom-guardian.gif" alt="像素橡果盔蘑菇守卫释放孢子" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-mushroom-guardian/README.md)

**提示词**

```text
A side-on pixel sprite of a squat mushroom guardian wearing an acorn-shell helmet, on a solid midnight field. It crouches, springs upward, releases a ring of three amber spore pixels and lands in its starting stance. Limited jade and gold palette, consistent scale, crisp edges, no game interface, square loop.
```

`pixel art` `sprite` `mushroom` `game` `loop`

### 6. 像素单车信使蹬车循环

<img src="gifs/pixel-bicycle-courier-cycle.gif" alt="像素单车信使蹬车循环" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-courier-cycle/README.md)

**提示词**

```text
A side-view pixel sprite of a teal-clad courier on a small orange bicycle, pedaling in place with a satchel bouncing behind the shoulder. Show a clean leg and wheel cycle on a single solid dark-plum field. Retro handheld game palette, crisp pixels, a fixed center point, no platform, UI or type; loop.
```

`pixel art` `sprite` `bicycle` `courier` `loop`

### 7. 像素软盘保存进度图标

<img src="gifs/pixel-floppy-disk-save-icon.gif" alt="像素软盘保存进度图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Crisp 16-bit pixel art UI icon centered on a solid dark-navy background: a retro teal floppy disk whose silver metal shutter slides open cleanly to the right, a small bright green pixel checkmark flashes above the disk, and the shutter glides smoothly back closed. Fixed camera, no cuts, no zoom, no text.
```

`pixel art` `floppy disk` `save` `ui` `icon`

### 8. 16 位像素星光菱晶护盾特效

<img src="gifs/starlight-crystal-shield-sprite.gif" alt="16 位像素星光菱晶护盾特效" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-starlight-shield-loop/README.md)

**提示词**

```text
A small cyan diamond crystal hovers at the center of a dark plum field. Four pixel sparks draw an octagonal ring of starlight around it, flash once, then retract into the diamond. Keep the center locked, sharp 16-bit sprite effect, high-contrast silhouette, seamless looping GIF, no text.
```

`pixel art` `crystal` `shield` `vfx` `sprite`

### 9. 勾选按钮按压撒彩纸微交互

<img src="gifs/confetti-checkmark-button-ui.gif" alt="勾选按钮按压撒彩纸微交互" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-confetti-stamp-feedback/README.md)

**提示词**

```text
A round apricot button with a simple cream checkmark presses inward, rebounds, and sends five flat confetti diamonds outward before they fade. Keep the icon centered and readable, photographed as nothing: this is a flat two-dimensional microinteraction on pale lavender, with no labels. Return to the unpressed button in a loop.
```

`ui` `microinteraction` `button` `checkmark` `confetti`

### 10. 16 位像素赛车起跑红绿灯

<img src="gifs/arcade-start-light-racers.gif" alt="16 位像素赛车起跑红绿灯" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-arcade-start-light/README.md)

**提示词**

```text
A low-resolution arcade starting-light animation: three bright red bulbs above a navy track turn off in order, one lime bulb lights, and two little racers launch from either side. A brisk scan-line wipe resets the scene on the last beat. Original 16-bit pixel art, no lettering, no borrowed game UI.
```

`pixel art` `arcade` `racing` `countdown` `16-bit`

### 11. 像素雷达扫描 UI 图标

<img src="gifs/pixel-radar-sweep-blip-icon.gif" alt="像素雷达扫描 UI 图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Retro 16-bit pixel art UI icon of a round dark-green radar screen centered on a deep navy background; a bright neon-green sweep line rotates steadily clockwise over the grid, lighting up two tiny glowing target blips that softly fade, crisp square pixels, no text, fixed camera, no cuts, no zoom.
```

`pixel art` `radar` `ui` `icon` `retro`

### 12. 像素黄昏温室旋转洒水器

<img src="gifs/pixel-greenhouse-sprinkler.gif" alt="像素黄昏温室旋转洒水器" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-greenhouse-sprinkler/README.md)

**提示词**

```text
A cozy pixel-art greenhouse at dusk: mint roof panes, terra-cotta pots and a tiny sprinkler rotating above a shelf of seedlings. The sprinkler sprays a few bright pixels in two directions and returns to its first angle. Stable scene, limited 16-bit palette, crisp square pixels, no text, seamless loop.
```

`pixel art` `greenhouse` `sprinkler` `16-bit` `loop`

**[查看本分类全部 122 条 →](categories/pixel-ui_zh.md)**

## 科普讲解动图

这里展示本分类最新的 12 条（共 35 条）。[查看全部 35 条 →](categories/explainers_zh.md)

### 1. 手机扫码三步图

<img src="gifs/phone-qr-scan-steps.gif" alt="手机扫码三步图" width="360">

<sub>3 帧 · 480×482 · 2.7s · GPT Image 2.6</sub>

📌 **来源：** [AI-Bridge Lab on note](https://note.com/doerstokyo_kb/n/nd71142ba2b9b)

**提示词**

```text
スマートフォンでQRコードを読み取る手順を、3コマのループGIFにしてください。1コマ目はカメラアプリを開く場面、2コマ目はQRコードにカメラを向ける場面、3コマ目は画面にリンクが表示される場面です。シンプルなフラットイラストにして、各コマの左上に「1」「2」「3」の番号を入れてください。
```

`phone` `qr` `tutorial` `diagram`

### 2. 报销单流转四步图

<img src="gifs/expense-claim-paper-trail.gif" alt="报销单流转四步图" width="360">

<sub>9 帧 · 480×158 · 2.5s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [WEEL（ウィール）メディア編集部 on WEEL](https://weel.co.jp/media/innovator/chatgpt-gif/)

**提示词**

```text
新人研修で使う、経費精算の流れを説明する動く図解GIFを作ってください。「申請」→「上長承認」→「経理確認」→「振込」の4ステップを左から右に並べ、矢印に沿って書類のアイコンが順番に進んでいくアニメーションにしてください。各ステップの文字は日本語で正確に表示し、背景は白のフラットデザインにしてください。
```

`expenses` `document` `workflow` `japanese`

### 3. 定滑轮提重物原理图解

<img src="gifs/fixed-pulley-weight-lift-explainer.gif" alt="定滑轮提重物原理图解" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Clean flat-vector science diagram on a warm off-white paper background showing a brass fixed pulley wheel mounted at the top with a charcoal rope looped over it. As the right side of the rope pulls smoothly downward, the pulley wheel rotates and lifts a coral-red square block straight up on the left, then smoothly lowers it back to the starting height. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `pulley` `diagram` `explainer` `mechanics`

### 4. 牛顿摆动量传递科普图解

<img src="gifs/newton-cradle-momentum-explainer.gif" alt="牛顿摆动量传递科普图解" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Clean flat-vector physics diagram on a solid off-white background: a sleek dark-slate frame holds five identical metallic silver steel spheres hanging in a neat centered row; the leftmost sphere swings down to tap the stationary middle spheres, instantly sending the rightmost sphere swinging outward to the same height and swinging back in steady rhythmic symmetry. Fixed front camera, no cuts, no zoom, no text labels.
```

`physics` `newton cradle` `momentum` `explainer` `diagram`

### 5. 音叉振动与声波扩散

<img src="gifs/tuning-fork-sound-wave-explainer.gif" alt="音叉振动与声波扩散" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Clean flat vector science diagram on a soft off-white background showing a silver tuning fork centered horizontally; its prongs vibrate rapidly while neat blue-gray concentric compression wave rings ripple outward to both sides, no text labels, fixed camera, no cuts, no zoom.
```

`sound waves` `physics` `explainer` `diagram` `vector`

### 6. 月球引力与潮汐

<img src="gifs/moon-tides-pull-explainer.gif" alt="月球引力与潮汐" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Simple flat science diagram, the Moon slowly circles a blue Earth and a light blue ocean bulge stretches toward the Moon and follows it around, small arrows show the pull, clean white background, fixed camera, no cuts, no zoom.
```

`tides` `moon` `science` `diagram`

### 7. 温室效应示意

<img src="gifs/greenhouse-effect-heat-trap-explainer.gif" alt="温室效应示意" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
A clean flat science diagram of the Earth's surface under a thin atmosphere layer, yellow sunlight arrows pass down through it, red heat arrows rise from the ground and some bounce back down off the layer while the ground glows warmer, no text, fixed camera, no cuts, no zoom.
```

`science` `climate` `diagram` `explainer`

### 8. 地球昼夜交替科普

<img src="gifs/earth-day-night-terminator-explainer.gif" alt="地球昼夜交替科普" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A clean flat educational animation of the Earth rotating slowly in space with the sunlit half bright and the night half dark, a small pin marker on the surface moving from day into night, simple labels "Day" and "Night", fixed camera, no cuts, no zoom.
```

`earth` `rotation` `day night` `science`

### 9. 火山剖面：岩浆上升

<img src="gifs/volcano-magma-chamber-explainer.gif" alt="火山剖面：岩浆上升" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A clean flat cutaway diagram of a volcano on a light background: an orange magma chamber deep underground glows and pulses, magma rises steadily up the central vent, and small puffs of grey ash drift out of the crater at the top. Simple educational infographic style with no text labels, fixed camera, no cuts, no zoom.
```

> 💡 **技巧：** 图解类写明“不要文字标注”，可以避免视频模型生成乱码文字。

`volcano` `diagram` `science` `cutaway` `education`

### 10. 锅中水的热对流

<img src="gifs/heat-convection-pot-explainer.gif" alt="锅中水的热对流" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 11. 柠檬电池点亮小灯

<img src="gifs/lemon-battery-led-explainer.gif" alt="柠檬电池点亮小灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 12. 蜜蜂传粉

<img src="gifs/bee-pollination-flower-explainer.gif" alt="蜜蜂传粉" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

**[查看本分类全部 35 条 →](categories/explainers_zh.md)**

## 节日与祝福

这里展示本分类最新的 12 条（共 35 条）。[查看全部 35 条 →](categories/holidays_zh.md)

### 1. 新年漆绘陀螺

<img src="gifs/lacquer-top-new-year.gif" alt="新年漆绘陀螺" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
A red lacquer spinning top with a cream spiral on its broad shoulder spins on a gold floor. Its tip stays at the center as the stem tilts in a small circle. Two flat pine sprigs frame the scene from the corners like a woodblock New Year card. Wide view, the whole top visible. Fixed camera, no cuts, no zoom.
```

`top` `new-year` `lacquer` `spiral`

### 2. 午夜派对纸吹龙

<img src="gifs/midnight-paper-party-blower.gif" alt="午夜派对纸吹龙" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-27</sub>

**提示词**

```text
A striped gold and coral paper party blower lies sideways on a midnight-blue New Year table sprinkled with tiny foil stars. Its tightly curled paper tongue unfurls to the right and rolls itself back up. Overhead stop-motion cut paper, plenty of empty space on both sides. Fixed camera, no cuts, no zoom.
```

`new-year` `party` `paper` `stars`

### 3. 红丝带黄铜节日摇铃

<img src="gifs/festive-brass-handbell-ribbon-holiday.gif" alt="红丝带黄铜节日摇铃" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Gleaming small polished brass holiday handbell tied with a crimson velvet ribbon bow hanging centered in front of dark evergreen pine needles and soft warm golden bokeh lights. The brass bell swings gently left and right as two faint golden chime shimmer arcs ripple outward, then settles smoothly back to center. Fixed camera, no cuts, no zoom, no text.
```

`holiday` `bell` `ribbon` `winter` `festive`

### 4. 圣诞树干蛋糕仙女棒星火

<img src="gifs/yule-log-cake-sparkler-holiday.gif" alt="圣诞树干蛋糕仙女棒星火" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Warm storybook illustration on a deep pine-green backdrop: a chocolate frosted yule log cake dusted with powdered sugar and topped with tiny red berries and rosemary sprigs sits centered on a cream plate; a single golden sparkler planted on top crackles gently, showering soft glowing golden sparks that drift outward and fade. Fixed camera, no cuts, no zoom, no text.
```

`yule log` `holiday` `sparkler` `christmas` `cake`

### 5. 月蛾信封展翅吐金色弯月

<img src="gifs/moth-moon-envelope-postcard.gif" alt="月蛾信封展翅吐金色弯月" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-moth-moon-postcard/README.md)

**提示词**

```text
A small lavender luna moth in a navy envelope opens its wings, releases one tiny gold crescent charm, then folds back into the envelope as the charm disappears behind the flap. Flat midnight-blue field, gold-foil accents, paper-cut sticker, fixed camera, no text, seamless short animation.
```

`luna moth` `envelope` `crescent` `paper-cut` `greeting`

### 6. 红丝带雪松果节日挂件

<img src="gifs/pinecone-ribbon-snow-holiday.gif" alt="红丝带雪松果节日挂件" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A frosted golden-brown pinecone ornament tied with a red velvet bow hangs from a spruce twig, gently swaying side to side as soft white snowflakes drift across a deep twilight blue background and tiny warm sparkles glint, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`pinecone` `ornament` `winter` `holiday` `snow`

### 7. 迷你 3D 圣诞树彩灯飘雪

<img src="gifs/miniature-christmas-tree-twinkle.gif" alt="迷你 3D 圣诞树彩灯飘雪" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [SurgePix on GitHub](https://github.com/SurgePix/gpt-image-2-6-gif-prompts#christmas-tree-gif-with-twinkling-lights)

**提示词**

```text
Create a seamlessly looping Christmas greeting GIF of a miniature Christmas tree decorated with red ribbons, golden ornaments, warm string lights, and a gold star on top. Place neatly wrapped red and cream gift boxes around its base on a snowy circular platform. Use a charming handcrafted 3D style, a pure white background, and cozy golden lighting. Keep the camera, tree, ornaments, star, gift boxes, and platform completely still. Animate only the string lights gently twinkling and a few delicate snowflakes drifting down in a repeating pattern. Preserve every decoration's shape and position throughout. Leave clean space above and beside the tree for a greeting to be added later. Make the first and last frames connect smoothly. Keep the image text-free.
```

`christmas` `tree` `twinkle` `snow` `3d`

### 8. 立体圣诞贺卡展开

<img src="gifs/holiday-popup-card-tree-open.gif" alt="立体圣诞贺卡展开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A red paper greeting card on a wooden table opens by itself and a paper pine tree pops up from the fold, little paper stars spring out around it, warm cozy light, papercraft style, fixed camera, no cuts, no zoom.
```

`holiday card` `pop-up` `christmas` `papercraft`

### 9. 圣诞拉炮拉开

<img src="gifs/christmas-cracker-pull-pop.gif" alt="圣诞拉炮拉开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
Two mittened hands pull a striped red and gold Christmas cracker from both ends until it pops open, sending out a paper crown, tiny stars and confetti over a wooden table, warm flat illustration, fixed camera, no cuts, no zoom.
```

`christmas` `cracker` `confetti` `holiday`

### 10. 姜饼人挥手祝福

<img src="gifs/gingerbread-man-wave-greeting.gif" alt="姜饼人挥手祝福" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A smiling gingerbread man with white icing details waves one arm cheerfully and bounces slightly, a small red scarf fluttering, with the words "Happy Holidays" in simple icing-style letters below, flat festive illustration on a warm red background, fixed camera, no cuts, no zoom.
```

`gingerbread` `holiday` `greeting` `christmas`

### 11. 壁炉上的圣诞袜轻摆

<img src="gifs/stocking-mantel-sway-firelight.gif" alt="壁炉上的圣诞袜轻摆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
Three knitted holiday stockings in red, green and cream hanging in a row from a wooden mantel, swaying slightly from side to side while warm firelight from below flickers across them and a string of small warm lights along the mantel twinkles. Cozy flat illustration, wide frame, fixed camera, no cuts, no zoom.
```

`christmas` `stockings` `fireplace` `cozy` `holiday`

### 12. 姜饼屋亮灯

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="姜饼屋亮灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

**[查看本分类全部 35 条 →](categories/holidays_zh.md)**

## 电商与产品展示

这里展示本分类最新的 12 条（共 39 条）。[查看全部 39 条 →](categories/product_zh.md)

### 1. 袖珍六角手风琴开合

<img src="gifs/green-concertina-bellows.gif" alt="袖珍六角手风琴开合" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
A small hexagonal concertina with green wooden ends and bright cream pleated bellows stands on a dark teal tabletop. The two ends ease apart horizontally, opening the accordion folds, then squeeze together. Front product view in soft studio light, lots of space at either side, no hands or labels. Fixed camera, no cuts, no zoom.
```

`concertina` `bellows` `instrument` `studio`

### 2. 黑色礼盒金蝴蝶结轻弹

<img src="gifs/gold-bow-lid-bounce.gif" alt="黑色礼盒金蝴蝶结轻弹" width="360">

<sub>9 帧 · 480×378 · 1.8s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [Sameer Sohail on OpenArt](https://openart.ai/blog/gpt-image-2-6-prompt-guide/)

**提示词**

```text
SCENE: A plain cream background with a soft shadow under the gift box.

SUBJECT: A square black gift box with a matte finish and a separate lid. A wide gold satin ribbon wraps around the box and ties into a large, shiny bow on top of the lid.

MOTION: The lid lifts a little, then drops back onto the box with a small bounce, and the bow wobbles as it lands. The movement ends the way it starts, so the loop repeats without a jump. The box base and the background stay still.

ART STYLE: Clean product photography. Soft studio light from the upper left, a slight top-down angle, and the box in the center of the frame.

CONSTRAINTS: One gift box only. The lid stays closed enough to hide what is inside. No text, logos, or extra decorations.
```

`gift` `box` `bow` `ribbon`

### 3. 双镜头反光相机转台展示

<img src="gifs/twin-lens-camera-turntable.gif" alt="双镜头反光相机转台展示" width="360">

<sub>12 帧 · 480×480 · 1.9s · GPT Image 2.6</sub>

📌 **来源：** [@shrey on Segmind](https://www.segmind.com/@shrey/gpt-image-2-6)

**提示词**

```text
A vintage twin-lens reflex camera stands on a seamless light-grey backdrop and rotates a smooth, steady 360-degree turntable around its vertical axis, one full revolution across the loop. It is a boxy black-and-chrome body with two stacked round glass lenses, a knurled focus knob, a brushed-metal winding crank and textured black leatherette panels. Keep the lens rings, engraved dial markings, rivets and leather grain identical in every frame; even studio lighting, fixed camera, no zoom. The last frame flows back into the first. No brand names, no logos, no text.
```

`camera` `turntable` `product` `photography`

### 4. 鼠尾草绿摩卡壶咖啡展示

<img src="gifs/moka-pot-espresso-brew-product.gif" alt="鼠尾草绿摩卡壶咖啡展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Minimalist studio product shot of a matte sage-green octagonal aluminum moka coffee pot with its hinged lid open, centered on a warm travertine stone slab against a soft taupe backdrop. Rich dark espresso wells smoothly up from the center spout as delicate wisps of warm steam curl upward, with clean soft studio rim lighting. Fixed front camera, no cuts, no zoom, no text.
```

`product` `moka pot` `coffee` `espresso` `studio`

### 5. 薄荷绿复古打字机字锤敲击

<img src="gifs/vintage-typewriter-carriage-product.gif" alt="薄荷绿复古打字机字锤敲击" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Minimalist studio product shot on a soft warm-gray seamless backdrop: a compact mint-green mechanical typewriter angled gently in the center; two shiny chrome typebars snap swiftly upward in turn to strike a blank cream sheet of paper while the carriage shifts smoothly one notch to the left and returns cleanly. Fixed camera, no cuts, no zoom, no brand logos or text.
```

`typewriter` `vintage` `product` `mechanical` `studio`

### 6. 红铜珐琅发条螃蟹横行

<img src="gifs/clockwork-crab-tin-walk.gif" alt="红铜珐琅发条螃蟹横行" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-clockwork-crab-walk/README.md)

**提示词**

```text
A toy clockwork crab assembled from copper tin and turquoise enamel takes four sideways steps on a dark blue tabletop. Its little wind-up key turns and alternating leg pairs lift visibly. Use a side silhouette, fixed camera and an invisible moving-belt effect to keep it centered. Clean mechanical loop, no words.
```

`clockwork` `tin toy` `crab` `mechanical` `loop`

### 7. 手摇咖啡磨豆机旋转

<img src="gifs/manual-coffee-grinder-crank-product.gif" alt="手摇咖啡磨豆机旋转" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Minimalist product shot of a matte black and walnut manual coffee grinder centered on a pale stone counter, its top wooden crank handle turning smoothly in steady circles, soft studio side light, no logos or text, fixed camera, no cuts, no zoom.
```

`coffee grinder` `product` `minimal` `studio` `walnut`

### 8. 户外水壶四配色快闪展示

<img src="gifs/trail-bottle-colorway-flash.gif" alt="户外水壶四配色快闪展示" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-trail-bottle-colorways/README.md)

**提示词**

```text
A compact ribbed aluminum trail bottle centered on a stationary plinth. Flash from persimmon to ultramarine to chalk to moss while each background shifts to a complementary flat tone. Keep cap, bottle silhouette, camera, scale and shadows aligned across all cuts. Editorial product GIF, no labels or text, cycle to orange.
```

`product` `bottle` `colorways` `flash` `editorial`

### 9. 海盐手工皂三场景旋转切镜

<img src="gifs/sea-salt-soap-plinth-cuts.gif" alt="海盐手工皂三场景旋转切镜" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-soap-launch-loop/README.md)

**提示词**

```text
A pale blue rectangular bar of unbranded sea-salt soap turns slowly on a sand-colored terrazzo plinth. Cut on the rotation through three matching views: wet blue tiles, frosted glass, then the original terrazzo. Hard directional light brings out salt crystals, tactile premium product styling, clean geometry, no lettering or logos, rhythmically looped.
```

`product` `soap` `turntable` `match cut` `minimal`

### 10. 木质八音盒开盖

<img src="gifs/music-box-lid-open-gears-product.gif" alt="木质八音盒开盖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Product shot of a polished walnut music box on a cream backdrop, its lid slowly lifts open and a small brass cylinder inside starts turning while tiny gold music notes float up, soft studio light, fixed camera, no cuts, no zoom.
```

`music box` `product` `wood` `gift`

### 11. 滑雪镜镜面流光

<img src="gifs/ski-goggles-lens-reflection-product.gif" alt="滑雪镜镜面流光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A pair of unbranded ski goggles with a mirrored orange lens rests on fresh snow, the reflection of a blue mountain ridge slides across the lens while a few snowflakes drift down, crisp studio product shot, fixed camera, no cuts, no zoom.
```

`product` `ski goggles` `winter` `reflection`

### 12. 运动鞋旋转展示

<img src="gifs/sneaker-sole-spin-product-shot.gif" alt="运动鞋旋转展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A single white-and-mint running sneaker floats centered on a seamless light gray studio background and rotates slowly on its vertical axis, soft shadow beneath, clean commercial product lighting, fixed camera, no cuts, no zoom.
```

`sneaker` `product` `turntable` `studio`

**[查看本分类全部 39 条 →](categories/product_zh.md)**

## 美食饮品

这里展示本分类最新的 12 条（共 40 条）。[查看全部 40 条 →](categories/food_zh.md)

### 1. 戴发带的饺子做深蹲

<img src="gifs/gym-dumpling-squash.gif" alt="戴发带的饺子做深蹲" width="360">

<sub>8 帧 · 439×440 · 2.0s · GPT Image 2.6</sub>

📌 **来源：** [StudyAI on Habr](https://habr.com/ru/companies/study_ai/articles/1106702/)

**提示词**

```text
Создай короткий зацикленный GIF в стиле качественной объёмной предметной иллюстрации. 
Один крупный пельмень в красной спортивной повязке лежит на маленьком синем гимнастическом коврике. 
У него нет лица, рук и ног. Комизм — в нелепой серьёзности этой сцены. 
Единственное движение: пельмень чуть сжимается по высоте и расправляется до исходной формы, будто делает самое ленивое упражнение в мире. 
Основание остаётся на месте, складки теста и повязка сохраняются. 
Простой светлый фон, мягкий свет, фиксированная камера, квадратный кадр. 
Один мягкий цикл около двух секунд, без скачка при повторе. 
Нужен готовый анимированный GIF без текста.
```

`dumpling` `headband` `exercise` `mat`

### 2. 荔枝裂壳露白

<img src="gifs/lychee-shell-split.gif" alt="荔枝裂壳露白" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-28</sub>

**提示词**

```text
One ripe pink lychee sits in a shallow mint saucer. Its pebbly shell splits down the middle and the two halves bend outward, revealing a glossy white sphere of fruit. Close food photograph in warm window light. Keep the entire fruit centered and the saucer still, no hands. Fixed camera, no cuts, no zoom.
```

`lychee` `fruit` `peel` `macro`

### 3. 粉红西柚榨汁

<img src="gifs/pink-grapefruit-juicer.gif" alt="粉红西柚榨汁" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-27</sub>

**提示词**

```text
A single pink grapefruit half rests cut side down on the ribbed cone of a clear glass citrus juicer. The fruit twists a quarter turn and two rivulets of pink juice run down the glass into the trough. Bright side view on a sunlit blush counter, tight food photograph with the whole juicer in frame. No hands. Fixed camera, no cuts, no zoom.
```

`grapefruit` `juicer` `citrus` `breakfast`

### 4. 提拉米苏撒可可粉特写

<img src="gifs/tiramisu-cocoa-dusting-food.gif" alt="提拉米苏撒可可粉特写" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Warm close-up studio food shot of a neat square slice of creamy mascarpone tiramisu resting on a matte white porcelain plate on an oak cafe table. A fine brass mesh sifter hovers just above and taps gently, showering a soft cloud of dark cocoa powder evenly onto the cream top before pausing. Fixed camera, no cuts, no zoom, no text.
```

`food` `tiramisu` `dessert` `cocoa` `cafe`

### 5. 黏土小水獭铁锅抛煎饼

<img src="gifs/otter-skillet-pancake-flip.gif" alt="黏土小水獭铁锅抛煎饼" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-otter-pancake-flip/README.md)

**提示词**

```text
A claymation river otter in a blue gingham apron flips a miniature pancake from a cast-iron skillet at a sunflower-yellow breakfast counter. The pancake makes one visible airborne turn, lands back in the pan, and the otter resets its wrist. Stable medium shot, chunky crafted forms, no text, looping GIF.
```

`otter` `claymation` `pancake` `breakfast` `food`

### 6. 酥皮蛋挞焦糖布丁心轻晃

<img src="gifs/egg-tart-custard-wobble-food.gif" alt="酥皮蛋挞焦糖布丁心轻晃" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Appetizing studio macro food shot on a warm terracotta ceramic plate over a pale linen table: a freshly baked golden flaky pastry egg tart with lightly caramelized spots sits centered; the glossy silky yellow custard filling gives two gentle springy wobbles from side to side while a faint wisp of warm steam rises softly above. Fixed camera, no cuts, no zoom, no text.
```

`egg tart` `pastry` `custard` `wobble` `food`

### 7. 鲷鱼烧烤模微开冒热气

<img src="gifs/taiyaki-iron-mold-steam-food.gif" alt="鲷鱼烧烤模微开冒热气" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Cozy close-up studio food shot on a dark wood counter: a black cast-iron fish-shaped taiyaki mold rests centered with a golden-brown crispy taiyaki waffle nestled inside; the top iron lid lifts slightly upward, releasing two delicate curls of warm white steam into the air before settling gently back down. Fixed camera, no cuts, no zoom, no text.
```

`taiyaki` `street food` `steam` `cast iron` `food`

### 8. 深红漆盘热姜茶袅袅升烟

<img src="gifs/ginger-tea-lacquer-steam.gif" alt="深红漆盘热姜茶袅袅升烟" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-ginger-tea-steam/README.md)

**提示词**

```text
A low glass cup of ginger tea on a deep-red lacquer tray, seen from the side in a close studio shot. Two translucent strands of steam slowly uncurl and fade while the cup, sliced ginger and reflected daylight remain still. Cozy shallow depth of field, no text, quiet repeating cinemagraph GIF.
```

`ginger tea` `steam` `cinemagraph` `drink` `cozy`

### 9. 热扭结面包撒海盐

<img src="gifs/pretzel-salt-sprinkle-bake-food.gif" alt="热扭结面包撒海盐" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Close-up of a freshly baked glossy golden-brown soft pretzel resting on a rustic wooden board, coarse white sea salt flakes gently sprinkle down onto its crust while thin wisps of warm steam drift upward, cozy bakery light, fixed camera, no cuts, no zoom.
```

`pretzel` `bakery` `food` `salt` `steam`

### 10. 铁盘摊可丽饼面糊

<img src="gifs/crepe-pan-batter-swirl-food.gif" alt="铁盘摊可丽饼面糊" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Close-up angled view of a dark cast-iron griddle where a wooden T-shaped spreader smoothly circles to swirl golden crepe batter into a thin even round, light wisps of steam rising, warm bistro lighting, fixed camera, no cuts, no zoom.
```

`crepe` `cooking` `food` `steam` `breakfast`

### 11. 熔岩巧克力蛋糕

<img src="gifs/chocolate-lava-cake-spoon-ooze.gif" alt="熔岩巧克力蛋糕" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Close-up of a chocolate lava cake on a white plate dusted with powdered sugar, a spoon presses into it and warm molten chocolate slowly oozes out onto the plate, soft restaurant light, fixed camera, no cuts, no zoom.
```

`chocolate` `dessert` `food` `lava cake`

### 12. 玻璃壶茶叶舒展

<img src="gifs/tea-leaves-unfurl-glass-pot.gif" alt="玻璃壶茶叶舒展" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Close-up of a clear glass teapot on a wooden table, hot water swirls inside as rolled green tea leaves slowly unfurl and drift down while the water turns pale gold, soft window light, fixed camera, no cuts, no zoom.
```

`tea` `glass` `food` `macro`

**[查看本分类全部 40 条 →](categories/food_zh.md)**

## 动态头像

这里展示本分类最新的 12 条（共 32 条）。[查看全部 32 条 →](categories/avatars_zh.md)

### 1. 灰猫眯眼表示怀疑

<img src="gifs/gray-cat-sure-side-eye.gif" alt="灰猫眯眼表示怀疑" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Sunburst</sub>

📌 **来源：** [RouteMux on RouteMux Docs](https://routemux.com/docs/images/gpt-image-2-6)

**提示词**

```text
Create a square looping reaction GIF meme. Close-up portrait of an original fluffy
round gray cat with expressive amber eyes. It looks straight ahead, slowly narrows
one eye and glances sideways with gentle skepticism, then blinks and returns to the
initial expression. Tactile soft clay-like 3D illustration, lilac studio background,
soft even light, fixed camera, no camera movement. Big dark lettering across the top
reads exactly SURE and stays perfectly still and legible in every frame. Tiny
controlled facial animation, consistent face, seamless loop. No other text, logos or
watermarks.
```

`cat` `skeptical` `side-eye` `portrait`

### 2. 酒红贝雷帽马来貘头像

<img src="gifs/tapir-beret-ear-wiggle-avatar.gif" alt="酒红贝雷帽马来貘头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Charming centered illustrated avatar portrait of a cute black-and-white Malayan tapir wearing a soft burgundy wool beret against a pale cream-blue studio backdrop. Its flexible little snout gives a playful wiggle and both rounded ears twitch happily before relaxing back to neutral. Warm flat-gouache illustration style, fixed camera, no cuts, no zoom, no text.
```

`avatar` `tapir` `beret` `ear wiggle` `illustration`

### 3. 姜黄围巾鸭嘴兽头像

<img src="gifs/platypus-knit-scarf-blink-avatar.gif" alt="姜黄围巾鸭嘴兽头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-23</sub>

**提示词**

```text
Cozy centered illustrated avatar portrait of a friendly brown platypus wearing a mustard-yellow ribbed knit scarf and tiny round wire glasses, centered inside a wide soft sage-green background. It blinks slowly twice and tilts its head slightly to one side with a gentle smile, then returns to center. Clean storybook gouache texture, fixed camera, no cuts, no zoom, no text.
```

`avatar` `platypus` `scarf` `glasses` `cute`

### 4. 戴贝雷帽龙猫抖耳头像

<img src="gifs/chinchilla-knit-beret-ear-wiggle-avatar.gif" alt="戴贝雷帽龙猫抖耳头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-20</sub>

**提示词**

```text
Cute animated avatar portrait framed neatly inside a soft lavender circular badge on a clean solid cream background: a fluffy silver-gray chinchilla wearing a cozy terracotta knit beret and round brass glasses wiggles both round ears playfully twice and gives a warm friendly blink. Fixed camera, no cuts, no zoom, no text.
```

`chinchilla` `beret` `avatar` `cute` `animal`

### 5. 耳罩雪貂动态头像

<img src="gifs/ferret-earmuffs-nose-twitch-avatar.gif" alt="耳罩雪貂动态头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A round avatar portrait of a fluffy white ferret wearing burgundy plush earmuffs, facing forward against a plain soft slate-blue background; it tilts its head slightly, twitches its pink nose twice, and gives a cheerful blink, clean flat illustration, fixed camera, no cuts, no zoom.
```

`ferret` `avatar` `earmuffs` `blink` `cute`

### 6. 围巾羊驼头像

<img src="gifs/alpaca-scarf-chew-blink-avatar.gif" alt="围巾羊驼头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A round avatar portrait of a fluffy cream alpaca wearing a striped red scarf, facing the viewer, it chews slowly, blinks once and wiggles its ears, soft flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`alpaca` `avatar` `blink` `cute`

### 7. 毛球帽海鹦头像

<img src="gifs/puffin-bobble-hat-blink-avatar.gif" alt="毛球帽海鹦头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A round avatar portrait of a cheerful puffin wearing a teal knitted bobble hat facing the viewer, it blinks twice and tilts its head so the pom-pom swings, soft flat illustration, centered on a plain peach background, fixed camera, no cuts, no zoom.
```

`puffin` `avatar` `blink` `cute`

### 8. 小熊猫歪头眨眼头像

<img src="gifs/red-panda-blink-head-tilt-avatar.gif" alt="小熊猫歪头眨眼头像" width="360">

<sub>40 帧 · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A round avatar portrait of a fluffy red panda facing the viewer, it blinks slowly and tilts its head gently from side to side with ears twitching, soft pastel flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`red panda` `avatar` `blink` `cute`

### 9. 围巾雪鸮头像

<img src="gifs/snowy-owl-scarf-head-turn-avatar.gif" alt="围巾雪鸮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A round avatar-style portrait of a fluffy snowy owl wearing a mustard yellow knitted scarf, centered on a soft teal background, it slowly tilts its head to one side, blinks its big amber eyes, then tilts back upright while a few snowflakes drift past. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`owl` `avatar` `scarf` `winter` `blink`

### 10. 戴毛球帽的北极兔

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="戴毛球帽的北极兔" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 11. 戴护耳帽的猞猁头像

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="戴护耳帽的猞猁头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 12. 围巾刺猬喝热饮头像

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="围巾刺猬喝热饮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

**[查看本分类全部 32 条 →](categories/avatars_zh.md)**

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
