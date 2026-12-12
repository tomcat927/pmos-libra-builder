# pmos-libra-builder

用 GitHub Actions 自动为 **Xiaomi Mi 4c（libra / MSM8992, aarch64）** 构建 postmarketOS 镜像。

- 设备状态：postmarketOS `downstream` 分类（厂商 3.10.107 内核）。Flashing / USB 网络 / WiFi / 屏幕 / 触摸 / 电池 可用；**蜂窝 modem 在 MSM8992/8994 全系基本 Broken**（本项目当服务器用，不需要）。
- 构建产物为 `boot.img` + rootfs 镜像（xz 压缩），从 Actions run 的 Artifacts 下载，然后在 Windows 用 `fastboot` 刷入。

## 用法
Actions → “Build postmarketOS for Xiaomi Mi 4c (libra)” → Run workflow，按需填写 channel / UI(console) / 额外包。

## 刷入前必读
1. **先备份**：`adb pull /sdcard/mi4c_bak`（刷 userdata 会清空 /sdcard）。
2. 手机进 fastboot：关机 → 音量减 + 电源。
3. 刷入（示例，具体分区以产物/deviceinfo 为准）：
   ```
   fastboot flash boot boot.img
   fastboot flash userdata rootfs.img
   fastboot reboot
   ```
4. 首次通过 USB 网络 SSH：`ssh user@172.16.42.1`（密码为构建时填的临时密码）。

## 已知风险
- downstream 端口质量一般，可能首次构建/引导失败，需迭代。
- **无电池直供电**：pmOS 无 Magisk-autoboot 等价机制，断电恢复后可能不自启，需要另外解决。
- 骁龙 808 全天候运行注意散热。
- 构建/刷机属实验性操作；保留安卓 boot 备份以便回滚。
