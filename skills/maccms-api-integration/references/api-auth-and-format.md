# 鉴权、限流与返回格式

本文提炼自 `说明文档/06-接口与采集手册.md` §2–§4、§8。

## 1. 五种鉴权，先对号入座

| 记号 | 机制 | 配置键 | 判定位置 |
| --- | --- | --- | --- |
| **P** | 开放 API 总闸 + 可选 IP 白名单 | `api.publicapi.status` / `.charge` / `.auth` | trait `app/api/controller/PublicApi.php` |
| **L** | 会员登录态 | — | Cookie 三件套 `user_id/user_name/user_check`（`check=md5(user_random-user_name-user_id-)`），或 `Authorization: Bearer <jwt>` |
| **I** | 站外入库口令 | `interface.status` / `interface.pass` | `app/api/controller/Receive.php`（`status!=1` 拒；`pass` 长度 <16 拒） |
| **A** | 聚合出口按内容类型的开关 + IP 白名单 | `api.{vod\|art\|actor\|role\|website\|manga}.status/charge/auth` | 各 `Provide::{类型}()` 顶部 + 私有 `checkDomainAuth` |
| **ADM** | 管理员会话 | — | `(new Admin)->checkLogin()`；计划任务豁免见运维手册 |

### P 的行为细节

- `api.publicapi.status != 1` → 直接 `echo 'closed'; die;`，返回**纯文本 `closed`，不是 JSON**。
- `charge == 1` 时按 `api.publicapi.auth`（`#` 分隔的 IP 或域名，域名 `gethostbyname`）比对客户端 IP，不匹配输出 `api/auth_err` 并 `exit`。
- **`127.0.0.1` 永远在白名单里**。本机自调一定能通，别当「线上也放行」的证据。
- 客户端 IP 取 `mac_get_client_ip()`：多层代理后要配 `trusted_proxies`，否则白名单判的是代理 IP。

### JWT（L 的可选传输）

- 总开关 `app.api_jwt_enabled`（默认 `'0'`），且 `app.api_jwt_secret` **长度 ≥32** 才会启用。
- 签发 `POST /api.php/auth/jwt`（HS256），`app.api_jwt_ttl` 默认 7200 秒，`app.api_jwt_iss` 默认 `maccms`。

### 限流

`PublicApi::apiRateLimit($action,$user_id,$limit,$window)` 按**用户 + IP 两个桶**计数，命中返回 `code 1020`。Redis 可用时用 `INCR`，否则退回缓存计数器。另有反爬中间件（`app.anti_scrape_api_*` / `anti_scrape_index_*`）与 IP 封禁中间件。

## 2. 接口清单（按鉴权归类）

### 2.1 P 类：内容读取（`api.publicapi` 一闸统管）

| URL 前缀 | 动作（节选） |
| --- | --- |
| `/api.php/vod/` | `index, get_list, get_detail, get_year, get_class, get_area, get_banner, get_hot, get_latest_by_type, get_rank, update_hits, digg, update_score, suggest, verify_pwd, get_play_info, get_down_info` |
| `/api.php/art/` | `index, get_list, get_detail, get_read_page, digg, update_hits, update_score, get_hot, get_latest, suggest` |
| `/api.php/manga/` | `get_list, get_detail, get_chapter, get_hot, get_latest, suggest` |
| `/api.php/actor/` | `index, get_list, get_detail, get_recommend, suggest` |
| `/api.php/role/` | `index, get_list, get_detail, get_recommend, suggest` |
| `/api.php/website/` | `index, get_list, get_detail, suggest` |
| `/api.php/type/` | `index, get_list, get_all_list, get_nav_types, get_type_with_children` |
| `/api.php/topic/` | `index, get_list, get_detail, get_recommend, suggest` |
| `/api.php/search/` | `index, suggest` |
| `/api.php/comment/` | `index, get_list, report, digg`；`submit` 需 **L** |
| `/api.php/gbook/` | `index, get_list, report`；`submit` 需 **L** |
| `/api.php/link/` · `/api.php/live/` | 链接、直播分类与列表 |
| `/api.php/config/` | `get_config, get_extra_var, get_tpl_config, get_mctheme, get_ads_files` |
| `/api.php/payment/` | `get_config, notify`（回调免鉴权）；`gopay, use_card, buy_popedom, upgrade, get_groups, get_cards` 需 **L** |
| `/api.php/order/` `/cash/` `/coupon/` `/seckill/` `/task/` `/userpm/` `/follow/` `/dynamics/` `/provide/` | 读取类 P，写操作一律 **L** |
| `/api.php/danmaku/` `/chatroom/` | `get_list/dplayer/index` 为 P；`send`/`report` 为 **L** |

### 2.2 其它

| URL | 鉴权 | 说明 |
| --- | --- | --- |
| `/api.php/user/*`（30 个动作） | 多数 **L** | 登录/注册、登出、找回密码、订单等 |
| `/api.php/ulog/*` | **L**（逐动作，无 P） | 观看进度：`progress, get_progress, merge, continue_list, delete_progress, report_fail` |
| `/api.php/auth/me` `/auth/permission` | **L** | 当前身份与权限 |
| `/api.php/auth/jwt` | 登录凭据 | 签发 JWT |
| `/api.php/recommend/list` | **L** | 个性化推荐 |
| `/api.php/analytics/{session,pageview,event}` | 开放 | 埋点上报；`aggregate` 需 **ADM** |
| `/api.php/monitor/cron` | `monitor.cron_token`（GET `?token=`） | 监控心跳，非计划任务 |
| `/api.php/timming/index` | **无鉴权** | 计划任务，见运维手册 |
| `/api.php/wechat/index` | 开放 | 微信回调 |
| `/api.php/provide/{vod,art,actor,role,manga,website}` | **A**（按类型） | 供外部采集的聚合出口 |
| `/api.php/provide/comment` | — | **空实现**，调用无输出 |
| `/api.php/receive/{vod,art,actor,role,website,manga,comment}` | **I** | 站外入库 |

不存在 `/api.php/novel/*`、`/api.php/sycms/*`；也不存在 `api/controller/Collect.php`。

## 3. 返回格式

### 3.1 读取类（P/L）

```json
{ "code": 1, "msg": "...", "info": { ... } }
```

- 列表分页：`info.offset` / `info.limit` / `info.total` / `info.rows`。
- banner / hot / rank / latest 用 `info.total` + `info.rows`。
- 详情：`info` 就是那一行记录。
- 播放/下载：`info.play_list / current / sid / nid / play_url`。原始字段 `vod_play_url`、`vod_play_server`、`vod_play_note` 在详情里被 `unset`，只走 `get_play_info`。
- 字段裁剪：每个动作各自写死 `field` 白名单。图片统一走 `mac_url_img()`，命中防盗链 key 时改写成 `/img.php?url=`。
- 编码 `JSON_UNESCAPED_UNICODE`；`code > 1` 表示失败（`error()` 出口）。
- 接口结果也有缓存，受 `app.cache_core` 与 `app.cache_time` 控制。

### 3.2 聚合出口（provide）

- JSON：顶层 `code` / `list` + 分页 `page` / `pagecount` / `limit` / `total`，`list[]` 为记录，另带同级 `class[]` 字典。
- `at=xml`：`<rss version="5.1">` + `<list page pagecount pagesize recordcount>` + `<video>` 子节点。
- **所有响应出网前都过 `mac_filter_tags()`**，把 `{:`、`<script`、`<iframe`、`<frameset`、`<object`、`onerror` 替换成 `*`。这是供数侧强制净化，不可配置。

## 4. 前台模板实际调用的 ajax

模板把基址写成 `data-api-base="{...}api.php"`，但点击量/评分/搜索建议走 index 入口：

| URL | 鉴权/条件 |
| --- | --- |
| `/index.php/ajax/data` | 开放 |
| `/index.php/ajax/suggest` | 开放，带限流 |
| `/index.php/ajax/hits` `/digg` `/score` `/referer` | 开放，Cookie 防重复 |
| `/index.php/ajax/search_hot` `/search_history` `/search_history_clear` | 历史需 **L** |
| `/index.php/ajax/pwd` | session key + 5 秒冷却 |
| `/index.php/ajax/verify_check` | 图形验证码通过后写 `{type}_verify` session |
| `/index.php/ajax/ai_chat` | `__token__` + 登录/验证码 + 限流 |
| `/index.php/vod/player` `/downer` | 播放权限/试看 |

播放器取址走 `/api.php/vod/get_play_info`、`/get_down_info`；付费会员播放口令校验走 `/api.php/vod/verify_pwd`。

## 5. `/img.php`（图片代理）

不是框架路由，是独立脚本，只吃 `$_GET['url']` 且必须以 `http(s)://` 开头。带 SSRF 守卫、5MB 上限、≤3 跳、魔数只放 GIF/PNG/JPEG/WEBP。接线方式：`upload.img_api`（默认 `/img.php?url=`）在 `mac_url_img()` 命中 `upload.img_key` 时拼上。这两个键留空就等于关代理，图片直链原站，防盗链由原站决定。
