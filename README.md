<div align="center">
  <img src="icon.png" width="96" alt="ZV Studio">
  <h1>ZV Studio</h1>
  <p><strong>为初代索尼 ZV-E10 写的 iPhone 传图、遥控与轻修图 App</strong></p>
  <p>
    <img alt="iOS 26+" src="https://img.shields.io/badge/iOS-26%2B-000000?style=flat-square">
    <img alt="ZV-E10" src="https://img.shields.io/badge/Camera-ZV--E10%20Gen%201-f5a623?style=flat-square">
    <img alt="LiveContainer" src="https://img.shields.io/badge/Install-LiveContainer%20%2F%20SideStore-2f81f7?style=flat-square">
  </p>
</div>

> 非官方项目，与索尼无关联。未上架 App Store，通过 LiveContainer / SideStore 侧载。

## 为什么做它

初代 ZV-E10 在官方移动端的体验有几处绕：

- **Creators' App 的机型列表只有 ZV-E10 II**，初代 ZV-E10 不在官方支持范围，需要第三方补丁才能连。
- **Imaging Edge Mobile 更像一个传图工具**：批量选择、按日期浏览、筛选都比较弱，导入中断后要重来。
- **数据线模式不开放存储**：初代 ZV-E10 在 USB 模式下无法导入照片，iOS 也没有开放的 USB Host，Wi-Fi 直连才是可行路径。

| 官方 App 的痛点 | ZV Studio 的做法 |
| --- | --- |
| Creators' App 不支持初代 ZV-E10 | 专为初代 ZV-E10 实现 Wi-Fi PTP/IP 连接 |
| 整卡枚举慢、导入断了要重来 | 按日期浏览，滚到可见才读；分批导入、暂停、重试、续传 |
| 部分地区需要登录云账号 | 全程本地，不需要账号，也不上传云端 |
| 手机端没有顺手的 LUT / 滤镜工作流 | 内置滤镜 + `.cube` 导入 + 批量套用 |

ZV Studio 专门为初代 ZV-E10 重写了连接、浏览和传输链路，目标很简单：**连上、看图、传走、修一下**。

## 能做什么

- **连接相机**：扫描相机屏幕上的二维码自动填热点，也可以手动连 `DIRECT-xxxx`；支持「查看照片」「照相模式」两种入口。
- **按日期浏览整卡**：年 / 月 / 日层级，按天分组；缩略图滚到可见才加载，不一次性拉完整卡。
- **分批导入**：选原图或 2M JPEG，队列串行传输，支持暂停、重试、断点续传，不阻塞继续浏览。
- **遥控拍摄**：实时取景、触摸对焦、AEL / AFL、光圈 / 快门 / ISO / EV、快门与录制、网格 / 直方图 / 假色、自拍延时。
- **图库整理**：导入系统「ZV Studio」相簿，支持收藏、筛选、删除、批量套滤镜。
- **滤镜与 LUT**：内置滤镜 + 导入 `.cube`（含一套富士 F-Log2 转 sRGB 的 LUT），支持强度、裁剪、边框。
- **本地优先**：照片、编辑和 LUT 都在手机本地，不需要账号。

## 界面预览

> 真机截图；「首页 / 相机照片 / 遥控拍摄」为未连接或演示数据状态，仅展示界面结构。

| 连接相机 | 首页 |
| --- | --- |
| <img src="docs/screenshots/01-connect.png" width="260" alt="连接相机"> | <img src="docs/screenshots/02-home.png" width="260" alt="首页"> |
| 扫码或手动连热点，选模式后进入 | 照片、遥控、模板、队列入口 |

| 相机照片 | 遥控拍摄 |
| --- | --- |
| <img src="docs/screenshots/03-timeline.png" width="260" alt="相机照片"> | <img src="docs/screenshots/04-remote.png" width="260" alt="遥控拍摄"> |
| 按天分组，滚到哪加载到哪 | 实时取景、参数与快门（未连接态） |

<div align="center">
  <img src="docs/screenshots/05-filter.png" width="300" alt="滤镜编辑器"><br>
  <sub>滤镜编辑器：内置滤镜与 LUT，强度、裁剪、边框</sub>
</div>

## 安装

### 推荐：LiveContainer

1. 先通过 **SideStore / AltStore / TrollStore** 安装 **LiveContainer**。
2. 下载最新 IPA：[`ZVStudio-unsigned.ipa`](https://github.com/ifeelok/zve10-studio-releases/releases/latest/download/ZVStudio-unsigned.ipa)。
3. 打开 LiveContainer → `+` → 选择 IPA，安装到容器。
4. 启动 ZV Studio，按连接页的步骤连接相机。

> LiveContainer 让 App 跑在容器里，不需要给每个 App 单独占一个 7 天签名名额；LiveContainer 本体仍需正常签名安装。

### SideStore / 添加应用源（自动更新）

SideStore 和 LiveContainer 都兼容 AltStore 格式的源：

```
https://raw.githubusercontent.com/ifeelok/zve10-studio-releases/refs/heads/main/apps.json
```

**SideStore**：Sources → 右上角 `+` → 粘贴地址 → Add Source → Browse 里找到 ZV Studio → Install。

**LiveContainer**：Sources → `+` → Add Manual 粘贴地址 → Add Source → 在源里安装到容器。

源里的下载地址固定指向 `releases/latest`，发新版后刷新源即可看到更新。

### 直接下载

```
https://github.com/ifeelok/zve10-studio-releases/releases/latest/download/ZVStudio-unsigned.ipa
```

历史版本见 [Releases](https://github.com/ifeelok/zve10-studio-releases/releases)。

## 兼容性

| 项目 | 要求 |
| --- | --- |
| iPhone | iOS 26.0 及以上 |
| 相机 | 索尼 ZV-E10（初代），固件 2.x 实测 |
| 连接 | 相机开启「智能手机连接功能」，iPhone 加入 `DIRECT-xxxx` 热点 |
| 网络 | 传图与遥控不需要互联网；只有下载 LUT 时需要 |

RAW 与视频按原文件导入；滤镜、边框等编辑主要面向 JPEG / HEIC。

## 常见问题

**相机显示 1910 张，App 显示 1939？**
App 统计的是卡内**文件数**（JPEG / RAW / 视频），相机播放页通常只算静态照片，视频单独计数。后续会把照片、视频、RAW 拆开显示。

**必须开相机热点吗？**
是。初代 ZV-E10 在数据线模式下不开放存储，iOS 也无法直接读 USB。

**覆盖安装会丢照片吗？**
不会。照片在系统相册「ZV Studio」相簿，LUT 和设置随 App 保留。

**支持 ZV-E10 II 或其他索尼机型吗？**
目前只针对初代 ZV-E10 的 PTP/IP 行为适配，其他机型未验证。

## LUT（可选）

`luts/` 目录放的是富士 F-Log2 胶片模拟 LUT 转 sRGB 后的版本。在 App 里「从链接导入 LUT 包」填：

```
https://cdn.jsdelivr.net/gh/ifeelok/zve10-studio-releases@main/luts/fuji-luts.json
```

导入后出现在「富士原版」分组，可删除、可替换成自己的清单或单个 `.cube` 直链。

> 富士官网对下载内容的说明是导入视频编辑软件使用，未授予随第三方 App 再分发的许可；此处为衍生文件，使用前请自行确认官方条款。

## 说明

- IPA 未签名，由 LiveContainer / SideStore 在安装时签名。
- 非官方项目，与索尼无关联；Sony、ZV-E10 仅用于说明兼容性。
- 本项目为个人自用工具，源码暂未公开；问题与建议请提 Issue。
