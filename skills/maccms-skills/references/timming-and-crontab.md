# 计划任务：端点、调度判定与执行文件

本文提炼自 `说明文档/07-定时任务与运维手册.md` §1–§6。

## 1. 触发方式（只有 HTTP 一条路）

- 端点：`GET /api.php/timming/index`，可选 `?name=<任务名精确匹配>`（按 `name` 字段，不是 id）。
- **没有命令行入口**：`config/console.php` 里没有 `timming`/`cron`/`cache` 类命令；`php vendor/bin/think` 不是计划任务执行方式。
- 外部调度（系统 crontab / 面板计划任务）只需周期性打这个端点；系统按「上次执行时间 + 配置间隔」自己判断哪条到期，不打端点就不会有任何自动动作。
- 入口 `api.php` 关掉执行时限与内存上限（`max_execution_time=0`、`memory_limit=-1`），长任务不被 PHP 掐断，但会长期占用一个 fpm 进程。
- 端点不校验后台登录；监控心跳另走 `/api.php/monitor/cron?token=<monitor.cron_token>`。

## 2. 四条调度判定

只有 `status === '1'` 的任务参与，然后：

| 条件 | 是否执行 |
| --- | --- |
| `enforce=1` 且当前请求有有效后台会话 | 立刻执行 |
| `runtime` 为空（从没跑过） | 执行 |
| `interval > 0` | 当且仅当今天命中 `weeks` **并且** `time() - runtime >= interval` |
| `interval == 0` | 今天命中 `weeks` **并且** 当前小时命中 `hours`（两位 `00..23`）**并且** 上次执行不在本周期同一小时 |

常见误读：

- 设了 `interval` **不会**忽略星期几——`weeks` 仍是前置条件。
- `weeks` 留空会让所有基于星期/间隔的判断都不成立。
- `status` 是**字符串比较**，`'1'` 才启用。

## 3. 任务字段（落 `app/extra/timming.php`）

| 字段 | 含义 |
| --- | --- |
| `id` | 数组键（当前与 `name` 同值） |
| `name` | 任务名，`?name=` 匹配它 |
| `status` | `'1'` 启用 / `'0'` 停用（字符串比较） |
| `des` | 后台展示描述 |
| `file` | 分发到的方法名；留空回落 `type`；`method_exists` 失败则回显「跳过」并 `continue` |
| `param` | query 风格字符串，`parse_str` 解析；留空时回落解析 `url` 的查询串 |
| `weeks` | 逗号分隔 `date('w')`（0-6），`strpos` 判定 |
| `hours` | 逗号分隔两位小时（`00`..`23`） |
| `interval` | 秒，>0 时按「距上次 ≥ interval」判定（仍要求 `weeks` 命中） |
| `runtime` | 上次执行 Unix 秒，程序写入 |

- 任务清单是 PHP 数组文件；执行前先把 `runtime=time()` 写回（`mac_arr2file`，内含 `opcache_invalidate`）。
- **`app/extra/` 必须对 php-fpm 用户可写**；写失败返回 `write_err_config`。
- 该文件被 gitignore（每次执行都改动）；安装器幂等重建。
- **执行结果不落盘**：只输出到 HTTP 响应体；没有任务日志表、没有执行历史文件，后台列表只显示上次运行时间。要看结果自己把 curl 输出重定向。
- **无并发互斥**：两个重叠请求都会读到旧 `runtime` 并同时跑同一任务。crontab 间隔要大于任务最长耗时，或自己加 `flock`。监控端有 `GATE_SEC=55` 闸门，计划任务没有等价实现。
- 处理器执行前 `reset()` 清空 `$_REQUEST`，避免下游控制器读到外部 GET 参数。

后台维护入口：网站参数 → 计划任务（`admin.php/timming/index`）；控制器 `index/info`（增改，POST 需 Token）/`del`/`field`（只允许改 `status`）。

## 4. 一轮请求的执行顺序

一次 HTTP 请求把本轮到期任务全部跑完：命中后 `$this->$file($param)`；处理器不存在只 `continue`；处理器抛异常被 `catch (\Throwable)` 吞下、写 `Log::error` 并回显一行，继续下一条。

### 4.1 处理器内部 `exit` 会截断本轮

| 处理器 | 落点 | 内部 `die/exit` | 会不会截断本轮 |
| --- | --- | --- | --- |
| `collect` | `admin/Collect::api()` | 0 | 否 |
| `cache` | `admin/Index::clear()` | 0 | 否 |
| `analytics` / `extsync` / `doubanscorefill` / `annotate` / `content_quality` / `user_profile` / `notify` / `vodpublish` / `pushbroadcast` / `user_access_purge` | 直接调 util，不经 admin 控制器 | 0 | 否 |
| `make` | `admin/Make::make()` → 各 `index()`/`map()`/… | 42 | **是**，每个子动作末尾 `exit` |
| `cj` | `admin/Cj::col_all()` | 6 | **是** |
| `urlsend` | `admin/Urlsend::push()` | 1 | **是** |

处置：把 `make`/`cj`/`urlsend` 挪到清单最后，或给它们留独立的高频 crontab。

被截掉的任务不会重试：`runtime=time()` 在调处理器**之前**就写回，截断也不回滚，只能等下一个周期。

## 5. 执行文件（file）清单

| file | 干什么 | 关键参数与副作用 |
| --- | --- | --- |
| `collect` | 按 `mid` 1/2/8/9/11/12 分派 vod/art/actor/role/website/manga | `cjurl`、`cjflag(=md5(cjurl))`、`ac`（`list/cjday/cjall/cjsel`）、`page`、`h` 或 `rday`；API 入口下单进程递归抓完全部翻页；完成后**清空全站缓存** |
| `make` | 静态生成（首页/地图/RSS/分类/详情/各模块） | `ac=index/map/rss/type/info/label/topic_*/actor_*/role_*/plot_*`，`ac2=wap/day/nomake`；详见前台模板与标签方向 URL/静态化参考 |
| `cj` | 自定义规则采集 | `id=<cj_node 节点号>`；URL 列表阶段只取第 1 页，内容阶段取倒数第二页 20 条 |
| `urlsend` | 推送提交（百度等） | `mid/limit(默50)/page(默1)/ac2=today/ids/range/ac`；`ac` 反射到 `extend/urlsend/<Ucfirst>.php`；API 入口自递归翻页 |
| `extsync` | 外部资源同步 | `provider=`（留空跑全部到期）；每次取 `ai_search.external_sources.sync_limit` 条（夹 20..1200）；写 `ext_provider/ext_sync_job/ext_sync_log/ext_source_item/ext_search_cache` |
| `doubanscorefill` | 豆瓣评分回填视频表 | `limit`（夹 1..5000，默 1000）、`overwrite`（1=覆盖已有分）；按主键分批 UPDATE `vod_douban_score`，删详情缓存；不写 `vod_time` |
| `user_profile` | 用户画像批量计算 | `limit`、`days`；写 `user_profile` |
| `vodpublish` | 定时发布上架 | `limit`（夹 1..500）；`vod_publish_time>0 且 <=now 且 vod_status IN (3,4)` → 置通过、清 `vod_publish_time`、刷 `vod_time`，删详情缓存并同步 Meilisearch |
| `pushbroadcast` | Web Push 广播队列派发 | `batch`(默100)、`max`(默500)；写 `push_queue`、`push_subscription` |
| `user_access_purge` | 访问日志收敛/清理 | `max`(默5000)；保留/匿名天数取 `monitor.retain_user_access_days`(默90)、`monitor.user_access_anonymize_days`(默30) |
| `cache` | 清缓存 | 走 `admin/Index::clear()` |
| `analytics` / `annotate` / `content_quality` / `notify` | 分析、标注、内容质量、通知 | 直接调对应 util |

随包 `timming.php` 共 14 条，默认启用 5 条：`analytics_hour`、`analytics_day`、`vod_publish`、`user_access_purge`、`push_broadcast`。

## 6. 增量口径

- 静态生成增量：`ac2=nomake`（内容比静态文件新的）/ `day`（今天更新的）；空 = 全量。
- 采集增量：`ac=cjday` + `rday`（近 N 小时）；`cjall` 全量。
- 定时采集排低谷：采集跑完无条件清空全站缓存，大站定时采集期间缓存命中率会掉底。
- 采集通道被站点反爬软封、连续零命中时，挂起对应通道（`--skip=<源>`），不删解析代码。

## 7. 典型 crontab 示例

```cron
# 每 5 分钟跑一轮到期任务
*/5 * * * * curl -s "https://example.com/api.php/timming/index" > /dev/null 2>&1
# 只跑某条任务
*/10 * * * * curl -s "https://example.com/api.php/timming/index?name=push_broadcast" > /dev/null 2>&1
```

- 间隔 ≥ 任务最长耗时，避免并发重复跑；必要时加 `flock`。
- `app/extra/timming.php` 不可写会返回 `write_err_config`。
- 时区：核对 `date.timezone` 与 crontab 时钟；`hours` 判定按服务器本地时间。
