---
abbrlink: 36878
categories:
  - - Hexo
  - - ' 教程'
cover: 'https://pic.imgdb.cn/item/6570b336c458853aef3e163f.jpg'
date: '2023.12.10'
tags:
  - Hexo
  - ' 教程'
title: 如何在GitHub上部署Hexo博客
updated: '2023-12-8T20:58:44.356+8:0'
---
## 前提条件

在开始之前，确保你已经完成了以下几步：

1. 安装[Node.js](https://nodejs.org/)。
2. 安装[Git](https://git-scm.com/)。
3. 拥有一个GitHub账户。
4. 创建一个名为`<your-username>.github.io`的新仓库，其中`<your-username>`是你的GitHub用户名。

## 安装Hexo

首先，通过npm安装Hexo命令行工具：

```bash
npm install -g hexo-cli
```

接着，初始化你的Hexo项目：

```bash
hexo init my-blog
cd my-blog
npm install
```

## 配置你的Hexo博客

修改 `_config.yml` 文件，确保至少修改以下部分：

```yaml
# Deployment
## Docs: https://hexo.io/docs/deployment.html
deploy:
  type: git
  repository: git@github.com:<your-username>/<your-username>.github.io.git
  branch: master
```

记得将 `<your-username>` 替换成你的GitHub用户名。

## 安装部署插件

为了使Hexo能够部署到GitHub Pages，你需要安装 `hexo-deployer-git` 插件：

```bash
npm install hexo-deployer-git --save
```

## 生成静态文件并部署

现在，你可以通过以下命令生成静态文件并部署到GitHub Pages：

```bash
hexo clean
hexo generate
hexo deploy
```

## 访问你的博客

部署完成后，你可以通过访问 `https://<your-username>.github.io` 来查看你的Hexo博客。

## 结语

恭喜你！现在你已经成功在GitHub Pages上部署了自己的Hexo博客。你可以开始自定义主题、发布文章和分享你的知识了。

---

希望这篇教程对你有所帮助，如果有任何问题，欢迎在评论区留言讨论。

```

```
