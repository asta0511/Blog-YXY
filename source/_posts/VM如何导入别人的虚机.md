---
layout: post
title: VM如何导入别人的虚机
tags:
  - 教程
  - VM
cover: 'https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dca0d7949c.png'
abbrlink: 28213
date: 2024-05-10 15:15:59
---

# VM如何导入别人的虚机

## 导言

我们在计算机学习过程中，往往需要大量的干净环境进行配置。我们可以下载他人的虚机导入到我们的VM中即可直接使用

## 准备

1. VMware Workstation Pro
2. 他人的虚机文件

## 步骤

1. 解压虚机文件，并找到虚机文件夹。我这里用ENSP虚机来演示
   ![1.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc2d37e6a5.png)

2. 打开VM，找到我们存放虚机文件的地方
   ![2.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc385b0d65.png)

3. 我们将解压的虚机文件方式根目录

   ![3.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc43018325.png)

4. 进入虚机文件夹，找到后缀名为.vmx的文件。双击打开

5. 选择我已复制虚机

   ![4.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc4b4b30db.png)

#### 注意：如果在此步骤结束 你已经可以打开虚机。后面的步骤可有可无。那么恭喜你 你已经按照成功。如果没有正常进入，进行下面的步骤

## 步骤（补充）

1. 右击虚机——点击设置——点击更改硬件兼容性
   ![5](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc5fd6312d.png)
2. 点击下一步——选择版本——找到可以兼容自己虚机版本的（推荐选择Workstation 17.x）
   ![6.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc6c2b2656.png)
3. 等待完成即可

到此处 恭喜你 你已经成功安装虚机
