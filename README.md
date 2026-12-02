# XMG 仙喵阁 · 明日方舟模块

账号 `nuochen-xmg`

## 当前版本 v3.0（meowplay 卡密对接）

| 项 | 值 |
|---|---|
| 版本 | **3.0** / versionCode 300 |
| 卡密后端 | `https://www.xmgxg.asia/meowplay/api`（appCode `app-pzqyxeba`） |
| 签名 | `HMAC-SHA256(appSecret, canonical)` 小写 hex，canonical 用 `\n` 连接 |
| 接口 | `/client/card/{status,login,heartbeat,logout}` |
| 源码包 | `xmg-v3.0-source-20261202.zip`（Release v3.0 附件） |

接口 canonical：

| 接口 | 原文 |
|---|---|
| status | `appCode\ncardCode\ntimestamp` |
| login | `appCode\ncardCode\ndeviceId\ntimestamp` |
| heartbeat | `appCode\nsessionToken\ndeviceId\ntimestamp` |
| logout | `appCode\nsessionToken\ndeviceId\ntimestamp` |

真实接口联调（2026-12-02）：

| 用例 | 结果 |
|---|---|
| 正确签名 + 不存在的卡 | `404 卡密不存在或不属于当前应用`（签名通过） |
| 改错 appSecret | `401 请求签名校验失败` |
| 时间戳 -1h | `401 请求时间戳已过期或偏差过大` |

## 上一版二进制 v2.1.7（2026-11-08 构建）

| 文件 | 内容 |
|---|---|
| `XMG仙喵阁-模块包-2026-11-08-构建源码与素材-20261119.zip` | 11-08 正式包 APK + apktool 反编译 + CoreLauncher smali diff + 图标流水线 |
| `XMG仙喵阁-明日方舟模块-v2.1.7-源码-20261119.zip` | v2.1.7 native 全树（`PvzRhMenu.h` 319,502 B） |

- 11-08 包内 `libhua.so` = 11-07 native 构建（SHA256 `16e7cc3f…`），未重编译
- `classes.dex` 29,420 B（`38a212b1…`），与 11-04 试装包相比 27 类仅 `CoreLauncher` 三个 smali 变化

## 构建 v3.0

```bash
# native（需 NDK 26.1.10909125）
ndk-build NDK_PROJECT_PATH=. APP_BUILD_SCRIPT=native/Android.mk NDK_APPLICATION_MK=native/Application.mk
# 模块 APK（manifest 3.0/300 + 新 dex + 新 so + 重签）
python tools/build_module_ui.py
# 卡密自检
node tools/xmg-license-client.mjs status <CARD>
```

## 校验

每个 zip 内含 `SOURCE-NOTES.md` 与 `SHA256SUMS.txt`；`SHA256SUMS.txt` 覆盖包内全部文件。
