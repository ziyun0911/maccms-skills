# 模板标签速查

本文提炼自 `说明文档/05-模板标签手册.md`。标签类 `app/common/taglib/Maccms.php`，预加载注册；想再加标签库要追加进 `config/view.php` 的 `taglib_pre_load`。

## 1. 语法骨架

```
{maccms:vod num="12" type="1" start="6" order="desc" by="hits_month" paging="yes" pageurl="vod/type"}
    <li>{$vo.vod_name} / {$vo.type.name} / {$key}</li>
{/maccms:vod}
```

### 1.1 三条底层规则

1. **`attr` 声明运行时零作用**：框架只收集标签上实际写出的属性，且只对 `must` 键做必填校验——本标签库一个 `must` 都没声明。属性写错、多写、漏写都不报错；唯一有效判定是「模型 `listCacheData()` 里读不读这个键」。
2. **`id=` 不是记录 ID**：标签库内复用为 volist 循环变量名（默认 `vo`）；按 ID 取数用 `ids=`。模型层从不读 `$lp['id']`。
3. **返回契约固定**：列表类标签模型返回 `['code','msg','page','pagecount','limit','total','list','pageurl','half']`。模板可见 `$__LIST__`（整个数组，循环入口 `$__LIST__['list']`）、`$__PAGING__`（仅 `paging="yes"` 生成）、`id=`/`key=` 指定的循环变量与下标名。
4. **非分页标签 `total` 恒为 0**：模型仅在 `paging="yes"` 时置 count；`paging="no"`（默认）不统计。判空用标签层暴露的 `$__TAG_COUNT__`（当前 `actor`/`art` 标签生成），`lt 1` 即空。volist 编译会把 `$__LIST__` 覆盖成 `list` 数组，循环体内读不到外层 `total`；`empty=` 属性只做纯字符串输出，不解析子标签。

`$__PAGING__` 可用键：`page_url / page_sp / page_total / page_current / page_prev / page_num_min …`（公共片段 `public/paging.html`）。

### 1.2 通用默认值（所有内容列表标签）

| 属性 | 默认 | 备注 |
| --- | --- | --- |
| `num` | `20` | — |
| `start` | `0` | 1-based 偏移，内部 `--` 换算 offset |
| `paging` | `no` | 只认 `yes`/`no`，其它值回落 `no` |
| `order` | `desc` | 只认 `asc`/`desc` |
| `by` | `time` | 非法值回落 `time` |
| `half` | `5` | 分页中段页码数 |
| `cachetime` | 空→取 `app.cache_time` | 见 §6 |

## 2. 20 个标签一览

| 标签 | 数据源 | 分页 | 生效属性（模型实读，节选） |
| --- | --- | --- | --- |
| `vod` | `mac_vod` | ✅ | `order by start num ids not rel paging pageurl type typenot class tag area lang year level letter half rel version state tv weekday timeadd timehits time hitsmonth hitsweek hitsday hits isend plot wd name actor director cachetime` |
| `art` | `mac_art` | ✅ | `order by start num ids not rel paging pageurl type typenot class tag level letter timeadd timehits time hits* wd name cachetime` |
| `manga` | `mac_manga` | ✅ | `order by start num ids not rel paging pageurl type typenot class tag level letter timeadd timehits time hits* wd name cachetime` |
| `topic` | `mac_topic` | ✅ | 同构但**无 `type/area/lang/year`**，多 `class tag level letter` |
| `actor` | `mac_actor` | ✅ | `order by start num ids not paging pageurl area sex name level letter type typenot starsign blood half timeadd timehits time wd cachetime` |
| `role` | `mac_role` | ✅ | `… rid actor name level letter half …` |
| `website` | `mac_website` | ✅ | `… area lang name level letter type typenot half … class tag refer referday referweek refermonth wd` |
| `type` | `mac_type` | ❌ | `order by start num ids names parent flag mid format not cachetime` |
| `link` | `mac_link` | ❌ | `order by type(=font\|pic) start num not cachetime`；无 `paging/pageurl/half` |
| `comment` | `mac_comment` | ✅ | `order by start num paging pageurl rid pid mid uid half` + 变量回填（§5.1） |
| `gbook` | `mac_gbook` | ✅ | `order by start num paging pageurl rid uid half` |
| `area` `lang` `class` `year` `version` `state` `letter` | 配置串，非数据库 | ❌ | **只认 `order start num tid`**（白名单在 `Extend.php`）；写 `by`/`cachetime` 无效 |
| `foreach` | 无（语法糖） | — | `name`（无默认、必填）`id`(=`vo`) `key`(=`key`) + 透传 `offset/length/mod/empty` |
| `for` | 无 | — | `start`(1) `end`(5) `comparison`(`elt`) `step`(1) `name`(`i`)，委托原生 `{for}` |

### 2.1 七个扩展字典标签

`area/lang/class/year/version/state` 读 `app/extra/maccms.php` 的 `app.vod_extend_*` 配置串（逗号分隔），`letter` 硬编码 `A..Z,0-9`。共性：

- 后台「网站参数」改这些扩展分类**即时生效**（无缓存）。
- `order` 只区分 `desc`（触发 `array_reverse`），其它值等同正序。
- 返回行键是 `area_name / lang_name / class_name / year_name / version_name / state_name / letter_name`。
- `tid` 是唯一额外键：`tid>0` 时改用该分类的 `type_extend.*` 字段作为字典来源。
- `start>1` 才做偏移（与 `vod` 的 `start>0` 判定不一致——`start="1"` 在两类标签上行为不同）。
- 固定 `page=1`，不支持分页。

### 2.2 `type` 标签四个特殊语义

| 属性 | 说明 |
| --- | --- |
| `ids` | 除数字/逗号列表外，还支持关键字 `parent` / `child` / `current` |
| `format` | 白名单 `def` / `tree`，`tree` 时建树 |
| `mid` | 只允许 1/2/8/11/12（vod/art/actor/website/manga 内容模型 id） |
| `by` | 只有 `id` / `sort` 两个合法值 |

**强制条件**：`type` 只取 `type_status=1`，`vod` 只取 `vod_status=1`；没有开关能让标签取到未审核数据。

## 3. `$maccms` 全局变量

唯一赋值点 `app/common/controller/All.php`。

| 组 | 键（节选） |
| --- | --- |
| 站点（`site` 整体透传） | `site_name`（经 `mac_tpl_text()` 多语言）、`site_url site_wapurl site_logo site_waplogo site_banner site_keywords site_description site_icp site_qq site_email site_tj site_status site_close_tip site_polyfill mob_status template_dir html_dir ads_dir install_dir` … |
| 路径 | `path`=`MAC_PATH`、`path_tpl`=`$GLOBALS['MAC_PATH_TEMPLATE']`、`path_ads` |
| 运行时 | `date`、`http_type`、`http_url`、`seo`、`controller_action`、`mid`、`aid`、`user_status` |
| 扩展字典 | `search_hot`、`art_extend_class`、`vod_extend_class/state/version/area/lang/weekday`、`actor_extend_area` |

同批注入的兄弟变量：`tplconfig`（= `$GLOBALS['mctheme']` 主题配置）、`mac_vod_playlink`。

⚠️ 不存在 `$maccms.manga_extend_class`（赋值止于 `actor_extend_area`，全仓零命中）。⚠️ `__TPL__` / `__STATIC__` 常量替换不存在。模板拼路径写 `{$maccms.path}`。

## 4. 隐式行为清单（容易被当成 bug）

1. **`comment` 可被模板变量回填**：`$comment_mid` / `$comment_rid` 覆盖标签上写的 `mid` / `rid`。
2. **`by="rnd"` 有两个效果**：走窗口随机（窗口大小 `vod_rnd_window_size`），并且完全不读写列表缓存。
3. **权限过滤会改 WHERE**：`app.popedom_filter=1` 时按当前用户组剔除不可见分类；同一个标签在不同用户组下结果不同。
4. **搜索后端改变取数路径**：`VodSearch` 或 Meilisearch 启用时，`wd/name/tag/class/actor/director` 走外部检索，缓存键随之变化。走 `VodSearch` 时预存列表长度超过 1000 就不生效、退回 `LIKE` 真查，同句查询明显变慢。
5. **`manga` 声明与实现不符**：声明的 `area,lang,year,version,state,tv,weekday,isend` 在 `Manga.php` 键提取段一个都不读，写这些属性对漫画标签无效。
6. **`foreach` 漏写 `name` 会渲染异常**（没有默认值）。
7. **剧情没有标签**：`{maccms:plot}` 不存在；`plot/` 模板全部用 `{maccms:vod plot="1"}` 出数据，另有 `Plot` 控制器承载页面。
8. **列表标签不做译文覆盖**。

## 5. 常用片段写法

```html
{include file="public/head"}
{include file="public/paging"}
{include file="ads/ads_icon1" ads_icon1_marquee="0"}
{include file="widget/vod_box" /}
```

- `file` 路径相对 `template/default/html/`；`ads/...` 对应 `template/default/ads/`。
- 支持向片段传参，片段内直接当变量用。
- 内容链接用 `{:mac_url(...)}` 族；ajax/用户态端点用 TP 原生 `{:url(...)}`。
- 分类级模板覆写：`{include}` 前用 `mac_tpl_fetch($model,$tpl,$default)` 按后台分类设置选模板。
- 前台短语多语言：`{:mac_front_string('key','中文兜底')}`、`{:mac_tpl_text('中文')}`。

## 6. 标签缓存（三层，都会造成「改了数据页面不变」）

| 层 | 键 | TTL | 说明 |
| --- | --- | --- | --- |
| 列表标签 | `cache_flag _ md5('{命名空间}_listcache_' + 查询条件 + order + page + num + start + pageurl)` | `cachetime=`，留空取 `app.cache_time` | 命名空间按标签；`type` 的键含语言。**键里没有数据版本 → 写数据不会失效** |
| 分类字典 | `cache_flag_type_list` / `_type_tree`（+ 每语言变体） | 由 TTL 配置 | 未命中自动回源重建；直接改库不会刷新，必须清 |
| 整页 HTML | 含 `cache_flag` + 内容语言 + 模板 + 参数 | `app.cache_time_page` | 仅 `app.cache_page=1` 时生效 |

- 总开关 `app.cache_core`（`'0'` = 不读不写，直查库）。
- 单个标签想立刻见效：写 `cachetime="0"`（走 `app.cache_time` 回落，实测仍会缓存）或关 `cache_core`；**唯一确定的一次性失效是改 `cache_flag`**。
- 七个扩展字典标签**没有缓存**（全程无 `Cache::` 调用）。
- 改 `.html` 不生效属于另一套：模板编译缓存 `runtime/temp/`，清它即可。
- 后台「清除缓存」清全部；口径见 `maccms-ops-security` 技能。

## 7. 属性怎么查才算准

想知道某属性到底生效不生效，唯一可靠办法：去对应模型的键提取段看它读不读。

| 标签 | 键提取位置 |
| --- | --- |
| vod / art / manga | `app/common/model/{Vod,Art,Manga}.php` 的 `listCacheData()` 开头 |
| actor / role / website / topic | 同名模型 `listCacheData()` |
| type / link / comment / gbook | 同名模型 |
| area/lang/class/year/version/state/letter | `app/common/model/Extend.php`（白名单 `:22-36`） |

后台还有「标签向导」页面（`admin.php/template/wizard`）可边写边查语法。
