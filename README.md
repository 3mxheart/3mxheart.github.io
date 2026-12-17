# 3mxheart.github.io

个人博客，纯静态页面，托管在 GitHub Pages 上：https://3mxheart.github.io/

没有任何构建步骤——编辑文件、提交、推送，几十秒后线上就是新的。

主题是 Claude 风格：暖纸底色、陶土橙强调色、衬线标题，吉祥物是 Claude Code 的橙色像素小蟹 **Clawd**
（`assets/clawd.svg`，首页、关于页、404 和 STM32 复习站的图标里都有它）。

## 目录结构

```
index.html          首页（Clawd + 终端 hero、项目与复习站、文章列表）
about.html          关于
404.html            找不到页面时的兜底（Clawd 摇头）
posts/
  hello.html        文章示例
  rea-cn.html       文章示例
stm32/
  index.html        STM32F103VET6 复习站（约 210KB，gzip 后 ~64KB）
  img/<id>.webp     20 张 CubeMX 原图（1936×1056，~1.8MB，灯箱 1:1 用，按需加载）
  img/t/<id>.webp   同名缩略图（960 宽，~20KB/张，列表用，loading=lazy）
assets/
  style.css         全站样式（Claude 风格主题 + 深色模式）
  clawd.svg         Clawd 像素小蟹（独立 SVG，可复用的吉祥物）
game2/              合成大奶娃 · 破解版
sql.html            旧页面：MySQL 实训全解
sql2.html           旧页面：MySQL 实训复习资料
favicon.svg         站点图标（Clawd 像素头像）
.nojekyll           告诉 GitHub Pages 不要用 Jekyll 处理这些文件
```

## Clawd 是什么

Claude Code CLI 里那只橙色像素小蟹，用 18×5 的终端半格字符拼出来，实际是 18×10 的像素网格：
`#D97757` 橙色身体 + 两只 `#1F1E1D` 方眼 + 四条 1×2 的腿。站内所有 Clawd 都是这份网格的 SVG 复刻
（`shape-rendering="crispEdges"`），眼睛带一个 `scaleY` 眨眼动画，外面再套 `clawd-bob` 上下浮动。

## 写一篇新文章

1. 复制 `posts/hello.html`，改个文件名，比如 `posts/my-first-post.html`；
2. 在文件里改标题（`<title>` 和 `<h1>`）、日期、正文；
3. 回到 `index.html`，在"文章"那段 `<ul class="post-list">` 里复制一个 `<li>`，
   改掉日期、标题、摘要和链接；
4. 提交并推送：

```bash
git add .
git commit -m "post: 新文章标题"
git push
```

## 本地预览

页面里的样式和图片都写在根路径上（`/assets/...`），所以直接双击 `index.html` 会变成没有样式的裸页面。
想看和线上一致的效果，在项目目录里起一个静态服务器，然后浏览器打开 http://localhost:8000 ：

```bash
python -m http.server 8000
```

本机已经装了 Python，所以不用再额外安装什么。习惯用 VS Code 的话，装个 Live Server 插件，
右键 `index.html` → Open with Live Server 也是一样的效果。

## 更新 STM32 复习站

源文件在 `sex/复习网页.html`（2.7MB 单文件，20 张图以 WebP base64 内嵌在 JS 里——这就是首屏慢的根源）。
用工作区的 `tools/deploy_stm32.py` 部署（幂等，可重复跑）：

```bash
python tools/deploy_stm32.py
```

脚本做的事：把内嵌图抽成 `img/<id>.webp` + `img/t/<id>.webp`（ffmpeg 缩到 960 宽、q78），
列表 `<img>` 改成缩略图 + `loading="lazy" decoding="async"` + `data-full` 指向原图，
灯箱打开（或鼠标悬停预取）时才拉原图；顺带把品牌标换 Clawd、右上加「← 博客」。
首屏传输从 ~2.6MB 降到 ~64KB（gzip 后 HTML），列表里每张缩略图 ~20KB 且进入视口才加载。

## 绑定自定义域名

买好域名后，在仓库里加一个 `CNAME` 文件，内容写域名（例如 `blog.example.com`），
然后到域名的 DNS 里加一条 CNAME 记录指向 `3mxheart.github.io`，
最后在仓库 Settings → Pages 里填上域名并开启 HTTPS。
