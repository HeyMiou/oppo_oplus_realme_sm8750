# KiritoCore

Starburst kernel for OnePlus 13 (PJZ110) by SeishunComplex.

一加 13（PJZ110）自定义内核，基于 6.6.118 GKI 源码，适用于 ColorOS 16.0.10.501。

## 功能
- Droidspaces 完整配置（macvlan / IPv6 NAT / UFW / NixOS），Requirements 检查全过
- BBR（加入不设默认）、ipset 全套、WireGuard、USB 网卡驱动、Docker 网络（veth / bridge / overlay）
- 无内置 KernelSU，root 使用原版 KernelSU LKM
- NoMount 作为 metamodule 安装，已实机验证
- 内核名 Starburst，后缀 `6.6.118-Starburst-v3`

## 构建
GitHub Actions 手动触发 `KiritoCore` workflow，全部默认选项即为正式版配置，产物为 `PJZ110-Starburst-v3-SeishunComplex.zip`。

## 刷机
备份 boot + init_boot → KernelSU 管理器 LKM 安装（不重启）→ KernelFlasher 刷 zip（不解压）→ 重启验证。

其他系统版本未验证，ARB 已熔断，勿刷低版本固件。刷机风险自负。

## 致谢
构建框架基于 cctv18/oppo_oplus_realme_sm8750，AnyKernel3 模板来自 osm0sis。
