# HR-TV

跨平台影视与 IPTV 直播播放器，支持 **Android TV / Android 手机 / Windows / macOS（arm64 / x86_64）**。

[![Telegram](https://img.shields.io/badge/Telegram-交流群-26A5E4?logo=telegram&logoColor=white)](https://t.me/+H5dnT8OtU2I4NmM0)
[English](./README_EN.md)

## ✨ 功能特性

- **全端覆盖**：Android TV、Android 手机、Windows、macOS（Universal，arm64 / x86_64 双架构）。
- **发现与分类**：豆瓣精选热映电影 / 剧集 / 综艺 / 动漫，支持榜单、类型、地区、年代、排序多维度筛选。
- **全网聚合搜索**：并发聚合多个资源站搜索影片，支持按源过滤，TV 端支持手机扫码搜片。
- **多源线路与测速优选**：自动聚合多条播放线路，并发测速并按清晰度 / 速度智能优选，支持手动换源与跨源自动续播。
- **全能播放器**：Android 原生 Media3 ExoPlayer + 桌面端 media_kit（MPV）双内核，自动过滤 m3u8 插播广告，支持倍速、选集、自动下一集、跨端防息屏、手机锁屏防误触与 TV 遥控器操作。
- **IPTV 直播**：支持 M3U 直播源、频道分组 / 搜索 / 收藏、多线路切换与全屏观看。
- **账号与多端同步**：支持账号注册登录、TV 端扫码登录，云端同步订阅源、观看进度与收藏。
- **跨端投屏与遥控**：同账号下手机 / 电脑可向 Android TV 或电脑云端投屏并远程遥控（播放 / 暂停 / 进度 / 切集 / 换台 / 音量）；支持局域网 DLNA / UPnP 投屏接收。
- **离线缓存与下载**：手机与电脑端支持 HLS / MP4 离线下载，下载自动去广告，多协程并发、断点续传、离线秒播。
- **灵活自定义**：游客可手动配置订阅源、开关资源站、批量测活，支持豆瓣镜像与网络代理策略；内置多镜像测速强制更新。

## ⭐ Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=hr-tv/hr-tv-releases&type=Date)](https://star-history.com/#hr-tv/hr-tv-releases&Date)

## 📱 软件截图

| 发现首页 | 分类筛选 |
| :---: | :---: |
| ![发现首页](docs/imgs/01-home.jpg) | ![分类筛选](docs/imgs/02-category.jpg) |

| 详情与多源测速优选 | 播放器 |
| :---: | :---: |
| ![详情页](docs/imgs/07-detail.jpg) | ![播放器](docs/imgs/08-player.jpg) |

| 直播 | 片库 |
| :---: | :---: |
| ![直播](docs/imgs/03-live.jpg) | ![片库](docs/imgs/04-library.jpg) |

| 聚合搜索 | 设置 |
| :---: | :---: |
| ![聚合搜索](docs/imgs/05-search.jpg) | ![设置](docs/imgs/06-settings.jpg) |

## 📦 下载与更新

- 正式版安装包与更新清单发布在 [hr-tv/hr-tv-releases](https://github.com/hr-tv/hr-tv-releases)。
- 客户端启动后会自动检测新版本，并通过多镜像测速下载与 SHA-256 校验完成覆盖安装。

## 💬 交流反馈

- Telegram 交流群：[https://t.me/+H5dnT8OtU2I4NmM0](https://t.me/+H5dnT8OtU2I4NmM0)
