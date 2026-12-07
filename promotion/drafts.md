# Blast Mo — promotion drafts

## Reddit r/SideProject

**Title:** Blast Mo — drop a photo in, get a 3D atmosphere out (no API keys, no uploads)

**Body:**
image-blaster turns one photo into a 3D world — but it needs Claude Code plus paid World Labs and FAL keys. I wanted the same feeling in a browser tab, so I built Blast Mo.

Drop any photo onto the page and it splits into floating depth layers (near = dark + low, far = bright + high), with fog, drifting dust, a glow behind the brightest spot, and four moods — Day, Dusk, Night, Neon. Drag to look around; the camera sways gently on its own. There's a generated ambient drone too (WebAudio, no audio files), and you can export the view as a PNG.

Everything runs client-side. Your photo never leaves the browser. Single HTML file, Three.js via CDN.

Free: 3 moods, 5 layers, 1024px export. Pro: Neon, 8 layers, 2048px, scene save/load.

Live: https://openx-mo.vercel.app/blast-mo/

What photo would you blast first?

## V2EX

**标题：** Blast Mo — 把一张照片变成 3D 氛围，不用 API key，不用上传

**正文：**
image-blaster 一张照片变 3D 世界，但要 Claude Code 加 World Labs 和 FAL 两把付费 key，还要在终端跑。我想在浏览器里直接玩到同款感觉，于是做了 Blast Mo。

把任意照片拖进页面，它会按「近 = 暗 + 靠下，远 = 亮 + 靠上」切成漂浮的景深层，加上雾、漂浮的尘光、最亮处背后的一团光晕，还有日头、黄昏、夜晚、霓虹四种气氛。拖动可以环视，停下来镜头会自己轻轻摇摆。还有一段 WebAudio 生成的环境音（无音频文件），当前画面可以导出 PNG。

全部在浏览器本地跑，相片不会上传。单个 HTML 文件，Three.js 走 CDN。

免费版：3 种气氛、5 层、1024px 导出；Pro：霓虹、8 层、2048px、场景储存／载入。

在线试玩：https://openx-mo.vercel.app/blast-mo/

你第一张想变 3D 的照片是什么？
