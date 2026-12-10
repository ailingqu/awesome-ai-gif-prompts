# Awesome AI GIF Prompts · 737+ 个案例

[English](README.md) · **简体中文**

![prompts](https://img.shields.io/badge/prompts-737-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--10-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

精选 **AI 直出 GIF 动图** 提示词合集：表情包、反应图、快闪、品牌动效、氛围循环、像素风。自有示例都是用所列提示词原样生成的，未做任何后期修改；社区精选标注了来源并署名作者。

> 🔄 **每日更新**：几乎每天新增 10 条我们实测的提示词，外加最多 10 条标注来源的 X 与网络社区精选，最近更新：**2026-12-10**。点 ⭐ Star 或 👀 Watch 第一时间看到新案例。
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
- [表情包与贴纸](#表情包与贴纸) · 245 条提示词
- [快闪与品牌动效](#快闪与品牌动效) · 96 条提示词
- [氛围循环动画](#氛围循环动画) · 166 条提示词
- [像素风与界面动效](#像素风与界面动效) · 106 条提示词
- [科普讲解动图](#科普讲解动图) · 26 条提示词
- [节日与祝福](#节日与祝福) · 24 条提示词
- [电商与产品展示](#电商与产品展示) · 26 条提示词
- [美食饮品](#美食饮品) · 25 条提示词
- [动态头像](#动态头像) · 23 条提示词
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

这里展示本分类最新的 12 条（共 245 条）。[查看全部 245 条 →](categories/stickers_zh.md)

### 1. 浣熊被礼物丝带缠住

<img src="gifs/raccoon-ribbon-tangle-wiggle-sticker.gif" alt="浣熊被礼物丝带缠住" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Round cartoon raccoon sitting in the center of the frame, wrapped up in a long shiny red gift ribbon with a big bow on its head, wiggling side to side to get free until the ribbon loosens and it gives a sheepish grin. Flat sticker style with a thick white outline, soft cream background, fixed camera, no cuts, no zoom.
```

`raccoon` `gift` `ribbon` `christmas` `sticker`

### 2. 水獭滑冰转圈

<img src="gifs/otter-ice-skate-spin-sticker.gif" alt="水獭滑冰转圈" width="360">

<sub>40 帧 · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Chubby chibi sea otter in a mustard yellow scarf and tiny white ice skates standing in the center of the frame on a small frozen pond, doing one happy spin on the spot with its arms out, scarf ends fluttering, then stopping with a proud little pose. Flat sticker style with a thick white outline, pale icy blue background, fixed camera, no cuts, no zoom.
```

`otter` `ice skating` `winter` `sticker` `chibi`

### 3. 海象戴手套鼓掌贴纸

<img src="gifs/walrus-mitten-clap-sticker.gif" alt="海象戴手套鼓掌贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Round cartoon walrus with small ivory tusks wearing teal mittens on its flippers, sitting in the center of the frame and clapping three times with a big happy grin while tiny sparkles pop around it. Soft lavender background, flat sticker illustration with thick white outline, fixed camera, no cuts, no zoom.
```

`sticker` `walrus` `applause` `reaction`

### 4. 北极熊宝宝滑雪橇贴纸

<img src="gifs/polar-bear-cub-sled-slide-sticker.gif" alt="北极熊宝宝滑雪橇贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Chubby chibi polar bear cub in a red knit hat sitting on a small wooden sled in the center of the frame, raising both paws and cheering as the sled glides a little forward over soft snow and settles back. Pale icy blue background with a few snowflakes, flat sticker illustration with thick white outline, fixed camera, no cuts, no zoom.
```

`sticker` `polar-bear` `winter` `cute`

### 5. 杂耍橙子的章鱼

<img src="gifs/octopus-juggling-oranges-sticker.gif" alt="杂耍橙子的章鱼" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Chibi pink octopus sticker with a thick white outline, juggling three oranges with its tentacles in a smooth circle and grinning proudly, on a plain lilac background. Flat cartoon style, fixed camera.
```

`octopus` `juggling` `sticker` `cute`

### 6. 困倦树懒喝咖啡贴纸

<img src="gifs/sleepy-sloth-coffee-sticker.gif" alt="困倦树懒喝咖啡贴纸" width="360">

<sub>16 帧 · 307×307 · 2.9s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
Sticker-style cartoon of a sleepy sloth in pajamas hugging a giant coffee mug on a white background, eyelids drooping shut then snapping open after a sip.
```

`sloth` `coffee` `sleepy` `sticker`

### 7. 裹成卷饼的猫

<img src="gifs/cat-blanket-burrito-sticker.gif" alt="裹成卷饼的猫" width="360">

<sub>9 帧 · 414×413 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A chubby gray cat rolled up in a cream blanket like a burrito, sticker style with a thick white outline, only its head peeking out as it slowly blinks sleepy eyes.
```

`cat` `blanket` `sleepy` `sticker`

### 8. 被弹出的吐司吓一跳

<img src="gifs/toast-pops-surprised.gif" alt="被弹出的吐司吓一跳" width="360">

<sub>16 帧 · 307×307 · 1.8s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A cheerful retro toaster on a white background; two slices of toast with cartoon faces pop up into the air, look shocked with wide eyes, then drop back down into the slots. Bold outlines, sticker style with white border.
```

`toast` `breakfast` `sticker` `funny`

### 9. 树懒按掉闹钟

<img src="gifs/sloth-alarm-snooze.gif" alt="树懒按掉闹钟" width="360">

<sub>9 帧 · 410×405 · 2.0s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A chubby cartoon sloth in pajamas lies in bed as a red alarm clock rings and shakes; the sloth slowly reaches out, taps the clock silent, and sinks back into the pillow with a happy sigh. Bold outlines, sticker style with white border.
```

`sloth` `morning` `sticker` `sleepy`

### 10. 疯狂敲键盘的猫

<img src="gifs/cat-typing-keyboard-fast.gif" alt="疯狂敲键盘的猫" width="360">

<sub>44 帧 · 360×360 · 3.7s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**提示词**

```text
ものすごい速さでキーボードを打つ猫の、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`cat` `keyboard` `work` `meme` `minimal-prompt`

### 11. 穿花朵玩偶服跳舞的猫

<img src="gifs/flower-costume-cat-dance.gif" alt="穿花朵玩偶服跳舞的猫" width="360">

<sub>65 帧 · 360×360 · 5.4s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**提示词**

```text
花の着ぐるみを着て踊る猫の、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`cat` `dance` `costume` `minimal-prompt` `japanese`

### 12. 西装白猫下班告辞（文字弹出）

<img src="gifs/suit-cat-osakini-shitsurei.gif" alt="西装白猫下班告辞（文字弹出）" width="360">

<sub>16 帧 · 298×318 · 2.3s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asahi_ai_x on X](https://x.com/asahi_ai_x/status/2125397102457168019)

**提示词**

```text
GIFを作って。スーツを着た白い猫が、鞄を持って、会釈して手を振る。画面の下に「お先に失礼します」の日本語の文字が下から弾むように「ぽん」と現れる（文字は大きく太く、一度出たら崩さない）。猫の顔は最初から最後まで同じ顔。背景は白、文字は読みやすい濃い紺色。最後は最初と同じ立ち姿に戻るなめらかなループ。コマ数は多めで。
```

`cat` `office` `caption` `japanese-text` `greeting`

**[查看本分类全部 245 条 →](categories/stickers_zh.md)**

## 快闪与品牌动效

这里展示本分类最新的 12 条（共 96 条）。[查看全部 96 条 →](categories/flash_zh.md)

### 1. ViNano 霓虹招牌亮起

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano 霓虹招牌亮起" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 2. 纸张折叠揭示 ViNano

<img src="gifs/vinano-paper-fold-reveal.gif" alt="纸张折叠揭示 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 3. 银色气球字感谢观看

<img src="gifs/silver-balloon-thank-you.gif" alt="银色气球字感谢观看" width="360">

<sub>30 帧 · 480×270 · 3.0s · Gemini</sub>

📌 **来源：** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**提示词**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 4. 面包店希伯来文霓虹招牌闪烁

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="面包店希伯来文霓虹招牌闪烁" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**提示词**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

### 5. 平成时代象征社交动图

<img src="gifs/heisei-era-sns-gif.gif" alt="平成时代象征社交动图" width="360">

<sub>6 帧 · 480×480 · 1.3s · GPT Image 2.6</sub>

📌 **来源：** [@rem_rev on X](https://x.com/rem_rev/status/2118252486360498485)

**提示词**

```text
平成を象徴する何か。SNS向けのGIF画像を生成して下さい。
```

`heisei` `retro` `nostalgia` `social`

### 6. 戴围巾的橘色小熊吉祥物挥手

<img src="gifs/orange-bear-scarf-mascot.gif" alt="戴围巾的橘色小熊吉祥物挥手" width="360">

<sub>12 帧 · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張品牌吉祥物 GIF。角色是一隻圓潤、可愛的橘色小熊，戴著米白色圍巾，站在簡潔的淺色背景前。小熊慢慢揮手，露出友善笑容。保留品牌配色與角色比例，循環播放，背景固定。
```

`mascot` `bear` `brand`

### 7. 圆润机器人吉祥物欢迎挥手

<img src="gifs/robot-mascot-welcome-wave.gif" alt="圆润机器人吉祥物欢迎挥手" width="360">

<sub>12 帧 · 357×358 · 1.9s · GPT Image 2.6</sub>

📌 **来源：** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**提示词**

```text
請製作一張 GIF 動畫，一隻圓潤可愛的機器人吉祥物站在畫面中央，先微笑眨眼，再抬起右手向觀眾揮手，最後恢復站立姿勢。使用柔和的藍白配色、簡潔 3D 插畫風格，背景灰白。保持角色造型、配色及身體比例一致，鏡頭固定，製作可以無縫循環的動畫。
```

`mascot` `brand` `3d`

### 8. “ON AIR”霓虹灯与音量表闪动

<img src="gifs/on-air-neon-meter-pulse.gif" alt="“ON AIR”霓虹灯与音量表闪动" width="360">

<sub>9 帧 · 480×270 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/gpt-image-2-6)

**提示词**

```text
Locked tripod close-up shot through a dark midnight recording studio glass booth window, 16:9 looping animation. Inside the dark acoustic booth, a sleek red neon sign reading 'ON AIR' above a minimal 4-bar digital LED audio level meter pulses in a clean seamless cycle: frame 1 starts at a soft dim crimson resting glow with four low blue meter bars, frames 3 to 6 flare into a bright vermilion neon halo with warm glass reflections while the LED bars jump into yellow and red peaks, and frames 7 to 9 settle smoothly back to the exact dim resting glow and four blue bars of frame 1. Condenser microphone silhouette and studio headphones in foreground stay completely still.
```

`neon` `studio` `text`

### 9. EMBER 标志火焰跳动

<img src="gifs/ember-logo-flame-flicker.gif" alt="EMBER 标志火焰跳动" width="360">

<sub>8 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/chatgpt-gif)

**提示词**

```text
Minimalist flat vector brand logo lockup on a solid charcoal-black square background, locked front-on view. Centered copper-orange stylized campfire emblem above clean cream geometric sans-serif all-caps wordmark reading "EMBER". Only the center flame tongue of the copper emblem flickers smoothly upward a few pixels and settles back into its exact starting silhouette on the final frame for a clean loop. Keep the wordmark "EMBER" and side logs completely motionless across every frame, crisp flat colors.
```

`logo` `brand` `flat`

### 10. 滑板 360 尖翻

<img src="gifs/skateboard-kickflip-360.gif" alt="滑板 360 尖翻" width="360">

<sub>12 帧 · 358×356 · 1.3s · gpt-image-2.6-gif</sub>

📌 **来源：** [@justynclark on X](https://x.com/justynclark/status/2118189691820482677)

**提示词**

```text
Create a GIF of a 360 kickflip on a skateboard
```

`skateboard` `sport` `trick`

### 11. 成语物件猜谜：四个陶瓷摆件轮流弹跳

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

### 12. 迷幻风跳舞猫

<img src="gifs/psychedelic-cat-dance.gif" alt="迷幻风跳舞猫" width="360">

<sub>9 帧 · 438×390 · 1.4s · gpt-image-2.6-gif</sub>

📌 **来源：** [@xedrik7 on X](https://x.com/xedrik7/status/2118258491043483978)

**提示词**

```text
psychedelic gif of cat dancing
```

`cat` `psychedelic` `dance`

**[查看本分类全部 96 条 →](categories/flash_zh.md)**

## 氛围循环动画

这里展示本分类最新的 12 条（共 166 条）。[查看全部 166 条 →](categories/loops_zh.md)

### 1. 冰洞光影流动

<img src="gifs/ice-cave-light-ripple-loop.gif" alt="冰洞光影流动" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Wide view inside a glowing blue glacier ice cave, sunlight filtering through the translucent ice ceiling creates slow shimmering ripples of light across the frozen walls, while a few tiny ice crystals float and sparkle in the air. Calm, serene, cinematic, fixed camera, no cuts, no zoom.
```

`ice cave` `glacier` `ambient` `winter` `loop`

### 2. 灯笼小巷落雪

<img src="gifs/lantern-snowy-alley-loop.gif" alt="灯笼小巷落雪" width="360">

<sub>24 帧 · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Quiet narrow stone alley at night lined with small wooden shops, warm paper lanterns hanging along the eaves glow and sway slightly while gentle snow falls steadily through the lantern light. Deep blue night tones with warm orange highlights, painterly illustration, tall vertical composition, fixed camera, no cuts, no zoom.
```

`loop` `snow` `night` `lanterns`

### 3. 冰瀑滴水

<img src="gifs/frozen-waterfall-icicle-drip-loop.gif" alt="冰瀑滴水" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Wide shot of a small frozen waterfall in a snowy forest, long blue-white icicles hanging from a rocky ledge, single water drops falling from the icicle tips into a dark half-frozen pool below while light snow drifts down. Quiet blue winter morning, fixed camera, no cuts, no zoom.
```

`winter` `ice` `waterfall` `nature`

### 4. 松枝落雪

<img src="gifs/winter-pine-branch-snowfall-loop.gif" alt="松枝落雪" width="360">

<sub>24 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Close-up of a dark green pine branch heavy with fresh snow, the branch dipping slightly as a clump of snow slides off and falls, light snowflakes drifting down past it against a soft grey-blue sky. Quiet winter mood, fixed camera, no cuts, no zoom.
```

`winter` `snow` `nature` `pine`

### 5. 沙丘风吹

<img src="gifs/desert-dunes-wind-loop.gif" alt="沙丘风吹" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Wide calm landscape of orange sand dunes under a soft pink dusk sky, wind lifting thin ribbons of sand off the dune crests while a few small clouds drift slowly. Fixed camera, no cuts, no zoom.
```

`desert` `dunes` `wind` `landscape`

### 6. 雪中小屋炊烟

<img src="gifs/snowy-cabin-chimney-smoke.gif" alt="雪中小屋炊烟" width="360">

<sub>16 帧 · 309×306 · 2.9s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A small wooden cabin on a snowy hillside at dusk, warm light glowing in the windows and gray smoke drifting from the chimney while light snow falls.
```

`cabin` `snow` `winter` `cozy`

### 7. 纸飞机在天空翻圈

<img src="gifs/paper-plane-sky-loop.gif" alt="纸飞机在天空翻圈" width="360">

<sub>9 帧 · 438×388 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127033281463964104)

**提示词**

```text
Create a looping GIF of a paper plane doing a slow loop in the sky. Use flat illustration style, smooth movement, and a seamless loop. Keep the background a plain light-blue sky with two small clouds and the subject consistent throughout.
```

`paper plane` `flat illustration` `sky` `loop`

### 8. 纸船驶过人行道上的雨水坑

<img src="gifs/paper-boat-sidewalk-rain-puddle.gif" alt="纸船驶过人行道上的雨水坑" width="360">

<sub>9 帧 · 384×384 · 1.8s · GPT Image 2.6 Flare (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping animation of a tiny paper boat sailing through a rain puddle on a city sidewalk, ripples spreading, flat illustrated style.
```

`paper-boat` `rain` `puddle` `flat-illustration`

### 9. 水彩橘猫在阳光窗台上眨眼甩尾

<img src="gifs/watercolor-ginger-cat-sunny-windowsill.gif" alt="水彩橘猫在阳光窗台上眨眼甩尾" width="360">

<sub>9 帧 · 432×768 · 1.3s · GPT Image 2.6 Flare (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping animation of a ginger cat on a sunny windowsill, slowly blinking and flicking its tail, watercolor style.
```

`cat` `watercolor` `windowsill` `cozy`

### 10. 雨天窗边的咖啡热气

<img src="gifs/rainy-window-coffee-steam.gif" alt="雨天窗边的咖啡热气" width="360">

<sub>30 帧 · 480×480 · 2.5s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [@asei_ikarashi on X](https://x.com/asei_ikarashi/status/2125545032564539531)

**提示词**

```text
雨の窓辺で、雨粒とコーヒーの湯気だけが動く、落ち着いたイラストの、ループするGIFを作って。カメラは固定で、最後は最初のポーズに戻して。
```

`rain` `coffee` `cozy` `lofi` `minimal-prompt`

### 11. 金色云隙中振翅的白鸽

<img src="gifs/golden-cloud-dove-light-rays.gif" alt="金色云隙中振翅的白鸽" width="360">

<sub>9 帧 · 288×288 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [@JasonHeatony7 on X](https://x.com/JasonHeatony7/status/2119882262317560298)

**提示词**

```text
A seamless looping GIF of a radiant white dove hovering gently in the center of a soft opening in golden clouds, wings spread wide and moving in slow, calm beats, surrounded by warm beams of heavenly light streaming down onto a still, misty river below. Tiny glowing particles of light drift slowly downward, and the light rays softly pulse brighter and dimmer. Locked camera, no zoom or pan. Minimal, peaceful motion. The dove stays in the same spot and its wings complete one full beat so the first and last frames match perfectly for a seamless loop. The dove keeps the same shape, size, two wings and white feathers throughout; natural, realistic wing movement; no morphing, no extra birds. Serene, holy, reverent atmosphere, realistic 8K detail, vertical 9:16.
```

`dove` `clouds` `light-rays` `serene`

### 12. 指纹隧道里的斑马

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

**[查看本分类全部 166 条 →](categories/loops_zh.md)**

## 像素风与界面动效

这里展示本分类最新的 12 条（共 106 条）。[查看全部 106 条 →](categories/pixel-ui_zh.md)

### 1. 像素暖风机升温进度

<img src="gifs/pixel-heater-warmup-meter.gif" alt="像素暖风机升温进度" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Pixel art scene of a small retro space heater on a wooden floor beside a shivering pixel cat, the heater coils glow from dark red to bright orange while a pixel temperature meter on the right fills up block by block from blue to red, and the cat stops shivering and curls up happily. 16-bit game style, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `heater` `progress bar` `cat` `winter`

### 2. 像素雪球加载条

<img src="gifs/pixel-snowball-loading-bar.gif" alt="像素雪球加载条" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Pixel art loading screen: a tiny yeti kid in a blue scarf stands on the left, rolls a snowball and throws it to the right, and the snowball lands on a white pixel loading bar that fills up one block further. Dark navy background, 16-bit retro game style, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel-art` `loading` `ui` `winter`

### 3. 像素风冰湖滑冰

<img src="gifs/pixel-ice-skating-pond-loop.gif" alt="像素风冰湖滑冰" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
16-bit pixel art scene of a small frozen pond at night ringed by snowy pine trees, two tiny skaters in red and blue scarves gliding in a circle on the ice, snow falling and lamp posts glowing. Retro game style, fixed camera, no cuts, no zoom.
```

`pixel-art` `winter` `skating` `night`

### 4. 像素篝火旁熟睡的狐狸

<img src="gifs/pixel-campfire-sleeping-fox.gif" alt="像素篝火旁熟睡的狐狸" width="360">

<sub>15 帧 · 480×270 · 1.3s · GPT Image 2.6 Sunburst (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping pixel-art animation of a cozy campfire at night under a starry sky, flames flickering, sparks rising, a fox sleeping beside it
```

`pixel-art` `campfire` `fox` `night` `cozy`

### 5. 像素风日式奇幻城市

<img src="gifs/pixel-japanese-fantasy-city.gif" alt="像素风日式奇幻城市" width="360">

<sub>80 帧 · 480×270 · 8.0s · GPT-6.2 Astra (ChatGPT)</sub>

📌 **来源：** [@leo114119 on X](https://x.com/leo114119/status/2123062551923798110)

**提示词**

```text
生成一个日式奇幻城市动画 GIF，像素艺术，超精细，超高质量，画面惊艳，整体协调统一且完美
```

`pixel-art` `city` `japanese` `fantasy` `minimal-prompt`

### 6. 黑曜石火焰剑光标

<img src="gifs/obsidian-sword-flame-cursor.gif" alt="黑曜石火焰剑光标" width="360">

<sub>14 帧 · 480×480 · 1.3s · GPT Image 2.6 Flare (sprite sheet to GIF)</sub>

📌 **来源：** [wuyoscar (after a workflow by @hAru_mAki_ch) on GitHub](https://github.com/wuyoscar/GPT-Image2-Skill/blob/HEAD/skills/gpt-image/references/gallery-gaming.md)

**提示词**

```text
An animation sprite sheet for a fantasy desktop cursor, inspired by a flaming-sword mouse pointer. Exactly 8 frames in a 4-column by 2-row uniform grid, read left to right then top to bottom. Canvas 2048 by 1024, each cell exactly 512 by 512. Transparent background, no gutters, no borders, no text, no labels. In every cell the same small ornate obsidian sword points diagonally toward the upper-left. Its sharp tip is fixed at cell coordinate (100,100), blade geometry and position identical in every frame. Bright amber and electric-blue flame curls around the blade, progressing smoothly through eight phases and returning to the initial shape at the loop boundary. The blade stays still; only flames, a few sparks and reflected light move. Keep all effects within the middle 360 by 360 pixels of each cell. Crisp illustrated game-UI asset, luminous edges, convincing metallic highlights, strong silhouette, no character, no duplicate swords within a cell. Do not draw checkerboards; use actual transparency.
```

`cursor` `game-ui` `sprite-sheet`

### 7. 雨天咖啡馆里敲键盘的像素橘猫

<img src="gifs/pixel-headphone-cat-rainy-cafe.gif" alt="雨天咖啡馆里敲键盘的像素橘猫" width="360">

<sub>12 帧 · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [OP響樂生活 on OP響樂生活 myfone blog](https://myfone.blog/tech-news/news6-chatgpt-gif-2611010/)

**提示词**

```text
請幫我生成一張復古像素風格（Pixel Art）的動態 GIF：畫面中央是一隻戴著耳機的橘貓，坐在雨天的咖啡館窗邊，雙手在筆電上規律敲鍵盤，旁邊有一杯熱咖啡冒著縷縷輕煙，背景窗戶有緩緩流下的雨滴，請確保動畫能流暢循環播放（Seamless loop）。
```

`pixel-art` `cat` `lofi` `rain` `cafe`

### 8. 8 位像素小牛行走循环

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

### 9. 像素勇者挥剑特效

<img src="gifs/pixel-hero-sword-slash.gif" alt="像素勇者挥剑特效" width="360">

<sub>12 帧 · 358×358 · 1.2s · GPT Image 2.6</sub>

📌 **来源：** [@YaReYaRu30Life on X](https://x.com/YaReYaRu30Life/status/2118166505603153922)

**提示词**

```text
GIFを作成。ドット絵の勇者。
剣にエフェクトをつけて振り回す
```

`pixel-art` `hero` `sword` `fx`

### 10. 绿色询价按钮流光

<img src="gifs/green-quote-button-shine.gif" alt="绿色询价按钮流光" width="360">

<sub>8 帧 · 480×238 · 1.1s · GPT Image 2.6</sub>

📌 **来源：** [末松 光太郎 on WizTry Blog](https://wiztrydx.com/blog/chatgpt-images-2-6-kaisetsu/)

**提示词**

```text
ホームページに置くボタンのループGIFを作って。横長の角丸で、緑色のボタンに白い文字で「無料見積りはこちら」。文字の位置は動かさず、光が左から右へ流れて、ボタンが少しだけふくらむ動きにして。背景は白。
```

`button` `ui` `japanese`

### 11. 灯泡图标慢慢亮起

<img src="gifs/lightbulb-icon-glow.gif" alt="灯泡图标慢慢亮起" width="360">

<sub>12 帧 · 308×414 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張極簡扁平插畫 GIF。畫面中央是一個黃色燈泡圖示，燈泡從微暗逐漸亮起，接著恢復原本狀態。背景純白、圖示位置固定，動畫柔和，不要任何文字，無縫循環。
```

`icon` `flat` `education`

### 12. 像素闪电劈落特效

<img src="gifs/pixel-lightning-strike.gif" alt="像素闪电劈落特效" width="360">

<sub>12 帧 · 358×268 · 1.0s · GPT Image 2.6</sub>

📌 **来源：** [@kasperzackgames on GitHub](https://github.com/kasperzackgames/chatgpt-pixel-effects/tree/main/effects/lightning)

**提示词**

```text
Make an animated GIF of a pixel-art lightning strike for a 2D side-view game, rendered as large as you can. 14 frames, about 70 ms per frame. Use fine pixel art: each art pixel is only 2 to 3 image pixels wide, so the bolt has a lot of detail (it spans the full frame height, about 120 art pixels). The camera does not move. The bottom edge of the frame is the ground line, and the bolt hits the ground at the bottom centre, at the same point in every frame. Don't draw the ground itself. Sequence: a thin flickering leader zigzags down from the top edge; the full bolt strikes: a thick jagged white core with an electric blue and violet glow outline and three or four forked branches; one frame where the bolt and a bright white burst at the impact point are at their brightest; the bolt flickers twice, changing its branches each time; at the impact point a burst of electric sparks flies out in arcs and short arcs of electricity crawl sideways along the ground; the bolt vanishes, leaving a glowing blue afterimage that fades; a few sparks and a small curl of dark smoke fade out until the frame is empty. True pixel art: crisp pixels on one even grid, hard edges, no anti-aliasing, no blur, no soft gradients, a limited palette of about 16 colours (white, pale cyan, electric blues, violets, two dark greys for the smoke). Background: flat solid pure green #00FF00 in every frame, nothing else. No text, no borders.
```

`pixel-art` `game-fx` `lightning`

**[查看本分类全部 106 条 →](categories/pixel-ui_zh.md)**

## 科普讲解动图

这里展示本分类最新的 12 条（共 26 条）。[查看全部 26 条 →](categories/explainers_zh.md)

### 1. 锅中水的热对流

<img src="gifs/heat-convection-pot-explainer.gif" alt="锅中水的热对流" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 2. 柠檬电池点亮小灯

<img src="gifs/lemon-battery-led-explainer.gif" alt="柠檬电池点亮小灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 3. 蜜蜂传粉

<img src="gifs/bee-pollination-flower-explainer.gif" alt="蜜蜂传粉" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

### 4. 雪花的六角生长

<img src="gifs/snowflake-hexagon-growth-explainer.gif" alt="雪花的六角生长" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat vector science illustration on a dark navy background: a tiny ice dot in the center grows into a six-armed snowflake, each arm extending outward at the same time and sprouting symmetrical side branches. Clean white and icy blue lines, minimal infographic style, fixed camera, no cuts, no zoom.
```

`science` `snowflake` `crystal` `explainer`

### 5. 地轴倾斜与四季

<img src="gifs/earth-axial-tilt-seasons.gif" alt="地轴倾斜与四季" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Simple flat diagram on a dark navy background: a glowing yellow Sun in the center and a tilted Earth circling it on a thin elliptical path, the Earth's axis staying pointed the same way so the lit half shifts between the northern and southern hemispheres. No text labels, fixed camera.
```

`earth` `seasons` `astronomy` `diagram`

### 6. 月相变化科普

<img src="gifs/moon-phases-orbit-explainer.gif" alt="月相变化科普" width="360">

<sub>16 帧 · 308×308 · 1.9s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
Simple flat diagram on a navy background with the Earth in the center and the Moon circling it, the sunlit half of the Moon shifting so its visible shape cycles from new to full and back.
```

`moon` `astronomy` `diagram` `science`

### 7. 磁感线形成过程

<img src="gifs/magnet-field-lines.gif" alt="磁感线形成过程" width="360">

<sub>16 帧 · 309×309 · 1.9s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Simple science diagram of a red and blue bar magnet on white paper: scattered iron filings slide into curved field lines from pole to pole, and four small compass needles around it turn to point along the lines. Labels "N" and "S" on the ends, clean textbook style.
```

`physics` `magnet` `science` `diagram`

### 8. 潜水艇上浮与下沉原理动画

<img src="gifs/submarine-dive-surface-explainer.gif" alt="潜水艇上浮与下沉原理动画" width="360">

<sub>8 帧 · 358×540 · 2.8s · GPT Image 2.6 (ChatGPT)</sub>

📌 **来源：** [谭世隆 on Zhihu](https://zhuanlan.zhihu.com/p/2102475589890454799)

**提示词**

```text
创建一个Gif，用动画的形式描绘潜水艇的上升与下沉的原理
```

`science` `submarine` `buoyancy` `diagram` `chinese`

### 9. 灯泡光晕明暗呼吸

<img src="gifs/light-bulb-halo-pulse.gif" alt="灯泡光晕明暗呼吸" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6 Flare</sub>

📌 **来源：** [@liangdabiao on GitHub](https://github.com/liangdabiao/whiteboard-teacher-video-motion/blob/HEAD/examples/sample/assets.json)

**提示词**

```text
A single centered minimalist light bulb, its soft golden halo gently pulsing brighter then dimmer, fixed camera, smooth even motion, every detail of the bulb stays identical across frames, ending exactly back at the starting pose for a seamless loop, clean flat pale background, no text, no logo
```

`explainer` `light-bulb` `minimal`

### 10. 烧杯漩涡鲁米诺化学发光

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

### 11. 大阪城建造过程

<img src="gifs/osaka-castle-construction.gif" alt="大阪城建造过程" width="360">

<sub>12 帧 · 358×358 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [@jammaru_lab on X](https://x.com/jammaru_lab/status/2118153279821787623)

**提示词**

```text
大阪城を建築する流れをGIFにして
```

`castle` `construction` `history` `process`

### 12. 水循环科普示意动图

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

**[查看本分类全部 26 条 →](categories/explainers_zh.md)**

## 节日与祝福

这里展示本分类最新的 12 条（共 24 条）。[查看全部 24 条 →](categories/holidays_zh.md)

### 1. 姜饼屋亮灯

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="姜饼屋亮灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 2. 门上花环铃铛摇响

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="门上花环铃铛摇响" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

### 3. 冬至汤圆

<img src="gifs/winter-solstice-tangyuan-bowl.gif" alt="冬至汤圆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Close-up of a white porcelain bowl of pink and white glutinous rice balls in clear sweet soup on a wooden table, a ceramic spoon slowly lifting one rice ball out of the soup while soft steam rises. Warm winter evening light, fixed camera, no cuts, no zoom.
```

`winter-solstice` `tangyuan` `chinese-festival` `steam`

### 4. 节日邮筒飞出信件

<img src="gifs/red-mailbox-holiday-letters.gif" alt="节日邮筒飞出信件" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Claymation scene of a small round red mailbox standing in fresh snow, its front flap popping open and three little white envelopes with red wax seals fluttering out and up into the falling snow. Warm cozy holiday lighting, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `mailbox` `claymation`

### 5. 纸星灯笼旋转发光

<img src="gifs/paper-star-lantern-glow-spin.gif" alt="纸星灯笼旋转发光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
A folded white paper star lantern hanging in a dark window, slowly rotating on its string, warm candlelight inside glowing through the paper and casting soft star-shaped shadows on the wall. Winter evening, fixed camera, no cuts, no zoom.
```

`lantern` `star` `holiday` `winter`

### 6. 玻璃彩球枝头摇摆

<img src="gifs/glass-bauble-branch-sway.gif" alt="玻璃彩球枝头摇摆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Close-up of a single deep red glass bauble hanging from a frosted pine branch, swaying gently side to side, warm string lights blurred into bokeh behind it, a small glint of light sliding across the glass surface. Cozy Christmas mood, fixed camera, no cuts, no zoom.
```

`christmas` `ornament` `bauble` `holiday`

### 7. 圣诞饼干撒糖粒

<img src="gifs/christmas-cookie-sprinkle-shake.gif" alt="圣诞饼干撒糖粒" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Top-down view of a star-shaped sugar cookie with white icing on a red checkered cloth, colorful sprinkles falling from above and bouncing onto the icing. Fixed camera, no cuts, no zoom.
```

`christmas` `cookie` `baking` `holiday`

### 8. 七烛台烛光

<img src="gifs/kinara-candles-glow.gif" alt="七烛台烛光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Flat warm illustration of a wooden candle holder with seven candles, three red, one black and three green, standing on a woven mat; the flames flicker softly and a gentle golden glow pulses on the wall behind. Fixed camera, no cuts, no zoom, no text.
```

`kwanzaa` `candles` `holiday` `warm`

### 9. 新年仙女棒画爱心

<img src="gifs/new-year-sparkler-heart.gif" alt="新年仙女棒画爱心" width="360">

<sub>9 帧 · 414×414 · 1.4s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
A gloved hand holding a lit sparkler against a black night sky, tracing a glowing golden heart in the air with bright sparks scattering from the tip.
```

`new year` `sparkler` `heart` `night`

### 10. 黏土雪人挥手

<img src="gifs/clay-snowman-scarf-wave.gif" alt="黏土雪人挥手" width="360">

<sub>16 帧 · 309×309 · 2.2s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
A round clay snowman with a knitted red scarf and a carrot nose standing on soft snow, lifting one twig arm to wave hello while the scarf tail flutters in a light breeze.
```

`snowman` `clay` `winter` `greeting`

### 11. 剪纸雪花彩带摇摆

<img src="gifs/paper-snowflake-garland-sway.gif" alt="剪纸雪花彩带摇摆" width="360">

<sub>16 帧 · 307×306 · 1.9s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
A string of white cut-paper snowflakes hanging across a dark blue wall, the garland swaying gently side to side while the snowflakes slowly spin on their threads.
```

`winter` `paper craft` `snowflake` `decoration`

### 12. 礼花筒喷彩纸

<img src="gifs/party-popper-confetti-burst.gif" alt="礼花筒喷彩纸" width="360">

<sub>16 帧 · 308×308 · 1.9s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A striped paper party popper on a deep navy background bursts open, shooting colorful confetti and curly streamers that drift slowly back down, no text.
```

`new year` `party` `confetti` `celebration`

**[查看本分类全部 24 条 →](categories/holidays_zh.md)**

## 电商与产品展示

这里展示本分类最新的 12 条（共 26 条）。[查看全部 26 条 →](categories/product_zh.md)

### 1. 镜头光圈叶片开合

<img src="gifs/camera-lens-aperture-blades-close.gif" alt="镜头光圈叶片开合" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Front close-up product shot of a black camera lens on a dark grey background, the metal aperture blades inside slowly close from wide open to a small hexagon and then open back up, a soft studio highlight sliding across the front glass. Sleek, minimal, high contrast, fixed camera, no cuts, no zoom.
```

`camera` `lens` `aperture` `product` `tech`

### 2. 细嘴壶手冲咖啡

<img src="gifs/gooseneck-kettle-pour-over-drip.gif" alt="细嘴壶手冲咖啡" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Minimal product shot of a matte black gooseneck kettle pouring a thin steady stream of hot water in a slow circle into a white ceramic pour-over dripper on a clear glass carafe, coffee drips into the carafe below and a little steam rises. Warm beige studio background, soft side light, photorealistic, fixed camera, no cuts, no zoom.
```

`product` `coffee` `kettle` `pour-over`

### 3. 香薰机喷雾

<img src="gifs/amber-glass-diffuser-mist.gif" alt="香薰机喷雾" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Product shot of an amber glass essential oil diffuser with a light wood base on a linen-covered shelf, a soft column of white mist rising and curling from its top while a warm glow pulses in the base. Calm spa mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`product` `diffuser` `home` `mist`

### 4. 毛线帽转台展示

<img src="gifs/knit-beanie-pompom-turntable.gif" alt="毛线帽转台展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Clean product shot of a chunky cream knit beanie with a fluffy oatmeal pom-pom slowly rotating on a light grey turntable, the pom-pom bouncing gently with each turn. Soft diffused studio light, plain warm grey background, fixed camera, no cuts, no zoom.
```

`product` `beanie` `knitwear` `turntable`

### 5. 钢笔转台墨滴

<img src="gifs/fountain-pen-turntable-ink-drop.gif" alt="钢笔转台墨滴" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Clean product shot of a navy blue fountain pen with a gold nib lying on a slowly rotating white turntable, a single drop of ink forming at the nib tip and falling onto a sheet of cream paper. Soft studio lighting, fixed camera, no cuts, no zoom.
```

`pen` `stationery` `product` `turntable`

### 6. 保温杯冰块碰撞

<img src="gifs/insulated-tumbler-ice-clink.gif" alt="保温杯冰块碰撞" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Clean product shot of a sage green stainless steel tumbler on a light stone pedestal, ice cubes dropping into it from above with small water droplets splashing, condensation beads forming on the sides. Studio lighting, fixed camera, no cuts, no zoom.
```

`tumbler` `drinkware` `product` `ice`

### 7. 玻璃香薰蜡烛跳动

<img src="gifs/glass-candle-jar-flicker.gif" alt="玻璃香薰蜡烛跳动" width="360">

<sub>16 帧 · 309×309 · 1.9s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
A frosted amber glass candle jar with a blank cream label on a light oak table, the flame flickering softly and casting a warm glow that pulses on the wall behind it.
```

`candle` `product` `home decor` `warm light`

### 8. 无线充电座光圈脉动

<img src="gifs/wireless-charger-ring-glow.gif" alt="无线充电座光圈脉动" width="360">

<sub>9 帧 · 412×414 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A smartphone resting on a round white wireless charging pad on a light oak desk, a soft blue ring of light pulsing around the edge of the pad, clean studio lighting.
```

`charger` `wireless` `tech` `product`

### 9. 哑光黑咖啡杯冒热气

<img src="gifs/matte-black-mug-steam.gif" alt="哑光黑咖啡杯冒热气" width="360">

<sub>18 帧 · 438×386 · 4.1s · GPT Image 2.6</sub>

📌 **来源：** [@mokhames1987 on X](https://x.com/mokhames1987/status/2127035059010163064)

**提示词**

```text
A matte black coffee mug on a wooden table, steam rising slowly.
```

`mug` `coffee` `steam` `product`

### 10. 智能音箱光环呼吸

<img src="gifs/smart-speaker-ring-pulse.gif" alt="智能音箱光环呼吸" width="360">

<sub>16 帧 · 309×309 · 1.9s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A tall hexagonal smart speaker made of dark walnut wood with a brass top stands on a light oak shelf; a thin ring of warm amber light around its top pulses and travels in a circle as if listening, then fades back to a soft glow. Minimal Scandinavian interior, product photography, fixed camera.
```

`smart speaker` `tech` `product` `glow`

### 11. 口红旋出展示

<img src="gifs/lipstick-twist-up-product.gif" alt="口红旋出展示" width="360">

<sub>9 帧 · 414×413 · 1.6s · gpt-image-2.6 · 生成于 2026-11-30</sub>

**提示词**

```text
A matte gold lipstick tube stands on a blush pink podium; the cap lifts away and the deep red bullet smoothly twists up, catching a soft highlight. Clean studio product shot, pastel background, fixed camera.
```

`lipstick` `cosmetics` `product` `beauty`

### 12. 双肩包拉链拉开

<img src="gifs/backpack-zipper-reveal.gif" alt="双肩包拉链拉开" width="360">

<sub>9 帧 · 414×413 · 1.4s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
A forest green canvas backpack stands upright on a light grey studio floor; its front pocket zipper pull slides across and the pocket opens to reveal a bright orange lining. Clean e-commerce product photography, soft shadow.
```

`backpack` `fashion` `product-shot` `ecommerce`

**[查看本分类全部 26 条 →](categories/product_zh.md)**

## 美食饮品

这里展示本分类最新的 12 条（共 25 条）。[查看全部 25 条 →](categories/food_zh.md)

### 1. 烤红薯掰开冒热气

<img src="gifs/roasted-sweet-potato-split-steam.gif" alt="烤红薯掰开冒热气" width="360">

<sub>32 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Close view of a roasted sweet potato with dark caramelized skin resting on brown paper on a wooden table, two hands in grey knit gloves gently break it in half to reveal bright orange fluffy flesh, and a soft swirl of steam rises from the middle. Warm winter street-food mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`sweet potato` `street food` `winter` `steam` `food`

### 2. 热红酒搅拌香料

<img src="gifs/mulled-wine-orange-star-anise-stir.gif" alt="热红酒搅拌香料" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Glass mug of deep red mulled wine on a wooden table with an orange slice, a star anise and a cinnamon stick floating on top, a cinnamon stick slowly stirs the drink in a circle and the orange slice turns with the swirl while steam rises. Warm candlelit background with soft bokeh, cozy food photography, fixed camera, no cuts, no zoom.
```

`food` `drink` `winter` `mulled-wine`

### 3. 吉事果撒肉桂糖

<img src="gifs/churros-cinnamon-sugar-dust.gif" alt="吉事果撒肉桂糖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Three golden ridged churros on brown paper next to a small cup of chocolate sauce, a sprinkle of cinnamon sugar falling from above and settling on the churros in a glittering shower. Warm cafe lighting, close-up, fixed camera, no cuts, no zoom.
```

`food` `churros` `dessert` `sugar`

### 4. 草莓大福切开

<img src="gifs/strawberry-daifuku-knife-cut.gif" alt="草莓大福切开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Close-up of a round white strawberry daifuku on a small black slate plate, a knife slicing slowly down through the middle and the two halves parting to reveal a whole red strawberry wrapped in smooth red bean paste. Soft natural light, fixed camera, no cuts, no zoom.
```

`food` `mochi` `japanese-dessert` `strawberry`

### 5. 芝士火锅蘸面包

<img src="gifs/cheese-fondue-bread-dip.gif" alt="芝士火锅蘸面包" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Small cast iron fondue pot of bubbling melted cheese, a cube of bread on a long fork dipping in and lifting out with a stretchy cheese string, gentle bubbles popping on the surface. Cozy cabin table, warm light, fixed camera, no cuts, no zoom.
```

`fondue` `cheese` `winter` `food`

### 6. 肉桂卷淋糖霜

<img src="gifs/cinnamon-roll-icing-drizzle.gif" alt="肉桂卷淋糖霜" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Fresh cinnamon roll on a small ceramic plate, thick white icing drizzling from a spoon above in a slow ribbon and spreading into the swirls, light steam rising. Warm morning light on a wooden table, fixed camera, no cuts, no zoom.
```

`cinnamon-roll` `pastry` `icing` `food`

### 7. 鸳鸯火锅翻滚

<img src="gifs/hotpot-broth-bubble.gif" alt="鸳鸯火锅翻滚" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Overhead view of a split hot pot, one side red chili broth and the other clear mushroom broth, both bubbling steadily while chopsticks dip a slice of mushroom in and lift it out. Fixed camera, no cuts, no zoom.
```

`hotpot` `soup` `chinese food` `steam`

### 8. 华夫饼黄油融化

<img src="gifs/waffle-butter-melt.gif" alt="华夫饼黄油融化" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Close-up of a golden square waffle on a white plate, a cube of butter on top slowly melting and running into the grid pockets while thin steam rises. Soft morning light, fixed camera, no cuts, no zoom.
```

`waffle` `breakfast` `butter` `food`

### 9. 草莓蘸巧克力

<img src="gifs/strawberry-chocolate-dip.gif" alt="草莓蘸巧克力" width="360">

<sub>16 帧 · 309×309 · 2.2s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
A fresh strawberry held by its stem dipping into a bowl of glossy melted dark chocolate, rising back out coated and shiny with a slow drip falling from the tip.
```

`strawberry` `chocolate` `dessert` `close-up`

### 10. 筷子夹起拉面

<img src="gifs/ramen-bowl-chopstick-lift.gif" alt="筷子夹起拉面" width="360">

<sub>16 帧 · 309×299 · 2.2s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
A steaming bowl of ramen with a soft-boiled egg and green onions on a wooden counter, a pair of chopsticks lifting a bundle of noodles up from the broth as steam rises.
```

`ramen` `noodles` `steam` `japanese food`

### 11. 热红酒冒热气

<img src="gifs/mulled-wine-cinnamon-steam.gif" alt="热红酒冒热气" width="360">

<sub>9 帧 · 414×414 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A clear glass mug of mulled wine with an orange slice and a cinnamon stick, steam curling up from the cup beside a frosty window with snow falling outside.
```

`mulled wine` `winter` `drink` `steam`

### 12. 松饼淋枫糖浆

<img src="gifs/pancake-stack-syrup-drip.gif" alt="松饼淋枫糖浆" width="360">

<sub>9 帧 · 414×400 · 1.6s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A tall stack of fluffy golden pancakes topped with a melting pat of butter on a white plate, amber maple syrup slowly dripping down the sides.
```

`pancake` `syrup` `breakfast` `food`

**[查看本分类全部 25 条 →](categories/food_zh.md)**

## 动态头像

这里展示本分类最新的 12 条（共 23 条）。[查看全部 23 条 →](categories/avatars_zh.md)

### 1. 戴毛球帽的北极兔

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="戴毛球帽的北极兔" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 2. 戴护耳帽的猞猁头像

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="戴护耳帽的猞猁头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 3. 围巾刺猬喝热饮头像

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="围巾刺猬喝热饮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 4. 耳廓狐耳罩眨眼头像

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="耳廓狐耳罩眨眼头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

### 5. 仓鼠厨师帽点头头像

<img src="gifs/hamster-chef-hat-nod-avatar.gif" alt="仓鼠厨师帽点头头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Round golden hamster in a tall white chef hat, head and shoulders centered on a warm peach background, nodding happily twice with its cheeks puffing out, the hat wobbling. Soft 3D clay style, fixed camera, no cuts, no zoom.
```

`hamster` `chef` `avatar` `nod`

### 6. 变色龙毛线帽头像

<img src="gifs/chameleon-beanie-color-shift-avatar.gif" alt="变色龙毛线帽头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Cute chibi chameleon wearing a mustard knit beanie, head and shoulders centered on a soft mint background, its skin slowly shifting from green to coral to teal while its big round eyes swivel left and right. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`chameleon` `avatar` `color-shift` `cute`

### 7. 戴手套挥手的雪豹

<img src="gifs/snow-leopard-mitten-wave-avatar.gif" alt="戴手套挥手的雪豹" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Round-faced chibi snow leopard wearing red knitted mittens, waving one paw hello and blinking, with soft snowflakes drifting behind it on a pale blue background. Flat cartoon avatar, fixed camera, no cuts, no zoom.
```

`snow leopard` `avatar` `winter` `wave`

### 8. 戴耳机点头的考拉

<img src="gifs/koala-headphones-nod-avatar.gif" alt="戴耳机点头的考拉" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Cute chibi koala wearing chunky yellow headphones, eyes closed, nodding its head to a beat with a small smile, centered on a mint green circle background. Flat cartoon style, fixed camera, no cuts, no zoom.
```

`koala` `avatar` `music` `cute`

### 9. 贝雷帽柯基画家头像

<img src="gifs/corgi-beret-artist-avatar.gif" alt="贝雷帽柯基画家头像" width="360">

<sub>9 帧 · 414×414 · 1.4s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
Circular profile avatar of a corgi wearing a tilted mustard beret on a soft lavender background, head and shoulders framed, ears perking up as it tilts its head and blinks.
```

`corgi` `avatar` `dog` `beret`

### 10. 围巾企鹅眨眼头像

<img src="gifs/penguin-scarf-wink-avatar.gif" alt="围巾企鹅眨眼头像" width="360">

<sub>9 帧 · 413×414 · 1.3s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
Circular profile avatar of a chubby penguin wearing a striped mint scarf on a pale peach background, head and shoulders framed, giving a playful one-eye wink and a small smile.
```

`penguin` `avatar` `wink` `winter`

### 11. 戴耳罩的小羊歪头

<img src="gifs/sheep-earmuffs-head-tilt-avatar.gif" alt="戴耳罩的小羊歪头" width="360">

<sub>8 帧 · 412×410 · 1.1s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A fluffy white sheep with a dark face and fuzzy lavender earmuffs, head-and-shoulders portrait on a pale yellow circle, tilting its head to one side and back.
```

`sheep` `avatar` `earmuffs` `winter`

### 12. 戴毛线帽的北极熊头像

<img src="gifs/polar-bear-cub-beanie-avatar.gif" alt="戴毛线帽的北极熊头像" width="360">

<sub>8 帧 · 412×414 · 1.4s · gpt-image-2.6 · 生成于 2026-12-01</sub>

**提示词**

```text
A round, fluffy polar bear cub wearing a knitted teal beanie with a pom-pom, head-and-shoulders portrait centered on a soft pink circle, blinking slowly and giving a small smile.
```

`polar bear` `avatar` `beanie` `cute`

**[查看本分类全部 23 条 →](categories/avatars_zh.md)**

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
