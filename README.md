# XMG 仙喵阁 · 明日方舟模块 v2.1.7（2026-11-08 构建）

账号 `nuochen-xmg` · 仓库只保留 11-08 的 v2.1.7 最新版，历史版本已移除

| 文件 | 内容 | 字节 |
|---|---|---|
| `XMG仙喵阁-模块包-2026-11-08-构建源码与素材-20261119.zip` | **11-08 正式包**：模块 APK 原件 + `libhua.so` + `classes.dex` + apktool 反编译（manifest/27 smali/39 res）+ 生成该 dex 的 Java 源 + 换图标流水线 + `CoreLauncher` 11-04→11-08 smali diff + `PROVENANCE.md` | 5,479,751 |
| `XMG仙喵阁-明日方舟模块-v2.1.7-源码-20261119.zip` | **v2.1.7 源码**：`native/` 全树（`PvzRhMenu.h` 319,502 B、ImGui、ByNameModding、Substrate、Dobby 静态库、字体）+ 直装 Java 侧 + `tools/*.py` + CHANGELOG + 2.1.6→2.1.7 diff | 3,738,292 |

## 版本事实

- 目标游戏：明日方舟 CN 2.7.91 / arm64-v8a；模块 `versionCode 217` / `versionName 2.1.7`
- 11-08 包内 `libhua.so` = 11-07 native 构建（SHA256 `16e7cc3f3a24c0a9…`，4,040,072 B），本轮未重新编译
- 11-08 包内 `classes.dex` 29,420 B（SHA256 `38a212b1…`），与 11-04 试装包相比 27 个类中仅 `CoreLauncher` 三个 smali 变化（`System.load` 改 `try/catch (Throwable)`）
- `PvzRhMenu.h`：v2.1.7 = **319,502 B / 6111 行**（已删 Lua 桥与协议直刷）

## 校验

两个包内均含 `SOURCE-NOTES.md` 与 `SHA256SUMS.txt`，载荷与打包时磁盘逐字节一致。
