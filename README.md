# dsh-pocket-shell

dsh-pocket 的安卓套壳（WebView 壳）。本仓库只放成品包，不放源码。

## 下载

到 Releases 取：`dsh-pocket-shell-6.7-public-r2.apk`

- 应用名「DSH Pocket 公开版」，包名 `com.dsh.pocket.pub`，版本 6.7-public-r2（versionCode 59），minSdk 23，targetSdk 35
- 可以和作者自用的内部版（`com.dsh.pocket`，6.7）装在同一个手机上：包名不同、签名不同，互不覆盖，数据各自独立
- sha256 `6571010a7bb598880cd2b220a892de4b5c0dc26b9d5ab409e3995f8c150d5554`
- 38,363,846 字节，已签名（v1+v2）

## 电脑端搭建教程

公开版安卓 App 只是浏览器壳，电脑上得先把 DSH 和 dsh-pocket 跑起来，手机才能用。从零搭建电脑端（含局域网、EasyTier 跨网、防火墙、验收和排障）见：[电脑端搭建教程（AI 执行版）](./电脑端搭建教程.md)。

## 这是什么

把电脑上 dsh-pocket 提供的手机网页装进一个原生 Android 应用：服务地址存在手机本地随时改，带历史记录、扫码/局域网探测、全屏常亮、检查更新、EasyTier 组网、无线调试上报等。网页本身由 dsh-pocket 插件提供，壳里不含插件代码。

## 6.7 改了什么

- 菜单新增「打开岸」：用当前服务地址的 origin 拼 `/an/<secret>/chat`，交给系统浏览器打开。配合 dsh-pocket 代理的 `/an/` 前缀中转，手机只记一个地址就能同时到 dsh-pocket 和岸（dsh-an-shore）。

## 公开版抹掉的东西

这个包是脱敏重编的，和作者自用的 6.7 只差这些默认值：

| 项 | 公开版 |
|---|---|
| 岸口令 `AN_SECRET` | 留空。点「打开岸」只提示，不会拼地址 |
| EasyTier 默认网络名 | `your-network-name`，换成自己的网络名 |
| EasyTier 网络密码 | 留空，填自己的 |
| EasyTier 初始节点 | 留空，填自己信任的节点 |
| EasyTier 虚拟网段 | `10.77.88.0/24`，本机虚拟 IP 按安装自动分配，网关提示 `10.77.88.1` |
| 无线调试上报 token | `change-me-wifi-adb-token` |

公开版用的是自己的 applicationId `com.dsh.pocket.pub` 和为公开版新生成的签名密钥，所以能和内部版并存；它不能覆盖内部版，内部版也覆盖不了它。

初版 `dsh-pocket-shell-6.7-public.apk`（6.7-public，versionCode 58）已撤下：它还留着内部版的默认初始节点，虚拟 IP 也是用和内部版同一套算法在同一网段里算的。现在提供的是 r2，上面两项都已改成公开版自己的中性默认值。
