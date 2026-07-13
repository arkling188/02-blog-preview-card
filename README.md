# Frontend Mentor - 博客预览卡片解决方案

这是我完成的 [Frontend Mentor Blog preview card 挑战](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS)。

## 设计稿

### 桌面版

![博客预览卡片桌面版设计稿](./design/desktop-design.jpg)

### 在线访问

[查看在线页面](https://arkling188.github.io/02-blog-preview-card/)

## 概览

这个项目是一个博客预览卡片。页面中有黄色背景、白色卡片、文章插图、文章标签、发布日期、标题、摘要和作者信息。

相比二维码组件，这个项目多了更多结构分组、卡片阴影、交互状态和行内/块级元素相关知识。

## 使用的技术

- HTML5
- CSS
- Flexbox
- `box-shadow`
- `inline-block`
- `box-sizing: border-box`
- hover 状态

## 我学到了什么

### HTML 结构要按内容意义分组

这个卡片可以拆成几块：图片区域、文章元信息、文章内容、作者信息。

```html
<div class="card_meta">
  <span class="card_tag">Learning</span>
  <span class="card_label">Published 21 Dec 2023</span>
</div>
```

父级负责一组内容的位置，子元素负责各自样式。

### 图片外面不一定要包 div

如果图片只是单独展示，可以直接给图片加 class：

```html
<img class="banner" src="assets/images/illustration-article.svg" alt="">
```

只有在需要裁剪、叠加内容或固定比例时，才更需要外面包一层。

### 图片溢出的原因

如果只给图片外层盒子设置宽高，而没有限制真正的 `img`，图片可能会按照原始尺寸溢出。解决方式是给真正的图片设置宽度：

```css
.banner {
  width: 100%;
}
```

### 黑色硬边阴影

设计稿里的阴影不是模糊阴影，而是硬边偏移阴影：

```css
box-shadow: 8px 8px 0 black;
```

表示向右 `8px`，向下 `8px`，不模糊，黑色。

### inline、inline-block、block

`span` 默认是 `inline`，不会独占一行。

`inline-block` 像“小盒子”，可以设置 padding 和宽高，但仍然会和其他行内内容排在一行。

`block` 会独占一行。

本项目中标签适合用 `inline-block`，日期适合用 `block`：

```css
.card_tag {
  display: inline-block;
}

.card_label {
  display: block;
}
```

### 选择器不要写得太深

例如 `.container .card_meta .card_tag` 不是错，但小项目中可以简化成 `.card_tag`。选择器越长，优先级越高，后续覆盖也越麻烦。

## 遇到的问题

### 卡片内部间距如何管理

一开始容易到处写 `margin: 19px`。后来更清楚的做法是：卡片整体留白交给 `.container` 的 `padding`，区域之间再用 `margin` 或 `gap` 微调。

### 标签和日期为什么排在一行

因为它们都是 `span`，默认是行内元素。要让日期换行，可以设置：

```css
.card_label {
  display: block;
}
```

### hover 状态

标题 hover 时变色：

```css
.card_title:hover {
  color: hsl(47, 88%, 63%);
  cursor: pointer;
}
```

这个挑战本身要求交互元素有 hover 和 focus 状态，后续可以把标题改成链接，补充 `:focus`。

## 继续改进

- 可以把标题改成 `a` 标签，更符合可点击文章标题的语义。
- 可以补充 `:focus` 状态，照顾键盘用户。
- 可以把 CSS 拆成单独文件。
- 可以减少选择器嵌套，让样式更容易维护。

## 作者

- arkling

## 核心总结

```text
先按内容意义分组，再写样式。
图片是否包 div，看是否需要额外布局职责。
inline-block 能设置大小，但不会自动换行。
硬边阴影用 box-shadow 的第三个值 0。
选择器够用就好，不要越写越深。
```
