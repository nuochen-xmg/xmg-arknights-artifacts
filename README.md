# XMG 仙喵阁 · 明日方舟模块 逆向与构建产物

账号 `nuochen-xmg` · 归档时间 2026-11-20

| 文件 | 内容 | 字节 |
|---|---|---|
| XMG仙喵阁-完整源码-20261119.zip | v2.1.6 基线完整 Gradle 工程（150 文件，含 Lua 桥/协议直刷） | 4,247,031 |
| XMG仙喵阁-明日方舟模块-v2.1.7-源码-20261119.zip | v2.1.7 native 全树 + 直装 Java 侧 + 打包链 + 2.1.6→2.1.7 diff | 3,738,292 |
| XMG仙喵阁-明日方舟模块-修订备份-20261119.zip | 15 个 `.bak-pre-*` 修订快照 + 三个 unified diff | 1,248,495 |
| XMG仙喵阁-明日方舟模块-源码-20261119.zip | 模块核心切片（PvzRh + UiKit + License + Java 桥） | 262,987 |
| XMG仙喵阁-模块包-2026-11-08-构建源码与素材-20261119.zip | 11-08 正式包 APK + apktool 反编译 + CoreLauncher smali diff + 图标流水线 | 5,479,751 |
| XMG-ashitayasumi-history.bundle | 上游 git 完整历史（可 clone/fetch 还原） | 7,380,268 |

## 关键事实

- 模块头 `PvzRhMenu.h`：v2.1.6 = 340,829 B（6560 行）；v2.1.7 = 319,502 B（6111 行，已删 Lua 桥与协议直刷）
- 11-08 正式包内 `libhua.so` = 11-07 native 构建（SHA256 `16e7cc3f…`），未重新编译；dex 仅 `CoreLauncher` 三个类有差异
- 每个 zip 内含 `SOURCE-NOTES.md` 与 `SHA256SUMS.txt`，载荷与本地磁盘逐字节一致

## 还原 git 历史

```bash
git clone XMG-ashitayasumi-history.bundle xmg-src
cd xmg-src && git checkout main
git remote add origin https://github.com/Byhuajiang/ashitayasumi.git
```
