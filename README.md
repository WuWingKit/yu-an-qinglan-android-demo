# 渝安青澜 Android APP

渝安青澜是一款面向重庆生态安葬与生命纪念场景的 Android APP。应用以本地数据与本地状态完整呈现产品流程，不建设后端 API，不承接真实殡葬预约、支付或政务申报。

## 项目状态

**本项目因项目终止而归档，开发与维护已结束。** 最终发布版本为 **v2.1.1**（`versionCode 6`，2026-09-08 发布）。仓库以只读形式保留源码、文档和发布记录。

## 下载与安装

- [v2.1.1 Android 安装包](https://github.com/WuWingKit/yu-an-qinglan-android-demo/releases/download/v2.1.1/yu-an-qinglan-v2.1.1.apk)适用于 Android 8.0（API 26）及以上版本，使用项目的 Android 调试证书签名。
- [最终发布页](https://github.com/WuWingKit/yu-an-qinglan-android-demo/releases/tag/v2.1.1)提供该版本的 APK 和源码快照。[发布说明与 APK 校验值](docs/release-notes-v2.1.1.md)
- [归档主分支源码 ZIP](https://github.com/WuWingKit/yu-an-qinglan-android-demo/archive/refs/heads/main.zip)包含最新说明与源码。完整 Git 历史可通过 `git clone https://github.com/WuWingKit/yu-an-qinglan-android-demo.git` 获取。

## 最终版本功能

- 5 Tab 外壳与 46 路由（45 既有 + 新增版权详情路由）：首页/政策（9）、安葬双轨（10）、追忆（15）、树洞（3）、我的（8）+ 启动页。
- 人间树洞与生灵树洞各有 15 条预置留言，提供点灯、叶片和花朵三种轻回应。动画遵循系统低动态设置。
- AI 追忆提供母亲、外公、周雅琴和狗狗小满四组配对照片与预制成片，支持本机预览、保存和销毁。生成进度为本地流程反馈，播放内容来自应用内置的视频。
- 人类/宠物纪念档案支持出生与离世日期（仅年份/年月/完整三档精度，旧 JSON 与旧快照兼容）。
- 首页轮播每页可配遮罩（按实测亮度推导）、园区导览出入口高辨识颜色+图标+形状（不只靠颜色）。
- 个人中心版权及授权收纳为单行入口，详情页与中英文授权书查看器完整可访问。
- 老年模式（全局字号/热区/对比度增强，DataStore 持久化）；本地数据层（DataStore 设置、JSON 本地内容、私有目录文件）；人宠双轨、树洞双池强类型隔离。
- v2.1.1 发布验证覆盖 249 项单元测试、Android Lint、Release 构建以及 Pixel 7 API 36 模拟器的覆盖安装和新增成片播放。

里程碑与变更见 [变更记录](CHANGELOG.md)。

## 产品基线

底部导航为：首页、安葬、追忆、树洞、我的。安葬、追忆和树洞均支持人类与宠物场景，但必须维持场地、数据和树洞内容池隔离。

应用明确遵循以下边界：

- 不接入真实后端、支付、地图、直播、AI 生成或政务系统。
- 所有业务数据均为本地虚构数据。
- 不提供公开社交关系、点赞排名、私信或楼中楼评论。
- AI 追忆仅展示私人、授权、可销毁的流程，不模拟逝者实时对话。
- 不展示重庆内河江葬服务，不进行忌日强提醒或思念行为量化。

详细范围见 [产品基线](docs/product-baseline.md)，最新 Word 与在线 Demo 的权威顺序和冲突处理见 [2026.09.05 迭代对齐](docs/iteration-2026-09-05-alignment.md)，同款视觉见 [Demo v11 对齐规范](docs/demo-v11-alignment.md)，技术决策见 [技术方案](docs/technical-plan.md)，实施拆分见 [路线图](docs/roadmap.md)。供其他开发 Agent 直接接手的目录边界、合并顺序、素材落位和验收清单见 [开发交接](docs/agent-handoff.md)。

设计交接文件：<https://www.figma.com/design/kadmc6qv1AbxxzUMoTh15m>。45 个路由与桌面总览的全量截图保存在 [`docs/reference/demo-v11-full/`](docs/reference/demo-v11-full/)，快速回归子集保存在 [`docs/reference/demo-v11/`](docs/reference/demo-v11/)，新增素材目录和生成提示词见 [`assets/README.md`](assets/README.md)。

## 开发环境

- Windows 11
- Android Studio 2026.1
- JDK 21，Java 与 Kotlin 编译目标均为 JVM 17
- Gradle Wrapper 9.1.0、Android Gradle Plugin 9.0.1、Kotlin 2.2.10
- Jetpack Compose 与 Material 3，依赖版本见 [版本目录](gradle/libs.versions.toml)
- Android SDK Platform 36，`compileSdk = 36`、`targetSdk = 36`、`minSdk = 26`
- Android 16 模拟器 `Pixel_7_API_36`

使用 Android Studio 打开仓库根目录并同步 Gradle，或参照 [local.properties.example](local.properties.example) 设置本机 SDK 路径。在 Windows PowerShell 中可运行以下命令。

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:lintDebug :app:assembleDebug --max-workers=1
.\gradlew.bat :app:assembleRelease --max-workers=1
```

APK 通常输出至 `app/build/outputs/apk/`。项目根路径含非 ASCII 字符时，应用模块的构建产物位于 Gradle 用户目录内的 `project-builds/yuanqinglan/app/outputs/apk/`。

## 资料来源

- 本地 `渝安青澜.docx`：详细功能与 UI 方案。
- 本地 `超干货总结.docx`：早期产品想法与视觉偏好。
- 本地 `渝安青澜——重庆花、林、江生态殡葬创新.pdf`：项目背景、调研和商业依据。
- [参考 Demo v11](https://1926e0d2e0b94540aaebdfef3ce96faa.app.workbuddy.link/)：5-Tab、人宠双轨与完整演示流程，作为最新交互和视觉基线。

三份原始文档包含个人联系信息，仅作为本地参考资料使用，已加入 `.gitignore`，不会上传到公开仓库。仓库中的 `docs/` 是去除个人信息后的工程基线。

## 许可与版权

Copyright (c) 2026 西南大学24级学行科创班胡荣杰（WuWingKit）。保留所有权利。

本项目不是开源软件。未经权利人事先明确的书面授权，禁止以任何目的利用本项目的全部或任何部分，包括商用、非商用、个人、教育、研究、竞赛、公益或其他用途。公开仓库仅保留 GitHub 服务条款要求的平台内浏览和 Fork 权限；这不构成使用、修改、部署、传播或商业化授权。完整条款见 [专有软件许可协议](LICENSE)。

当前有效的特定书面授权、适用对象、比赛用途及签名凭证见 [软件授权记录](docs/AUTHORIZATIONS.md)。公开授权记录不构成对其他个人或组织的许可。

## 著作权声明与认证证据

“渝安青澜”V2.1.0 源码归档文件与 APK 安装包已于 **2026年09月08日**分别取得联合信任时间戳服务中心签发的可信时间戳认证证书。证书编号、认证时间、认证码、PDF 原件、双语图片预览及验证说明见 [可信时间戳认证与著作权声明](docs/COPYRIGHT_EVIDENCE.md)。

可信时间戳用于证明其对应电子数据自申请时间起已经存在且内容保持完整、未被篡改；其性质不同于国家版权主管部门颁发的计算机软件著作权登记证书。仓库公开认证材料不构成任何新增许可，使用边界仍以本仓库 [专有软件许可协议](LICENSE) 及权利人签发的特定书面授权为准。
