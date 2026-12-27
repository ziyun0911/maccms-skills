# 缓存体系、日志与监控命令

本文提炼自 `说明文档/07-定时任务与运维手册.md` §7–§9。

## 1. 四个缓存开关（`app/extra/maccms.php`）

| 键 | 作用 |
| --- | --- |
| `app.cache_flag` | 所有业务缓存键的命名空间前缀；**改它 = 一次性让全部缓存失效**；多站共用一套 Redis/Memcache 时靠它隔离。留空时安装/保存自动生成（`substr(md5(time()),0,10)`）；安全体检会把弱默认值当 WARN 检测 |
| `app.cache_core` | 数据缓存总开关（列表/详情/分类/接口结果）。`'0'` = 不读不写，直查库 |
| `app.cache_time` | 数据缓存 TTL（秒）；`<1` 被强制成 60 |
| `app.cache_page` | 整页 HTML 缓存开关，仅前台入口生效；TTL 取 `app.cache_time_page`（默认 3600） |
| `app.cache_type` | `'file'`；白名单外的值一律回落 `file`；选 redis/memcache 时 host/port/password 由中间件动态注入 |

## 2. 三层缓存与键拼法

| 层 | 键 | 谁写 | 失效方式 |
| --- | --- | --- | --- |
| 整页 HTML | `HTTP_HOST _ MAC_MOB _ cache_flag _ 内容语言 _ 模板 _ http_build_query(参数)` | `All.php` 读/写 | 改 `cache_flag` / 清缓存 / 等 TTL |
| 列表标签 | `cache_flag _ md5('{命名空间}_listcache_' + 查询条件 + order + page + num + start + pageurl)` | 各模型 `listCacheData()` | **键里没有数据版本，写数据不会失效**；只能等 TTL、改 `cache_flag` 或全清 |
| 分类字典 | `cache_flag_type_list` / `_type_tree`，多语言再加 `cache_flag_{语言}_type_list` / `_type_tree` | `Type.php` | 保存分类时由后台重刷；**直接改库不会**，必须清 |

例外与补充：

- 标签 `by="rnd"` 时既不读也不写列表缓存。
- `ResourceHub` 删的是**不带 `cache_flag`** 的 `'cache_type'` 键，与 `Type` 的键名不同源；删了它不等于刷了分类缓存。
- 采集跑完无条件清空全站缓存，大站定时采集期间缓存命中率会掉底。
- 播放地址和播放器列表不在缓存里，是生成的静态 JS `static/js/playerconfig.js`；清缓存时由后台 `Base` 从 `vodplayer/voddowner/vodserver` 三个配置重建。改播放器配置后必须走一次清缓存。
- **模板编译缓存是另一套**：`runtime/temp/`；改 `.html` 不生效就清它。

## 3. 后台「清除缓存」清了什么

`Index::clear()` → `Base::_cache_clear()`：

1. 重建 `playerconfig.js`；
2. `Dir::delDir(runtime/cache)` + `runtime/log` + `runtime/temp`；
3. `Cache::clear()`；
4. `VodSearch::clearOldResult(true)`。

权限点 `index/clear`。

## 4. 「改了不生效」定位顺序

1. 改的是 `.html` → 清 `runtime/temp/` 编译缓存。
2. 列表/详情取不到新数据 → 业务列表/详情缓存（改 `cache_flag` 或临时 `cache_core=0` 验证）。
3. 整页还是旧 HTML → 整页 HTML 缓存（`app.cache_page=1` 时生效）。
4. 静态化站点 → 静态文件需重生成。
5. 接口结果缓存同口径；多站共用缓存时核对 `cache_flag` 隔离。

## 5. 日志

- 通道：`config/log.php` 默认 `file`，`level=[]`（**空数组＝所有级别都记**），`realtime_write=false`（请求结束批量落盘），`max_files=0`。**未找到日志轮转/清理配置**，只受框架 2MB 分片默认值约束 → 长期运行需自己加清理。
- 落盘位置按入口再分一层：`runtime/{admin|index|api}/log/<年月>/<日>.log`；仓库也存在根级 `runtime/log/…`（CLI 与早期写入）。
- ⚠️ `config/app.php` 的 `app_debug` 出厂 `true`、`show_error_msg` 也是 `true`——生产环境请改成 `false`，否则异常页会把 SQL、配置路径暴露给访客。没有自定义全局异常 handler（`exception_handle` 为空）。
- 后台可查的日志页：`ulog`（用户行为/积分）、`user_access_log`（风控，可封/解 IP）、`visit`、`plog`、`adminaudit`（后台操作审计）、`vodplayfail`、`analytics`；爬虫日志读 `runtime/log/bot/<日期>.txt`。

## 6. 监控告警

监控指标由 `monitor` 组配置：`enabled` 总开关、`req_metrics_enabled`、`req_sample_rate`、`slow_ms`（慢请求阈值，默认 1000，后台输入框 50..60000）、IP 画像与风控日志阈值、指标保留天数、告警预算、`allow_shell`、`heartbeat_url`、`cron_token`。打点在 `MonitorRequest.php`，桶文件写 `runtime/monitor/{req,ip}`。

心跳/巡检由 `/api.php/monitor/cron?token=…` 驱动，阶段 flush/collect/biz/heartbeat/access/alert/anomaly，各阶段自带 55s/60s/3600s 闸门。**未找到 SQL 慢查询记录实现**，只有请求级 `slow_ms`。

## 7. 命令行工具（CLI）

```bash
php vendor/bin/think doctor                  # 全站自检：环境/目录/数据库/版本闸门/派生产物/安全体检，逐项 ok/WARN/FAIL
php vendor/bin/think doctor --json           # 机器可读输出，供监控脚本消费
php vendor/bin/think front:bundle            # 重建前台/后台 CSS 与后台 JS 资源包（6 张产物）
php vendor/bin/think front:bundle --check    # 只校验包是否与源文件一致，drift 返回码 1（CI 用）
php vendor/bin/think blocklist:sync          # 把拦截清单从单一来源写回 5 份服务器配置
php vendor/bin/think blocklist:sync --check  # 只校验围栏区块是否一致，drift 返回码 1
php vendor/bin/think upgrade:run             # 按文件名顺序执行 app/data/upgrade/*.sql，成功才登记
php vendor/bin/think upgrade:run --dry-run   # 只列待执行脚本与语句数，不碰数据库
php vendor/bin/think seo:generate            # AI 生成 SEO 元数据
php vendor/bin/think seo:generate --mid=2 --limit=50 --id=123
php vendor/bin/think hotwords:pick           # 从点播热度榜抽热门搜索词，只打印
php vendor/bin/think hotwords:pick --apply  # 写回 app/extra/maccms.php 的 app.search_hot
```

要点：

- 注册表只有一条自定义清单：`config/console.php` 里的 `SeoAiGenerate`、`FrontBundleBuild`、`BlocklistSync`、`Doctor`、`UpgradeRun`、`HotWordsPick`；值是纯类名，靠 `Command::getName()` 自报名字。
- `doctor` 六分区：运行环境 / 目录与文件 / 数据库 / 版本与闸门 / 派生产物 / 安全体检。任何 `FAIL` → 退出码 1，`WARN` 不改退出码。
- ⚠️ `doctor` 自己 `define('APP_PATH', …)` 后才调 `mac_load_extra()`：CLI 下不补这一步，凡读 `app/extra/` 的检查都会拿到空配置。`hotwords:pick` 有同样的坑。
- `blocklist:sync`：单一来源 `BlocklistRules.php`，只重写围栏（`# >>> maccms:blocklist:<名> >>>` … `# <<< … <<<`）之间的内容，围栏外手写规则不动；`missing-file/no-fence/broken-fence/drift` 四种异常态报错并返回 1。改拦截名单的唯一正确姿势：改 `BlocklistRules` 常量 → `blocklist:sync` → `--check` 复验。
- `upgrade:run`：文件命名 `^\d{8}_\d{2}_[a-z0-9_]+\.sql$`，不合规标 `bad-name` 不执行；已登记脚本内容被改过标 `modified` 跳过；一条语句失败就停在该脚本，不登记、不再执行后面的脚本。
- `front:bundle`：改了 CSS/JS 源文件必须重跑构建，否则线上还是旧包；`auth-ui.css` 故意不入包（要排在管理员自定义 head 注入块之后）。
- 框架自带命令：`service:discover`、`vendor:publish`、`clear`、`build`、`optimize:*`、`make:*`、`run`。
- ⚠️ 没有跑定时任务的命令行入口；CLI 不定义 `ENTRANCE`/`MAC_PATH`，代码用到都得判 `defined('ENTRANCE')`。
