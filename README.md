# 枝江三视图集

嘉然、贝拉、乃琳、心宜和思诺的服装与角色多视角参考图。图集以录播截图为素材，通过 AI 生成并按角色归档。

**[浏览在线图集 →](https://asoul-gallery.pages.dev/)** · [查看仓库原图](./content)

[![嘉然、贝拉和乃琳的五周年团服，分别展示正面、背面及左右侧面](./assets/readme/anniversary-gallery.webp)](https://asoul-gallery.pages.dev/)

## 角色相册

| 角色 | 在线相册 | 原图目录 | B 站主页 |
| --- | --- | --- | --- |
| 贝拉 | [浏览](https://asoul-gallery.pages.dev/bella/) | [`bella`](./content/bella) | [贝拉kira](https://space.bilibili.com/672353429) |
| 嘉然 | [浏览](https://asoul-gallery.pages.dev/diana/) | [`diana`](./content/diana) | [嘉然今天吃什么](https://space.bilibili.com/672328094) |
| 乃琳 | [浏览](https://asoul-gallery.pages.dev/eileen/) | [`eileen`](./content/eileen) | [乃琳Queen](https://space.bilibili.com/672342685) |
| 心宜 | [浏览](https://asoul-gallery.pages.dev/fiona/) | [`fiona`](./content/fiona) | [心宜不是心仪](https://space.bilibili.com/3537115310721181) |
| 思诺 | [浏览](https://asoul-gallery.pages.dev/gladys/) | [`gladys`](./content/gladys) | [思诺snow](https://space.bilibili.com/3537115310721781) |

相册中点开图片可放大查看或下载。站内还有[脑洞波](https://asoul-gallery.pages.dev/naodongbo/)和[其他素材](https://asoul-gallery.pages.dev/other/)相册。

图片仅供非商用，可免费使用，无需标注来源。AI 生成图与原 3D 模型可能存在细节差异，使用前请与原素材核对。

## 本地预览

安装 [Hugo Extended](https://gohugo.io/installation/) 和 [Go 1.25 或更新版本](https://go.dev/doc/install)。

```bash
git clone https://github.com/urlyy/asoul_gallery.git
cd asoul_gallery
hugo server
```

打开 <http://localhost:1313/>。运行 `hugo` 可将静态站点生成到 `public/`。

要补充图片，把 PNG 放入对应相册目录。相册封面和图片说明可在同目录的 `index.md` 中设置。

## 主题与部署

- 站点主题使用 [Hugo Gallery](https://github.com/nicokaiser/hugo-theme-gallery/)（通过 Hugo Modules 引入）。
- 部署参考 [Cloudflare Pages 的 Hugo 部署指南](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/)。
- 站点图标参考 [favicon 配置教程](https://ibrights.github.io/post/blog20210527/)与 [RealFaviconGenerator](https://realfavicongenerator.net)。

## 许可与版权

本项目的网站代码采用 [MIT License](./LICENSE) 开源。

本项目收录的图片素材不适用 MIT License。在项目作者有权授权的范围内，图片使用须遵守以下约定：

- 允许免费用于非商业用途，包括转载、修改及二次创作。
- 无需署名或注明来源。
- 未经许可，禁止商业使用。

A-SOUL 相关角色形象、服装设计及原始素材的知识产权归各自权利人所有。
本项目为非官方粉丝作品，与官方无关。上述授权不涉及第三方享有的权利。
