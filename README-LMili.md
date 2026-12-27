# QuickShop-Hikari — LMili 适配版

- 原仓：https://github.com/QuickShop-Community/QuickShop-Hikari （克隆时 HEAD `4044775`，2026-12-26，`hikari` 分支，版本 `6.3.0.6`，本版 `6.3.0.6-lmili.1`）
- 协议：GPL-3.0 / AGPL-3.0 双协议（见原仓 `LICENSE`），保留署名。
- 构建工具核实：**Gradle**（非 manifest 预估的 Maven；仓内无 pom，
  `settings.gradle.kts` + `build-logic` 约定插件，上游 CI 亦为 Gradle + JDK 25）。

## 调度适配（上游 Folia 优先）

上游已声明 `folia-supported: true`，全部调度经 FoliaLib
（`QuickShop.folia().getScheduler()`：runLater/runTimer/runAtLocationLater/
实体与区域调度、`isOwnedByCurrentRegion` 检查），源码内无
`Bukkit.getScheduler()` 直调。本次保留上游 FoliaLib 路径，
未引入 lmili-api 适配层；FoliaLib 自身的平台检测在 LMili（Folia 基底）上
应走 Folia 分支，但未实机验证，如检测失败会回退 Bukkit 调度，需实机确认。

## 改动清单

- 新增 `quickshop-bukkit/src/main/resources/lmili.json`：id `lmili.quickshophikari`，
  通用插件声明真实主类 `com.ghostchu.quickshop.QuickShopBukkit`，随 shadowJar 进 jar 根目录。
- `plugin.yml`：新增 `mili-supported: true`（`folia-supported: true` 上游已有）。
- `gradle.properties`：版本 `6.3.0.6` → `6.3.0.6-lmili.1`。
- 新增 `.github/workflows/build-release.yml`：push(main)+workflow_dispatch，
  JDK 25，`bash gradlew :quickshop-bukkit:shadowJar -x test`，
  softprops 发 `quickshop-bukkit/build/libs/QuickShop-Hikari-*.jar`。
  只打主插件 jar，不含 addon/compatibility 模块（上游 CI 全量 build 另有排除项）。

## 已知限制（未改，如实记录）

- 上游自建线程池未替换为 LMili 统一调度：`QuickExecutor` 的
  work-stealing/cached/profile-IO 等多个池、`ShopLoader` 的
  work-stealing 加载池、`PaperSkullProvider` 的 ThreadPoolExecutor、
  HikariCP 连接池。它们处理 DB/IO/皮肤请求，不直接触碰世界状态；
  商店展示/库存/告示牌等游戏内回调走 FoliaLib 区域/实体调度。
- 未做 LMili 实机运行验证（尤其 FoliaLib 平台检测，见上）。
