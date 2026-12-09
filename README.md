# lmi-kernel-docker-ci

为 **Redmi K30 Pro / POCO F2 Pro (lmi, SM8250)** 在 **LineageOS 23.2 (Android 16)** 上
启用 Docker 所需内核能力的最小化内核重建工程。

## 目标设备实测基线

| 项 | 值 |
|---|---|
| 设备 | POCO F2 Pro (lmi) / Redmi K30 Pro，`androidboot.cert=M2001J11C` |
| 系统 | LineageOS 23.2-20261111-NIGHTLY-lmi（Android 16 / SDK 36）|
| 内核 | `4.19.325-cip131-st15-perf` |
| 内核源码 | `LineageOS/android_kernel_xiaomi_sm8250` |
| 分支 | `lineage-23.2` |
| 提交 | `71b13e62f057a649b77fe4062feb73ee72ad609c`（与设备 `g71b13e62f057` 一致）|
| 工具链 | Android clang 21.0.0 (`r563880c`)，LLD 21，`+pgo +bolt +lto +mlgo` |
| Root | APatch 11289（内核级），`/data/adb/ap/ori.img` 为原始 boot 备份 |
| 分区 | A-only（`boot` / `dtbo` / `super`），无 A/B 槽 |

## Docker 无法启动的根因

实测 `/proc/self/ns/` 只有 `cgroup mnt net uts`，缺少 `pid` / `ipc` / `user`：

```
CONFIG_PID_NS             NOT SET   <- 致命：runc 无法创建容器
CONFIG_IPC_NS             NOT SET
CONFIG_USER_NS            NOT SET
CONFIG_CGROUP_DEVICE      NOT SET
CONFIG_CGROUP_PIDS        NOT SET
CONFIG_BRIDGE_NETFILTER   NOT SET
CONFIG_NETFILTER_XT_MATCH_ADDRTYPE NOT SET
CONFIG_MACVLAN            NOT SET
CONFIG_VXLAN              NOT SET
CONFIG_OVERLAY_FS_INDEX   NOT SET
CONFIG_POSIX_MQUEUE       NOT SET
```

这不是权限或 SELinux 问题，是内核能力缺失，只能通过重建内核解决。

## 构建方式

`config/lmi-docker.config` 为增量片段，合并于：

```
vendor/kona-perf_defconfig
  + vendor/xiaomi/sm8250-common.config
  + vendor/xiaomi/lmi.config
  + config/lmi-docker.config     <- 本工程
```

工作流 `.github/workflows/build-kernel.yml`：

- 浅克隆上游指定分支，记录 `HEAD` 后 **删除 `.git`**，使 `scripts/setlocalversion`
  不追加 `-g<sha>`/`-dirty`，从而 `UTS_RELEASE` 与设备现存内核逐字节一致，
  `/vendor/lib/modules` 下 3 个 vendor 模块的 vermagic 校验不受影响。
- 保留 `CONFIG_LTO_CLANG=y` 与 `CONFIG_CFI_CLANG=y`（与官方构建一致），
  故必须使用 Android clang r563880c，不能用发行版 clang。
- 产物：`Image` + `kernel.config` + `UTS_RELEASE.txt` + `SOURCE_COMMIT.txt`。

## 风险与回退

- 内核不启动 → 长按电源强制重启进 fastboot，`fastboot flash boot` 刷回备份。
- 已存在的安全资产：`/data/adb/ap/ori.img`（134MB，原始未打补丁 boot）。
- **刷入前必须先备份当前 boot 分区到 PC**，不要依赖单一备份。
- `CONFIG_MODVERSIONS=y`：若最终 CRC 与 3 个 vendor 模块不一致，模块加载会失败
  （仅影响 `gspca_main`/`rmnet_perf`/`rmnet_shs`，后者为网络性能增强，非致命）。
