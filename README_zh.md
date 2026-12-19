# Awesome AI GIF Prompts · 797+ 个案例

[English](README.md) · **简体中文**

![prompts](https://img.shields.io/badge/prompts-797-ff713a) ![model](https://img.shields.io/badge/model-GPT%20Image%202.6-8a63d2) ![updated](https://img.shields.io/badge/updated-2026--12--19-2ea44f) ![license](https://img.shields.io/badge/license-CC%20BY%204.0-2bb3a3) [![awesome](https://awesome.re/badge.svg)](https://awesome.re)

精选 **AI 直出 GIF 动图** 提示词合集：表情包、反应图、快闪、品牌动效、氛围循环、像素风。自有示例都是用所列提示词原样生成的，未做任何后期修改；社区精选标注了来源并署名作者。

> 🔄 **每日更新**：几乎每天新增 10 条我们实测的提示词，外加最多 10 条标注来源的 X 与网络社区精选，最近更新：**2026-12-19**。点 ⭐ Star 或 👀 Watch 第一时间看到新案例。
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
- [表情包与贴纸](#表情包与贴纸) · 256 条提示词
- [快闪与品牌动效](#快闪与品牌动效) · 100 条提示词
- [氛围循环动画](#氛围循环动画) · 175 条提示词
- [像素风与界面动效](#像素风与界面动效) · 112 条提示词
- [科普讲解动图](#科普讲解动图) · 31 条提示词
- [节日与祝福](#节日与祝福) · 30 条提示词
- [电商与产品展示](#电商与产品展示) · 33 条提示词
- [美食饮品](#美食饮品) · 32 条提示词
- [动态头像](#动态头像) · 28 条提示词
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

这里展示本分类最新的 12 条（共 256 条）。[查看全部 256 条 →](categories/stickers_zh.md)

### 1. 毛衣小獾吹热茶贴纸

<img src="gifs/badger-sweater-tea-blow-sticker.gif" alt="毛衣小獾吹热茶贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A cute flat-illustrated badger wearing round glasses and a knitted red sweater holds a warm ceramic mug with both paws, gently blowing steam away and squinting with a happy smile, centered on a plain warm cream background, fixed camera, no cuts, no zoom.
```

`badger` `tea` `sticker` `cozy` `cute`

### 2. 白兔摘耳扔掉「我不想听」

<img src="gifs/bunny-ears-toss-not-listening.gif" alt="白兔摘耳扔掉「我不想听」" width="360">

<sub>16 帧 · 384×384 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [@@PixVerse_JP on X](https://x.com/PixVerse_JP/status/2129093459827126292)

**提示词**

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

### 3. 浣熊修复古收音机弹弹簧

<img src="gifs/raccoon-retro-radio-repair.gif" alt="浣熊修复古收音机弹弹簧" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-raccoon-radio-repair/README.md)

**提示词**

```text
A tiny raccoon mechanic in red overalls flips two toggles on a retro tabletop radio; the amber dial flickers, a spring pops up, and the raccoon catches it and resets. Risograph grain with violet shadows and acid-yellow highlights. Static square framing, one readable burst of activity, no lettering, short looping GIF.
```

`raccoon` `radio` `risograph` `retro` `sticker`

### 4. 羊毛毡狐獴回头瞪眼反应图

<img src="gifs/meerkat-burrow-double-take.gif" alt="羊毛毡狐獴回头瞪眼反应图" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-meerkat-double-take/README.md)

**提示词**

```text
A felted meerkat with a turquoise scarf peers from a terracotta burrow against a peach studio background. Its ears perk, it glances right, then snaps its gaze back with wide eyes before relaxing into the opening pose. Handcrafted wool fibers, medium close-up, no question marks or captions, short looping reaction GIF.
```

`meerkat` `felt` `reaction` `double take` `sticker`

### 5. 雪地天使小兔贴纸

<img src="gifs/snow-angel-bunny-sticker.gif" alt="雪地天使小兔贴纸" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-16</sub>

**提示词**

```text
A chubby white bunny lies on its back in fresh snow and sweeps its arms and legs up and down, leaving a snow-angel shape, then giggles, cute chibi sticker style with a thick white outline on a pale blue background, fixed camera, no cuts, no zoom.
```

`bunny` `snow` `sticker` `winter`

### 6. 刺猬滚雪球

<img src="gifs/hedgehog-snowball-roll-grow-sticker.gif" alt="刺猬滚雪球" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
A chibi sticker of a tiny hedgehog in green mittens pushing a snowball across the frame, the snowball grows bigger until it gently bumps back and the hedgehog peeks around it, flat bold outline illustration on a soft lavender background, fixed camera, no cuts, no zoom.
```

`hedgehog` `snowball` `funny` `sticker`

### 7. 打喷嚏的小鸭

<img src="gifs/duckling-sneeze-scarf-fly-sticker.gif" alt="打喷嚏的小鸭" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
A chibi sticker of a fluffy yellow duckling in an oversized red scarf, it scrunches its face, sneezes hard so the scarf flips up over its head, then shakes it back down, bold outline flat illustration on a pale blue background, fixed camera, no cuts, no zoom.
```

`duckling` `sneeze` `winter` `sticker`

### 8. 猫咪疯狂敲键盘

<img src="gifs/cat-paw-keyboard-typing-sticker.gif" alt="猫咪疯狂敲键盘" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A chibi sticker of a round gray cat sitting at a tiny laptop, both front paws hammering the keyboard rapidly with tiny sparks and a sweat drop flying off, flat bold outline illustration on a pale yellow background, fixed camera, no cuts, no zoom.
```

`cat` `typing` `funny` `sticker`

### 9. 发抖捧着热可可的企鹅

<img src="gifs/penguin-hot-cocoa-shiver-sticker.gif" alt="发抖捧着热可可的企鹅" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A chibi sticker-style penguin in a red knitted hat holds a steaming mug of hot cocoa with both flippers, shivering side to side and puffing a little cloud of breath, flat pastel illustration on a soft pale blue background, fixed camera, no cuts, no zoom.
```

`penguin` `cocoa` `winter` `sticker`

### 10. 水豚泡柚子浴

<img src="gifs/capybara-yuzu-bath-sticker.gif" alt="水豚泡柚子浴" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A relaxed capybara sticker with a thick white outline sitting in a round wooden tub of steaming water, three yellow yuzu fruits bob slowly on the surface while the capybara closes its eyes and one yuzu balances on its head, wobbling gently. Soft flat illustration on a plain warm beige background, fixed camera, no cuts, no zoom.
```

`capybara` `sticker` `bath` `yuzu` `winter`

### 11. 小海豹雪地打滚

<img src="gifs/seal-pup-snow-roll-sticker.gif" alt="小海豹雪地打滚" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A chubby white seal pup sticker with a thick white outline, lying on a patch of snow against a flat pale blue background, it rolls over onto its back, wiggles its flippers happily, then rolls back onto its belly. Cute flat chibi illustration, subject centered, fixed camera, no cuts, no zoom.
```

`seal` `sticker` `chibi` `snow` `cute`

### 12. 浣熊被礼物丝带缠住

<img src="gifs/raccoon-ribbon-tangle-wiggle-sticker.gif" alt="浣熊被礼物丝带缠住" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Round cartoon raccoon sitting in the center of the frame, wrapped up in a long shiny red gift ribbon with a big bow on its head, wiggling side to side to get free until the ribbon loosens and it gives a sheepish grin. Flat sticker style with a thick white outline, soft cream background, fixed camera, no cuts, no zoom.
```

`raccoon` `gift` `ribbon` `christmas` `sticker`

**[查看本分类全部 256 条 →](categories/stickers_zh.md)**

## 快闪与品牌动效

这里展示本分类最新的 12 条（共 100 条）。[查看全部 100 条 →](categories/flash_zh.md)

### 1. 雪花球微光显现 ViNano

<img src="gifs/vinano-snowglobe-shimmer-reveal.gif" alt="雪花球微光显现 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A clear glass snow globe resting on a polished walnut base against a dark cozy backdrop; swirling white snowflakes part gently inside the dome to reveal the clean warm-gold 3D word "ViNano" floating centered inside, soft bokeh lights behind, fixed camera, no cuts, no zoom.
```

`vinano` `snow globe` `text reveal` `winter` `brand`

### 2. 可可奶泡 ViNano

<img src="gifs/vinano-cocoa-foam-letters.gif" alt="可可奶泡 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Top-down view of a mug of hot cocoa, marshmallows drift aside and the word "ViNano" gently forms in white foam on the surface while steam rises, warm cafe light, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `cocoa` `winter`

### 3. ViNano 擦霜显字

<img src="gifs/vinano-frost-wipe-window-reveal.gif" alt="ViNano 擦霜显字" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A frosted window glass fills the frame, a mittened hand wipes across it once, revealing the word "ViNano" glowing in warm golden light behind the glass, fixed camera, no cuts, no zoom.
```

`vinano` `text reveal` `frost` `winter`

### 4. 扫雪露出 ViNano

<img src="gifs/vinano-snow-brush-reveal.gif" alt="扫雪露出 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A top-down view of a smooth layer of fresh white snow covering a dark wooden board, a gloved hand sweeps across from left to right and brushes the snow away, revealing the word "ViNano" carved in clean bold letters underneath. Crisp winter daylight, fixed camera, no cuts, no zoom.
```

`brand` `logo reveal` `snow` `text` `winter`

### 5. ViNano 霓虹招牌亮起

<img src="gifs/vinano-neon-sign-flicker-on.gif" alt="ViNano 霓虹招牌亮起" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
A dark red brick wall at night with an unlit neon sign spelling the word "ViNano" in cursive letters, the sign flickers twice and then lights up in bright pink and cyan, casting a soft glow on the bricks, with a light snow falling in front. Moody urban look, fixed camera, no cuts, no zoom.
```

`neon` `sign` `brand` `logo reveal` `night`

### 6. 纸张折叠揭示 ViNano

<img src="gifs/vinano-paper-fold-reveal.gif" alt="纸张折叠揭示 ViNano" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
A square sheet of coral paper on a soft cream background folds open in two quick creases like origami, revealing the word "ViNano" printed in bold dark navy letters in the center, then a small paper star pops up beside it. Clean flat motion graphics style, soft shadows, fixed camera, no cuts, no zoom.
```

`brand` `logo-reveal` `paper` `motion-graphics`

### 7. 银色气球字感谢观看

<img src="gifs/silver-balloon-thank-you.gif" alt="银色气球字感谢观看" width="360">

<sub>30 帧 · 480×270 · 3.0s · Gemini</sub>

📌 **来源：** [@hanagekkou on X](https://x.com/hanagekkou/status/2123891691757416496)

**提示词**

```text
ピンク、水色、薄紫色、パステルカラーのグラデーションを背景にシャボン玉がフワフワと下から上へ浮かび上がる空間で「Thank you
 for watching」と銀色のバルーン文字が飛び出してきます
```

`thank-you` `balloon` `bubbles`

### 8. 面包店希伯来文霓虹招牌闪烁

<img src="gifs/hebrew-neon-bakery-sign.gif" alt="面包店希伯来文霓虹招牌闪烁" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [Cadabra AI on Cadabra AI Blog](https://www.livinginmovie.com/en/blog/how-to-make-gif-in-chatgpt)

**提示词**

```text
A seamless looping animated GIF of a glowing neon sign on a dark brick wall of a small bakery at night, photorealistic. The camera stays fixed. Only the neon moves: it flickers twice and then glows steady, and a soft pink and blue light pulses on the bricks. The last frame returns exactly to the first frame. The neon reads in big Hebrew letters, exactly: "יוצא מהתנור". Every Hebrew letter must be correct and read right to left. The text stays in the same position in every frame. No other text anywhere.
```

`neon` `sign` `text-in-gif` `hebrew` `night`

### 9. 平成时代象征社交动图

<img src="gifs/heisei-era-sns-gif.gif" alt="平成时代象征社交动图" width="360">

<sub>6 帧 · 480×480 · 1.3s · GPT Image 2.6</sub>

📌 **来源：** [@rem_rev on X](https://x.com/rem_rev/status/2118252486360498485)

**提示词**

```text
平成を象徴する何か。SNS向けのGIF画像を生成して下さい。
```

`heisei` `retro` `nostalgia` `social`

### 10. 戴围巾的橘色小熊吉祥物挥手

<img src="gifs/orange-bear-scarf-mascot.gif" alt="戴围巾的橘色小熊吉祥物挥手" width="360">

<sub>12 帧 · 358×358 · 2.2s · GPT Image 2.6</sub>

📌 **来源：** [牧牧的成長實驗室 on 方格子 vocus](https://vocus.cc/article/6aebf9a0fd8978000170526d)

**提示词**

```text
製作一張品牌吉祥物 GIF。角色是一隻圓潤、可愛的橘色小熊，戴著米白色圍巾，站在簡潔的淺色背景前。小熊慢慢揮手，露出友善笑容。保留品牌配色與角色比例，循環播放，背景固定。
```

`mascot` `bear` `brand`

### 11. 圆润机器人吉祥物欢迎挥手

<img src="gifs/robot-mascot-welcome-wave.gif" alt="圆润机器人吉祥物欢迎挥手" width="360">

<sub>12 帧 · 357×358 · 1.9s · GPT Image 2.6</sub>

📌 **来源：** [蘇柔瑋 on 數位時代 BusinessNext](https://www.bnext.com.tw/article/92943/chatgpt-gif-generator-prompts)

**提示词**

```text
請製作一張 GIF 動畫，一隻圓潤可愛的機器人吉祥物站在畫面中央，先微笑眨眼，再抬起右手向觀眾揮手，最後恢復站立姿勢。使用柔和的藍白配色、簡潔 3D 插畫風格，背景灰白。保持角色造型、配色及身體比例一致，鏡頭固定，製作可以無縫循環的動畫。
```

`mascot` `brand` `3d`

### 12. “ON AIR”霓虹灯与音量表闪动

<img src="gifs/on-air-neon-meter-pulse.gif" alt="“ON AIR”霓虹灯与音量表闪动" width="360">

<sub>9 帧 · 480×270 · 1.6s · GPT Image 2.6</sub>

📌 **来源：** [Fuxuan Guo on ChatCut Blog](https://chatcut.io/blog/gpt-image-2-6)

**提示词**

```text
Locked tripod close-up shot through a dark midnight recording studio glass booth window, 16:9 looping animation. Inside the dark acoustic booth, a sleek red neon sign reading 'ON AIR' above a minimal 4-bar digital LED audio level meter pulses in a clean seamless cycle: frame 1 starts at a soft dim crimson resting glow with four low blue meter bars, frames 3 to 6 flare into a bright vermilion neon halo with warm glass reflections while the LED bars jump into yellow and red peaks, and frames 7 to 9 settle smoothly back to the exact dim resting glow and four blue bars of frame 1. Condenser microphone silhouette and studio headphones in foreground stay completely still.
```

`neon` `studio` `text`

**[查看本分类全部 100 条 →](categories/flash_zh.md)**

## 氛围循环动画

这里展示本分类最新的 12 条（共 175 条）。[查看全部 175 条 →](categories/loops_zh.md)

### 1. 雪夜温泉漂浮木桶

<img src="gifs/onsen-wooden-bucket-steam-loop.gif" alt="雪夜温泉漂浮木桶" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
An outdoor stone hot spring pool at winter dusk where a small hinoki wooden bucket bobs gently on the dark rippling water, soft white steam curls upward and light snowflakes drift down past snowy rocks, calm painterly illustration, fixed camera, no cuts, no zoom.
```

`onsen` `hot spring` `winter` `steam` `loop`

### 2. 素描本蓝笔涂鸦自行车绕圈

<img src="gifs/sketchbook-bicycle-doodle-ride.gif" alt="素描本蓝笔涂鸦自行车绕圈" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-sketchbook-bicycle/README.md)

**提示词**

```text
A sketchbook close-up with a simple cobalt pen doodle of a tiny bicycle. The wheels start spinning and a pennant flutters, then the bicycle rides in one small circle on the page and returns to its original outline. Keep the paper and camera fixed, no hands or text, whimsical looping animation.
```

`sketchbook` `doodle` `bicycle` `pen` `loop`

### 3. 沙漠玻璃温室昼夜光影循环

<img src="gifs/desert-greenhouse-day-night.gif" alt="沙漠玻璃温室昼夜光影循环" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-greenhouse-day-to-night/README.md)

**提示词**

```text
Seen from outside, a tiny steel-framed desert greenhouse holds several tall cacti. Pink dawn sweeps into turquoise afternoon glass, then deep violet night with a single interior grow lamp and back to dawn. Fixed wide composition and architecture, softly textured gouache, smooth light changes in a brief ambient loop, no text.
```

`greenhouse` `desert` `day to night` `gouache` `loop`

### 4. 红顶天文台四种天色循环

<img src="gifs/observatory-four-skies-loop.gif" alt="红顶天文台四种天色循环" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-observatory-weather-cycle/README.md)

**提示词**

```text
A small red-domed observatory on a rocky bluff against a locked circular composition, illustrated as colored pencil over paper. Clouds give way to a shower, dawn rainbow, clear starry sky and then back to drifting clouds. Preserve the building and horizon in every frame. Soft weather transitions in a short square loop.
```

`observatory` `weather` `colored pencil` `loop`

### 5. 冰湖钓鱼小屋

<img src="gifs/ice-fishing-hut-smoke-loop.gif" alt="冰湖钓鱼小屋" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A small orange ice fishing hut stands on a frozen lake at dusk, thin smoke curls from its chimney and its window glows, light snow drifts down, pine shoreline in the distance, calm flat illustration, fixed camera, no cuts, no zoom.
```

`ice fishing` `lake` `winter` `loop`

### 6. 雪山缆车

<img src="gifs/cable-car-snow-peaks-loop.gif" alt="雪山缆车" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A small red cable car glides slowly along its wire above snowy pine slopes, its window lights glowing and light snow falling, distant blue peaks behind, calm flat illustration, fixed camera, no cuts, no zoom.
```

`cable car` `mountain` `snow` `loop`

### 7. 发光水母脉动

<img src="gifs/jellyfish-lamp-glow-pulse-loop.gif" alt="发光水母脉动" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A translucent jellyfish with long trailing tentacles pulses gently up and down in the dark ocean, its bell glowing soft violet and cyan in rhythm, tiny plankton specks drifting, minimal elegant illustration, fixed camera, no cuts, no zoom.
```

`jellyfish` `ocean` `glow` `loop`

### 8. 提灯狐狸雪夜漫步

<img src="gifs/fox-lantern-snow-walk-loop.gif" alt="提灯狐狸雪夜漫步" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A small orange fox carrying a glowing paper lantern trots in place at the center of a quiet snowy forest at night while soft snowflakes drift down, flat storybook illustration, warm lantern glow against deep blue trees, fixed camera, no cuts, no zoom.
```

`fox` `lantern` `snow` `night` `loop`

### 9. 冰湖营地上空的极光

<img src="gifs/aurora-frozen-lake-tent-loop.gif" alt="冰湖营地上空的极光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A wide night scene of a small glowing orange tent on a frozen lake, with green and violet aurora ribbons slowly waving across a starry sky and their reflection shimmering faintly on the ice. Calm stylized digital painting, fixed camera, no cuts, no zoom.
```

`aurora` `night` `tent` `winter` `cinemagraph`

### 10. 冰洞光影流动

<img src="gifs/ice-cave-light-ripple-loop.gif" alt="冰洞光影流动" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Wide view inside a glowing blue glacier ice cave, sunlight filtering through the translucent ice ceiling creates slow shimmering ripples of light across the frozen walls, while a few tiny ice crystals float and sparkle in the air. Calm, serene, cinematic, fixed camera, no cuts, no zoom.
```

`ice cave` `glacier` `ambient` `winter` `loop`

### 11. 灯笼小巷落雪

<img src="gifs/lantern-snowy-alley-loop.gif" alt="灯笼小巷落雪" width="360">

<sub>24 帧 · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Quiet narrow stone alley at night lined with small wooden shops, warm paper lanterns hanging along the eaves glow and sway slightly while gentle snow falls steadily through the lantern light. Deep blue night tones with warm orange highlights, painterly illustration, tall vertical composition, fixed camera, no cuts, no zoom.
```

`loop` `snow` `night` `lanterns`

### 12. 冰瀑滴水

<img src="gifs/frozen-waterfall-icicle-drip-loop.gif" alt="冰瀑滴水" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Wide shot of a small frozen waterfall in a snowy forest, long blue-white icicles hanging from a rocky ledge, single water drops falling from the icicle tips into a dark half-frozen pool below while light snow drifts down. Quiet blue winter morning, fixed camera, no cuts, no zoom.
```

`winter` `ice` `waterfall` `nature`

**[查看本分类全部 175 条 →](categories/loops_zh.md)**

## 像素风与界面动效

这里展示本分类最新的 12 条（共 112 条）。[查看全部 112 条 →](categories/pixel-ui_zh.md)

### 1. 像素雷达扫描 UI 图标

<img src="gifs/pixel-radar-sweep-blip-icon.gif" alt="像素雷达扫描 UI 图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Retro 16-bit pixel art UI icon of a round dark-green radar screen centered on a deep navy background; a bright neon-green sweep line rotates steadily clockwise over the grid, lighting up two tiny glowing target blips that softly fade, crisp square pixels, no text, fixed camera, no cuts, no zoom.
```

`pixel art` `radar` `ui` `icon` `retro`

### 2. 像素黄昏温室旋转洒水器

<img src="gifs/pixel-greenhouse-sprinkler.gif" alt="像素黄昏温室旋转洒水器" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-pixel-greenhouse-sprinkler/README.md)

**提示词**

```text
A cozy pixel-art greenhouse at dusk: mint roof panes, terra-cotta pots and a tiny sprinkler rotating above a shelf of seedlings. The sprinkler sprays a few bright pixels in two directions and returns to its first angle. Stable scene, limited 16-bit palette, crisp square pixels, no text, seamless loop.
```

`pixel art` `greenhouse` `sprinkler` `16-bit` `loop`

### 3. 像素降雪天气图标

<img src="gifs/pixel-snow-day-weather-icon.gif" alt="像素降雪天气图标" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Pixel art weather app icon, a puffy white cloud bobs gently while small square snowflakes fall beneath it and a temperature number blinks, dark blue rounded-square background, fixed camera, no cuts, no zoom.
```

`pixel art` `weather` `icon` `snow`

### 4. 像素礼盒开奖

<img src="gifs/pixel-gift-box-loot-open.gif" alt="像素礼盒开奖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
Pixel art game reward screen, a wrapped gift box shakes twice, its lid bursts open and a golden star and three coins fly upward with sparkles, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `gift` `reward` `game ui`

### 5. 像素圣诞树闪灯

<img src="gifs/pixel-christmas-tree-lights-blink.gif" alt="像素圣诞树闪灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A 16-bit pixel art Christmas tree with red, yellow and blue string lights that blink in alternating patterns, a star on top twinkling, small pixel snow falling on a dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `christmas` `lights` `8-bit`

### 6. 像素篝火烤棉花糖

<img src="gifs/pixel-campfire-marshmallow-roast.gif" alt="像素篝火烤棉花糖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A 16-bit pixel art scene of a small fox sitting by a crackling campfire in a snowy forest at night, holding a marshmallow on a stick over the flames; the fire flickers, sparks float upward, and the marshmallow slowly turns golden brown. Limited color palette, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel art` `campfire` `fox` `16-bit` `cozy`

### 7. 像素暖风机升温进度

<img src="gifs/pixel-heater-warmup-meter.gif" alt="像素暖风机升温进度" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Pixel art scene of a small retro space heater on a wooden floor beside a shivering pixel cat, the heater coils glow from dark red to bright orange while a pixel temperature meter on the right fills up block by block from blue to red, and the cat stops shivering and curls up happily. 16-bit game style, dark navy background, fixed camera, no cuts, no zoom.
```

`pixel art` `heater` `progress bar` `cat` `winter`

### 8. 像素雪球加载条

<img src="gifs/pixel-snowball-loading-bar.gif" alt="像素雪球加载条" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Pixel art loading screen: a tiny yeti kid in a blue scarf stands on the left, rolls a snowball and throws it to the right, and the snowball lands on a white pixel loading bar that fills up one block further. Dark navy background, 16-bit retro game style, crisp pixels, fixed camera, no cuts, no zoom.
```

`pixel-art` `loading` `ui` `winter`

### 9. 像素风冰湖滑冰

<img src="gifs/pixel-ice-skating-pond-loop.gif" alt="像素风冰湖滑冰" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
16-bit pixel art scene of a small frozen pond at night ringed by snowy pine trees, two tiny skaters in red and blue scarves gliding in a circle on the ice, snow falling and lamp posts glowing. Retro game style, fixed camera, no cuts, no zoom.
```

`pixel-art` `winter` `skating` `night`

### 10. 像素篝火旁熟睡的狐狸

<img src="gifs/pixel-campfire-sleeping-fox.gif" alt="像素篝火旁熟睡的狐狸" width="360">

<sub>15 帧 · 480×270 · 1.3s · GPT Image 2.6 Sunburst (API)</sub>

📌 **来源：** [useapi.net on useapi.net](https://useapi.net/docs/articles/gpt-image-2-6-gif-api)

**提示词**

```text
Looping pixel-art animation of a cozy campfire at night under a starry sky, flames flickering, sparks rising, a fox sleeping beside it
```

`pixel-art` `campfire` `fox` `night` `cozy`

### 11. 像素风日式奇幻城市

<img src="gifs/pixel-japanese-fantasy-city.gif" alt="像素风日式奇幻城市" width="360">

<sub>80 帧 · 480×270 · 8.0s · GPT-6.2 Astra (ChatGPT)</sub>

📌 **来源：** [@leo114119 on X](https://x.com/leo114119/status/2123062551923798110)

**提示词**

```text
生成一个日式奇幻城市动画 GIF，像素艺术，超精细，超高质量，画面惊艳，整体协调统一且完美
```

`pixel-art` `city` `japanese` `fantasy` `minimal-prompt`

### 12. 黑曜石火焰剑光标

<img src="gifs/obsidian-sword-flame-cursor.gif" alt="黑曜石火焰剑光标" width="360">

<sub>14 帧 · 480×480 · 1.3s · GPT Image 2.6 Flare (sprite sheet to GIF)</sub>

📌 **来源：** [wuyoscar (after a workflow by @hAru_mAki_ch) on GitHub](https://github.com/wuyoscar/GPT-Image2-Skill/blob/HEAD/skills/gpt-image/references/gallery-gaming.md)

**提示词**

```text
An animation sprite sheet for a fantasy desktop cursor, inspired by a flaming-sword mouse pointer. Exactly 8 frames in a 4-column by 2-row uniform grid, read left to right then top to bottom. Canvas 2048 by 1024, each cell exactly 512 by 512. Transparent background, no gutters, no borders, no text, no labels. In every cell the same small ornate obsidian sword points diagonally toward the upper-left. Its sharp tip is fixed at cell coordinate (100,100), blade geometry and position identical in every frame. Bright amber and electric-blue flame curls around the blade, progressing smoothly through eight phases and returning to the initial shape at the loop boundary. The blade stays still; only flames, a few sparks and reflected light move. Keep all effects within the middle 360 by 360 pixels of each cell. Crisp illustrated game-UI asset, luminous edges, convincing metallic highlights, strong silhouette, no character, no duplicate swords within a cell. Do not draw checkerboards; use actual transparency.
```

`cursor` `game-ui` `sprite-sheet`

**[查看本分类全部 112 条 →](categories/pixel-ui_zh.md)**

## 科普讲解动图

这里展示本分类最新的 12 条（共 31 条）。[查看全部 31 条 →](categories/explainers_zh.md)

### 1. 音叉振动与声波扩散

<img src="gifs/tuning-fork-sound-wave-explainer.gif" alt="音叉振动与声波扩散" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Clean flat vector science diagram on a soft off-white background showing a silver tuning fork centered horizontally; its prongs vibrate rapidly while neat blue-gray concentric compression wave rings ripple outward to both sides, no text labels, fixed camera, no cuts, no zoom.
```

`sound waves` `physics` `explainer` `diagram` `vector`

### 2. 月球引力与潮汐

<img src="gifs/moon-tides-pull-explainer.gif" alt="月球引力与潮汐" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Simple flat science diagram, the Moon slowly circles a blue Earth and a light blue ocean bulge stretches toward the Moon and follows it around, small arrows show the pull, clean white background, fixed camera, no cuts, no zoom.
```

`tides` `moon` `science` `diagram`

### 3. 温室效应示意

<img src="gifs/greenhouse-effect-heat-trap-explainer.gif" alt="温室效应示意" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
A clean flat science diagram of the Earth's surface under a thin atmosphere layer, yellow sunlight arrows pass down through it, red heat arrows rise from the ground and some bounce back down off the layer while the ground glows warmer, no text, fixed camera, no cuts, no zoom.
```

`science` `climate` `diagram` `explainer`

### 4. 地球昼夜交替科普

<img src="gifs/earth-day-night-terminator-explainer.gif" alt="地球昼夜交替科普" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A clean flat educational animation of the Earth rotating slowly in space with the sunlit half bright and the night half dark, a small pin marker on the surface moving from day into night, simple labels "Day" and "Night", fixed camera, no cuts, no zoom.
```

`earth` `rotation` `day night` `science`

### 5. 火山剖面：岩浆上升

<img src="gifs/volcano-magma-chamber-explainer.gif" alt="火山剖面：岩浆上升" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A clean flat cutaway diagram of a volcano on a light background: an orange magma chamber deep underground glows and pulses, magma rises steadily up the central vent, and small puffs of grey ash drift out of the crater at the top. Simple educational infographic style with no text labels, fixed camera, no cuts, no zoom.
```

> 💡 **技巧：** 图解类写明“不要文字标注”，可以避免视频模型生成乱码文字。

`volcano` `diagram` `science` `cutaway` `education`

### 6. 锅中水的热对流

<img src="gifs/heat-convection-pot-explainer.gif" alt="锅中水的热对流" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Clean flat science explainer illustration of a cutaway glass pot of water on a stove flame, seen from the side. Small red arrows rise up the middle of the water from the hot bottom, curve outward at the surface, turn blue and sink down along the sides, forming two steady circular loops while a few bubbles rise. Plain white background, simple labels "HOT" and "COOL", fixed camera, no cuts, no zoom.
```

`convection` `heat` `physics` `science` `explainer`

### 7. 柠檬电池点亮小灯

<img src="gifs/lemon-battery-led-explainer.gif" alt="柠檬电池点亮小灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Clean science explainer illustration of a halved lemon on a white desk with a copper strip and a zinc strip pushed into it, two wires leading to a small red LED. Little yellow dots flow along the wires in a loop and the LED glows brighter. Flat vector style with soft shadows, plain light grey background, fixed camera, no cuts, no zoom.
```

`explainer` `science` `electricity` `lemon`

### 8. 蜜蜂传粉

<img src="gifs/bee-pollination-flower-explainer.gif" alt="蜜蜂传粉" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat educational illustration of a honeybee landing on a large yellow flower in the center, golden pollen grains sticking to its fuzzy legs, then the bee lifting off toward a second flower on the right with small dotted arrows showing the path. Simple pastel colors, textbook diagram style, fixed camera, no cuts, no zoom.
```

`science` `bee` `pollination` `explainer`

### 9. 雪花的六角生长

<img src="gifs/snowflake-hexagon-growth-explainer.gif" alt="雪花的六角生长" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Flat vector science illustration on a dark navy background: a tiny ice dot in the center grows into a six-armed snowflake, each arm extending outward at the same time and sprouting symmetrical side branches. Clean white and icy blue lines, minimal infographic style, fixed camera, no cuts, no zoom.
```

`science` `snowflake` `crystal` `explainer`

### 10. 地轴倾斜与四季

<img src="gifs/earth-axial-tilt-seasons.gif" alt="地轴倾斜与四季" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Simple flat diagram on a dark navy background: a glowing yellow Sun in the center and a tilted Earth circling it on a thin elliptical path, the Earth's axis staying pointed the same way so the lit half shifts between the northern and southern hemispheres. No text labels, fixed camera.
```

`earth` `seasons` `astronomy` `diagram`

### 11. 月相变化科普

<img src="gifs/moon-phases-orbit-explainer.gif" alt="月相变化科普" width="360">

<sub>16 帧 · 308×308 · 1.9s · gpt-image-2.6 · 生成于 2026-12-02</sub>

**提示词**

```text
Simple flat diagram on a navy background with the Earth in the center and the Moon circling it, the sunlit half of the Moon shifting so its visible shape cycles from new to full and back.
```

`moon` `astronomy` `diagram` `science`

### 12. 磁感线形成过程

<img src="gifs/magnet-field-lines.gif" alt="磁感线形成过程" width="360">

<sub>16 帧 · 309×309 · 1.9s · gpt-image-2.6 · 生成于 2026-11-29</sub>

**提示词**

```text
Simple science diagram of a red and blue bar magnet on white paper: scattered iron filings slide into curved field lines from pole to pole, and four small compass needles around it turn to point along the lines. Labels "N" and "S" on the ends, clean textbook style.
```

`physics` `magnet` `science` `diagram`

**[查看本分类全部 31 条 →](categories/explainers_zh.md)**

## 节日与祝福

这里展示本分类最新的 12 条（共 30 条）。[查看全部 30 条 →](categories/holidays_zh.md)

### 1. 红丝带雪松果节日挂件

<img src="gifs/pinecone-ribbon-snow-holiday.gif" alt="红丝带雪松果节日挂件" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A frosted golden-brown pinecone ornament tied with a red velvet bow hangs from a spruce twig, gently swaying side to side as soft white snowflakes drift across a deep twilight blue background and tiny warm sparkles glint, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`pinecone` `ornament` `winter` `holiday` `snow`

### 2. 迷你 3D 圣诞树彩灯飘雪

<img src="gifs/miniature-christmas-tree-twinkle.gif" alt="迷你 3D 圣诞树彩灯飘雪" width="360">

<sub>9 帧 · 480×480 · 1.8s · GPT Image 2.6</sub>

📌 **来源：** [SurgePix on GitHub](https://github.com/SurgePix/gpt-image-2-6-gif-prompts#christmas-tree-gif-with-twinkling-lights)

**提示词**

```text
Create a seamlessly looping Christmas greeting GIF of a miniature Christmas tree decorated with red ribbons, golden ornaments, warm string lights, and a gold star on top. Place neatly wrapped red and cream gift boxes around its base on a snowy circular platform. Use a charming handcrafted 3D style, a pure white background, and cozy golden lighting. Keep the camera, tree, ornaments, star, gift boxes, and platform completely still. Animate only the string lights gently twinkling and a few delicate snowflakes drifting down in a repeating pattern. Preserve every decoration's shape and position throughout. Leave clean space above and beside the tree for a greeting to be added later. Make the first and last frames connect smoothly. Keep the image text-free.
```

`christmas` `tree` `twinkle` `snow` `3d`

### 3. 立体圣诞贺卡展开

<img src="gifs/holiday-popup-card-tree-open.gif" alt="立体圣诞贺卡展开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A red paper greeting card on a wooden table opens by itself and a paper pine tree pops up from the fold, little paper stars spring out around it, warm cozy light, papercraft style, fixed camera, no cuts, no zoom.
```

`holiday card` `pop-up` `christmas` `papercraft`

### 4. 圣诞拉炮拉开

<img src="gifs/christmas-cracker-pull-pop.gif" alt="圣诞拉炮拉开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-13</sub>

**提示词**

```text
Two mittened hands pull a striped red and gold Christmas cracker from both ends until it pops open, sending out a paper crown, tiny stars and confetti over a wooden table, warm flat illustration, fixed camera, no cuts, no zoom.
```

`christmas` `cracker` `confetti` `holiday`

### 5. 姜饼人挥手祝福

<img src="gifs/gingerbread-man-wave-greeting.gif" alt="姜饼人挥手祝福" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A smiling gingerbread man with white icing details waves one arm cheerfully and bounces slightly, a small red scarf fluttering, with the words "Happy Holidays" in simple icing-style letters below, flat festive illustration on a warm red background, fixed camera, no cuts, no zoom.
```

`gingerbread` `holiday` `greeting` `christmas`

### 6. 壁炉上的圣诞袜轻摆

<img src="gifs/stocking-mantel-sway-firelight.gif" alt="壁炉上的圣诞袜轻摆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
Three knitted holiday stockings in red, green and cream hanging in a row from a wooden mantel, swaying slightly from side to side while warm firelight from below flickers across them and a string of small warm lights along the mantel twinkles. Cozy flat illustration, wide frame, fixed camera, no cuts, no zoom.
```

`christmas` `stockings` `fireplace` `cozy` `holiday`

### 7. 姜饼屋亮灯

<img src="gifs/gingerbread-house-icing-lights-twinkle.gif" alt="姜饼屋亮灯" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Close view of a small gingerbread house on a wooden table with white icing on the roof edges and gumdrop decorations, tiny candy lights along the roof flicker on one by one in red, green and gold while a light dusting of powdered sugar snow drifts down. Warm cozy kitchen background softly blurred, fixed camera, no cuts, no zoom.
```

`gingerbread` `christmas` `holiday` `lights` `cozy`

### 8. 门上花环铃铛摇响

<img src="gifs/front-door-wreath-bell-jingle.gif" alt="门上花环铃铛摇响" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Close view of a dark green wooden front door with a round pine wreath tied with a red velvet bow, a small brass bell hanging under the bow swings and jingles while the wreath gently shakes, as if someone just knocked. Warm porch light, soft snow drifting past, cozy storybook illustration, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `wreath` `door`

### 9. 冬至汤圆

<img src="gifs/winter-solstice-tangyuan-bowl.gif" alt="冬至汤圆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Close-up of a white porcelain bowl of pink and white glutinous rice balls in clear sweet soup on a wooden table, a ceramic spoon slowly lifting one rice ball out of the soup while soft steam rises. Warm winter evening light, fixed camera, no cuts, no zoom.
```

`winter-solstice` `tangyuan` `chinese-festival` `steam`

### 10. 节日邮筒飞出信件

<img src="gifs/red-mailbox-holiday-letters.gif" alt="节日邮筒飞出信件" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Claymation scene of a small round red mailbox standing in fresh snow, its front flap popping open and three little white envelopes with red wax seals fluttering out and up into the falling snow. Warm cozy holiday lighting, fixed camera, no cuts, no zoom.
```

`holiday` `christmas` `mailbox` `claymation`

### 11. 纸星灯笼旋转发光

<img src="gifs/paper-star-lantern-glow-spin.gif" alt="纸星灯笼旋转发光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
A folded white paper star lantern hanging in a dark window, slowly rotating on its string, warm candlelight inside glowing through the paper and casting soft star-shaped shadows on the wall. Winter evening, fixed camera, no cuts, no zoom.
```

`lantern` `star` `holiday` `winter`

### 12. 玻璃彩球枝头摇摆

<img src="gifs/glass-bauble-branch-sway.gif" alt="玻璃彩球枝头摇摆" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Close-up of a single deep red glass bauble hanging from a frosted pine branch, swaying gently side to side, warm string lights blurred into bokeh behind it, a small glint of light sliding across the glass surface. Cozy Christmas mood, fixed camera, no cuts, no zoom.
```

`christmas` `ornament` `bauble` `holiday`

**[查看本分类全部 30 条 →](categories/holidays_zh.md)**

## 电商与产品展示

这里展示本分类最新的 12 条（共 33 条）。[查看全部 33 条 →](categories/product_zh.md)

### 1. 手摇咖啡磨豆机旋转

<img src="gifs/manual-coffee-grinder-crank-product.gif" alt="手摇咖啡磨豆机旋转" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Minimalist product shot of a matte black and walnut manual coffee grinder centered on a pale stone counter, its top wooden crank handle turning smoothly in steady circles, soft studio side light, no logos or text, fixed camera, no cuts, no zoom.
```

`coffee grinder` `product` `minimal` `studio` `walnut`

### 2. 户外水壶四配色快闪展示

<img src="gifs/trail-bottle-colorway-flash.gif" alt="户外水壶四配色快闪展示" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-trail-bottle-colorways/README.md)

**提示词**

```text
A compact ribbed aluminum trail bottle centered on a stationary plinth. Flash from persimmon to ultramarine to chalk to moss while each background shifts to a complementary flat tone. Keep cap, bottle silhouette, camera, scale and shadows aligned across all cuts. Editorial product GIF, no labels or text, cycle to orange.
```

`product` `bottle` `colorways` `flash` `editorial`

### 3. 海盐手工皂三场景旋转切镜

<img src="gifs/sea-salt-soap-plinth-cuts.gif" alt="海盐手工皂三场景旋转切镜" width="360">

<sub>9 帧 · 480×480 · 1.4s · GPT Image 2.6</sub>

📌 **来源：** [RaphaelAI-OpenLab on GitHub](https://github.com/RaphaelAI-OpenLab/awesome-gpt-image-2.6-prompts/blob/main/cases/raphael-soap-launch-loop/README.md)

**提示词**

```text
A pale blue rectangular bar of unbranded sea-salt soap turns slowly on a sand-colored terrazzo plinth. Cut on the rotation through three matching views: wet blue tiles, frosted glass, then the original terrazzo. Hard directional light brings out salt crystals, tactile premium product styling, clean geometry, no lettering or logos, rhythmically looped.
```

`product` `soap` `turntable` `match cut` `minimal`

### 4. 木质八音盒开盖

<img src="gifs/music-box-lid-open-gears-product.gif" alt="木质八音盒开盖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Product shot of a polished walnut music box on a cream backdrop, its lid slowly lifts open and a small brass cylinder inside starts turning while tiny gold music notes float up, soft studio light, fixed camera, no cuts, no zoom.
```

`music box` `product` `wood` `gift`

### 5. 滑雪镜镜面流光

<img src="gifs/ski-goggles-lens-reflection-product.gif" alt="滑雪镜镜面流光" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A pair of unbranded ski goggles with a mirrored orange lens rests on fresh snow, the reflection of a blue mountain ridge slides across the lens while a few snowflakes drift down, crisp studio product shot, fixed camera, no cuts, no zoom.
```

`product` `ski goggles` `winter` `reflection`

### 6. 运动鞋旋转展示

<img src="gifs/sneaker-sole-spin-product-shot.gif" alt="运动鞋旋转展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A single white-and-mint running sneaker floats centered on a seamless light gray studio background and rotates slowly on its vertical axis, soft shadow beneath, clean commercial product lighting, fixed camera, no cuts, no zoom.
```

`sneaker` `product` `turntable` `studio`

### 7. 机械表机芯微距

<img src="gifs/mechanical-watch-gears-tick-macro.gif" alt="机械表机芯微距" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A macro product shot of an open mechanical watch movement on a dark slate surface, brass gears turning slowly, the balance wheel swinging back and forth in a steady rhythm, and a small highlight gliding across the polished steel bridges. Studio lighting, shallow depth of field, fixed camera, no cuts, no zoom.
```

`watch` `gears` `macro` `product` `luxury`

### 8. 镜头光圈叶片开合

<img src="gifs/camera-lens-aperture-blades-close.gif" alt="镜头光圈叶片开合" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Front close-up product shot of a black camera lens on a dark grey background, the metal aperture blades inside slowly close from wide open to a small hexagon and then open back up, a soft studio highlight sliding across the front glass. Sleek, minimal, high contrast, fixed camera, no cuts, no zoom.
```

`camera` `lens` `aperture` `product` `tech`

### 9. 细嘴壶手冲咖啡

<img src="gifs/gooseneck-kettle-pour-over-drip.gif" alt="细嘴壶手冲咖啡" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Minimal product shot of a matte black gooseneck kettle pouring a thin steady stream of hot water in a slow circle into a white ceramic pour-over dripper on a clear glass carafe, coffee drips into the carafe below and a little steam rises. Warm beige studio background, soft side light, photorealistic, fixed camera, no cuts, no zoom.
```

`product` `coffee` `kettle` `pour-over`

### 10. 香薰机喷雾

<img src="gifs/amber-glass-diffuser-mist.gif" alt="香薰机喷雾" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Product shot of an amber glass essential oil diffuser with a light wood base on a linen-covered shelf, a soft column of white mist rising and curling from its top while a warm glow pulses in the base. Calm spa mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`product` `diffuser` `home` `mist`

### 11. 毛线帽转台展示

<img src="gifs/knit-beanie-pompom-turntable.gif" alt="毛线帽转台展示" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Clean product shot of a chunky cream knit beanie with a fluffy oatmeal pom-pom slowly rotating on a light grey turntable, the pom-pom bouncing gently with each turn. Soft diffused studio light, plain warm grey background, fixed camera, no cuts, no zoom.
```

`product` `beanie` `knitwear` `turntable`

### 12. 钢笔转台墨滴

<img src="gifs/fountain-pen-turntable-ink-drop.gif" alt="钢笔转台墨滴" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Clean product shot of a navy blue fountain pen with a gold nib lying on a slowly rotating white turntable, a single drop of ink forming at the nib tip and falling onto a sheet of cream paper. Soft studio lighting, fixed camera, no cuts, no zoom.
```

`pen` `stationery` `product` `turntable`

**[查看本分类全部 33 条 →](categories/product_zh.md)**

## 美食饮品

这里展示本分类最新的 12 条（共 32 条）。[查看全部 32 条 →](categories/food_zh.md)

### 1. 热扭结面包撒海盐

<img src="gifs/pretzel-salt-sprinkle-bake-food.gif" alt="热扭结面包撒海盐" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Close-up of a freshly baked glossy golden-brown soft pretzel resting on a rustic wooden board, coarse white sea salt flakes gently sprinkle down onto its crust while thin wisps of warm steam drift upward, cozy bakery light, fixed camera, no cuts, no zoom.
```

`pretzel` `bakery` `food` `salt` `steam`

### 2. 铁盘摊可丽饼面糊

<img src="gifs/crepe-pan-batter-swirl-food.gif" alt="铁盘摊可丽饼面糊" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
Close-up angled view of a dark cast-iron griddle where a wooden T-shaped spreader smoothly circles to swirl golden crepe batter into a thin even round, light wisps of steam rising, warm bistro lighting, fixed camera, no cuts, no zoom.
```

`crepe` `cooking` `food` `steam` `breakfast`

### 3. 熔岩巧克力蛋糕

<img src="gifs/chocolate-lava-cake-spoon-ooze.gif" alt="熔岩巧克力蛋糕" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Close-up of a chocolate lava cake on a white plate dusted with powdered sugar, a spoon presses into it and warm molten chocolate slowly oozes out onto the plate, soft restaurant light, fixed camera, no cuts, no zoom.
```

`chocolate` `dessert` `food` `lava cake`

### 4. 玻璃壶茶叶舒展

<img src="gifs/tea-leaves-unfurl-glass-pot.gif" alt="玻璃壶茶叶舒展" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
Close-up of a clear glass teapot on a wooden table, hot water swirls inside as rolled green tea leaves slowly unfurl and drift down while the water turns pale gold, soft window light, fixed camera, no cuts, no zoom.
```

`tea` `glass` `food` `macro`

### 5. 章鱼小丸子翻面

<img src="gifs/takoyaki-pan-pick-flip.gif" alt="章鱼小丸子翻面" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
Close-up of a round cast iron takoyaki pan where two thin picks flip the golden batter balls one after another, steam rising and batter sizzling, appetizing flat illustration, fixed camera, no cuts, no zoom.
```

`takoyaki` `street food` `sizzle` `cooking`

### 6. 筷子挑起拉面

<img src="gifs/ramen-bowl-steam-noodle-lift.gif" alt="筷子挑起拉面" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A close-up of a steaming bowl of ramen with a soft egg and green onions, chopsticks lift a bundle of noodles slowly upward while steam curls off the broth, warm moody lighting on a wooden counter, fixed camera, no cuts, no zoom.
```

`ramen` `noodles` `steam` `food`

### 7. 敲开焦糖布蕾

<img src="gifs/creme-brulee-spoon-crack.gif" alt="敲开焦糖布蕾" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A close-up of a crème brûlée in a white ramekin on a wooden table, a silver spoon taps the caramelized sugar top and it cracks into glossy amber shards, revealing the pale creamy custard underneath. Warm soft light, shallow depth of field, fixed camera, no cuts, no zoom.
```

`dessert` `creme brulee` `food` `close-up` `crack`

### 8. 烤红薯掰开冒热气

<img src="gifs/roasted-sweet-potato-split-steam.gif" alt="烤红薯掰开冒热气" width="360">

<sub>32 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Close view of a roasted sweet potato with dark caramelized skin resting on brown paper on a wooden table, two hands in grey knit gloves gently break it in half to reveal bright orange fluffy flesh, and a soft swirl of steam rises from the middle. Warm winter street-food mood, shallow depth of field, fixed camera, no cuts, no zoom.
```

`sweet potato` `street food` `winter` `steam` `food`

### 9. 热红酒搅拌香料

<img src="gifs/mulled-wine-orange-star-anise-stir.gif" alt="热红酒搅拌香料" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Glass mug of deep red mulled wine on a wooden table with an orange slice, a star anise and a cinnamon stick floating on top, a cinnamon stick slowly stirs the drink in a circle and the orange slice turns with the swirl while steam rises. Warm candlelit background with soft bokeh, cozy food photography, fixed camera, no cuts, no zoom.
```

`food` `drink` `winter` `mulled-wine`

### 10. 吉事果撒肉桂糖

<img src="gifs/churros-cinnamon-sugar-dust.gif" alt="吉事果撒肉桂糖" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Three golden ridged churros on brown paper next to a small cup of chocolate sauce, a sprinkle of cinnamon sugar falling from above and settling on the churros in a glittering shower. Warm cafe lighting, close-up, fixed camera, no cuts, no zoom.
```

`food` `churros` `dessert` `sugar`

### 11. 草莓大福切开

<img src="gifs/strawberry-daifuku-knife-cut.gif" alt="草莓大福切开" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Close-up of a round white strawberry daifuku on a small black slate plate, a knife slicing slowly down through the middle and the two halves parting to reveal a whole red strawberry wrapped in smooth red bean paste. Soft natural light, fixed camera, no cuts, no zoom.
```

`food` `mochi` `japanese-dessert` `strawberry`

### 12. 芝士火锅蘸面包

<img src="gifs/cheese-fondue-bread-dip.gif" alt="芝士火锅蘸面包" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Small cast iron fondue pot of bubbling melted cheese, a cube of bread on a long fork dipping in and lifting out with a stretchy cheese string, gentle bubbles popping on the surface. Cozy cabin table, warm light, fixed camera, no cuts, no zoom.
```

`fondue` `cheese` `winter` `food`

**[查看本分类全部 32 条 →](categories/food_zh.md)**

## 动态头像

这里展示本分类最新的 12 条（共 28 条）。[查看全部 28 条 →](categories/avatars_zh.md)

### 1. 耳罩雪貂动态头像

<img src="gifs/ferret-earmuffs-nose-twitch-avatar.gif" alt="耳罩雪貂动态头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-19</sub>

**提示词**

```text
A round avatar portrait of a fluffy white ferret wearing burgundy plush earmuffs, facing forward against a plain soft slate-blue background; it tilts its head slightly, twitches its pink nose twice, and gives a cheerful blink, clean flat illustration, fixed camera, no cuts, no zoom.
```

`ferret` `avatar` `earmuffs` `blink` `cute`

### 2. 围巾羊驼头像

<img src="gifs/alpaca-scarf-chew-blink-avatar.gif" alt="围巾羊驼头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-17</sub>

**提示词**

```text
A round avatar portrait of a fluffy cream alpaca wearing a striped red scarf, facing the viewer, it chews slowly, blinks once and wiggles its ears, soft flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`alpaca` `avatar` `blink` `cute`

### 3. 毛球帽海鹦头像

<img src="gifs/puffin-bobble-hat-blink-avatar.gif" alt="毛球帽海鹦头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-14</sub>

**提示词**

```text
A round avatar portrait of a cheerful puffin wearing a teal knitted bobble hat facing the viewer, it blinks twice and tilts its head so the pom-pom swings, soft flat illustration, centered on a plain peach background, fixed camera, no cuts, no zoom.
```

`puffin` `avatar` `blink` `cute`

### 4. 小熊猫歪头眨眼头像

<img src="gifs/red-panda-blink-head-tilt-avatar.gif" alt="小熊猫歪头眨眼头像" width="360">

<sub>40 帧 · 270×480 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-12</sub>

**提示词**

```text
A round avatar portrait of a fluffy red panda facing the viewer, it blinks slowly and tilts its head gently from side to side with ears twitching, soft pastel flat illustration, centered on a plain mint background, fixed camera, no cuts, no zoom.
```

`red panda` `avatar` `blink` `cute`

### 5. 围巾雪鸮头像

<img src="gifs/snowy-owl-scarf-head-turn-avatar.gif" alt="围巾雪鸮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-11</sub>

**提示词**

```text
A round avatar-style portrait of a fluffy snowy owl wearing a mustard yellow knitted scarf, centered on a soft teal background, it slowly tilts its head to one side, blinks its big amber eyes, then tilts back upright while a few snowflakes drift past. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`owl` `avatar` `scarf` `winter` `blink`

### 6. 戴毛球帽的北极兔

<img src="gifs/arctic-hare-pom-hat-ear-flop-avatar.gif" alt="戴毛球帽的北极兔" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-10</sub>

**提示词**

```text
Cute chibi white arctic hare with long ears poking out of a red knit hat with a fluffy pom-pom, head and shoulders centered in the frame, one ear slowly flops down over its eye, the hare blinks and wiggles its nose, then the ear pops back up. Soft lavender background, clean flat illustration, fixed camera, no cuts, no zoom.
```

`hare` `bunny` `avatar` `winter hat` `chibi`

### 7. 戴护耳帽的猞猁头像

<img src="gifs/lynx-earflap-hat-blink-avatar.gif" alt="戴护耳帽的猞猁头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-08</sub>

**提示词**

```text
Cute chibi lynx with tufted ears poking through a cream earflap hat, head and shoulders centered in the frame, blinking slowly and then giving a small smile while its ear tufts twitch. Soft mint green background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `lynx` `winter` `cute`

### 8. 围巾刺猬喝热饮头像

<img src="gifs/hedgehog-scarf-mug-sip-avatar.gif" alt="围巾刺猬喝热饮头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-07</sub>

**提示词**

```text
Cute chibi hedgehog wearing a striped mustard scarf holding a tiny red mug with both paws in the center of the frame, lifting it to take a sip and then closing its eyes happily as a little steam curl rises. Soft pastel peach background, flat illustration avatar style, fixed camera, no cuts, no zoom.
```

`avatar` `hedgehog` `cute` `winter`

### 9. 耳廓狐耳罩眨眼头像

<img src="gifs/fennec-fox-earmuff-blink-avatar.gif" alt="耳廓狐耳罩眨眼头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Fennec fox with oversized ears tucked under fluffy pink earmuffs, head and shoulders centered on a pale lavender background with light snowflakes drifting, the fox blinks slowly and its ears twitch once. Soft pastel illustration, fixed camera, no cuts, no zoom.
```

`fox` `winter` `avatar` `blink`

### 10. 仓鼠厨师帽点头头像

<img src="gifs/hamster-chef-hat-nod-avatar.gif" alt="仓鼠厨师帽点头头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Round golden hamster in a tall white chef hat, head and shoulders centered on a warm peach background, nodding happily twice with its cheeks puffing out, the hat wobbling. Soft 3D clay style, fixed camera, no cuts, no zoom.
```

`hamster` `chef` `avatar` `nod`

### 11. 变色龙毛线帽头像

<img src="gifs/chameleon-beanie-color-shift-avatar.gif" alt="变色龙毛线帽头像" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-06</sub>

**提示词**

```text
Cute chibi chameleon wearing a mustard knit beanie, head and shoulders centered on a soft mint background, its skin slowly shifting from green to coral to teal while its big round eyes swivel left and right. Flat vector illustration, fixed camera, no cuts, no zoom.
```

`chameleon` `avatar` `color-shift` `cute`

### 12. 戴手套挥手的雪豹

<img src="gifs/snow-leopard-mitten-wave-avatar.gif" alt="戴手套挥手的雪豹" width="360">

<sub>40 帧 · 360×202 · 4.0s · Omni 1.2 Flash (Google Flow, video to GIF) · 生成于 2026-12-04</sub>

**提示词**

```text
Round-faced chibi snow leopard wearing red knitted mittens, waving one paw hello and blinking, with soft snowflakes drifting behind it on a pale blue background. Flat cartoon avatar, fixed camera, no cuts, no zoom.
```

`snow leopard` `avatar` `winter` `wave`

**[查看本分类全部 28 条 →](categories/avatars_zh.md)**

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
