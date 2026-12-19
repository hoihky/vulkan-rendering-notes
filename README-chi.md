# 用 Vulkan 搭建实时渲染器

这是一本**教学书**，讲如何用 Vulkan 设计并实现一套实时前向渲染器，并与参考引擎 **Afire** 同步动手。每一章都会讲理论、设计取舍，以及带真实 Afire 源码引用的逐步实现。

**中文站点：** 与英文站点分开，生成到 `site-zh/`。

HTML 站点的阅读体验最好：导航、搜索、语法高亮，以及章与章之间的跳转都已经做好。本仓库里的 Markdown 是源稿；建议跟着站点来读。

## 在本地生成站点

需要旁边有一份 [MDWeb](https://github.com/hoihky/MDWeb) 检出（可用 `MDWEB_DIR` 改路径）。

```bash
./build-site.sh
npx serve site-zh
```

中文站点落在 `site-zh/`，英文站点落在 `site/`。要换输出目录，分别设置 `ZH_OUT` 和 `EN_OUT`。然后打开 [http://localhost:3000](http://localhost:3000)（或 `serve` 打印出来的端口）。
