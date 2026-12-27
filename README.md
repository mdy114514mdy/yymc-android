# OpusMC 安卓版（原 YYMC）

APK 在设备内起一个只绑 `127.0.0.1` 的静态 HTTP 服务，WebView 从 `http://127.0.0.1:8720/index.html` 加载随包内置的 OpusMC，因此存档、Worker、音效、WebAudio 都在同源 http 回环里正常工作，不需要外部静态服务器。

> **v1.1.3 已发布（2026-12-27）**：内嵌 mirror `de37757`。多世界云存档（一个存档码下多世界：向导/面板列表、选中下载、单世界上传、删除单个云端世界），以及删除整个存档码（账号页原「删除账号」按钮替换为「删除存档码」，二次确认后清空云端全部世界与本机登录态，不删本机世界）。
>
> 下载：[YYMC.apk](https://github.com/mdy114514mdy/yymc-android/releases/download/v1.1.3/YYMC.apk) · [Release 页面](https://github.com/mdy114514mdy/yymc-android/releases/tag/v1.1.3)。旧版 v1.0.0–v1.1.2 保留在 Releases。

## v1.1.3 产物

| 项 | 值 |
|---|---|
| 文件 | `YYMC.apk`（应用显示名 `OpusMC`，包名仍 `cn.mdy.yymc` 以兼容旧安装） |
| 版本 | `versionName=1.1.3`，`versionCode=7` |
| 大小 | **111,889,632 字节（106.7 MiB）** |
| SHA-256 | `6a1140eaedc1edbc52e24a0ca667c9338f517634c2bbb8234db0b4b6dc98addc` |
| 签名 | APK Sig v2 + v3 通过；证书 `CN=YYMC, OU=mirror, O=mdy, C=CN`，SHA-256 `e1a74e0856e28eeeb581fff93b93e79c739f5957359a5e2382324a38aaced748` |
| 备份 | 旧 v1.0.2 包在 `../_tmp/backup-before-mobile-sync-20261224/YYMC-android-v1.0.2.apk`，SHA-256 `054625045b610ecf1add2b1fa3f1dbc68edaabd71c539b95d71106ca986dcc4a` |

**签名提醒**：旧 v1.0.2 包用的是另一张证书（SHA-256 `7be0e218…`），和本仓库长期保存的 `yymc.keystore` 不同。手机上装有旧版时需先卸载旧版再装 v1.1.0，存档不会随卸载保留；从 v1.1.0 起固定用仓库 `yymc.keystore`，以后自签更新可覆盖安装。

## v1.1.3 实测

| 项 | 结果 |
|---|---|
| 包结构 | 4860 条目，`testzip()` 无坏条目；`classes.dex` 20,056 B、13 个 `cn/mdy/yymc` 类，`zipalign -c 4` 通过 |
| 内嵌资源 | 4854 个站点文件 = 5 个入口/脚本/本体 + **4849 个 m4a**（89.2 MB），逐个与最新桌面包的 `site/` 比对，差异 **0** |
| 游戏本体 | 50,951,979 B，SHA-256 `fe76bb2dbd7e697556bf6000cae7fbd3204452c801802882f2e1875237909cca`；含多世界云存档向导/面板、删除存档码、每3分钟脏检查同步，以及 `serverip.txt` 指针、`seq/ack` 可靠轮询 |
| 入口页 | `assets/site/index.html` 8,572 B，SHA-256 `db3940eba9a9a95577a635777a4ac351ef23125b1c75e59a8c9f5eb6b593c1d1`，标题 `OpusMC 横屏版`，不再自动注入旧 `rooms=` 参数 |
| 区块 worker | `chunk_worker.js` 11,093,031 B，SHA-256 `0a5d9384c16b1f8be6fc59e0b84ee3d66e0d81ef35de8c9567e0821ee2dd14a0` |
| 站点比对 | APK `assets/site/` 与最桌面包 `site/` 共 4854 个文件，逐字节比对差异 0 |
| Android 真机 | **未在真机上复测**；上述是产物校验 + 同一套 Java 中继类的桌面回环测试。游戏页面与桌面单文件版相同，已在桌面端用无头 Chrome 实测读指针并连上 Cloudflare 信令 |

## 从源码构建

环境（2026-12-24 实测）：Windows 11 + Git Bash、Microsoft OpenJDK **25.0.3**、Python 3.12、Android SDK 在 `E:\android-sdk`（`build-tools/31.0.0` 提供 aapt2/zipalign/apksigner，`34.0.0/lib/d8.jar` 提供新版 d8，`platforms/android-31/android.jar`）。不需要 Gradle/androidx。

```bash
cd /e/deepseek/_deploy/yymc-android
bash build.sh
```

`build.sh` 的路径在顶部 `BT/BT34/PLAT`；通过 `cygpath -m "$W"` 把仓库路径转成 Windows 风格交给 Python（Windows 原生 Python 不认 `/e/...`，不转换会只收 0 个音效、写 dex 时找不到 APK）。步骤：

1. 从 `site/` 收集入口、`OpusMC.v6.html`、`chunk_worker.js` 与 4849 个 m4a 到 `assets/site/`（实测 `sounds 4849 / 89.2 MB`）。
2. `aapt2 link -A assets -0 m4a --version-code 7 --version-name 1.1.3` → `build/app-unsigned.apk`（含 assets 106.3 MB）。
3. `javac --release 8 -classpath android.jar` 编译 `src`（排除 DevMain/FileAssets）→ 13 个 class。
4. `java -cp d8.jar com.android.tools.r8.D8 --min-api 24` → `build/dex/classes.dex` 19.6 KB。
5. Python zipfile 以 STORED 追加 `classes.dex`，`zipalign -f 4`。
6. `apksigner sign --ks yymc.keystore` → `YYMC.apk`。日志里会出现大量 `zip W ... WARNING: header mismatch`，随后 apksigner 输出 `Verifies`；成品 v2/v3 校验、`testzip()`、`zipalign -c 4` 均通过。

更新 `site/`：从 `../yymc-desktop/site/` 同步（4854 个文件，源目录本体已是 `de37757` 的 `fe76bb2d…`）。游戏每次启动会去 GitHub Pages 读 `serverip.txt`，所以换信令主机不需要重新打包 APK。

## 验证命令

```bash
/e/android-sdk/build-tools/31.0.0/aapt2.exe dump badging YYMC.apk | head -8
/e/android-sdk/build-tools/31.0.0/apksigner.bat verify -v YYMC.apk
/e/android-sdk/build-tools/31.0.0/zipalign.exe -c -v 4 YYMC.apk | tail -1
python - <<'PY'
import zipfile, re, hashlib
z = zipfile.ZipFile("YYMC.apk"); n = z.namelist()
print("条目:", len(n), "testzip:", z.testzip())                 # 4860 None
print("m4a:", sum(x.endswith(".m4a") for x in n))                 # 4849
dex = z.read("classes.dex")
print("类数:", len(set(re.findall(rb"Lcn/mdy/[A-Za-z0-9_/$]+;", dex))))  # 13
g = z.read("assets/site/game/OpusMC.v6.html")
print("game:", len(g), hashlib.sha256(g).hexdigest())  # 50951979 fe76bb2d…
PY
```

## 设备内中继与联机口径

- 静态资源：`AssetHandler` 从 APK `assets/site/` 读取，支持 Range 206；WebView 设置 JS、DOM Storage、Database、媒体自动播放和 `usesCleartextTraffic=true`，加载本地 http 回环。
- 新联机：页面内 `P2PSignalSocket` 直连 PHP 信令，信令地址来自 GitHub Pages 的 `serverip.txt`，之后 WebRTC DataChannel 玩家直连；这些请求由 WebView 直接发 HTTPS，不经过原生 `/rooms`。
- 旧 `RoomsProxy`/`WsTunnel`/`Upstream` 仍编译在 `classes.dex` 里供历史页面兼容，默认上游 `xz.honghemc.cn:8443` 已下线；新 `index.html` 不注入 `rooms=`，所以当前网页版不会使用它们。`DevMain` 自测时请求 `/rooms/p2p` 会因假上游未启动而 502，与静态服务无关。

## 更新记录

| 版本 | 变化 |
|---|---|
| **v1.1.3** | 同步 mirror `de37757`：多世界云存档（向导/面板多世界列表、选中下载、上传选中的本机世界、删除云端世界、分页），删除整个存档码（账号页「删除存档码」二次确认清码清云端世界）；versionCode 7 / versionName 1.1.3；内嵌游戏 50,951,979 B |
| **v1.1.2** | 同步 mirror `fd4ec62` 云存档：存档码+密码账户、OpusCloudWizard、世界列表「云端…」OpusCloudPanel、每 3 分钟无改动跳过自动同步、P2P 房主同步/访客跳过；versionCode 6 / versionName 1.1.2；内嵌游戏 50,930,559 B |
| **v1.1.1** | 同步 mirror `05d69a9` 可靠信令：poll 带 seq/ack 保留未确认消息、按 seq 去重，握手超时 60s；versionCode 5 / versionName 1.1.1；内嵌游戏 50,892,607 B |
| **v1.1.0** | 同步 latest mirror `d249524`：OpusMC 品牌、涂蜡铜门图标修复、用户名登录、PHP P2P + `serverip.txt` 动态信令地址、Cloudflare 重试；应用显示名改为 OpusMC；`build.sh` 修复 Windows Python 路径并固定 versionCode 4 / versionName 1.1.0 |
| v1.0.2 | 官方式旧包：存档导出/导入更新，但内嵌改名前旧游戏（游戏本体 51,896,595 B，无新 P2P/动态指针）；详见备份文件 |
| v1.0.1 / v1.0.0 | 历史自签中继版本 |

## 已知坑

1. Windows Git Bash 里 `$PWD` 是 `/e/...`，原生 Python 不识别 → `build.sh` 用 `cygpath -m`。
2. `d8.bat` 在 JDK 9+ 下带 `-Djava.ext.dirs` 起不来 → 直接 `java -cp $BT34/lib/d8.jar ... D8`。
3. 源码里出现内部类 `$1` 会让旧 d8 出问题 → 源码全部顶层类。
4. `classes.dex` 不在 APK 根会闪退；用上面验证脚本确认 13 个类和 `testzip`。
5. Android 11+ 侧载需允许安装未知来源；换签名必须卸载重装。
6. `site/` 是随仓库跟踪的大资源（4854 个文件与桌面包一致）；只改 `index.html`、游戏本体、worker 三个文件就同步，不要全局替换游戏文件里压缩数据。
