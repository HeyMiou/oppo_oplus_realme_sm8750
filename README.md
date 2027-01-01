# PJZ110 Kernel by HeyMiou

一加 13（PJZ110）ColorOS 16.0.10.501 自定义内核，基于 6.6.118 GKI 源码。

## 功能
- Droidspaces 完整配置（macvlan / IPv6 NAT / UFW / NixOS），Requirements 检查全过
- 无内置 KernelSU，root 使用原版 KernelSU LKM
- NoMount 可在开机验证后作为 metamodule 安装
- 内核后缀与原厂一致：`6.6.118-android15-8-g93e223c276e7-abogki500782043-4k`

## 已知问题
- 开机进入桌面后会先自动重启一次，之后正常，原因未定位，介意慎刷。

## 构建
GitHub Actions 手动触发 `PJZ110-6.6.118-HeyMiou` workflow，全部默认选项即为正式版配置，产物为 `PJZ110-6.6.118-HeyMiou.zip`。

## 刷机
备份 boot + init_boot → KernelSU 管理器 LKM 安装（不重启）→ KernelFlasher 刷 zip（不解压）→ 重启验证。

其他系统版本未验证，ARB 已熔断，勿刷低版本固件。刷机风险自负。

## 致谢
构建框架基于 cctv18/oppo_oplus_realme_sm8750，AnyKernel3 模板来自 osm0sis。
