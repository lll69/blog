---
layout: post
is_changelog: true
title: "LAndroid-Web Changelog / 更新日志"
date: 2026-12-26 14:36 +0800
last_modified_at: 2026-12-26 14:36 +0800
categories: [changelog]
lang: zh-CN
permalink: /changelogs/landroid-web.html
top_title: Changelogs
top_link: /changelogs/
---

以下列出 LAndroid-Web 项目的主要更新日志．  
The following lists the major changelogs of the LAndroid-Web project.

## 2026-12-26
* 将 index.html 基于反色的深色模式修改为基于 CSS 的深色模式  
  Change index.html from an inverted-color dark mode to a CSS-based dark mode
* 修复 Chrome/Chromium 在深色模式下按钮颜色不正常问题  
  Fix the issue where button colors in Chrome/Chromium look wrong in dark mode
* 添加 `Play 17Preview content` 和 `Don't plant flags when landing` 选项  
  Add options `Play 17Preview content` and `Don't plant flags when landing`

## 2026-12-23
* 修复部分基于 WebView 的浏览器无法长按的问题，通过创建额外的 `Skip Animation` 按钮并添加 `-webkit-touch-callout: none`  
  Fixed the issue where some WebView-based browsers couldn't long-press by creating an extra `Skip Animation` button and adding `-webkit-touch-callout: none`
* 将 favicon15.svg 和 baklava_platlogo.svg 中的 `#00000000` 改为 `transparent` 以避免 WebView 显示问题  
  Change `#00000000` to `transparent` in favicon15.svg and baklava_platlogo.svg to avoid WebView display issues


## 2026-12-21
* 修复全屏按钮在较新版 Chrome / Chromium-based 浏览器上无法退出全屏问题  
  Fixed the issue where the fullscreen button couldn't exit fullscreen on newer versions of Chrome/Chromium-based browsers

## 2026-12-20

* 向更多页面添加更新日志链接  
  Added changelog links to more pages
* 将部分彩蛋的 `alert()` 改为 Snackbar 显示  
  Changed some of the Easter Eggs from `alert()` to display as a Snackbar
* 添加关于 FPS、vFPS、cFPS 以及 15/16 彩蛋右下角控件的说明  
  Added notes on FPS, vFPS, cFPS, and the bottom-right controls in 15/16 Easter Egg
* 添加 [浏览器需求](https://landroid.js.org/browsers.html) 页面  
  Added [Browser Requirements](https://landroid.js.org/browsers.html) page
* 修复网速较慢时彩蛋列表返回闪白屏问题  
  Fixed the issue where the Easter Egg list flashes a white screen when going back with a slow internet connection

## 2026-12-19

* 为更多彩蛋添加旧版浏览器支持，已在 Chrome 53 进行测试  
  Added support for more Easter Eggs on legacy browsers, tested in Chrome 53
* 添加更新日志页面  
  Added the changelog page
* 修复 Planet Viewer 页面在切换版本后查找结果错误的问题  
  Fixed an issue where Planet Viewer returned incorrect search results after switching versions

## 2026-12-18

* 14/15/16 版本为一些不支持 `BigInt` 的旧版浏览器添加支持，已在 Chrome 53 进行测试  
  Added support for the 14/15/16 versions on legacy browsers that don't support `BigInt`, tested in Chrome 53

## 2026-11-30

* 可以在 14/15/16 版本中体验 17Preview 彩蛋内容  
  The 17Preview Easter Egg content can now be experienced within the 14/15/16 versions
* 向 Planet Viewer 和彩蛋列表添加浏览器功能检测  
  Added browser feature detection to Planet Viewer and the Easter Egg list
* 向 15(V)/16(Baklava) 版本添加 cFPS 显示（实际每秒计算帧数）  
  Added cFPS display (Actual frames calculated per second) to the 15(V)/16(Baklava) versions

## 2026-11-29

* 修复 16(Baklava) 版本的文字与 AUTO 按钮重叠问题  
  Fixed the text overlapping issue with the AUTO button in the 16(Baklava) version
* 删除对浏览器 `String.prototype.matchAll` 的要求  
  Removed the requirement for `String.prototype.matchAll`
* 修复 en-US 语言下日期格式错误问题  
  Fixed the incorrect date format in the en-US locale
* 修复轨迹 Deque 问题  
  Fixed the Deque issue with ship tracks
* 彩蛋列表添加 16(Baklava) 版本进入页  
  Added the 16(Baklava) landing page to the Easter Egg list
* 添加 [17Preview Easter Egg Planet Viewer](https://landroid.js.org/viewer17.html) 页面  
  Added the [17Preview Easter Egg Planet Viewer](https://landroid.js.org/viewer17.html) page

## 2026-11-25

* Planet Viewer 页面查找功能只能查找存在的日期  
  The search function on the Planet Viewer page can only look for dates that exist.
* 修复 15(V)/16(Baklava) 版本的字体字号  
  Fix the font size for 15(V)/16(Baklava) versions

## 2026-11-24

* 修复 16(Baklava) 版本在暂停时无法手动缩放问题
* Planet Viewer 页面添加查找功能
* 将 16(Baklava) 版本星系名称从 BKL 修复为 16

## 2026-10-19

* 修复 Planet Viewer 深色模式异常
* Planet Viewer 页面显示日期标题

## 2026-09-27

* 添加 16(Baklava) 版本图标
* Planet Viewer 添加 16(Baklava) 版本入口
* 各个页面添加深色模式支持

## 2026-09-06

* 16(Baklava) 版本缩放添加平滑过渡
* 15(V)/16(Baklava) 版本默认隐藏控件

## 2026-08-14

* 添加 KitKat 彩蛋进入页
* 将 16(Baklava) 版本星系名称从 VIC 修复为 BKL
* 添加 16(Baklava) 版本 AUTO 按钮

## 2026-08-13

* 添加 KitKat 彩蛋

## 2026-07-31

* 彩蛋列表添加 [Planet Viewer](https://landroid.js.org/viewer.html) 入口
* 将 15(V)/16(Baklava) 版本最大倍速从 32x 修改为 50x
* 将 14/15/16 页面标题从 `Easter Egg Player` 修改为 `Easter Egg Simulator`
* 修复：在 15(V) 版本总是显示 THR 状态
* 14/15/16 版本允许鼠标右键显示浏览器菜单

## 2026-06-16

* 添加 JellyBean 彩蛋

## 2026-06-14

* 彩蛋列表添加 UpsideDownCake / VanillaIceCream 版本进入页
* 修改彩蛋列表部分彩蛋的进入方式

## 2026-06-13

* 添加 Gingerbread / Honeycomb / IceCreamSandwich 彩蛋
* 向主页添加 [彩蛋列表](https://landroid.js.org/eggs/) 入口

## 2026-06-12

* 添加 16(Baklava) 版本
* 添加 [彩蛋列表](https://landroid.js.org/eggs/) 页面

## 2026-01-22

* 将 15(V) 版本星系名称从 UDC 修复为 VIC
* [Planet Viewer](https://landroid.js.org/viewer.html) 页面添加多个主题
* [Planet Viewer](https://landroid.js.org/viewer.html) 页面添加显示所有小数位的选项

## 2026-01-21

* 将 Autopilot 状态显示从顶端移到底端
* 优化了轨迹绘制性能
* 向 15(V) 版本增加倍速功能

## 2026-01-17

* 更改 vFPS 计算方法
* 鼠标双击可固定操作手柄
* 将 `#rrggbbaa` 颜色改为 `rgba(r,g,b,a)` 颜色以避免 Android WebView 显示问题

## 更早

* 2026-01-10: 添加 [Planet Viewer](https://landroid.js.org/viewer.html) 页面
* 2026-01-09: 添加 Roboto Mono 字体，将所有显示名称改为首字母大写
* 2025-08-17: 修改 FPS 计算方法
* 2025-08-16: 修改 Dynamic zoom 算法，缩放更加平滑
* 2025-08-10: 向 15(V) 版本增加暂停、自动隐藏控件功能
* 2025-07-16: 使用 [landroid.js.org](https://landroid.js.org) 域名
* 2025-07-15: 加入 15(V) 版本
* 2025-07-14: 第一个版本完成
* 2025-07-11: 项目创建
