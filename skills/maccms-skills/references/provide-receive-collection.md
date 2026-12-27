# 供数出口、站外入库与主动采集

本文提炼自 `说明文档/06-接口与采集手册.md` §5–§6。

## 1. 把数据供出去：聚合/采集出口

`GET /api.php/provide/vod/?参数`（`art/actor/role/manga/website` 同构）。

| 参数 | 含义 |
| --- | --- |
| `ac` | `list`（默认，精简字段 + `class[]`）/ `videolist` / `detail`（后两者切到 `field='*'` 并输出完整播放组） |
| `t` | 分类 ID |
| `ids` | 逗号分隔 ID；`detail` 下传单个 ID 会计数 |
| `pg` | 页码，默认 1 |
| `pagesize` | 每页条数，**上限 100** |
| `wd` | 名称模糊匹配 |
| `h` | 只取最近 N 小时更新 |
| `year` | `YYYY` 或 `YYYY-YYYY` |
| `isend` | 是否完结 |
| `from` | 播放来源过滤 |
| `sort_direction` | `asc` / `desc`（仅 vod） |
| `at` | `xml` 走 RSS，否则 JSON |

另外两个**配置侧过滤串**会直接拼进 WHERE：`api.{类型}.datafilter` / `typefilter`。供数时想隐藏某些分类/某些源，用这两个键，不要改代码。

## 2. 把数据收进来：站外入库（别人推给你）

`/api.php/receive/{类型}`，口令走**参数 `pass`**（query 或 form，`input('','','trim,urldecode')`）。前置：`interface.status=1` 且 `pass` 匹配且长度 ≥16。

| 动作 | 必填 |
| --- | --- |
| `receive/vod` | `vod_name` + (`type_id` 或 `type_name`) |
| `receive/art` | `art_name` + 类型 |
| `receive/actor` | `actor_name` + `actor_sex` + 类型 |
| `receive/role` | `role_name` + `role_actor` + (`vod_name` 或 `douban_id`) |
| `receive/website` | `website_name` + 类型 |
| `receive/manga` | `manga_name` + 类型 |
| `receive/comment` | `comment_name` + `comment_content` + `comment_mid` + (`rel_name` 或 `douban_id`) |

传 `type_name` 时用 `interface.{vodtype|arttype|actortype|websitetype|mangatype}` 做**分类名 → 分类 ID** 映射。入库实际由模型 `Collect::{类型}_data()` 完成，返回 `json_encode(..., JSON_UNESCAPED_UNICODE)`。

> 免登录 + 纯口令，`interface.pass` 一旦泄露就是任意写库。用完就关（`interface.status=0`，出厂即 `0`），并定期换。

### 三道门禁（3001/3002/3003）与字段错误码

入库校验按代码顺序：开关与口令 → 必填字段 → 分类映射/关联。门禁码与字段错误码以 `app/api/controller/Receive.php` 与模型 `Collect.php` 为准；旧文档里的码表不要照抄，对接前先核代码。

## 3. 主动采集（你去抓资源站）

不走 `api.php`，在后台：**采集 → 自定义接口**（`admin.php/collect/*`）、**自定义规则**（`admin.php/cj/*`）、**资源枢纽**（`admin.php/resource_hub/*`）。

### 3.1 `cjflag` 约定（code 9001）

接口 `cjflag` **必须等于 `md5(cjurl)`**（`app/common/model/Collect.php`），否则返回 `code 9001`。随包样例任务里的 `cjflag=tv6_com` 是无效值，想跑就把 `cjurl` 换成真实资源站、`cjflag` 换成它的 md5。

### 3.2 采集执行要点

- `collect` 按 `mid` 1/2/8/9/11/12 分派 vod/art/actor/role/website/manga；关键参数 `cjurl`、`cjflag(=md5(cjurl))`、`ac`（`list/cjday/cjall/cjsel`）、`page`、`h` 或 `rday`。
- **API 入口下会单进程递归抓完全部翻页**，完成后**清空全站缓存**。
- `cj`（自定义规则）：URL 列表阶段只取第 1 页，内容阶段取 `page($total_page-1, 20)`（倒数第二页 20 条）。
- 定时采集见运维与安全自检方向的 `collect` / `cj` 任务；采集通道被站点反爬软封、连续零命中时，按运维口径挂起对应通道（`--skip=<源>`），不删解析代码。

### 3.3 资源站节点

资源站节点表 `mac_cj_node`（`app/admin/controller/Cj.php`）。「采集 → 资源站中心」是资源站/采集源管理页，和插件云市场无关，别混淆。

## 4. 对接自检清单

- [ ] 读取类：确认 `api.publicapi.status=1`；需要会员态的动作核对 Cookie/JWT 开关。
- [ ] 供数：核对 `ac` / `ids` / `pg` / `pagesize`（≤100）/ `at`；隐藏分类走 `datafilter` / `typefilter`。
- [ ] 入库：`interface.status=1`、`pass` ≥16 位；必填字段与分类映射齐；对接完关闭开关。
- [ ] 采集：`cjflag = md5(cjurl)`；资源站可达性与反爬情况；采集排低谷（完成后清全站缓存）。
- [ ] 排障先看缓存：接口结果带 `cache_flag`，改数据不变时清缓存或临时 `cache_core=0` 验证。
