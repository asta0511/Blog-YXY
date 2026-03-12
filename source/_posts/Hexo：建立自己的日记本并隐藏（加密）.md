---
title: Hexo：建立自己的日记本并隐藏（加密）
cover: 'https://pic.imgdb.cn/item/6570b336c458853aef3e163f.jpg'
tags:
  - Hexo
  - 插件
date: 2023.12.14
abbrlink: 24498
---
# Hexo：建立自己的日记本并隐藏（加密）
### 当使用Hexo构建个人博客时，您可能会希望创建一个私人日记本，其中的文章可以被隐藏或加密。在这个教程中，我将向您展示如何使用Hexo插件hexo-hide-posts（文章隐藏）和hexo-blog-encrypt（文章加密）来实现这一目标。
***
## 基础步骤：
### 步骤1：安装Hexo

首先，确保您已经安装了Node.js和Git。然后，使用以下命令安装Hexo：

```
npm install -g hexo-cli
```

### 步骤 2：创建Hexo博客

使用以下命令创建一个新的Hexo博客：

```
hexo init myblog cd myblog npm install
```
### 步骤 3：安装插件
#### 安装插件1 ：hexo-hide-posts（文章隐藏）
#### [Hexo 插件：hexo-hide-posts 文章隐藏 | 阳小楊 (yxyang.top)](https://blog.yxyang.top/posts/50010.html)
#### 安装插件2：hexo-blog-encrypt（文章加密）
#### [Hexo插件：hexo-blog-encrypt 文章加密 | 阳小楊 (yxyang.top)](https://blog.yxyang.top/posts/5848.html)
---
### 小楊有话说
对于文章加密推荐使用标签加密
优点：方便 快捷
配置完成之后只需要给日记加上“日记”标签即可进行加密
并且也可以给具有“日记”标签的文章设置独立密码（也可对单独文章取消加密）
详细请看
[Hexo插件：hexo-blog-encrypt 文章加密 | 阳小楊 (yxyang.top)](https://blog.yxyang.top/posts/5848.html)


