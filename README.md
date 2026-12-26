# iQOO Infograph

一款面向 **iQOO Watch GT 2** 的 BlueOS 方形表盘作品，基于 BlueOS Studio 官方 Watchface 模板开发，包名为 com.iqoo.infograph。

## 预览

![Infograph 静态底图](src/watch3001/assets/infograph_base_432x514.png)

上图是表盘的静态底图。时间、指针、数据和弧形进度由表盘代码在设备运行时绘制，因此底图预览不包含实时读数。

## 当前功能

- 数字时间与中心模拟时针、分针、秒针
- 电量百分比及随电量变化的弧形进度
- 当前温度、当日高低温及天气弧形进度
- BlueOS 计步器步数和运动健康心率
- AOD 样式下隐藏秒针

天气通过 BlueOS 网络接口请求 Open-Meteo，目前使用香港坐标；如需其他地区，请在 src/watch3001/index.ux 中更换天气请求坐标。

## 在 BlueOS Studio 中预览和打包

1. 用 BlueOS Studio 打开本项目根目录。
2. 选择 watch-square 目标预览表盘布局。
3. 使用 **Build Package** 生成调试包，在 iQOO Watch GT 2 上安装并从表盘选择界面验证。
4. 发布或提交作品集前，按 vivo 平台要求使用自己的签名和表盘 ID。

签名私钥、证书、依赖目录和生成的构建包均由 .gitignore 排除，不应提交到公开仓库。
