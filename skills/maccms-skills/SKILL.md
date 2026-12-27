---
name: maccms-skills
description: >
    maccms12（ThinkPHP 8 / PHP ≥ 8.0.2）影视内容管理系统开发与运维技能合集，覆盖站点插件与扩展驱动、
    前台模板与标签、开放接口/供数/采集、站点配置与后台运营、定时任务/缓存/日志/安全自检五个方向。
    当用户要求新建或排查插件、钩子、服务商驱动、模板标签、URL 与静态化、接口对接、供数入库、
    采集规则、站点配置键、后台菜单、播放地址格式、多语言、计划任务、缓存、日志监控或上线安全自检时使用。
---

# MacCMS（maccms12）开发与运维技能合集

本合集覆盖 maccms12 仓库的插件、模板、接口、配置、运维安全五个方向。文中路径均相对站点根目录（docroot）；所有行为约定以当前代码树与仓库 `说明文档/` 手册为准，写不出依据的句子不要写。

环境基线：PHP ≥ 8.0.2（本机验证 8.3.8），ThinkPHP 8.1.4；MySQL 5.7 / 8.0+，表前缀 `mac_`，编码 `utf8mb4`。

## 方向索引

| 方向 | 适用场景 | 参考文档 |
| --- | --- | --- |
| §1 插件与扩展驱动 | 完整功能插件、服务商驱动、播放器/服务器/下载器注册表 | `references/addon-structure.md`、`references/addon-hooks-routing.md`、`references/extend-drivers.md` |
| §2 前台模板与标签 | 模板目录、楼层片段、`{maccms:xxx}` 标签、URL 生成、静态化 | `references/template-structure.md`、`references/tag-reference.md`、`references/url-and-static.md` |
| §3 接口对接、供数与采集 | 第三方对接、provide/RSS 供数、receive 入库、资源站采集 | `references/api-auth-and-format.md`、`references/provide-receive-collection.md` |
| §4 站点配置与后台运营 | 配置键定位与生效层级、后台菜单、内容共性、播放地址、多语言 | `references/config-layers.md`、`references/admin-operations.md` |
| §5 定时任务、缓存、日志与安全自检 | 计划任务、三层缓存、日志监控、上线前安全核对 | `references/timming-and-crontab.md`、`references/cache-and-log.md`、`references/security-checklist.md` |

## 通用行为准则

1. **结论要能核对**：涉及行为约定先查对应 `references/` 与 `说明文档/` 手册；不照抄 v10 / 旧文档写法。
2. **密钥值不写进交付文档或代码**：只写配置键名与去哪填（`interface.pass`、`api_jwt_secret`、`monitor.cron_token` 同理）。
3. **不臆造控制器、标签、变量和开关**：先看模型/控制器/代码实际读不读，写错多写漏写往往不报错。
4. **改动前先分清归属方向**：跨方向问题（如采集归接口、缓存归运维、模板覆写归模板）按 §1–§5 定位，不要混改。

## §1 插件与扩展驱动开发

maccms12 的插件系统是仓库**自实现**的（`app/common/addon/`），不依赖 v10 时代的 `karsonzhang/fastadmin-addons`；`think\Addons`、`think\addons\Route`、`Hook::listen()` 一类 v10 写法都不要照抄。

参考文档：
- [references/addon-structure.md](references/addon-structure.md)：包结构、命名约束、`info.ini`、生命周期、`install.sql`、配置读写（写代码前必读）
- [references/addon-hooks-routing.md](references/addon-hooks-routing.md)：6 个钩子插槽、参数与异常语义、插件路由、控制器鉴权、本地包安全闸门
- [references/extend-drivers.md](references/extend-drivers.md)：七类驱动契约、新增步骤、播放器/服务器/下载器注册表

### 行为准则

1. **不照抄 v10 插件写法**：本仓库没有 `fastadmin-addons`、没有 `bootstrap.js` 合并机制、没有 `get_addon_config()` 等旧函数；一律以 `app/common/addon/` 现有实现为准。
2. **代码位置不能错**：插件代码在仓库根 `addons/<name>/`；`app/data/addon/` 只放开发者文档，解压到那里后台列表看不见。
3. **敏感动作必须自带鉴权**：插件页面路由不经过后台登录态与 `auth.php` 权限校验；后台型控制器要在 `_initialize()` 里自己判登录、自己校验 CSRF。
4. **包里不带运行期数据**：`config.values.php`、安装后生成的静态资源副本、语言包加载产物都不打进发布包。
5. **不写注释进配置/代码产物**：`info.ini`、`config.values.php` 这类整文件回写的文件不能写注释；仓库自有代码已剥离注释，知识点写进文档。

### 工作流程

1. **分清扩展形态**：先判断需求属于哪一种（依据 `references/extend-drivers.md` §1）——
   - 一块完整功能（页面、接口、登录/社交增强）→ **插件** `addons/<name>/`；
   - 换一家服务商（OSS/七牛上传、短信、收银台、推送、UrlSend）→ **驱动** `app/common/extend/<flag>/`；
   - 加解析播放器 / 资源线路 / 下载方式 → **注册表** `app/extra/vodplayer.php` 等；
   - 接资源站 → **采集规则**（数据库，归 §3 接口对接与采集方向）。
   没有第五种形态：模板主题不是插件，在 `template/` 下。
2. **收集需求**：插件/驱动名（小写字母数字下划线）、要挂的钩子、是否需要后台页面、是否建表、是否需要配置项。
3. **搭骨架**：按 `references/addon-structure.md` §2 建目录与主类；`info.ini` 的 `name` 对齐目录名。
4. **实现生命周期与钩子**：`install()` / `uninstall()` / `enable()` / `disable()`；钩子方法只实现现有插槽（`references/addon-hooks-routing.md` §2）。需要新插槽必须先把 `addon_hook()` 合进主库并登记，不能假设未合入的钩子存在。
5. **实现控制器与视图**：后台型控制器先过鉴权；静态资源、语言包由插件自己在 `appInit()` / `install()` / `enable()` 里部署加载，`uninstall()` 里清理。
6. **本地验证**：装（zip 或手工放目录）→ 启用 → 触发钩子/访问页面 → 停用 → 卸载 → 查表与静态资源是否清干净；再换自定义表前缀跑一遍 SQL。
7. **交付**：给出目录清单、安装/启用步骤、依赖的扩展（如 zip）与安全自检项。

### 插件骨架

```php
<?php
namespace addons\demo;

use app\common\addon\Addon;

class Demo extends Addon
{
    public function install(): bool
    {
        return true;
    }

    public function uninstall(): bool
    {
        // 核心只删目录：建的表、写进 upload/ 与 static/ 的东西要自己在这里清
        return true;
    }

    // 钩子方法名 = 钩子名 snake_case 转驼峰；参数要改内容时必须按引用接收
    public function appInit()
    {
    }
}
```

### 关键约定

- **命名**：目录名 / 插件名匹配 `^[a-z][a-z0-9_]{0,31}$`；带中划线、大写字母、纯数字开头的目录会被彻底无视，后台不出现也不报错。主类文件名用 `ucfirst(name).php`（如 `Demo.php`）。
- **启用才生效**：装完强制 `state=0`，必须手动启用；只有 `state=1` 的插件参与钩子调度与插件 URL 访问。
- **钩子返回值被丢弃**：调度器最后返回传进来的原始 `$params`；想改字符串/数组内容，参数必须写 `&` 引用；对象（如 `Request`）属性改动直接可见。
- **异常被吞**：钩子抛任何 `Throwable` 都会被 `catch` 后记 `Log::error('[addon] hook … failed: …')`，页面照常返回；排错第一现场是 `runtime/log/`。
- **配置读取**：主类内 `$this->getConfig('字段名', '默认')`；读的是请求内缓存，改完文件要下一个请求才生效。
- **SQL**：`install.sql` 用 `__PREFIX__` 占位；不写注释行、不写存储过程/触发器；DDL 全部 `IF NOT EXISTS`。`install()` 里不要再跑一遍 `install.sql`（核心紧接着自动导入）。
- **卸载不删表不删数据**：`install.sql` 建的表、`upload/` 的文件全部保留；DROP 语句与资源清理必须写在 `uninstall()` 里。

### 排障速查

| 现象 | 先查 |
| --- | --- |
| 后台列表里没有已解压的插件 | 目录名正则；缺 `info.ini`；`info.ini` 的 `name` 是否对齐目录名 |
| 装完插件不生效 | `info.ini` 的 `state` 是否为 `1`；启停一次重写它 |
| 插件页 404 | ① state；② 目录名正则；③ 控制器文件名首字母是否等于 `ucfirst(路由段)`；④ `_initialize()` 是否抛错 |
| 钩子没跑 | `app/extra/addons.php` 的 `hooks` 有没有该键；方法名驼峰是否对得上；`runtime/log/` 有没有 `[addon] hook … failed` |
| 钩子跑了但改动丢失 | 插件方法参数没写 `&` |
| 配置页保存报「schema/类型错误」 | `config.php` 的 `type` 是否在 13 个允许值内、`name` 是否合法 |
| 新驱动在配置页下拉里不出现 | 类名 ≠ 文件名、命名空间写错，或视图模板名不匹配 |
| 本地上传报「未启用 zip」 | `php -m` 有没有 `zip`；缺扩展时装也装不上、卸也卸不掉（备份是卸载前置条件） |

更多排障项见 `说明文档/10-插件与扩展手册.md` §13；安全边界见 §5 运维与安全自检方向。

## §2 前台模板与标签开发

模板引擎是 think-template，定界符 `{` `}`；标签库 `Maccms` 通过 `taglib_pre_load` 预加载，模板里必须带 `maccms:` 前缀；`{volist}` `{if}` `{foreach}` `{include}` `{php}` 等原生语法无需前缀。

参考文档：
- [references/template-structure.md](references/template-structure.md)：目录结构、五个路径常量、PC/手机选择链、控制器→模板三级映射、缺页兜底
- [references/tag-reference.md](references/tag-reference.md)：20 个标签、属性生效判定、`$maccms` 全局变量、标签缓存与隐式行为
- [references/url-and-static.md](references/url-and-static.md)：`mac_url()` 出口、路由与伪静态、`Make` 静态生成与增量模式

### 行为准则

1. **属性是否生效只看模型读不读**：标签 `attr` 声明在运行时零作用，写错、多写、漏写都不报错；唯一可靠判定是对应模型 `listCacheData()` 里有没有读这个键。
2. **不臆造标签和变量**：`{maccms:plot}` 不存在；`$maccms.manga_extend_class` 不存在；`__TPL__` / `__STATIC__` 常量替换不存在。拼路径用 `{$maccms.path}` / `{$maccms.path_tpl}`。
3. **改完先想缓存**：模板改动不生效分两套——编译缓存 `runtime/temp/`（改 `.html`）与业务列表/整页缓存（见 `references/tag-reference.md` §6）；定位错了清缓存也没用。
4. **模板里不留注释**：本仓库自有模板已剥离 HTML 注释；新增说明写进 `说明文档/`，别写进 `.html`。`{php}` 块里不要用裸 `$` 变量（编译会吞裸变量产出非法 PHP）。
5. **后台模板编辑器只当查看器**：其保存黑名单会把 `{$`、`{:`、`file` 等正常模板字符替换成 `*` 并拒绝保存；上线改模板走文件/FTP/Git。

### 工作流程

1. **认准出数路径**：首页楼层可能走三条互不相通的路径——模板 SSR 标签、悬停 ajax 接口、懒加载楼层配置；先定位楼层属于哪条，再改对应位置（`references/template-structure.md` §5）。
2. **收集需求**：页面类型（首页/分类列表/详情/播放/下载/演员…）、模板目录、PC 与移动端是否分开、需要的标签与排序。
3. **定位模板文件**：按「控制器名=子目录，方法名=文件名」找到默认模板；分类级覆写字段（`type_tpl` / `type_tpl_list` / `type_tpl_detail` / `type_tpl_play` / `type_tpl_down`）优先。
4. **写标签与片段**：按 `references/tag-reference.md` 选标签、填属性；片段用 `{include file="..."}`，可传参。
5. **写链接**：内容链接一律走 `{:mac_url(...)}` 族；ajax/用户态端点用 TP 原生 `{:url(...)}`。
6. **验证**：浏览器核对渲染、取数、分页、空态；改静态资源带 `mac_tpl_asset_ver()` 版本参数；必要时清 `runtime/temp/` 与业务缓存。
7. **交付**：模板目录清单、依赖的分类覆写字段、静态化/伪静态配套项。

### 最小片段

```html
{include file="public/head"}

{maccms:vod num="12" type="1" order="desc" by="score" paging="yes" pageurl="vod/type"}
    <li>
        <a href="{:mac_url_vod_detail($vo)}">{$vo.vod_name}</a>
        <span>{$vo.type.type_name}</span>
    </li>
{/maccms:vod}

{include file="public/paging"}
```

### 关键约定

- **`id=` 不是记录 ID**：标签库内复用为 volist 循环变量名（默认 `vo`）；按 ID 取数用 `ids=`。
- **返回契约固定**：列表标签模型返回 `['code','msg','page','pagecount','limit','total','list','pageurl','half']`；模板可见 `$__LIST__`（循环入口 `$__LIST__['list']`）、`$__PAGING__`（仅 `paging="yes"`）、循环变量与下标名。
- **非分页标签 `total` 恒为 0**：不能用它判断分类有无数据；判空用 `$__TAG_COUNT__`（部分标签生成）`lt 1`。
- **通用默认值**：`num=20`、`start=0`（1-based 偏移）、`paging=no`、`order=desc`、`by=time`、`half=5`、`cachetime` 留空取 `app.cache_time`。
- **强制条件**：`type` 只取 `type_status=1`，`vod` 只取 `vod_status=1`；没有开关能让标签取到未审核数据。
- **搜索后端会改取数路径**：启用 `VodSearch` / Meilisearch 时，`wd/name/tag/class/actor/director` 走外部检索，缓存键随之变化。

### 排障速查

| 现象 | 根因与处置 |
| --- | --- |
| 改了模板没生效 | 清 `runtime/temp/` 编译产物；批量替换/切换模板目录后必清 |
| 标签不出数 | 去模型 `listCacheData()` 核对属性键；`by` 值是否在白名单内（非法回落 `time`） |
| 列表有数据但 `total=0` | 非分页标签不统计 count，判空改用 `$__TAG_COUNT__` |
| 打开链接 404，`?s=` 能打开 | 伪静态规则没装/没生效；或 `rewrite.status=1` 但服务器规则缺 `index.php?s=` 兼容 |
| URL 里还带 `index.php/` | `rewrite.status` 仍是 `0`，不是路由问题 |
| 生成静态提示「浏览模式不是静态」 | 对应 `view.*` 没设成 2/3（`references/url-and-static.md` §4） |
| 第三方模板某些页 500/空白 | 缺页且 default 兜底也没命中；补 `public/404.html` 或补该页模板 |
| 移动端渲染成 PC 模板 | `site.mob_status=0`，或 wap 三键与 PC 三键同值 |
| 图片路径出现 `//` 或漏斜杠 | `site.install_dir`（=`MAC_PATH`）与 `static`/`upload` 拼接问题；子目录部署要把 `install_dir` 设成 `/子目录/` |

更多排障项见 `说明文档/04-前台模板与静态化手册.md` §11、`05-模板标签手册.md` §8。

## §3 接口对接、供数与采集

接口入口 `api.php`，绑定 `BIND_MODULE='api'`；没有路由表，走 ThinkPHP 默认「控制器/方法」解析。形态：`/api.php/{控制器}/{动作}[.html|.xml]?参数`，控制器名大小写不敏感，动作下划线保留。找不到控制器落到空控制器 `MyError`。全站没有 JSONP / callback 参数，也不做签名校验。

参考文档：
- [references/api-auth-and-format.md](references/api-auth-and-format.md)：五种鉴权、JWT、限流白名单、读取类/聚合出口返回格式与强制净化
- [references/provide-receive-collection.md](references/provide-receive-collection.md)：provide 参数清单、receive 必填字段与门禁、`cjflag` 约定与采集入口

### 行为准则

1. **逐参数以代码和后台「API 文档」页为准**：接口字段不照抄旧文档；先看控制器动作的 `field` 白名单，再谈映射。
2. **本机通不等于线上通**：`127.0.0.1` 永远在开放接口白名单里，别拿本机自测当线上放行证据；多层代理后要配 `trusted_proxies`，否则白名单判的是代理 IP。
3. **供数侧净化不可关闭**：所有出网响应过 `mac_filter_tags()`，`{:`、`<script`、`<iframe` 等会被替换成 `*`；正文里真有这些片段会被打掉，属预期行为。
4. **不臆造控制器**：不存在 `/api.php/novel/*`、`/api.php/sycms/*`，也没有 `api/controller/Collect.php`（采集逻辑在模型 `app/common/model/Collect.php` 和后台控制器）。

### 工作流程

1. **判明方向**：是读取本站数据给第三方（P/L 类接口）、把本站数据供出去（provide）、接收外部推数据入库（receive），还是主动去抓资源站（后台采集）。
2. **核对鉴权**：按 `references/api-auth-and-format.md` §1 对号入座（P / L / I / A / ADM）；需要会员态或 JWT 先确认开关与密钥长度。
3. **核对返回结构**：读取类 `{code,msg,info}`；聚合出口 `code/list/page/pagecount/limit/total/class[]`；`info` 分页用 `offset/limit/total/rows`。
4. **供数/入库对接**：按 `references/provide-receive-collection.md` 填参数、核必填字段与门禁；入库口令长度 ≥16。
5. **采集配置**：资源站接口 `cjflag` 必须等于 `md5(cjurl)`；主动采集在后台「自定义接口 / 自定义规则 / 资源枢纽」，不走 `api.php`。
6. **验证与排障**：对照排障表；接口结果有缓存，改了数据接口不变先清缓存/改 `cache_flag` 验证。

### 关键约定

- **开放接口总闸**：`api.publicapi.status != 1` 直接返回纯文本 `closed`（不是 JSON）。
- **JWT**：总开关 `app.api_jwt_enabled`（默认 `'0'`），且 `app.api_jwt_secret` 长度 ≥32 才启用；签发 `POST /api.php/auth/jwt`，HS256，TTL 默认 7200 秒。
- **限流**：`PublicApi::apiRateLimit()` 按用户 + IP 两个桶计数，命中返回 `code 1020`；Redis 可用时用 `INCR`，否则退回缓存计数器。
- **详情字段裁剪**：原始 `vod_play_url`、`vod_play_server`、`vod_play_note` 在详情里会被 `unset`，播放/下载地址走 `get_play_info` / `get_down_info`。
- **图片地址**：统一走 `mac_url_img()`，命中防盗链 key 时改写成 `/img.php?url=`；`img.php` 是独立脚本，只吃 `$_GET['url']` 且必须 `http(s)://` 开头。
- **接口结果也有缓存**：受 `app.cache_core` 与 `app.cache_time` 控制，键带 `cache_flag`。

### 排障速查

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

更多细节见 `说明文档/06-接口与采集手册.md`；采集通道被反爬软封的处置口径见 §5 运维与安全自检方向。

## §4 站点配置与后台运营

站点配置分三层：框架层（`config/`，无后台入口）、站点层（`app/extra/`，后台页面回写）、数据层（数据库表，后台 CRUD）。改配置前先判断要动哪一层。

参考文档：
- [references/config-layers.md](references/config-layers.md)：三层结构、`app/extra/` 加载与回写机制、幂等补写、分区速查与生效口径
- [references/admin-operations.md](references/admin-operations.md)：后台菜单地图、内容共性、播放地址三段格式、破坏性动作清单、四层多语言机制

### 行为准则

1. **先定位键再谈改法**：站点层配置项「键 → 作用 → 后台入口 → 生效方式」以 `说明文档/02-站点配置参考.md` 为准；不要凭旧文档猜键名，缺键在线上是静默取 `null`，不报错也不留日志。
2. **不往回写文件里写注释**：`maccms.php` / `timming.php` / `vodplayer.php` 等整文件 `var_export` 回写，手写注释会在下次保存时被静默抹掉；说明写进外部文档。
3. **改了不生效先分层排查**：站点层手改文件下一个请求即生效（无配置缓存）；不生效多半是业务缓存/编译缓存（见 §5 运维与安全自检方向），或改到了不被读取的死键。
4. **权限与 `show` 分开**：`auth.php` 里 `show=0` 只决定左菜单是否出现，不决定权限；菜单里没有 ≠ 动作不可调用。
5. **破坏性动作先备份**：数据库还原/替换、批量播放器重写、站群保存、删账号等动作见 `references/admin-operations.md` §3，动之前先做库外/文件外备份。

### 工作流程

1. **判层**：框架开关（调试、时区、数据库连接、会话、日志、视图引擎）→ 手改 `config/`；站点参数/播放器/采集/定时/黑名单/域名 → `app/extra/`；分类、播放器条目、会员分组、广告位 → 数据库后台 CRUD。
2. **找入口**：按配置分区对照后台菜单（网站参数各子页、采集区、模板与生成、用户区、监控告警、应用区）；找不到入口先看是否 `show=0` 或整组为空。
3. **核对生效条件**：有些键依赖前置开关（如外部数据源、JWT、云市场）；保存一次对应页面会补齐缺失键。
4. **改动与验证**：后台保存后观察前台；静态页/模板编译缓存按 §5 运维与安全自检方向口径清理。
5. **交付**：说明改动的键、所在层、后台入口、依赖开关与回滚方式。

### 关键约定

- **加载机制**：`mac_load_extra()` 非递归 `glob()` 扫 `app/extra/*.php`，按文件名注册成独立配置命名空间；不能建子目录（挪进子目录等于没被加载）。
- **两种读法**：`config('maccms.xxx')` 只认文件真实存在的键；`$GLOBALS['config']['xxx']` 拿到的是中间件内存兜底后的那份。新代码统一走 `config()`，并把键真落进文件，别依赖 `Init` 兜底。
- **保存不丢键**：控制器先读旧数组 `array_merge($旧,$新)` 再整体回写；已存在键保留位置，新分区追加末尾。
- **新增键走幂等补写**：`isset()` / `array_key_exists()` 判断 → 只在缺失时填默认值 → 用 `$changed` 标志决定是否落盘；不要整文件覆盖。
- **不写密钥值进文档**：只写键名与去哪填。

### 排障速查

| 现象 | 先看 |
| --- | --- |
| 找不到某个后台入口 | 是否 `show=0`（从对应 Tab/链接进）；或整组为空被隐藏；权限组没勾该动作 |
| 保存成功但前台没变化 | 静态页/缓存未重生成；`runtime/temp` 旧渲染；业务列表缓存 |
| 改配置后某功能报「未配置」 | 键缺失读出空；进对应后台页保存一次补齐 |
| 播放列表集数错乱、出现空集 | 粘贴文本里的换行与多余 `#`/`$$$`；线路名不在播放器注册表 |
| 某条线路前台不显示 | 线路名（from）必须能在播放器注册表找到 |
| 分类删不掉 | 下面还有内容或子分类 |
| 后台动作没审计痕迹 | 操作审计只记中间件覆盖到的后台请求，非全站 |

更多见 `说明文档/02-站点配置参考.md` §8、`03-后台操作手册.md` §10。

## §5 定时任务、缓存、日志与安全自检

计划任务由后台规则驱动 `api.php/timming/*`；缓存分列表标签、分类字典、整页 HTML 三层；安全边界集中在登录态、权限组、CSRF、核心文件哈希闸门与内部目录/后缀拦截。

参考文档：
- [references/timming-and-crontab.md](references/timming-and-crontab.md)：计划任务端点、四条调度判定、14 个执行文件、`exit` 截断与并发锁、增量口径
- [references/cache-and-log.md](references/cache-and-log.md)：三层缓存与键拼法、清除缓存口径、日志位置、监控告警与命令行工具
- [references/security-checklist.md](references/security-checklist.md)：登录与会话、权限模型、双令牌 CSRF、哈希闸门、拦截名单单一来源、现状缺口清单

### 行为准则

1. **计划任务不按系统 cron 周期自动触发**：系统按上次执行时间 + 配置间隔判断是否该跑；不打端点就不会有任何自动动作。
2. **不假设命令行/API 入口有独立鉴权**：`api.php/timming/*` 与多个 `command.php/*` 命令省略登录检查；URL 暴露面必须用 Web 服务器规则或口令收敛。
3. **改缓存口径先分清是哪一层**：模板编译缓存、业务列表缓存、整页 HTML 缓存，处置方式不同（见 `references/cache-and-log.md`）。
4. **安全结论以代码现状为准**：技能里标注的「现状缺口」随版本可能变化；上线前逐条核对当前代码与 `说明文档/09-安全与权限手册.md`。
5. **口令/密钥不写进交付文档**：只写键名与去哪填。

### 排障：计划任务不跑 / 截断 / 不并发

1. 确认入口可达：`GET api.php/timming/index`（或带 `?name=`），HTTP 200 只是端点活着，不代表任务跑了。
2. 核对四条调度判定：站点未关闭、任务 `status=1`、间隔到点、执行文件存在；任一不过直接跳过。
3. 看 `runtime/log/` 与任务日志；每个执行方法跑完 `exit`，API 单进程递归翻页，截断多为超时/分页/未续跑。
4. 并发：多个任务在同一轮串行执行；进程内锁按任务名，跨进程/跨机依赖数据库锁；多次命中不重复跑。
5. 增量任务用 `ac2=nomake/day`，不要全量反复跑。

### 排障：改了数据页面不变

1. 改的是 `.html` → 清 `runtime/temp/` 编译缓存。
2. 列表/详情取不到新数据 → 业务列表/详情缓存（改 `cache_flag` 或临时 `cache_core=0` 验证）。
3. 整页还是旧 HTML → 整页 HTML 缓存（`app.cache_page=1` 时生效）。
4. 静态化站点 → 静态文件需重生成。

### 上线安全自检

1. 登录：后台入口改名/隐藏、口令强度、会话与 Cookie 属性、登录失败限流。
2. 权限：超管之外的账号逐页核对权限组；高危动作（数据库、update、批量播放器、站群）只留运维本人。
3. CSRF：确认 `security_csrf_admin=1`；豁免名单最小化；`__token__` 与 JWT 双令牌口径核对。
4. 暴露面：`app/`、`runtime/`、`vendor/`、`composer.json` 等内部目录与敏感后缀在 Apache/nginx/IIS 三层规则里都被 deny。
5. 免登录口令入口：开放接口白名单、入库口令、监控 cron token、JWT 密钥、回调免鉴权动作逐项核对。

### 关键约定

- **计划任务端点无鉴权**：`timming/index` 不校验登录；`monitor/cron` 用 `monitor.cron_token`（GET `?token=`）。
- **任务配置落 `app/extra/timming.php`**：`status/interval/tasks[]`；`tasks[].file/name/status/interval/param`。
- **缓存总闸**：`app.cache_core`（`'0'` = 不读不写，直查库）；各层 TTL 由 `cache_time` / `cache_time_page` 等控制。
- **日志**：`runtime/log/` 按日分文件；`runtime/` 不可被 Web 直接访问。
- **核心文件哈希闸门**：后台 `Base.php` 启动先对核心文件算哈希，不符直接白页；改核心代码前先备份，改完同步闸门（见安全清单）。

### 排障速查

| 现象 | 先查 |
| --- | --- |
| 任务一直不跑 | 端点有没有被定时打；任务 `status`；间隔；执行文件存在；站点是否关闭 |
| 跑到一半停 | 超时/内存；单批大小 `app.makesize`；API 入口 `info()` 单批 999；未续跑增量 |
| 两个进程同时跑同一任务 | 跨进程/跨机锁口径；进程内锁不挡外部进程 |
| 改数据前台不变 | 按上面四层缓存顺序定位；接口结果缓存同口径 |
| 后台整站白页 | 核心文件哈希闸门不过（改过 `Update.php` 等核心文件） |
| 访问后台跳安装页 | `app/data/install/install.lock` 是否存在 |
| 登录后回登录页 | 会话/Cookie 域与 SameSite；反向代理是否丢 scheme |
| 监控告警收不到 | `push` 驱动配置、`monitor` 开关、`monitor.cron_token` |

更多见 `说明文档/07-定时任务与运维手册.md`、`09-安全与权限手册.md`。
