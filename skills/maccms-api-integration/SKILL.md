---
name: maccms-api-integration
description: >
    对接 maccms12 的 api.php 开放接口：鉴权核对、读取类接口取数、对外供数（provide/RSS）、
    站外入库（receive）与主动采集规则。当用户要求对接第三方客户端、配置资源站采集、
    排查接口 403/closed、入库失败或采集 code 9001 时使用。
---

# MacCMS 接口对接、供数与采集

接口入口 `api.php`，绑定 `BIND_MODULE='api'`；没有路由表，走 ThinkPHP 默认「控制器/方法」解析。形态：`/api.php/{控制器}/{动作}[.html|.xml]?参数`，控制器名大小写不敏感，动作下划线保留。找不到控制器落到空控制器 `MyError`。全站没有 JSONP / callback 参数，也不做签名校验。

参考文档：
- [references/api-auth-and-format.md](references/api-auth-and-format.md)：五种鉴权、JWT、限流白名单、读取类/聚合出口返回格式与强制净化
- [references/provide-receive-collection.md](references/provide-receive-collection.md)：provide 参数清单、receive 必填字段与门禁、`cjflag` 约定与采集入口

## 行为准则

1. **逐参数以代码和后台「API 文档」页为准**：接口字段不照抄旧文档；先看控制器动作的 `field` 白名单，再谈映射。
2. **密钥值不写进文档/代码**：只写配置键名与去哪填（`interface.pass`、`api_jwt_secret`、`monitor.cron_token` 同理）。
3. **本机通不等于线上通**：`127.0.0.1` 永远在开放接口白名单里，别拿本机自测当线上放行证据；多层代理后要配 `trusted_proxies`，否则白名单判的是代理 IP。
4. **供数侧净化不可关闭**：所有出网响应过 `mac_filter_tags()`，`{:`、`<script`、`<iframe` 等会被替换成 `*`；正文里真有这些片段会被打掉，属预期行为。
5. **不臆造控制器**：不存在 `/api.php/novel/*`、`/api.php/sycms/*`，也没有 `api/controller/Collect.php`（采集逻辑在模型 `app/common/model/Collect.php` 和后台控制器）。

## 工作流程

1. **判明方向**：是读取本站数据给第三方（P/L 类接口）、把本站数据供出去（provide）、接收外部推数据入库（receive），还是主动去抓资源站（后台采集）。
2. **核对鉴权**：按 `references/api-auth-and-format.md` §1 对号入座（P / L / I / A / ADM）；需要会员态或 JWT 先确认开关与密钥长度。
3. **核对返回结构**：读取类 `{code,msg,info}`；聚合出口 `code/list/page/pagecount/limit/total/class[]`；`info` 分页用 `offset/limit/total/rows`。
4. **供数/入库对接**：按 `references/provide-receive-collection.md` 填参数、核必填字段与门禁；入库口令长度 ≥16。
5. **采集配置**：资源站接口 `cjflag` 必须等于 `md5(cjurl)`；主动采集在后台「自定义接口 / 自定义规则 / 资源枢纽」，不走 `api.php`。
6. **验证与排障**：对照排障表；接口结果有缓存，改了数据接口不变先清缓存/改 `cache_flag` 验证。

## 关键约定

- **开放接口总闸**：`api.publicapi.status != 1` 直接返回纯文本 `closed`（不是 JSON）。
- **JWT**：总开关 `app.api_jwt_enabled`（默认 `'0'`），且 `app.api_jwt_secret` 长度 ≥32 才启用；签发 `POST /api.php/auth/jwt`，HS256，TTL 默认 7200 秒。
- **限流**：`PublicApi::apiRateLimit()` 按用户 + IP 两个桶计数，命中返回 `code 1020`；Redis 可用时用 `INCR`，否则退回缓存计数器。
- **详情字段裁剪**：原始 `vod_play_url`、`vod_play_server`、`vod_play_note` 在详情里会被 `unset`，播放/下载地址走 `get_play_info` / `get_down_info`。
- **图片地址**：统一走 `mac_url_img()`，命中防盗链 key 时改写成 `/img.php?url=`；`img.php` 是独立脚本，只吃 `$_GET['url']` 且必须 `http(s)://` 开头。
- **接口结果也有缓存**：受 `app.cache_core` 与 `app.cache_time` 控制，键带 `cache_flag`。

## 排障速查

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 返回纯文本 `closed` | `api.publicapi.status != 1` | 后台「对接与账号/API」打开开放接口 |
| 返回 `api/auth_err` | `charge=1` 且客户端 IP 不在白名单 | 补白名单；核对 `trusted_proxies` |
| 本机测试通、线上 403 | `127.0.0.1` 恒放行造成假象 | 用外网 IP 复测 |
| `receive/*` 一直失败 | `interface.status=0`，或 `pass` 长度 <16 | 开启并设 ≥16 位口令 |
| 采集 `code 9001` | `cjflag != md5(cjurl)` | 用 `cjurl` 的 md5 作 `cjflag` |
| 正文 `<script>` 变成 `*` | `mac_filter_tags()` 强制净化 | 预期行为，供数侧不可关闭 |
| 详情拿不到 `vod_play_url` | 字段被 `unset` | 改用 `/api.php/vod/get_play_info` |
| 数据改了接口不变 | 接口结果缓存 | 清缓存 / 改 `cache_flag` / 临时 `cache_core=0` |
| `/api.php/provide/comment` 空白 | 方法体为空实现 | 无该数据源，别接 |
| `Authorization: Bearer` 不认 | `api_jwt_enabled='0'` 或 `api_jwt_secret` 长度 <32 | 开开关并设 ≥32 位密钥 |

更多细节见 `说明文档/06-接口与采集手册.md`；采集通道被反爬软封的处置口径见运维侧经验。
