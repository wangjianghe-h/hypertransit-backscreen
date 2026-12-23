# 出行岛 · 公交地铁：V4.3 C+B 显示兼容版

这是独立的个人兼容分支，保留 V4.3 C+B 的布局和资源，只更新读取通知数据的方式。已用未修改的 REAREye r409 验证；无需更换 REAREye。原 [V4.3 C+B 定版](https://github.com/wangjianghe-h/hypertransit-backscreen/tree/284ba9785106e4afb70d90bcde9c27014d734dc2) 和 [V3 发布版](https://github.com/wangjianghe-h/hypertransit-backscreen/releases/tag/v3.0.0) 不受影响。

## 文件与导入

1. 配套个人模块：[HyperTransitIsland 0.1.5-rear-display-route-ab（versionCode 10）签名 APK](https://github.com/wangjianghe-h/HyperTransitIsland/releases/download/personal-rear-display-0.1.5-code10/HyperTransitIsland-0.1.5-rear-display-route-ab-code10-signed.apk)（[个人预发布说明](https://github.com/wangjianghe-h/HyperTransitIsland/releases/tag/personal-rear-display-0.1.5-code10)｜[对应源码](https://github.com/wangjianghe-h/HyperTransitIsland/tree/c4b36095d8504f8b347ecfcd9f12cea1052926e7)）。
2. 在 REAREye 组件管理器中直接导入 [hyper_transit_island.zip](./hyper_transit_island.zip?raw=true)，无需解压。不要使用 GitHub 的 “Download ZIP”，那是仓库源码快照。组件 ID 为 `hyper_transit_island`；通知源为高德地图 `com.autonavi.minimap / template_v2`。

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| 背屏组件 ZIP | 510569 | `e4cbdd88c05516ba78e5218f48f286c10a8db7492e9160bcddf2fe4c86c32ffa` |
| 配套 code10 签名 APK | 1078755 | `d593fa21a77d7b60f310c3f11113dfb81facb50a8d2bf70205a1458142c02e75` |

## 数据从哪里来

[上游 PR #1](https://github.com/Amadeusssssss/HyperTransitIsland/pull/1) **只**从发送端提供独立的 `Notification.extras["ht_transit_display"]` 展示数据，不改小米焦点通知 JSON。原版 REAREye 模板并不能直接读取任意顶层 extra，所以仅安装纯 PR 构建，不等同于配好了这张扩展卡。

配套个人 APK 在编译时显式开启兼容层，仅对模块自己发布的对应高德通知，将同一个展示对象镜像到 `miui.rear.param → rear_param_v1.ht_transit_display`，并指定本组件的 `business=hyper_transit_island`。不会覆盖发送前已有的后屏通知键。这个兼容层不在上游 PR 中。本主题优先使用合法的新镜像，旧版模块可继续走 `param_v2.htiRear`；两者都不可用则显示基础通知。

## 实测边界

- 真机使用模块内置演示、原版 REAREye r409 和配套 code10：场景 5、6、8 在亮屏及自然息屏各验证一次（25% → 85% → 站外换乘）；连续切换 5 → 8 → 0 → 11 时，旧的双段轨道会清除。旧模块配新主题的回退也在真机验证通过。
- 空对象、非法字段与异业数据等完整矩阵采用离线测试；共 201 条读取断言，另跑过 404 项布局/换乘检查。没有把这些离线结果计作真机实测。
- 以上是内置演示，不是真实公交、地铁通勤路测；不会保证所有宿主版本或地图数据组合都有相同表现。
