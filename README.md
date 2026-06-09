# luci-theme-material APK

这个仓库用于通过 GitHub Actions 从 [`outlook84/luci`](https://github.com/outlook84/luci) 的 `dev` 分支构建 `luci-theme-material` 的 OpenWrt APK 包。

## 特点

- 提供 Material、Material Dark 和 Material Light 三种主题入口。
- 适配 OpenWrt 25.12 的 APK 包管理体系，主题包为架构无关包。
- 优化配色。
- 优化中文字体可读性。

## 预览

![Material Light](light.png)

![Material Dark](dark.png)

## 安装方式

从本仓库的 [Releases](../../releases) 页面下载最新的 `luci-theme-material_*.apk` 文件，然后上传到 OpenWrt 设备安装。

通过 SSH 登录 OpenWrt 后执行：

```sh
apk add --allow-untrusted ./luci-theme-material_*.apk
```

安装完成后，在 LuCI 的主题设置中选择 Material 主题。

## 兼容性

`luci-theme-material` 是 LuCI 主题包，不包含架构相关二进制文件。根据 LuCI 的打包规则，该包会生成 `Architecture: all` 的 APK。

需要注意：

- APK 包适用于使用 `apk` 包管理器的 OpenWrt 25.12.0 或同一代系统。
- 主题包依赖 `luci-base`。
- 建议在与 OpenWrt 25.12.0 / 对应 LuCI 体系接近的系统上使用。

## 许可证

本仓库使用 [Apache License 2.0](LICENSE)。
