# 出行岛 · 公交地铁｜V4.3 C+B

供 RearEYE 导入的高德公交、地铁背屏通知组件。本分支保留 V4.3 C+B 定版的原始 ZIP 和展开内容；没有修改布局、资源或功能。V3 仍由 [v3.0.0](https://github.com/wangjianghe-h/hypertransit-backscreen/releases/tag/v3.0.0) 提供。

## 导入

下载本分支根目录的 [hyper_transit_island.zip](./hyper_transit_island.zip?raw=true)，直接导入 RearEYE，无需解压。不要使用 GitHub 的 “Download ZIP”，那是整个仓库的快照，不是组件包。

- 文件大小：508681 字节
- SHA-256：`6229d4452d2d6f8b444652264a0798655bcf0842cd7e3653d473b319ad090991`
- 组件 ID：`hyper_transit_island`；类型：`notification`；场景：高德地图 `template_v2`
- 组件声明的最低宿主版本号为 `409`，依赖高德地图（`com.autonavi.minimap`）和 HyperTransitIsland（`io.github.amadeusssssss.hypertransit`）。

## 兼容与验证

旧版模块如果只发送基础通知字段，组件会回退到基础显示。完整扩展卡片需要模块发送 `htiRear.v = "1"`；两段线路的站数、颜色、换乘状态及段内进度还需要相应的 `htiRear.track` 字段。配套版本是 [HyperTransitIsland rear.3 源码](https://github.com/wangjianghe-h/HyperTransitIsland/tree/a32a465cb1e37d6f5d8c4c4dab505d5769547b25)，可查看[该提交的构建记录](https://github.com/wangjianghe-h/HyperTransitIsland/actions/runs/51036644035)。组件本身不生成导航数据，也不包含模块 APK。

定版验证使用真机上的模块内置演示，不是实际公交或地铁通勤测试。线路名称、站数与进度取决于高德和模块提供的数据。
