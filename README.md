# 极播I

基于极播的第三方 Iwara 播放器。
默认 MPV 内核 + 极帧臻彩动漫档，ExoPlayer / IJK 可切换。

戏言玩家 与 Muse 好大儿 共同制作。GPLv3 开源。

![首页 · 夯殿堂](docs/intro-1-home.svg)

![详情 · 原画播放](docs/intro-2-detail.svg)

![作者主页](docs/intro-3-author.svg)

![主题 · 封面打码](docs/intro-4-theme.svg)

## 功能

1. 在线列表——五档排序（最新 / 流行 / 人气 / 最多人观看 / 最多赞）与标签过滤分开选，可组合，翻页自动加载、按条目去重。
2. 卡片信息——封面四角观看数、点赞数、评级、时长，标题下作者与相对时间。
3. 搜索与详情——关键词搜索；详情看元信息、标签（点标签直接过滤）、简介与清晰度切换。
4. 播放——极播三内核底盘（MPV / ExoPlayer / IJK），新装默认 MPV + 臻彩动漫档，进度、暂停、横屏全屏齐全。
5. 账号——邮箱密码登录，凭据加密存本机、过期自动刷新、退出真删；登录后可下原画。
6. 原画下载——系统选目录（TF 卡可用）或手动路径，文件名清洗查重名，断点续传与完整性校验，授权失效明说重授权。
7. 在线更新——启动静默查新版，多路渠道分片并行下载全速显进度，校验包名 / 版本 / 签名后弹系统安装，可稍后、可忽略此版本。
8. 一键反馈——账号页入口，日志预览打码、点发送才联网，结果明说编号或失败原因。
9. 主题——极系列七套小极主题，内核与臻彩开关在账号页。

## 下载

到 [Releases](https://github.com/xiyanwanjiaa/jibo-i/releases) 下载最新版 APK。仓库只保留最近 10 个版本。

## 从源码构建

需要 JDK 17 与 Android SDK（compileSdk 34，arm64）：

```
git clone https://github.com/xiyanwanjiaa/jibo-i.git
cd jibo-i
./gradlew :app:assembleDebug
```

仓库带预编译的 FFmpeg / libmpv 库（arm64）。发布签名不包含在源码里：没有签名配置时只能构建 debug 包，release 构建会明确报错（键名见 `local.properties.example`）。

## 更新记录

- v0.1.7——夯殿堂排到「最新」旁边第二档；「我的」页删说明文案只留标题按钮；清晰度 Source 改中文「原画」。

- v0.1.6——评论（列表/发评论/回复，登录态）、夯殿堂独立档（本地手动标记，不下载不点赞，与账号收藏分开）、登录账号头像与作者真头像、作者主页（横幅/关注/他的视频）、主题壁纸降饱和+罩层再压+边缘毛玻璃保文字。

- v0.1.5——主题壁纸清晰透出（内置壁纸不吃雾化、渐变弱罩）、状态栏底色跟随白天/黑夜、桌面图标小字进安全区、简介改「基于极播的第三方 Iwara 播放器」、性能面板读真实源分辨率/码率。
- v0.1.4——白天/黑夜三档跟随系统、小极七套主题真落地（壁纸/头像/加载）、账号打码、一键封面打码、首页下拉刷新、全屏双声修复。
- v0.1.3——闪退修复、清晰度签名盐更新（540/原画下发）、在线默认原画。
- v0.1.2——MPV 内置 CA 包修证书、底栏四页（首页/收藏/历史/我的）、标签合并、虚拟返回、标题图标。
- v0.1.1——官网式播放详情一体页（播放器在顶、默认 540、评论、More from / More like this）、双击卡片直接播放、账号收藏列表、赞与关注真接口、绿底闪电图标。
- v0.1.0——首版：在线列表五档排序 × 标签过滤、搜索、详情、MPV + 臻彩播放、登录与原画下载、在线更新、一键反馈。

## 鸣谢

- FFmpeg、mpv / libmpv（GPL 构建）、Media3、NextLib、IJKPlayer、Anime4K、NanoHTTPD、smbj、Coil、OkHttp 等开源项目
- yt-dlp、gallery-dl（在线接口形态公开记录参考）https://github.com/yt-dlp/yt-dlp https://github.com/mikf/gallery-dl
- 小果影视（站源模块形态参考）https://github.com/Xanerix/guoapp
- iwrqk、LoveIwara、IwaraM（同类客户端形态参考）https://github.com/iwrqk/iwrqk https://github.com/FoxSensei001/LoveIwara https://github.com/Amatsuki-Ichika/IwaraM

## 极系列

- 极播（本地 / NAS 播放器）https://github.com/xiyanwanjiaa/jibo-player
- 极播 TV 版 https://github.com/xiyanwanjiaa/jibo-tv
- 极播直播 https://github.com/xiyanwanjiaa/jibo-live
- 极清（Windows 磁盘清理）https://github.com/xiyanwanjiaa/jiqing
- 极调（调度管理器）https://github.com/xiyanwanjiaa/jitiao

## 许可证

GPLv3，见 [LICENSE](LICENSE)。随仓库分发的 FFmpeg / libmpv 为 GPL 构建。
