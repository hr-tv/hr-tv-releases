# HR-TV Public Releases

HR-TV 跨平台（Android TV / Android 手机 / Windows / macOS Universal）公开发布与自动更新仓库。

- 本仓库**不包含任何业务源码**，仅存放 GitHub Actions 打包工作流、公开安装包 Release 以及 `prod/latest.json` 更新清单。
- 客户端线上包注入 `APP_ENV=prod`，启动时通过中国大陆多镜像测速拉取 `prod/latest.json` 并执行强制更新校验。
- Android 调试包与线上发布包共用统一签名密钥，支持直接覆盖安装，无需卸载重装。
