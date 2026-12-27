# dsh-pocket-shell

dsh-pocket 的安卓套壳（WebView 壳），包名 `com.dsh.pocket`。本仓库只放成品包，不放源码。

## 下载

到 Releases 取：`dsh-pocket-shell-6.7-public.apk`

- 版本 6.7（versionCode 58），minSdk 23，targetSdk 35
- sha256 `001e9ec90c8614a8ace74386eeb4fc2059653ccaf19cc13b3dac825726d63415`
- 38,363,846 字节，已签名（v1+v2）

## 这是什么

把电脑上 dsh-pocket 提供的手机网页装进一个原生 Android 应用：服务地址存在手机本地随时改，带历史记录、扫码/局域网探测、全屏常亮、检查更新、EasyTier 组网、无线调试上报等。网页本身由 dsh-pocket 插件提供，壳里不含插件代码。

## 6.7 改了什么

- 菜单新增「打开岸」：用当前服务地址的 origin 拼 `/an/<secret>/chat`，交给系统浏览器打开。配合 dsh-pocket 代理的 `/an/` 前缀中转，手机只记一个地址就能同时到 dsh-pocket 和岸（dsh-an-shore）。

## 公开版抹掉的东西

这个包是脱敏重编的，和作者自用的 6.7 只差这几个默认值：

| 项 | 公开版 |
|---|---|
| 岸口令 `AN_SECRET` | 留空。点「打开岸」只提示，不会拼地址 |
| EasyTier 默认网络名 / 网络密码 | `dsh-pocket` / 空，要在设置里填自己的 |
| 无线调试上报 token | `change-me-wifi-adb-token` |

签名用的是为公开版新生成的密钥，和作者手机上那个包的签名不同，不能覆盖安装。
