# 出行岛 · 公交地铁背屏

用高德地图乘公交、坐地铁时，翻到小米手机背面就能看路线和换乘提示。以 102 路转 2 号线为例：在车上时，蓝色进度点沿公交段前进；进入站外换乘后，重点切到下一条地铁线，背屏显示从哪个口进站、还要走多远。

**当前正式组件：v4.3.1（V4.3 C+B 兼容版）** · [下载组件 ZIP](https://github.com/wangjianghe-h/hypertransit-backscreen/releases/download/v4.3.1/hyper_transit_island.zip) · [查看 Release](https://github.com/wangjianghe-h/hypertransit-backscreen/releases/tag/v4.3.1) · [下载配套模块 APK](https://github.com/wangjianghe-h/HyperTransitIsland/releases/download/personal-rear-display-0.1.5-code10/HyperTransitIsland-0.1.5-rear-display-route-ab-code10-signed.apk)

## 真机背屏

下面两张均为 **REAREye r409 原版 + HyperTransitIsland 0.1.5 code10** 真机上运行内置演示时的背屏截图，未用模拟图替代。两张对应不同阶段，不是同一画面换色。

**亮屏 · 即将换乘。** 102 路这一段已走到约 85%；下方显示中心客运站、步行 65 米，以及转乘 2 号线的南门 C2 口。

![亮屏：102 路即将换乘 2 号线，中心客运站，步行 65 米至南门 C2 口。](docs/screenshots/v4.3.1/bright-transfer.png)

**自然息屏 · 站外换乘。** 进度点来到两段路线的交界，2 号线高亮；黑底上仍能看到南门 C2 口、方向和「站外步行 65 米 · 约 2 分钟」。

![自然息屏：2 号线高亮，南门 C2 口，往高铁南站，站外步行 65 米。](docs/screenshots/v4.3.1/aod-interchange.png)

## 安装

1. 准备支持背屏的小米 HyperOS 设备、高德地图，以及可用的 [REAREye](https://github.com/killerprojecte/REAREye)（组件最低版本号 **409**；实测 r409）。配套模块要求 Android 15 或以上、支持 libxposed API 102 的 LSPosed；已有可用环境不用重装 REAREye。
2. 想使用新版数据，请安装 [HyperTransitIsland 0.1.5 背屏兼容版 APK（versionCode 10）](https://github.com/wangjianghe-h/HyperTransitIsland/releases/download/personal-rear-display-0.1.5-code10/HyperTransitIsland-0.1.5-rear-display-route-ab-code10-signed.apk)，按[原项目安装说明](https://github.com/Amadeusssssss/HyperTransitIsland#readme)启用模块并确认其作用域。[个人版构建说明](https://github.com/wangjianghe-h/HyperTransitIsland/releases/tag/personal-rear-display-0.1.5-code10)与背屏 ZIP 是两项不同的下载。
3. 打开 REAREye 的组件管理器，导入 [v4.3.1 的 `hyper_transit_island.zip`](https://github.com/wangjianghe-h/hypertransit-backscreen/releases/download/v4.3.1/hyper_transit_island.zip)。**不要解压**，也不要下载 GitHub 自动提供的 `Source code (zip)`；默认分支根目录保留的是历史组件文件，不是此 Release 附件。
4. 运行模块内置演示检查显示，或在高德地图开始公共交通导航。组件读取已有通知，不会自行生成路线或站数；通知没有提供的信息不会补造。组件 ID：`hyper_transit_island`。

## 兼容与验证

| 环境 | 显示方式 |
| --- | --- |
| 配套 0.1.5 code10 + 新组件 | 个人模块只为自己发布的匹配高德通知提供后屏展示数据。卡片可显示两段路线、各段进度、换乘方向和站口。 |
| 旧模块 + 新组件 | 有旧版 `htiRear` 字段时，沿用原数据；没有可用扩展数据时，回退到基础通知显示。无需为此修改 REAREye。 |
| 想保留历史外观/版本 | [v3.0.0 原包](https://github.com/wangjianghe-h/hypertransit-backscreen/releases/tag/v3.0.0) 和 [V4.3 C+B 定版源码](https://github.com/wangjianghe-h/hypertransit-backscreen/tree/284ba9785106e4afb70d90bcde9c27014d734dc2) 仍保留。 |

真机演示验证了亮屏和自然息屏下的 **25% → 85% → 站外换乘**，以及切到无双段路线的场景时旧轨道会清除。旧模块配新组件的回退也已验证。完整缺失/非法字段矩阵在离线测试中覆盖；这些演示**不是实际通勤路测**。

**文件校验（SHA-256）**

| 下载 | 字节数 | SHA-256 |
| --- | ---: | --- |
| v4.3.1 组件 ZIP | 510569 | `e4cbdd88c05516ba78e5218f48f286c10a8db7492e9160bcddf2fe4c86c32ffa` |
| 配套 code10 APK | 1078755 | `d593fa21a77d7b60f310c3f11113dfb81facb50a8d2bf70205a1458142c02e75` |

## 项目来源

本仓库提供背屏组件，导航展示数据来自 [HyperTransitIsland 原项目](https://github.com/Amadeusssssss/HyperTransitIsland)，背屏宿主是 [REAREye](https://github.com/killerprojecte/REAREye)。[上游 PR #1](https://github.com/Amadeusssssss/HyperTransitIsland/pull/1) 提议通过独立通知字段提供只读展示数据，目前尚未合并。原版 REAREye 不会把任意顶层通知字段直接交给模板，因此 [code10 的后屏兼容层](https://github.com/wangjianghe-h/HyperTransitIsland/tree/c4b36095d8504f8b347ecfcd9f12cea1052926e7) 单独维护，不属于上游 PR。

[NekoStash 商店投稿 #48](https://github.com/NekoStash/submission/issues/48) 目前待审核；投稿不等于已上架，现可从上面的正式 Release 直接下载。
