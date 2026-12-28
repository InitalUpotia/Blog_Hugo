# 博客写作与维护手册

> 本文件放在 `docs/` 下，不参与 Hugo 站点构建。
> 最后核对时间：2026-12-20。
> 目标：让作者本人和其他 AI 在尽量少的上下文下，快速理解站点结构、写作流程和不可随意改动的部分。

---

## 0. 快速事实

- 框架：Hugo extended + PaperMod；当前构建版本 0.167.0
- 部署：GitHub `main` → Vercel 自动执行 `hugo --gc --minify`
- 站点语言：中文为默认语言，位于根路径；英文位于 `/en/`
- 英文定位：中文文章的译文，不独立发布英文文章
- 评论：Waline，服务端 `https://waline.inital.top`
- 全站统计：自建 API `https://stats.inital.top/api/hit`
- 背景图：`https://t.alcy.cc/ycy?json`，同一标签页内固定
- 构建产物：`public/`，已被 Git 忽略
- 不需要 Go，也不要重新引入 Hugo Modules；短代码已经内联到 `layouts/shortcodes/`
- 主题 `themes/PaperMod/` 是 Git submodule，不要直接改主题文件
- 本地 `public/` 可能被 `hugo server` 写入 `livereload.js`，不要拿本地 `public/` 当线上产物判断

---

## 1. 站点整体架构

```text
content/                  Markdown 原稿
    ├── posts/            文章，推荐 Page Bundle
    ├── columns/          专栏 taxonomy 的介绍页
    ├── about.md
    ├── archives.md
    ├── search.md
    ├── guestbook.md
    └── sorted/           隐藏的排序页父级
            ↓
layouts/                  Hugo 模板：页面结构、partials、shortcodes
assets/css/extended/      自定义 CSS
i18n/                     自定义界面文案的中英文翻译
static/                   logo、favicon、Safari 图标等静态资源
            ↓
Hugo 构建
            ↓
public/                   HTML/CSS/图片产物
            ↓
Vercel                    部署 https://blog.inital.top/
```

### 1.1 Hugo 的工作方式

- `content/**/*.md` 写内容
- `layouts/**` 决定页面长什么样
- `assets/css/extended/custom.css` 是主要视觉定制文件
- `static/` 下的文件会原样复制到站点根目录
- `hugo --gc --minify` 生成 `public/`
- 浏览器里的页面 = HTML 骨架 + CSS 皮肤 + JavaScript 行为

### 1.2 主要页面类型

| 页面 | 路径 | 模板 |
|---|---|---|
| 首页 | `/`、`/en/` | PaperMod 默认 + `homeInfoParams` |
| 文章列表 | `/posts/`、`/en/posts/` | `layouts/list.html` |
| 文章详情 | `/posts/xxx/`、`/en/posts/xxx/` | `layouts/_default/single.html` |
| 专栏总览 | `/columns/`、`/en/columns/` | `layouts/columns/terms.html` 或主题模板 |
| 标签总览 | `/tags/`、`/en/tags/` | `layouts/taxonomy.html` |
| 归档 | `/archives/`、`/en/archives/` | PaperMod 的 `archives` 布局 |
| 搜索 | `/search/`、`/en/search/` | PaperMod 的 `search` 布局 |
| 留言板 | `/guestbook/`、`/en/guestbook/` | `layouts/_default/guestbook.html` |
| 排序视图 | `/posts/oldest/` 等 | `layouts/list.html` + `content/sorted/` |

---

## 2. 多语言结构

### 2.1 URL 规则

`hugo.yaml` 当前配置：

```yaml
defaultContentLanguage: "zh"
defaultContentLanguageInSubdir: false
```

所以：

```text
中文：/posts/foo/
英文：/en/posts/foo/
```

中文 URL 保持根路径，不额外加 `/zh/`。

### 2.2 文件规则

中文源文保持原来的无后缀文件名：

```text
content/posts/foo.md
```

英文译文新增 `.en.md`：

```text
content/posts/foo.en.md
```

Page Bundle：

```text
content/posts/foo/
├── index.md
├── index.en.md
└── 图片资源
```

同一个路径下的中文和英文文件会自动配对，**不需要强制改中文文件名为 `.zh.md`**。

如果中英文文件名或 slug 不一致，需要在两边都写相同的：

```yaml
translationKey: "posts/foo"
```

> 不要只在英文文件里写 `translationKey`。两边不一致时，Hugo 可能不认为它们是译文，评论/阅读量也不会串通。

### 2.3 英文只做译文

英文文章不独立创作。约定：

- 英文内容必须能找到对应中文源文
- 未翻译完的 `.en.md` 用 `draft: true`
- 不要在英文文件里写语言无关的固定 `url`
- 典型错误：

```yaml
# 错：英文归档会抢占中文 /archives/
url: "/archives/"
```

英文页应该让 Hugo 自动生成 `/en/...`，不要手写和中文相同的 `url`。

### 2.4 语言切换

- 由 `layouts/partials/header.html` 处理
- 使用当前页的 `.Translations`
- 当前页有对应译文才显示语言入口
- 当前页没有译文则隐藏英文入口，避免跳到 404
- 中英文菜单在 `hugo.yaml` 的 `languages.<lang>.menu` 中分别配置
- 语言菜单链接的是当前页译文，不是各语言首页

### 2.5 hreflang / canonical

- PaperMod 的 `head.html` 已通过 `.AllTranslations` 输出 `hreflang`
- 不要重复在 `extend_head.html` 再加一套 `hreflang`
- canonical 由 PaperMod 生成
- sitemap 由 Hugo 生成；`enableRobotsTXT: true` 已开启

### 2.6 中英文数据是否共享

已共享：

- 站点总 PV / UV
- 文章评论
- 文章阅读量
- 列表页文章卡片阅读量
- 留言板评论：中英文都使用 `/guestbook/` 作为 Waline path

仍分开：

- 搜索索引：`/index.json` 和 `/en/index.json` 各管各语言
- 标签、专栏 taxonomy
- 英文和中文的 taxonomy 术语
- 英文页面的搜索 UI/placeholder 仍需单独翻译

---

## 3. 日常写作流程

### 3.1 新建中文文章

推荐 Page Bundle：

```bash
hugo new content posts/my-post/index.md
```

结构：

```text
content/posts/my-post/
├── index.md
├── cover.webp
├── 1.webp
└── 2.webp
```

单文件也可以：

```text
content/posts/my-post.md
```

但图片路径更容易错，非必要不推荐。

### 3.2 中文 Front Matter 模板

`archetypes/default.md` 当前模板：

```yaml
---
date: '2026-11-25T20:00:00+08:00'
draft: true
title: '文章标题'
author: 'iNITAL'
tags: []
# columns: ['iNITAL 的垃圾站']
# cover:
#   image: "cover.webp"
#   alt: ""
#   caption: ""
---
```

常用字段：

| 字段 | 说明 |
|---|---|
| `title` | 标题 |
| `date` | 发布时间，保留 `+08:00` |
| `draft` | `true` 不发布，`false` 发布 |
| `author` | 作者 |
| `tags` | 标签数组 |
| `columns` | 专栏数组，值必须和 `content/columns/` 目录名一致 |
| `description` | 摘要，建议每篇都写 |
| `math` | 需要公式时写 `math: true` |
| `cover` | 封面图 |
| `lastmod` | 需要覆盖自动最后更新时间时才写 |

> 专栏的 key 是 `columns`（复数），配置来自 `taxonomies: category: columns`。

### 3.3 新建英文译文

直接复制中文文件并改名为 `.en.md`：

```bash
cp content/posts/my-post/index.md content/posts/my-post/index.en.md
```

然后：

1. 翻译正文和 front matter 中的标题、摘要、图注
2. 把 `draft` 改成 `true`，翻译完成后再改 `false`
3. 如果文件名和中文不同，两边都加 `translationKey`
4. 不要把英文文件的 `url` 写成中文路径

英文 Front Matter 可以简化为：

```yaml
---
title: 'English Title'
date: '2026-11-25T20:00:00+08:00'
draft: true
author: 'iNITAL'
tags: ['Test']
description: 'English summary'
# translationKey: 'posts/my-post'   # 只有路径/slug 不一致时才需要
---
```

### 3.4 发布

```bash
hugo --gc --minify --printPathWarnings
git add -A
git commit -m "post: 文章标题"
git push
```

Vercel 会重新构建。发布前确认：

- 中文和英文都没有误留 `draft: true`
- 英文页面内容已经翻译，不是中文复制品
- 封面图片存在
- 本地预览过浅色/深色模式

---

## 4. 正文写法

### 4.1 图片

Page Bundle 内直接写文件名：

```markdown
![](1.webp "~ 图注 ~")
```

当前渲染钩子：

`layouts/_default/_markup/render-image.html`

图片分支：

- 带 `"标题"` 时输出 `<figure>` + `<figcaption>`
- 加 `loading="lazy"` 和 `decoding="async"`
- Page Bundle 内的图片会按原始比例生成 480 / 720 / 1080 / 1500 宽度的 WebP `srcset`
- 同时输出原图 `width` / `height`，避免布局跳动
- 点击正文图片打开原图灯箱，不缩放、不裁切
- 如果图片本身在链接里，不会抢链接点击
- 静态目录图片和远程图片不做 resize，但仍然支持灯箱

视频分支：

- `.webm`、`.mp4`、`.mkv` 会自动渲染成 `<video>`
- 默认自动播放、循环、静音、带控制条
- 详见 4.1.1

它**不会**：

- 自动裁剪或改变纵横比
- 对静态目录/远程图片做压缩
- 对视频做转码

所以正文图片仍然建议上传前手动压缩，单张控制在 300KB 以内。

封面图由 PaperMod 处理，可能生成响应式 `srcset`。

灯箱文件：

- 模板：`layouts/partials/image-lightbox.html`
- 样式：`assets/css/extended/custom.css` 的 `.image-lightbox`
- 使用方式：直接按普通 Markdown 图片写，不需要额外短代码
- 打开/关闭与背景图查看一致：淡入淡出、点击任意处关闭、按 Esc 关闭
- 关闭时焦点回到原图片
- 文章页封面图也会自动接入同一个原图灯箱

### 4.1.1 GIF 替代视频（webm / mp4 / mkv）

支持两种写法。

**写法一：继续用图片语法**

```markdown
![](demo.webm "图注")
```

渲染钩子会识别 `.webm`、`.mp4`、`.mkv`，自动输出：

- `<video>`
- `controls`
- `loop`
- `muted`
- `autoplay`
- `playsinline`
- `preload="metadata"`

适合直接把 GIF 换成循环静音视频。

**写法二：使用 video 短代码**

```markdown
{{< video src="demo.webm" poster="cover.webp" >}}
```

或同时提供 WebM / MP4 回退：

```markdown
{{< video
  webm="demo.webm"
  mp4="demo.mp4"
  poster="cover.webp"
  autoplay="true"
  loop="true"
  muted="true"
  controls="false"
  caption="演示动画"
>}}
```

可用参数：

| 参数 | 说明 |
|---|---|
| `src` | 单个视频地址，自动按扩展名判断类型 |
| `webm` / `mp4` / `mkv` | 分别添加不同格式的 source |
| `poster` | 视频封面图 |
| `autoplay` | `true` 时自动播放 |
| `loop` | `true` 时循环 |
| `muted` | `true` 时静音 |
| `controls` | 默认 `true`，`false` 时隐藏控制条 |
| `preload` | 默认 `metadata` |
| `width` / `height` | 可选尺寸 |
| `caption` | 图注 |
| `alt` | 无障碍标签 |
| `class` | 额外 CSS 类 |

注意：

- 浏览器原生支持最好的是 **MP4（H.264/AAC）** 和 **WebM（VP9/Opus）**
- **MKV 不被大多数浏览器直接支持**，可以放进 source 列表作为回退，但不要只提供 MKV
- 视频不会被 Hugo 压缩；请上传前用 ffmpeg 等工具转码
- 自动播放需要 `muted="true"`，否则浏览器通常会拦截

ffmpeg 示例：

```bash
# GIF → MP4
ffmpeg -i input.gif -movflags faststart -pix_fmt yuv420p \
  -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" output.mp4

# GIF → WebM
ffmpeg -i input.gif -c:v libvpx-vp9 -b:v 0 -crf 32 -an output.webm
```

### 4.2 数学公式

Front matter：

```yaml
math: true
```

正文：

```markdown
行内：$E = mc^2$

块级：
$$
\int_0^1 x^2 \, dx
$$
```

没有 `math: true` 的页面不会加载 KaTeX。

长块级公式在窄屏使用横向滚动，不会被文章卡片裁切。对应样式是 `custom.css` 里的 `.katex-display`；这不是把公式缩小，而是保留原尺寸、允许左右滑动查看。

### 4.3 Mermaid

正文代码块使用 `mermaid` 语言标记即可。

- `layouts/partials/mermaid.html` 先检查页面有没有 `.mermaid` 节点
- 没有节点就不加载 Mermaid
- 主题切换时会重新渲染

### 4.4 网易云音乐 / Bilibili

短代码已经内联，不依赖 Hugo Modules：

```markdown
{{< netease-cloud-music id=22805132 type=song height=80 width=500 title="Masquerade" >}}

{{< bilibili "BV1uhYueJErx" >}}
```

Bilibili 播放器已默认 `autoplay=0`。

网易云播放器的外壳与行为：

- 短代码输出 `.netease-player` 玻璃外壳（`--glass-bg` / `--glass-border` / `--radius` / `--glass-shadow` + `backdrop-filter`），iframe 放在里面，宽度由外壳统一限制为 `min(100%, 540px)` 并居中
- 播放器是第三方 iframe，内部样式改不了：`music.163.com/outchain/player` 只支持 `type / id / auto / height`，没有主题参数，所以它不会跟随深浅色
- 外壳默认 `display: none`，脚本给 iframe 设好 `src` 后才加 `.is-ready` 显示；脚本失败时不会出现空玻璃框
- 无 JavaScript 时由短代码末尾的 `<noscript>` 链接兜底（链接在外壳外面，不会被隐藏）
- iframe 自己加 `border-radius: calc(var(--radius) - 4px)`
- 不要再给 `.netease-cloud-music-frame` 写 `max-width`：主题的 `.md-content iframe { max-width: 100% }` 优先级更高（类+元素 > 单类），之前就因此把 540px 上限压掉、播放器撑满正文宽度
- 样式在 `assets/css/extended/custom.css` 的 `.netease-player` / `.netease-cloud-music-frame`

### 4.5 Markdown 扩展

当前启用：

```markdown
==高亮==
++插入++
^上标^
~下标~
~~删除~~
```

Goldmark 的 `unsafe` 没有开启，原始 HTML 默认不渲染。

### 4.6 专栏与标签

- 新专栏：新建 `content/columns/专栏名/_index.md`
- 文章引用：`columns: ['专栏名']`
- 标签自动生成 `/tags/`
- 专栏 URL 和目录名有关，上线后尽量不要改名

### 4.7 引用本篇章节（平滑滚动）

短代码：`layouts/shortcodes/section-link.html`

推荐给目标标题固定 ID：

```markdown
## 配置说明 {#config}
```

正文里引用：

```markdown
详见 {{< section-link "#config" "配置说明" >}}。
```

也支持命名参数：

```markdown
详见 {{< section-link anchor="#config" text="配置说明" >}}。
```

行为：

- 生成 `#config` 的本篇锚点链接
- 复用 PaperMod 已有的文章内平滑滚动
- 不会新开标签页
- 目标标题会按 `scroll-margin-top` 落在视口约 34% 的位置
- 尊重 `prefers-reduced-motion`：系统要求减少动态效果时直接定位
- 只用于本篇章节；跨文章仍用普通链接或 `relref`

目标标题没有固定 ID 时，也可以填 Hugo 自动生成的 ID，但以后改标题文字可能失效。

### 4.7.1 跨文章链接（ref / relref）

跨文章链接使用 Hugo 内置的 `relref` / `ref` 短代码，不需要额外模板或配置。推荐写法：

```markdown
[另一篇文章]({{< relref "posts/another-post" >}})
```

说明：

- 路径写 `content/` 下的页面路径；Page Bundle 写目录名，不写 `index.md`
- `relref` 输出相对链接（如 `/posts/another-post/`），站内跳转优先用它
- `ref` 输出完整绝对 URL，适合需要绝对地址的场景
- 链接会按当前语言解析：中文页指向中文文章，英文页指向对应英文译文
- 以后修改 slug、permalink 或增加其他语言译文，链接会自动跟着变化；如果改的是内容目录名，仍需同步修改这里的路径
- 目标文章不存在时构建会直接报错，能在发布前发现坏链

现有文章中的跨文章链接已改用 `relref`，例如：

```markdown
[iNITAL 的垃圾站：过去的想法实现了，然后呢？——HUAWEI MateBook E 2019（中）]({{< relref "posts/HUAWEI-MateBook-E-2019-Linux" >}})
```

### 4.8 标签组（/tags/ 分组）

当前使用一层标签组，不是无限嵌套：

```text
组
└── 标签
```

文章 front matter：

```yaml
tags: ["算法", "图论"]
groups: ["技术"]
```

配置：

```yaml
taxonomies:
  tag: tags
  tag_group: groups
```

URL：

```text
/tags/算法/
/groups/技术/
```

展示关系在：

```text
data/tag_groups.yaml
```

```yaml
- name: 技术
  description: "硬件、Linux 与其他技术记录。"
  tags:
    - 技术
    - Linux
    - 算法
```

注意：

- `data/tag_groups.yaml` 只负责“组里有哪些标签”、组介绍和 `/tags/` 的展示
- 组介绍通过 `description` 字段配置，显示在 `/tags/` 分组和 `/groups/技术/`
- 文章里的 `groups` 负责“文章属于哪个组”和 `/groups/技术/` 的文章列表
- 两边要同步，否则会出现“标签在组里，但组页没有文章”或文章有组但标签未归档
- `/tags/` 顶部计数只统计叶子标签，组名不算标签
- 组页面文章数来自 `.Pages`
- 英文译文目前使用中文标签组；翻译标签后要同步考虑英文组名
- 不要把嵌套对象直接写进 `tags`

### 4.9 正文折叠框

项目覆盖了 PaperMod 的 `collapse` 短代码，仍然使用原生 `<details>`，但输出带玻璃样式的 `.fold-box` 容器：

````markdown
{{< collapse summary="点击展开代码" >}}

```python
print("hello")
```

公式：$E = mc^2$

{{< /collapse >}}
````

默认展开：

```markdown
{{< collapse summary="默认展开" openByDefault=true >}}
内容
{{< /collapse >}}
```

特性：

- 顶部标题使用原生 `<details>` 折叠，不依赖 JavaScript
- 展开后在右下角显示无文字的上箭头按钮，点击即可收起；上下两个图标固定为相同宽度并右对齐，中心保持在同一铅直线上
- 右下角按钮为渐进增强：脚本由 `layouts/partials/collapse-control.html` 提供，无 JavaScript 时按钮隐藏，顶部标题仍可正常折叠
- 收起后焦点回到 `<summary>`；如果标题已滚出视口，会按 `prefers-reduced-motion` 选择平滑或瞬时滚回
- `summary` 支持 Markdown
- 内部支持 Markdown、代码块、图片、公式
- 关闭状态内容仍在 HTML 中，搜索和 SEO 可见
- 玻璃卡片样式：`.fold-box` 在 `assets/css/extended/custom.css`
- 展开/收起高度使用约 0.3s 缓动，支持 `prefers-reduced-motion`
- 关闭时上下留白对称；内容区底部留白单独处理
- 使用 `+ / −` 替代默认三角标记
- 关闭状态和展开状态都保留原生键盘操作
- 如果以后需要“互斥展开”或记忆状态，再考虑 JavaScript

短代码来自项目覆盖：

```text
layouts/shortcodes/collapse.html
```

不要在正文里直接写裸 `<details>`，当前 Goldmark 的 `unsafe` 没有开启。

### 4.10 取消指定段落的首行缩进

全局规则是 `.post-content p { text-indent: 2em; }`。如果某一段不想缩进，用 `noindent` 短代码包起来：

```markdown
{{< noindent >}}
这段文字不缩进，可以继续使用 **Markdown**、公式和链接。
{{< /noindent >}}
```

对应的样式是：

```css
.post-content .no-indent,
.post-content .no-indent p {
  text-indent: 0;
}
```

适用场景：

- 图片说明、步骤说明、提示语
- 代码/公式前后的短说明
- 不希望被首行缩进破坏对齐的段落

不要用它包整篇文章，普通正文仍然保持默认缩进。

注意：不要把 `noindent` 嵌套在 `collapse` 里面。`collapse` 内部的 `.Inner | markdownify` 不会保留嵌套短代码生成的块级 HTML，内容会丢失。折叠框内容已经默认不缩进，不需要再套 `noindent`。

---

## 5. 评论、阅读量与外部服务

### 5.1 Waline 文章评论

相关文件：

- `layouts/partials/comments.html` → 调用 `waline.html`
- `layouts/partials/waline.html`
- `layouts/partials/comment-path.html`

行为：

- 评论区接近视口 600px 时才加载 Waline
- Waline UI 语言按页面语言切换：`zh-CN` / `en-US`
- 文章评论和留言板评论都通过 `path` 共享

### 5.2 评论/阅读量跨语言共享

`layouts/partials/comment-path.html` 的规则：

- 中文页面：使用自己的 `.RelPermalink`
- 英文页面：在 `.Translations` 中找中文源文，使用中文源文的 `.RelPermalink`
- 找不到中文源文时，退回英文自己的路径

例如：

```text
中文：/posts/foo/
英文：/en/posts/foo/
Waline path：两边都是 /posts/foo/
```

注意：

- 这个机制依赖“中英文文件能配对”
- 同路径的 `foo.md` / `foo.en.md` 自动配对
- 文件名或 slug 不同时，两边都要写 `translationKey`
- 不要随意改这个 partial，否则历史评论和阅读量会分家

### 5.3 留言板

`layouts/_default/guestbook.html`：

- 中文 `/guestbook/` 和英文 `/en/guestbook/` 都使用 Waline path `/guestbook/`
- 所以留言板评论共享
- UI 语言仍按页面切换

### 5.4 阅读量

- 文章详情：`single.html` 里用 `pageviewCount`，带 `path` 和 `data-path`
- 列表卡片：`list.html` 里用 `data-path`
- 两者都通过 `comment-path.html` 取共享路径
- Waline 服务端在 `https://waline.inital.top`

### 5.5 全站 PV / UV

`layouts/partials/extend_footer.html`：

- 调 `https://stats.inital.top/api/hit`
- 只在正式域名 `blog.inital.top` 统计
- 本地/预览不会污染线上数据
- 中英文页面都算进同一个站点总量

### 5.6 搜索

- `/search/` 和 `/en/search/` 分别使用各语言的 `index.json`
- 搜索页已设置 `robotsNoIndex: true`
- 英文搜索页的 `placeholder` 目前仍是中文，需要后续翻译
- 搜索索引目前不跨语言共享

---

## 6. 背景图、毛玻璃与页面组件

### 6.1 随机背景

位置：`layouts/partials/extend_head.html`

- 请求 `https://t.alcy.cc/ycy?json`
- URL 写入 `sessionStorage` 的 `blog-bg-url`
- 同一标签页内翻页不变
- 新标签页/关闭浏览器后重新随机
- 接口失败时退回 `https://t.alcy.cc/ycy`

导航栏有：

- 欣赏背景图按钮
- 更换背景图按钮
- 换图时使用 `.bg-transition-layer` 做交叉淡入
- 支持 `prefers-reduced-motion`

### 6.2 毛玻璃

主要位置：`assets/css/extended/custom.css`

- 使用 `--glass-*` 变量
- 深色模式选择器是 `[data-theme="dark"]`，不要写 `.dark`
- 不支持的浏览器有 `@supports not` 和 `--fb-glass` 兜底
- 卡片、页脚、标签、分页、排序菜单、大纲都有玻璃样式
- 另有一档更轻的 `--tag-glass-*`（`/tags/` 标签胶囊、归档行聚光），需要“轻一点”的玻璃时用它，不要新造参数

### 6.3 桌面大纲

- `layouts/partials/toc-sidebar.html`
- 仅在 `ShowToc: true` 且目录链接数大于 1 时显示
- 桌面端 `min-width: 1200px`
- 位置随屏幕自适应，当前高亮项固定在面板中上部
- 点击大纲标题会落在视口约 34% 处
- 移动端隐藏，使用文章内的 `<details>` TOC
- 文章标题的 `scroll-margin-top: 34vh` 也在 `custom.css` 中

### 6.4 列表页排序

- `/posts/` 默认发布时间新到旧
- `/posts/oldest/` 发布时间旧到新
- `/posts/updated/` 最后编辑新到旧
- `/posts/updated-oldest/` 最后编辑旧到新
- 英文对应 `/en/posts/...`
- 排序控制：`layouts/partials/sort-control.html`
- 静态排序页：`content/sorted/`
- 不要在 `.en.md` 里写语言无关的固定 `/posts/...` URL

### 6.5 页面切换与顶部进度条

- DOM 和脚本：`layouts/partials/page-transition.html`
- 在 `header.html` 最前面引入，保证遮罩尽早出现在 DOM 中
- 样式在 `assets/css/extended/custom.css` 的 `.page-transition` / `.page-progress`

行为：

- 页面进入：遮罩显示当前背景图和蒙版，再淡出
- 遮罩本身复用当前背景图和蒙版，切换时不会出现纯色空白
- 点击同源普通链接：遮罩淡入，约 260ms 后导航
- 顶部 3px 进度条在加载/切换时显示，下方显示“加载中...”毛玻璃标签
- 进度条文案来自 `i18n/zh.yaml` / `i18n/en.yaml` 的 `custom_page_loading`
- 加载标签在不支持 `backdrop-filter` 的浏览器里会自动回退到半透明底色
- 内部 `#锚点` 交给 PaperMod 原有平滑滚动，不触发整页切换
- 外链、`target="_blank"`、`download`、修饰键点击不拦截
- 支持 `data-no-transition` 跳过过渡
- 支持 `prefers-reduced-motion`
- 不需要 SPA，也没有使用 PJAX

如果以后加新的全局导航脚本，注意不要重复拦截点击，也不要在 `#锚点` 上阻止默认行为。

### 6.6 相关文章

文章页底部使用 Hugo 原生 `Related`：

- 配置在 `hugo.yaml` 的 `related` 段
- 匹配权重：columns 100 > keywords 80 > tags 50 = groups 50
- 最多显示 4 篇同语言文章
- 只在 `posts` section 显示
- 模板：`layouts/partials/related-posts.html`
- 样式：`.related-posts` / `.related-post-card`
- 没有相关文章时不显示空模块
- 不跨语言推荐

### 6.7 Taxonomy 描述

标签组：

- 在 `data/tag_groups.yaml` 的组对象里增加 `description`
- `/tags/` 的分组标题下显示
- `/groups/<组>/` 的标题下显示

栏目：

- 在 `content/columns/<专栏>/_index.md` 的 front matter 增加 `description`
- 栏目 term 页标题下显示
- `/columns/` 总览卡片显示摘要
- 正文内容仍然可以写更长的介绍

示例：

```yaml
title: "iNITAL 的垃圾站"
description: "ThinkPad、Windows 平板、复古电脑和各种电子垃圾的折腾记录。"
```

不要在 description 里重复整篇正文；它应该是一两句话的摘要。

### 6.8 阅读进度条

文章页底部有一条 2px 渐变进度条，统计 `.post-content` 的阅读进度：

- 顶部 3px 条：页面加载/切换进度
- 底部 2px 渐变条：正文阅读进度
- 不包含评论区、页脚等内容
- 正文图片加载后会重新计算
- 支持 `prefers-reduced-motion`
- 模板：`layouts/partials/reading-progress.html`
- 样式：`.reading-progress`

### 6.9 专栏内上一篇 / 下一篇

文章属于某个 `columns` 专栏时，文章底部的全局上一篇/下一篇会替换为专栏内导航：

- 显示“所属专栏”和专栏链接
- 按专栏内文章日期排序
- 上一篇是更早的文章，下一篇是更新的文章
- 只在专栏内有多篇文章时出现
- 不属于专栏的文章继续使用原来的全站上一篇/下一篇
- 中英文分别使用各自语言的专栏页面
- 模板：`layouts/partials/column-nav.html`
- 样式：`.column-nav`

### 6.10 首页置顶 / 精选

文章 front matter 控制：

```yaml
pinned: true     # 首页置顶区
featured: true   # 首页精选区
```

行为：

- 置顶区显示在首页介绍下方、普通文章列表上方
- 精选区显示在置顶区下方
- 置顶/精选文章不会重复出现在普通首页列表中
- 同时设置 `pinned` 和 `featured` 时，只进入置顶区
- 两组都按日期倒序
- 卡片完全复用普通文章列表卡片（`layouts/partials/post-card.html`），图片左右交替、封面、摘要、元信息、阅读量均与普通列表一致
- 唯一区别是卡片左上角叠加“置顶”或“精选”小标识（`.list-card-badge`），不改变原有卡片布局
- 区块不显示可见标题，避免与卡片左上角标识重复；仅保留 `aria-label` 供辅助技术识别
- 有 `cover` 的文章显示响应式封面图，没有封面则保持纯文字卡片
- 只在首页第一页显示
- 没有对应文章时不显示空模块
- 不限数量；不想展示时把 front matter 改回 `false` 或删掉
- 模板：`layouts/partials/home-special.html`、`layouts/partials/post-card.html`

### 6.11 随机文章

顶部导航右侧按钮区的骰子图标（位于日夜模式切换与查看背景图按钮之间）会随机打开一篇当前语言的已发布文章：

- 按钮在 `layouts/partials/header.html` 中，无需在菜单里配置
- 文章地址列表输出到按钮的 `data-random-posts`
- 点击时由 `layouts/partials/random-post.html` 随机选择，并排除当前正在阅读的文章
- 中英文各自只随机各自语言的文章（英文当前只有译文时数量会很少）
- 通过临时链接触发页面切换脚本，保留淡出效果和顶部进度条
- 没有 JavaScript 时回退到当前语言的 `/posts/` 列表页
- 随机范围是当前语言所有 `Section` 为 `posts` 的已发布文章，不受置顶/精选影响

### 6.12 归档页行级聚光玻璃

归档页（`/archives/`、`/en/archives/`）的每一行在“鼠标所在 / 当前阅读”时浮现一块轻档玻璃，静止时不显示任何面板。

- 样式：`assets/css/extended/custom.css` 的 `.archive-entry::before`
- 脚本：`layouts/partials/archive-focus.html`，由 `layouts/partials/extend_footer.html` 引入
- 粒度是**单条文章行**（`.archive-entry`）。不要改成整年或整月：`.archive-year` 高于视口，滚动时浏览器会重新触发 mouseenter / mouseout，整块玻璃会忽隐忽现
- 玻璃用轻档 `--tag-glass-*`，绝对定位伪元素、`inset: -4px -12px`、`pointer-events: none`，只改 `opacity`，不改盒模型（避免悬停时布局跳动）
- 上下只外扩 4px：相邻两行间距 10px，两行同时高亮也不会互相压住
- `.archive-entry` 加了 `isolation: isolate`，让伪元素的 `z-index: -1` 留在本行内部
- 桌面：`:hover` / `:focus-within` 淡入；`:hover` 限定在 `@media (hover: hover) and (pointer: fine)`，避免触屏点一下后 `:hover` 粘住
- 触屏：脚本只在 `(hover: none)` 设备上启用，桌面端不注册任何监听
  - 焦点线在视口高度约 42% 处（和“目标落在视口约 34% 处”的约定同一侧）
  - 滚动过程中全部熄灭，停稳约 150ms 后点亮焦点线穿过（或距离 ≤ 12px）的那一行，类名 `.is-current`
  - 页面顶部 / 底部没有行穿过焦点线时不点亮，不回退到第一行或最后一行
- 只监听 `scroll` / `resize` / `orientationchange`（passive），不拦截点击，不影响页面切换脚本
- 归档行本身是整行链接（`.entry-link` 覆盖），玻璃不拦截点击
- 支持 `prefers-reduced-motion`（不淡入）与 `@supports not` 兜底
- 没有 `.archive-entry` 的页面脚本直接 return

### 6.13 悬停动效统一

位置都在 `assets/css/extended/custom.css` 末尾。

- 上下篇 `.paginav a`：主题原本没有 `transition`，悬停是瞬时变色；现在 0.2s 过渡背景 / 阴影 / 位移，悬停与 `:focus-visible` 时上浮 2px、阴影 `--glass-shadow-hover`、背景 `--glass-bg-hover`
- 上下篇标题下划线：主题是 `.paginav span:hover:not(.title)` 瞬间加下划线；现在静止时 `text-decoration-color: transparent`，悬停淡入
- 文章底部标签 `.post-tags a`：同一套 0.2s，额外把边框换成 `--tertiary`（标签本身有 1px 边框，不会引起布局跳动）
- 悬停上浮时长统一 0.2s
  - 文章 / 专栏卡片（`.post-entry`、`.first-entry`、`.column-card`、`.post-single`）从 0.3s 改为 0.2s
  - `.searchResults li` 从主题的 `transform .25s` 改为 `transform` + `border-color` 0.2s（原来边框变色是瞬时的）
- 原来共享的 `.post-tags a:hover, .paginav a:hover` 规则已删除，悬停态统一在文件末尾声明
- `prefers-reduced-motion` 统一收尾块：关闭文章 / 专栏卡片、标签胶囊、相关文章、搜索结果、下拉菜单与箭头、排序菜单、桌面大纲条目、主题 `details::details-content` 的过渡，并取消上浮与箭头旋转
- 大动效（页面切换、进度条、灯箱、背景查看器、折叠框、归档行、上下篇、标签）在各自小节里单独处理；平滑滚动两处（主题锚点、`toc-sidebar`）本身已尊重该设置

---

## 7. 核心文件地图

| 文件/目录 | 作用 |
|---|---|
| `hugo.yaml` | 站点配置、语言、菜单、参数、Markdown、taxonomies |
| `vercel.json` | Vercel 构建、HUGO_VERSION、缓存头 |
| `content/posts/` | 中文文章与英文译文 |
| `content/columns/` | 专栏介绍页 |
| `content/sorted/` | 隐藏排序页父级 |
| `data/tag_groups.yaml` | 标签组与子标签的展示映射 |
| `content/about.md`、`about.en.md` | 关于页 |
| `content/archives.md`、`archives.en.md` | 归档页 |
| `content/search.md`、`search.en.md` | 搜索页 |
| `content/guestbook.md`、`guestbook.en.md` | 留言板 |
| `layouts/list.html` | 列表页、排序、阅读量、分页、组页 |
| `layouts/_default/single.html` | 文章详情、阅读量、语言切换相关 |
| `layouts/_default/guestbook.html` | 留言板 Waline |
| `layouts/taxonomy.html` | 标签总览、标签组总览、数量统计 |
| `layouts/columns/terms.html` | 专栏卡片 |
| `layouts/partials/header.html` | 导航、语言切换、下拉菜单、背景按钮 |
| `layouts/partials/waline.html` | 文章评论区 |
| `layouts/partials/comment-path.html` | 评论/阅读量共享路径 |
| `layouts/partials/toc-sidebar.html` | 桌面大纲 |
| `layouts/partials/sort-control.html` | 排序菜单 |
| `layouts/partials/background-viewer.html` | 全屏背景、换图 |
| `layouts/partials/page-transition.html` | 页面淡入淡出、顶部进度条 |
| `layouts/partials/extend_head.html` | 背景图、KaTeX、head 扩展 |
| `layouts/partials/extend_footer.html` | 页脚统计、运行时间、Mermaid、归档焦点线脚本引入 |
| `layouts/shortcodes/` | 内联的 Bilibili/网易云短代码 |
| `layouts/shortcodes/video.html` | webm/mp4/mkv 视频短代码 |
| `layouts/shortcodes/section-link.html` | 本篇章节引用，文章内平滑滚动 |
| `layouts/shortcodes/noindent.html` | 指定段落取消首行缩进 |
| `layouts/_default/_markup/render-image.html` | 正文图片响应式、懒加载和图注 |
| `layouts/partials/image-lightbox.html` | 正文图片原图灯箱 |
| `layouts/partials/related-posts.html` | 文章底部相关文章 |
| `layouts/partials/reading-progress.html` | 底部文章阅读进度条 |
| `layouts/partials/column-nav.html` | 专栏内上一篇/下一篇 |
| `layouts/partials/home-special.html` | 首页置顶/精选区块 |
| `layouts/partials/post-card.html` | 普通文章列表卡片，置顶/精选复用并叠加标识 |
| `layouts/partials/random-post.html` | 导航栏随机文章入口的随机跳转脚本 |
| `layouts/partials/archive-focus.html` | 归档页触屏焦点线，滚动停稳后点亮当前行 |
| `layouts/partials/collapse-control.html` | 折叠框右下角收起按钮的点击处理 |
| `i18n/zh.yaml`、`i18n/en.yaml` | 自定义 UI 文案 |
| `assets/css/extended/custom.css` | 全站视觉定制 |
| `static/` | logo、favicon、Safari 图标等 |
| `docs/` | 本手册，不参与构建 |

---

## 8. 部署与本地开发

### 8.1 Vercel

- 推送到 `main`
- Vercel 使用 `HUGO_VERSION=0.167.0`
- 构建命令：`hugo --gc --minify`
- 输出目录：`public`
- `/assets/*` 有长期缓存

### 8.2 本地预览

```bash
hugo server -D
```

- `-D` 包含草稿
- 不要用本地 `public/` 判断线上状态
- 本地 dev server 可能写入 `livereload.js`，这不是线上问题

### 8.3 构建检查

```bash
hugo --gc --minify --printPathWarnings
```

当前构建会剩下 Hugo/PaperMod 自身的弃用警告：

- `languageCode` 配置弃用
- `LanguageDirection` / `LanguageCode` / `LanguageName` 主题用法弃用

这些不是当前构建错误，但主题升级时值得处理。

---

## 9. 已知问题 / 待办

> 更新于 2026-12-19。

### 9.1 英文内容翻译

仍包含中文或未完成翻译的文件：

- `content/columns/iNITAL 的垃圾站/_index.en.md`：正文段落仍为中文
- `content/posts/yoga-3-11/index.en.md`：正文为中文，且 `draft: true`

其余英文页（`about.en.md`、`guestbook.en.md`、`search.en.md`、`hello-world.en.md` 等）已确认主要为英文。

处理原则：

- 未翻译完：`draft: true`
- 已经上线但不完整：翻译或 `robotsNoIndex`
- 不要为了“让英文站有内容”而保留中文正文

### 9.2 搜索/分类仍按语言分开

- 搜索索引不共享
- 标签、专栏 taxonomy 不共享
- 留言板评论已经共享

如果以后要做到“全站搜索包含中英文”，需要单独合并索引，不是改一个配置就能完成。

### 9.3 测试资源

`static/` 中可能有测试用图片/未使用图片。清理前先全局搜索引用，不要直接删除正在被文章引用的文件。

### 9.4 已处理（保留记录）

- **英文专栏封面 404**：已确认英文专栏页与分页页的封面都指向存在的 `/columns/.../cover.webp` 资源；正文图片 render hook 输出绝对 `RelPermalink`，[terms.html](D:/Blog/myblog/layouts/columns/terms.html) 的缩略图兜底也改为仅输出实际存在的资源，不再生成指向错误相对路径的图片
- **正文坏链**：`content/posts/HUAWEI-MateBook-E-2019/index.md` 中缺少协议头的链接已补全为 `https://blog.inital.top/posts/huawei-matebook-e-2019-linux/`
- **正文图片偏大**：已由 `layouts/_default/_markup/render-image.html` 生成响应式 WebP `srcset`，并保留原图用于灯箱

---

## 10. 不要做的事

1. 不要提交 `public/`
2. 不要直接改 `themes/PaperMod/`
3. 不要把中文文章批量改名为 `.zh.md`，当前约定是无后缀中文 + `.en.md` 英文
4. 不要在 `.en.md` 里写语言无关的固定 `url`
5. 不要只在一侧写 `translationKey`
6. 不要重复添加 `hreflang`
7. 不要随意改 `layouts/partials/comment-path.html`
8. 不要用 `.dark` 写深色样式，使用 `[data-theme="dark"]`
9. 不要把 `search.md` / `search.en.md` 的 `robotsNoIndex` 删掉
10. 不要引入 Hugo Modules 或依赖 Go 的构建步骤
11. 不要把 `layouts/partials/waline.html` 改成非懒加载
12. 不要在 `draft: true` 的文章里引用不存在的封面或图片

---

## 11. 发布 Checklist

- [ ] 中文 `draft` 已按需关闭
- [ ] 英文 `.en.md` 已翻译，不是中文复制品
- [ ] 英文未完成项保持 `draft: true`
- [ ] `title`、`date`、`description` 正确
- [ ] `tags`、`columns` 名称存在
- [ ] 封面和正文图片文件存在
- [ ] 中英文路径能配对，评论/阅读量路径符合预期
- [ ] 浅色/深色模式都预览过
- [ ] `hugo --gc --minify --printPathWarnings` 通过
- [ ] `git status` 没有多余文件
- [ ] push 后确认 Vercel 构建成功
- [ ] 线上检查文章、图片、评论、阅读量

---

## 12. 给其他 AI 的快速交接

如果让其他 AI 改这个站，先让它读：

1. 本文件
2. `hugo.yaml`
3. `layouts/partials/comment-path.html`
4. `layouts/partials/header.html`
5. `layouts/list.html`
6. `layouts/_default/single.html`
7. 与任务相关的 partial / CSS

需要它先确认：

- 当前语言是 zh 默认、en 在 `/en/`
- 英文只做译文，不独立发布
- 评论/阅读量按中文路径共享
- 留言板共享 `/guestbook/`
- 搜索和 taxonomy 仍然分开
- `public/` 不是源码
- 主题 submodule 不直接改

改完后至少跑：

```bash
hugo --gc --minify --printPathWarnings
```

并检查：

- 中文页面是否仍是 `lang="zh"`
- 英文页面是否仍是 `lang="en"`
- 归档 `/archives/` 和 `/en/archives/` 是否都存在
- 文章评论/阅读量的 `data-path` 是否仍指向中文路径
- 搜索页是否仍为 `noindex`
- `robots.txt` 和 `sitemap.xml` 是否还存在

---

## 13. 命令速查

```bash
# 本地预览（含草稿）
hugo server -D

# 只构建检查
hugo --gc --minify --printPathWarnings

# 新文章（Page Bundle）
hugo new content posts/my-post/index.md

# 发布
git add -A
git commit -m "post: 文章标题"
git push

# 查看改动
git status --short
git diff --stat
```


---

## 14. 当前进度与后续清单（2026-12-20）

### 已完成并验收

- 正文图片响应式缩放（保留原始比例），点击进入灯箱显示原图
- 灯箱支持封面图，淡入淡出、点击任意处 / Esc 退出
- 相关文章：`columns(100) > keywords(80) > tags(50) = groups(50)`，最多 4 篇
- 标签组（`groups` taxonomy + `data/tag_groups.yaml`）及标签组描述
- 专栏描述、专栏卡片
- 阅读进度条（文章底部，区别于顶部加载进度条）
- 专栏内上一篇 / 下一篇
- 首页置顶 / 精选（front matter 控制）
- 置顶 / 精选卡片复用普通文章卡片，仅左上角增加标识（已通过用户验收）
- 随机文章入口（顶部导航骰子图标，位于日夜切换与背景图按钮之间，等待用户验收）
- 页面切换淡入淡出 + 顶部进度条 + “加载中...”毛玻璃标签
- 折叠框、公式保护、noindent、视频短代码、本篇章节引用等正文能力
- 中英文共享评论 / 阅读量，英文仅作译文
- 归档页行级聚光玻璃（桌面 hover / 键盘 focus，触屏焦点线，轻档 `--tag-glass-*`）
- 上下篇与文章底部标签的悬停动效（0.2s，与“相关文章”卡片一致）
- 悬停上浮时长统一 0.2s；`prefers-reduced-motion` 统一收尾块

### 待用户验收

- 随机文章：点击顶部导航的骰子图标，应跳转到当前语言的随机文章；重复点击应尽量切换到不同文章
- 归档页触屏焦点线：真机触屏滚动停稳后，视口约 42% 处的那一行应点亮，滚动过程中应全部熄灭。本地只做了“伪造 `(hover: none)` + 重新执行内联脚本”的逻辑验证，没有在真机上跑过
- `prefers-reduced-motion`：开启系统“减少动态效果”后，卡片、标签胶囊、相关文章、菜单应不再上浮和过渡。本地只确认规则已生效在样式表中，没有做功能性实测

### 下一步

- 等待验收，或继续处理之前列出的可选项：
  - 下拉菜单 `max-height` 展开动画（内容高度固定却会“长高”，且超过 200px 会被裁）
  - 阅读进度条 `transition: transform 0.1s linear`（滚动驱动时略微滞后）
  - “加载中...”标签跟整页 `load` 绑定，图片多的文章页会挂得比较久
  - 浅 / 深色切换没有任何过渡（蒙版与玻璃层一起硬切）
  - Waline 在浅色模式下的可读性（输入框透明、占位符与“0 字”对比度低）

### 已知但暂不处理

- 少数英文 `.en.md` 仍是中文正文（见第 9.1 节）
- 搜索 / taxonomy 仍按语言分开（见第 9.2 节）
- `languageCode` 及 `.Language.LanguageDirection` 等 Hugo 弃用警告，后续可统一迁移
- 中文站仍有英文标题（`Posts` / `Columns` / `Tags` / `Search` / `GuestBook`），改 `content/posts/_index.md`、`content/search.md`、`content/guestbook.md` 的 `title` 与 taxonomy 标题即可，注意不要动 `url`

### 最近完成的修复（2026-12-20）

- 归档页行级聚光玻璃：桌面 `:hover` / `:focus-within`，触屏焦点线（42% 视口高、停稳 150ms 后点亮），轻档 `--tag-glass-*`
- 上下篇 `.paginav a`、文章底部标签 `.post-tags a` 补上 0.2s 悬停过渡（主题原本是瞬时变色），上下篇标题下划线改为淡入
- 悬停上浮时长统一 0.2s：文章 / 专栏卡片 0.3s → 0.2s，`.searchResults li` 补上 `transform` + `border-color` 过渡
- 新增 `prefers-reduced-motion` 统一收尾块，覆盖卡片、标签胶囊、相关文章、搜索结果、下拉与排序菜单、桌面大纲、主题 `details`
- 同步本手册：新增 6.12 / 6.13 两节，补充 6.2 的轻档玻璃、7 的文件地图、14 的进度与待验收项

### 最近完成的修复（2026-12-19）

- 启用并文档化 Hugo 内置的 `ref` / `relref` 跨文章链接，现有两处写死 URL 已改用 `relref`
- 修复 `HUAWEI-MateBook-E-2019` 正文中缺少 `https://` 的坏链
- 加固英文专栏封面 / 分页封面路径，重新构建后全站本地链接与资源扫描 0 个失效
- 清理本文档中过时的“已知问题”记录

### 每次改动后的最低检查

```bash
hugo --gc --minify --printPathWarnings
```

- 中文页面 `lang="zh"`，英文页面 `lang="en"`
- `/archives/` 与 `/en/archives/` 存在
- 评论 / 阅读量 `data-path` 仍指向中文路径
- 搜索页 `noindex`
- `robots.txt`、`sitemap.xml` 存在
- 首页无置顶/精选时普通列表不受影响
