# ZEEWHO Jailbreak Repo

ZEEWHO 官方越狱源（原生支持 **Rootless** 与 **RootHide**），用于向 **ZEEWHO** 仪表投屏实时转发 iOS 系统通知与来电提醒。

## 越狱源地址

```text
https://zeewho-labs.github.io/zeewho-jb-repo
```

- 源主页与一键添加：[打开源页面](https://zeewho-labs.github.io/zeewho-jb-repo)
- 插件名称：**ZEEWHO Notify Bridge**（`com.zeewho.notifybridge`）
- 当前版本：`0.0.3`
- 系统要求：`iOS 15.0+` Rootless / RootHide 越狱（Dopamine、Dopamine-roothide、palera1n、Bootstrap 等，兼容 ElleKit / Substitute / MobileSubstrate）
- 原生架构：`iphoneos-arm64`（Rootless）+ `iphoneos-arm64e`（RootHide 原生直装，无需 Convert）
- 直接下载安装包：
  - Rootless：[com.zeewho.notifybridge_0.0.3_iphoneos-arm64.deb](https://zeewho-labs.github.io/zeewho-jb-repo/debs/com.zeewho.notifybridge_0.0.3_iphoneos-arm64.deb)
  - RootHide：[com.zeewho.notifybridge_0.0.3_iphoneos-arm64e.deb](https://zeewho-labs.github.io/zeewho-jb-repo/debs/com.zeewho.notifybridge_0.0.3_iphoneos-arm64e.deb)

## 安装步骤

1. 在 Sileo 或 Zebra 中添加软件源 `https://zeewho-labs.github.io/zeewho-jb-repo`（Sileo 会按你的越狱环境自动匹配 Rootless 或 RootHide 原生包）。
2. 搜索并安装 **ZEEWHO Notify Bridge**。
3. 安装完成后重启主屏幕（Respring），让插件注入 `SpringBoard` 生效。

## 使用方式

1. 打开 ZEEWHO App（需包含通知投屏功能的版本），进入「投屏与车机」并确保顶部画面源选中「HUD 码表」。
2. 下滑到「投屏设置」分组，点击「通知投屏」。
3. App 会自动与插件完成本机握手；如停留在引导页，点击底部「重新检测」。
4. 打开「开启通知投屏」总开关，按需配置来电提醒、隐私模式与应用白名单。
5. 可点击「发送测试通知」或「模拟来电提醒」在 HUD 预览中验证效果。

## 隐私与原理

- 仅注入 `com.apple.springboard`，通过纯 Objective-C Runtime Hook 捕获通知与来电事件。
- 所有通知内容、已安装应用列表与 64x64 图标均仅通过本机回环 `127.0.0.1:41965` 传输至 ZEEWHO App，不经过任何外部服务器。
