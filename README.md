# tbt_images

> 个人技术博客的图片托管仓库（非代码项目）。

## 这是什么

这个仓库**不是软件项目**，而是 [技术博客](https://hyrx-tg.github.io/) 的图片图床：

- 通过 [Qexo](https://github.com/QexoHub/Qexo) 自动上传博客文章里的图片
- 图片以年/月组织（如 `Qexo/25/1/`）
- 博客文章通过 raw.githubusercontent.com 直接引用这里的图片链接

## 为什么单独建仓库

把图片和图床从博客源码仓库分离，可以：

1. 减小博客主仓库体积，加快 Hexo 构建和部署
2. 图片走 GitHub 全球 CDN，博客加载更快
3. 图片管理不影响博客的版本历史

## 相关项目

| 项目 | 用途 |
| :-- | :-- |
| [HYRX-TG.github.io](https://github.com/HYRX-TG/HYRX-TG.github.io) | 技术博客（Hexo + Butterfly），本图床的使用方 |
| [个人主页](https://github.com/HYRX-TG/HYRX-TG) | 项目索引与分类导航 |

---

<sub>本仓库内容由 Qexo 自动维护，一般无需手动修改。</sub>
