# OpenWrt-AN758X-pkgs

独立编译并发布 Airoha AN7581 / AN7583（`aarch64_cortex-a53`, musl）及通用 `all` 架构的用户态插件包，同时产出 **`.apk`**（`qwe-qaq/ponwrt` `master` + `OpenWrt-AN758X-base` `toolchain-cache`）和 **`.ipk`**（`padavanonly/immortalwrt-mt798x-6.6` @ `ec9ef10e`，对齐 `openwrt237`）两种格式。

> 本仓库为公开仓库，仅包含通用开源插件与占位配置 `luci-app-npc`（`1.2.3.4` / `abcdefg` / `enable '0'`）。不包含任何私有配置、密钥或 `kmod-*` 内核模块。

## 包含包列表

- **主题与商店**：`luci-theme-vantage`（含中文）、`luci-app-store`（含 `taskd` / `luci-lib-taskd` / `luci-lib-xterm`）
- **代理前端与核心（仅保留 Xray + Sing-Box）**：`luci-app-passwall`（含中文）、`luci-app-passwall2`（含中文）、`luci-app-openclash`、`xray-core`、`sing-box`、`chinadns-ng`、`geoview`、`v2ray-geoip`、`v2ray-geosite`、`dns2socks`、`microsocks`、`tcping`
- **穿透 / 终端 / USB 打印用户态**：`luci-app-npc`（含中文）、`npc`、`luci-app-ttyd`（含中文）、`ttyd`、`luci-app-usb-printer`（含中文）、`p910nd`

`kmod-usb-printer`、`printer-support` 等内核相关包保留在 `OpenWrt-AN758X-base` 中。

## Release 产物（tag: `latest`）

- `an758x-pkgs-apk.tar.gz` / `an758x-pkgs-ipk.tar.gz`：含 `primary/`（主包与中文包）和 `deps/`（编译出的非内核用户态依赖）
- 各个 `primary/` 单包 `.apk` 与 `.ipk`
- `SHA256SUMS.txt` 与 `MANIFEST-apk.txt` / `MANIFEST-ipk.txt`
