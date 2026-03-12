---
layout: post
title: VM安装ENSP教程（附赠完整的VM虚拟机文件）
tags:
  - VM
  - 教程
cover: 'https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dca0d7949c.png'
abbrlink: 23473
date: 2024-05-10 15:20:02
---

# VM安装ENSP教程（附赠完整的VM虚拟机文件）

## 前言：

在自己电脑上安装ENSP的时候，因为环境混乱，导致安装出现了大量问题。然后想不如直接在VM虚拟机上安装。也发现了各种困难，但是都克服了。

## 准备：

  1. 系统：ed2k://|file|cn_windows_10_education_version_1703_updated_march_2017_x64_dvd_10194187.iso|4470315008|BA9D2AB8865B80C2227E6E08BB2DD2AE|/（win10 1703 ：我在msdn下载的）
  2. VirtualBox和ensp下载链接
     【阿里云盘】：VM安装ENSP https://www.aliyundrive.com/s/7oxEgr7ntGc 点击链接保存，或者复制本段内容，打开「阿里云盘」APP ，无需下载极速在线查看，视频原画倍速播放。
     【百度网盘】：链接：https://pan.baidu.com/s/1hsjQ0XmWvl2gXgHI_8vQyQ?pwd=fnwc 提取码：fnwc
     【夸克云盘】我用夸克网盘分享了「VM安装ENSP」，点击链接即可保存。打开「夸克APP」，无需下载在线播放视频，畅享原画5倍速，支持电视投屏。链接：https://pan.quark.cn/s/ed2e198391ab  提取码：bpgH 

## 安装步骤

### 提醒

一定要安装顺序，进行操作。不然会导致一些未知错误。

### 操作

1. 安装win10虚拟机

2. 开机后关闭防火墙（反正是虚拟机，能管的我都关了）
   教程：https://blog.yxyang.top/posts/32258.html

3. powershell（管理员）禁用hyperv（需要重启生效）

   ```
   bcdedit /set hypervisorlaunchtype off
   ```

   ![1.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dbef418803.png)

4. 重启

5. 安装VirtualBox

6. 安装ensp（我下文提供的ensp安装包里面就有VirtualBox，但是版本不对，所以我又提供了一个新的，在第5步就已经安装了-->所以安装时，不要勾选下图那个框）
   ![3.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc0b327d5e.png)

   Tip：安装顺序是先安装VirtualBox，再安装ENSP以及配套软件

   ![2.png](https://yxyangpic.oss-cn-hangzhou.aliyuncs.com/2024/05/10/663dc0218532b.png)

7. 重启（到此处一共需要重启两次 这里一次 第四步一次）

8. 开机后启动ensp，启动AR2220测试，启动设备，打开命令窗，还是会出现####### 刷屏，后来发现稍作等待就会出现奇迹

## 总结

按照教程进行操作即可在VM虚拟机里安装ENSP。如果不想按照教程我也准备了懒人压缩包

懒人包下载链接
【阿里云盘】：VM安装ENSP https://www.aliyundrive.com/s/7oxEgr7ntGc 点击链接保存，或者复制本段内容，打开「阿里云盘」APP ，无需下载极速在线查看，视频原画倍速播放。
【百度网盘】：链接：https://pan.baidu.com/s/1hsjQ0XmWvl2gXgHI_8vQyQ?pwd=fnwc 提取码：fnwc
【夸克云盘】我用夸克网盘分享了「VM安装ENSP」，点击链接即可保存。打开「夸克APP」，无需下载在线播放视频，畅享原画5倍速，支持电视投屏。链接：https://pan.quark.cn/s/ed2e198391ab提取码：bpgH 

VMware 虚机安装教程：https://blog.yxyang.top/posts/28213.html
