---
layout: post
title: "修复 Ballex 和部分 Unity 游戏在 Android 13+ 卡在启动界面黑屏问题"
date: 2027-01-02 14:05 +0800
categories: [blog]
lang: zh-CN
description: "由于安卓13的通知权限授予方式发生变化，导致Unity游戏与授权弹窗冲突，无法进入游戏"
---

找到了几年前的手机版 Ballex 游戏，在安卓 13 设备无法打开，安卓 12 正常

经过AI排查，定位为权限问题：没有给通知权限！安卓13的通知授权页面与游戏冲突，导致游戏无法启动

解决方案：打开 Ballex 的应用信息界面，打开通知权限，强行停止应用后重新进入即可

AI排查结果

> 已经定位为权限问题：**Android 13 的通知运行时权限 `POST_NOTIFICATIONS` 未授权**。
>
> 证据：
>
> - 设备为 Android 13（SDK 33）；Ballex 版本 `1.1.6`，`targetSdk 28`。
> - 检查时 Ballex 进程 CPU 仅约 3.7%，但当前前台焦点不在 Ballex，而在 MIUI 权限页 `com.lbe.security.miui/...GrantPermissionsActivity`。
> - `dumpsys package` 显示：
>   - `android.permission.POST_NOTIFICATIONS: granted=false`
> - logcat 中该应用大约每 50ms 就发起一次权限请求：
>   - `REQUEST_PERMISSIONS ... callingPackage com.MushREB.Ballex`
> - 权限页窗口反复出现 `waitingToShow=true` 后立刻销毁，从未真正绘制出来，所以屏幕是黑屏、CPU 占用也低。
> - 反编译 APK 后确认：这是 Unity 2018.2 的权限请求组件；`onRequestPermissionsResult()` 收到空结果时会再次请求，在 Android 13 和 MIUI 权限逻辑下形成循环，阻塞 Ballex 启动。
>
> 授权并重启后：
>
> - `POST_NOTIFICATIONS: granted=true`
> - `REQUEST_PERMISSIONS` 请求次数变为 0
> - 前台焦点恢复为 Ballex
> - Unity 正常启动，画面队列约 60fps，无崩溃日志
> - 已进入 Ballex 欢迎界面，当前停在“点击确定进入教程”

![未授权时无法启动]({{site.baseurl}}/assets/2027/2027-01-02-ballex-android13-hang/physical-before-grant.png)  
未授权时无法启动

![授予通知权限后正常进入]({{site.baseurl}}/assets/2027/2027-01-02-ballex-android13-hang/physical-running.png)  
授予通知权限后正常进入
