[README.md](https://github.com/user-attachments/files/36282120/README.md)
# ZWRT F7005MV3 GitHub Actions 编译配置

给 ZTE ZXHN F7005MV3（中国移动版）在线编译 fxfall/ZWRT 固件，插件清单见
`config/f7005mv3.seed.config`。

## 用法

1. 在 GitHub 新建一个仓库（公开或私有都可以；私有仓库的 Actions 有免费额度限制，
   单次编译约 1–1.5 小时）。
2. 把 zip 解压到仓库根目录（zip 里的文件就在根目录，不要多套一层文件夹），
   仓库里应出现：
   - `.github/workflows/build-zwrt-f7005mv3.yml`
   - `config/f7005mv3.seed.config`
   - `README.md`（本文件，可选）
3. 打开仓库的 **Actions** 页，左侧选 **Build ZWRT F7005MV3**，
   点 **Run workflow**：
   - `upstream_ref`：上游分支/标签/提交，默认 `next`。
   - `publish_release`：勾上则同时发布到 Releases；不勾则只生成
     Actions artifact（保留 30 天）。
4. 编译成功后下载 artifact，里面有：
   - `immortalwrt-zte-zx279133-zte_f7005mv3-initramfs.itb`（首次刷机 TTL/TFTP 引导用）
   - `immortalwrt-zte-zx279133-zte_f7005mv3-squashfs-sysupgrade.bin`（正式固件）
   - manifest、完整 `.config`、`sha256sums.txt`

## 插件清单

- iStore（`luci-app-store`，编译时加 linkease/istore feed）
- 代理：Prism + dae + FlowProxy（三个全编，使用时只开一个；Prism 核心不预置）
- USB 共享：automount + ksmbd + wsdd2 + hd-idle + diskman
- 小工具：UPnP、ttyd、定时重启、流量统计、监控图表、MiniDLNA
- 主题：Argon 3.x（配置界面已整合进主题包，不再单独选
  `luci-app-argon-config`，那只是主题包提供的虚拟包名）、AeroWRT、
  Material、OpenWrt 2020（另有 ZWRT 自带 Design + Bootstrap）
- `luci-app-lumen`（DDNS / ACME / 反代 / 端口转发）
- VPN：WireGuard + Tailscale
- 不编：IPTV（`luci-app-zte-iptv`、`mcfast`）、DDNS、网络唤醒、aria2

## 工作流里处理过的坑

- dae 是 eBPF 程序：种子配置打开了内核 `DEBUG_INFO_BTF` / `BPF_EVENTS`，
  依赖安装包含宿主 clang/llvm/lld。
- Tailscale 包默认依赖标准 `kmod-tun`，但 ZWRT 用 `kmod-npu-tun` 替代并
  明确支持 Tailscale；工作流会去掉这一条依赖，避免把冲突的标准驱动编进来。
- `make defconfig` 后逐个校验清单里的包是否真的被选中，包名写错或依赖
  不满足会立刻失败，不会白等一小时。
- 编译后校验两个固件产物存在、sysupgrade 不超过 233 MiB UBI 分区、
  关键包确实进了 manifest。

## 刷机提醒

- 刷机前确认铭牌硬件版本为 HW V3.0。
- 首次刷机需 3.3V USB-TTL（只接 TX/RX/GND，绝不接 VCC）+ TFTP：
  先引导 initramfs，备份原厂分区（尤其含 MAC/SN/LOID/光校准的
  `parameter tags`），再刷 sysupgrade 并按上游文档改 U-Boot
  `mtdparts`/`bootcmd`。
- 回退原厂需要完整闪存备份，刷之前务必备份。
