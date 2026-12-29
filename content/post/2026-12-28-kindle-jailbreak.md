---
layout: post
title: "把一台 2013 年的 Kindle 从抽屉里救活"
subtitle: "越狱、换名画锁屏、装 KOReader，再把烦人的自动更新关掉"
description: "一台吃灰的 Kindle Paperwhite 2，固件 5.12.2.2。用 WatchThis 漏洞越狱，装上 KUAL 和 KOReader，锁屏换成浮世绘和博物插画，把自己侧载的无 DRM 书捡回来，最后关掉 OTA。记一下全过程，包括卡了我一个小时的那个手势。"
excerpt: "锁屏永远是那几张特价图书广告，系统老得动不了。与其继续吃灰，不如花一个下午把它彻底改造一遍。"
author: "Huabing（Robin）Zhao"
date: 2026-12-28
image: "https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Tsunami_by_hokusai_19th_century.jpg/1280px-Tsunami_by_hokusai_19th_century.jpg"
tags: [Kindle, Jailbreak, WatchThis, KOReader, E-ink, DIY]
categories: [Tech, Life]
showtoc: yes
URL: "/2026/12/28/kindle-jailbreak/"
---

周末翻抽屉，翻出一台 2013 年的 Kindle Paperwhite 2。屏幕没坏，电池还能撑一周，就是系统实在太老：锁屏永远是那几张特价图书的广告，想换换不掉；只能用自带的阅读器，EPUB 还得先转格式。放着吃灰可惜，扔了更可惜。那就花个下午，看看能折腾成什么样。

目标想好了三件事：把锁屏换成自己喜欢的画，装一个能直接读 EPUB 的阅读器，再把系统的自动更新关掉。最后这条是保险：越狱靠的就是老固件里的漏洞，哪天被 OTA 偷偷升级堵上，这台机器就再也改不动了。

先交代一下设备。Kindle Paperwhite 2，也就是第六代，2013 年那批，Wi-Fi 版，序列号 9017 开头。固件停在 5.12.2.2，屏幕 758×1024 的灰度墨水屏。全程用一根 USB 线连着我的 Mac 操作。

## 动手之前，先备份

越狱这套流程会强制恢复一次出厂设置，机器上的东西全没。所以第一件事是整机备份。插上线进入存储模式，直接 rsync 整盘拷出来：

```bash
# Kindle 以 USB 存储挂载在 /Volumes/Kindle
rsync -a --delete /Volumes/Kindle/ ~/Kindle-backup/
# 拷完对一遍，确认和设备上一模一样
diff -r /Volumes/Kindle ~/Kindle-backup
```

我这台是 1330 个文件、421 MB，`diff` 跑完没有任何差异，才敢往下走。

这里插一句 macOS 的脾气：想把 Kindle 弹出时，`diskutil eject` 经常失败，报一个被 `mds_stores` 占用的错，那是 Spotlight 在给这个卷建索引。别跟它较劲，换成 `diskutil unmount force` 就行。这条命令后面还要用很多次，记着。

## 越狱：钻演示模式的空子

用的工具叫 [WatchThis](https://github.com/notmarek/WatchThis)，作者 katadelos，对应三个 CVE（2022-23224/23225/23226）。它钻的是 Kindle「店面演示模式」的空子：先把设备骗进演示模式，再借一个构造好的更新包往系统里塞一把开发者公钥，塞进去之后，自定义的 `.bin` 就能刷了。

从对应固件的目录里拿到 PW2 的那份 payload，核对了一下 MD5 跟包里 `demo.json` 写的 checksum 一致，就照官方流程走。大致是：恢复出厂，语言选 English (United States)；在搜索框敲 `;enter_demo` 进演示模式，然后从 Demo Menu 里 Sideload 那份 payload，装上配套的 hotfix，重启。

有个细节早期教程写的是选 en_GB，我实测 en_US 也能出 Sideload 选项，不用纠结。另一个更重要的细节：敲 `;enter_demo` 之前，屏幕一定要是亮的。它要是在锁屏睡眠状态，你怎么敲都没反应。我一开始就卡在这，以为命令失效了，其实是屏幕根本没醒。

这份 payload 我逐个文件看过，就是装了一把开发者公钥（`/etc/uks/pubdevkey01.pem`）加几个开发标志位，没别的动作，是干净的。装完重启看到正常主屏，就算成了。

## 手势那一步，我卡了快一个小时

真正折磨人的不是刷包，是中间要做的一个手势：两指点屏幕右下角，再往左滑，把一个隐藏菜单调出来。教程里一句话的事，我试了无数次就是出不来。

后来才想明白，问题还是屏幕状态。它那会儿在锁屏，我对着一张睡眠图点来点去，当然没用。先按一下电源把屏幕唤醒，再点右下角、往左滑，菜单就出来了。知道以后一秒钟的事，不知道的时候能把人耗到怀疑人生。官方那个演示视频帮我定位到了这一点，卡住的话值得看一遍：<https://www.youtube.com/watch?v=JzuIGbGPpig>。

整个过程里还白屏了好几次，刷包时也弹过一次 "Application Error"。别慌，这是墨水屏刷新或者系统框架重启没跟上，不是变砖。长按电源三四十秒硬重启，每次都能回来。

## 装上 KUAL，后面全靠它

越狱只是把门打开了，真正干活的是 NiLuJe 那套工具链。核心是 KUAL，一个越狱应用的启动器；配一个叫 MRPI 的包安装器，你把 `.bin` 丢进 `mrpackages/` 目录，它自己就装了。

把这几个安装包拷到 Kindle 根目录，在搜索框敲 `;log mrpi` 触发安装。屏幕上蹦出 "Hush little baby" 的字样，就是 MRPI 开始干活了，等它跑完即可。后面换锁屏、装 KOReader，都是往这个流程里喂包。

顺带记一个坑：有时候插上 USB，Mac 的系统信息里能看到设备在 USB 总线上，却死活不挂载成磁盘。这时候在 Kindle 上敲 `;uzb`，手动让它进 USB 存储模式就好了。

## 换上名画锁屏

换锁屏靠 NiLuJe 的 ScreenSavers hack。装好之后，图片放这个目录：

```
/mnt/us/linkss/screensavers/
```

有个必须知道的规矩：这个 hack 认的是 `bg_ssNN.png` 这种命名，`bg_ss00.png`、`bg_ss01.png` 往后排。我一开始用了带描述的文件名，结果全被忽略，图标也没换，白折腾。老老实实按它的编号来。

图片要先处理成墨水屏认的样子：758×1024 的灰度 PNG，而且满屏裁切、不留白边。我用 ImageMagick：

```bash
magick input.jpg -colorspace Gray \
  -resize 758x1024^ -gravity center -extent 758x1024 \
  -quality 92 bg_ss00.png
```

选什么图，中间走了点弯路。一开始我让 AI 生成了几张「中式极简」插画，装上一看，丑得我自己都不想解锁。后来换思路，去 Wikimedia Commons 上找公共版权的名作，效果立刻不一样。墨水屏是灰度的，浮世绘、老博物插画这类本来就靠线条和明暗的作品，比彩色照片合适得多。最后留了六张：歌川广重的《大桥骤雨》和《上野月之松》，葛饰北斋的《神奈川冲浪里》，海克尔的水母和蜂鸟博物插画，还有雷杜德的玫瑰植物图。

挑图有个教训值得单说：满屏裁切会牺牲掉画面边缘，所以很依赖完整构图的画不能选。比如北斋的《赤富士》，那个标志性的锥形山体一裁就没了；丢勒的犀牛，头和题字被切掉之后也认不出了。这两张我都弃了。构图偏满、主体居中的，才扛得住裁。

另外，抓图别太猛。Wikimedia 的 API 有速率限制，批量请求很容易撞上 429，加点延时退避，或者干脆用精确文件名去查，省得空跑。

换好之后，短按一下电源让它睡眠，名画就轮着出来了。要是还显示旧图，去 KUAL 里把 Screen Savers 的框架重启一下，这步可能又闪一下白屏，等它自己回来就好。

## 顺手装了 KOReader

既然门已经开了，就把 [KOReader](https://github.com/koreader/koreader) 也装上。这是个开源的第三方阅读器，排版、字典、PDF 重排都比原生强，关键是 EPUB 直接读，不用再转格式。

装法很省事：下对应机型的 zip，解压到 Kindle 根目录，它会自己在 KUAL 里加一个入口，点进去就能用。相当于给这台 Kindle 加了个第二桌面，想用原生就用原生，想要强排版就切 KOReader。

## 把自己的书捡回来

恢复出厂之后书都没了。亚马逊买的带 DRM 的那些不用管，重新下载就有；我真正在意的是自己侧载进去的那批无 DRM 的书，得挑出来拷回去。

于是写了个小脚本，按加密标志分类。MOBI 和 AZW 这类，加密类型写在 record0 偏移 `0x0C` 的位置：0 是没加密，1 是旧式加密，2 是亚马逊 DRM。EPUB 则看压缩包里有没有 `META-INF/encryption.xml`。

```python
# 读 MOBI/AZW 的 DRM 标志（record0 偏移 0x0C，2 字节大端）
import struct

def mobi_encryption(path):
    with open(path, "rb") as f:
        header = f.read(78)
        f.seek(78)
        first_offset = struct.unpack(">I", f.read(4))[0]
        f.seek(first_offset)
        rec0 = f.read(16)
    return struct.unpack(">H", rec0[0x0C:0x0E])[0]  # 0=无 1=旧式 2=DRM
```

扫下来，31 本是无 DRM 的，连着它们的 `.sdr` 目录一起拷回去，那里面存着阅读进度，拷回来翻到哪页还是哪页。剩下 21 本 KFX、19 本带 DRM 的 azw3 跳过。

拷的时候又撞上 macOS 一个老毛病：它会给每个文件生成一个 `._` 开头的隐藏伴随文件。这些东西留在 Kindle 上，书库里会冒出一堆乱码条目。记得拷完把它们删掉。

## 最后，关掉自动更新

这步是整件事的保险。越狱用的是老固件的漏洞，一旦 OTA 把系统升上去，漏洞补了，这台机器以后就改不动了。

关法很直接，用一个叫 renameotabin 的 KUAL 扩展，把负责更新的那两个二进制文件改个名，系统就找不到、更新不了了：

```sh
mntroot rw
cd /usr/bin
mv otaupd otaupd.bck
mv otav3  otav3.bck
mntroot ro
reboot
```

把扩展拷到 `extensions/` 目录，在 KUAL 里点一下 Rename OTA binaries，重启，自动更新就被挡住了。哪天想恢复，跑配套的 restore 把名字改回去就是。

## 一个下午之后

收工的时候，这台 2013 年的老机器变成了这样：越狱装好了 KUAL 和 KOReader，锁屏是六张轮换的名画，自己的书和阅读进度都回来了，自动更新也关死了。

还有两个想继续折腾的念头，这回先记下来。一个是把它做成墨水屏台钟：离线预渲染 1440 张图，一分钟一张，当锁屏循环推上去。另一个更有意思，越狱之后装上 USBNetLite 开 SSH，用 Python 定时生成一张信息图推到屏上，贴冰箱上当家庭信息屏：天气、旅行和假期倒计时、购物清单，购物清单直接连 Apple 提醒事项，手机上随手加一条，冰箱上就自动多一行。这两个做出来再单独写。

老设备不一定要扔。拆开系统的壳，它还能当很久的玩具。

---

*本文记录的是我对自己的设备做的改造，仅供参考。越狱有变砖和失保的风险，要动手请自己掂量。文中用到的锁屏图片都来自 Wikimedia Commons 上的公共版权作品。*
