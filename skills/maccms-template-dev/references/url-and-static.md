# URL 生成、路由伪静态与静态化

本文提炼自 `说明文档/04-前台模板与静态化手册.md` §1、§5–§7。

## 1. 同一页面的三条输出路径

| 模式 | 配置键 | 页面由谁产生 | 谁决定链接长相 |
| --- | --- | --- | --- |
| **动态**（出厂默认） | `view.* = 0` | 每次请求由 PHP 渲染 | `mac_url()` 走 ThinkPHP `url()` |
| **伪静态** | `rewrite.status = 1`（+ 可选 `rewrite.route_status`） | 仍是 PHP 渲染，只是 URL 换皮 | `mac_url()` 去掉 `index.php/` 前缀 |
| **静态** | `view.* = 2 / 3`（详情页=2，播放/下载页=3） | 后台「生成静态」或计划任务预先写出 HTML 文件 | `mac_url()` 改用 `path.*` 模板拼路径 |

三态互不排斥：`view` 是逐页开关（首页、地图、RSS、分类、详情、播放…各一个键），可以只把 vod 详情设成静态、列表保持动态。

⚠️ **伪静态和静态是两套机制**。选了静态模式（`view.*≥2`）后，该页链接直接按 `path.*` 模板生成，`rewrite` 规则对它不起作用。

`view.*` 后台可选三档：`0` 动态、`2` 静态模式（一页一文件）、`3` 静态每集一页（仅 `vod_play` / `vod_down` / `manga_read` / `manga_down`）。代码还认 `4`（播放页每线路一页）与 `>=2` 粗判断，界面没有对应选项，需要就直接改 `app/extra/maccms.php`。`view.search` / `view.vod_show` / `view.art_show` / `view.manga_show` 只有动态一档。

## 2. `mac_url()` 是唯一出口

入口 `app/common.php`，签名 `mac_url($model, $param=[], $info=[])`；对外是一族便捷函数（`mac_url_vod_detail()`、`mac_url_type()`、`mac_url_vod_play()`…）。

处理顺序：

1. 丢掉空参数、`page` 缺省填 `1`、`page=1` 时清空、`ksort($param)`——参数顺序稳定，同一页永远生成同一 URL，利于缓存与 SEO。
2. `$GLOBALS['ismake']=='1'` 表示当前在静态生成流程里，影响是否走静态路径分支。
3. `switch($model)` 分派。合法形态：`index/index`、`map/index`、`rss/*`、`label/*`、`vod|art|actor|website/show`、`vod/type`、`vod|art|manga|actor|role|plot|topic/detail`、`vod|manga/play`、`vod|manga/down`；其余落到框架 `url()`。
4. **静态分支**用 `config.path.*` 当模板串，把 `{id} {en} {page} {type_id} {type_en} {type_pid} {type_pen} {md5} {year} {month} {day} {sid} {nid}` 逐个替换；路径以 `/` 结尾自动补 `index`。`{md5}` = `md5(主键ID)`，只在启用 ID 混淆时需要。
5. **动态分支**调 TP `url()`，按 `rewrite.status` 决定加不加 `index.php/`：

| `rewrite.status` | `suffix_hide` | 产出样例 |
| --- | --- | --- |
| `0` 关 | — | `/index.php/vod/detail/id/123.html` |
| `1` 开 | `0` | `/voddetail/123.html` |
| `1` 开 | `1` | `/voddetail/123/`（同时把 `-/` `_/` `-.` `_.` 换成 `/`；`show`/`search` 页除外） |

6. **ID 呈现方式**逐模块可配（`rewrite.vod_id` / `art_id` / `type_id` …）：`0` 自增 ID 明文；`1` 用拼音/英文标识（`vod_en`、`type_en`…）；`2` 用 `mac_alphaID()` 转可逆短字符串。`encode_key` + `encode_len` 一旦有对外收录链接就不要再改，改了全部老链接失效。

### 2.1 `path.*` 可配清单

后台「网站参数 → URL地址配置 → 静态路径设置」可改 18 项：`topic_index topic_detail vod_type vod_detail vod_play vod_down art_type art_detail label actor_index actor_detail role_index role_detail plot_index plot_detail vod_role vod_plot manga_type manga_detail manga_read manga_down`，加 `page_sp`（分页连接符，出厂 `_`）、`suffix`（静态后缀，出厂 `html`）。

出厂值形如 `vodhtml/{id}/index`。没有 `path[index]`/`path[map]`/`path[rss]`/`path[search]`。

⚠️ **出厂配置缺 `manga_*` 四键**：`view` / `path` / `rewrite` 数组里没有 `manga_detail` / `manga_type` / `manga_read` / `manga_down` / `manga_id`，而表单与 `mac_url()` 的 `case 'manga/detail'` 会读。做漫画站务必先进一次后台「URL地址配置」保存一次（整段覆盖写 `view`/`path`/`rewrite`，四键即补齐）。

## 3. 路由表与伪静态

### 3.1 `app/index/route/rewrite.php` 是生成物

58 条 `Route::rule(...)`，由后台保存 URL 配置时机器生成：

- 输入是表单里 `rewrite[route]` 文本框，每行 `规则 => 目标`，行间以 `\r` 分隔。
- 生成器同时写死一份 35 项 `Route::pattern()`（`id/ids/wd/en/...`，`page/tid/mid/rid/pid/sid/nid/uid` 限 `\d+`）。
- 发布页开关决定 `sitehome` 与 `publish-<id>` 两条规则是否注入。
- **别手改这个文件**：下次保存 URL 配置就整份覆盖。要自定义规则就改后台文本框。
- 用脚本/接口直接 POST 纯 `\n` 会把规则塌成一行、一条都解析不出来；绕过后台写配置时请用 `\r\n`。

### 3.2 路由开着也不影响 PATH_INFO

生效路由参数来自配置组 `route`：`route_complete_match=true`、`url_route_must=false`、`url_common_param=true`、`action_bind_param='param'`。`url_route_must=false` 所以路由文件始终加载、命中就用，未命中回落 PATH_INFO；`rewrite.status` 只管「生成的链接长什么样」，**不是**路由开关。`?s=/vod/detail/id/1` 兼容模式同样可用。

`route_complete_match=true` 是有意的：关掉后带可选变量的规则会前缀匹配，把 detail/type 路由劫走。新加规则要写全，不能指望前缀命中。

### 3.3 Web 服务器规则

`说明文档/伪静态规则/` 下四套现成配置，都是「请求的不是真实文件/目录就转进入口」：Apache `.htaccess`、nginx `maccms.conf`、IIS7+ `web.config`、IIS6 `httpd.ini`。规则文件同时带内部目录/后缀访问控制（口径见 `maccms-ops-security` 技能）。

- 示例文件没有压缩与静态资源过期两段——这两段只在根 `.htaccess` 里；换 nginx/IIS 时 gzip 与 expires 要自己写。
- 静态后缀若改成 `shtml`，规则文件里写死的 `.html` 也要一起替换。

## 4. 生成静态：`Make` 控制器

### 4.1 两条驱动方式

```
后台：  admin.php/make/opt                ← 图形化勾选、逐批跳转推进
计划：  api.php/timming/make?name=...     ← Timming::make() new 控制器后直接调 make($param)
```

`Make::__construct()` 做两件事：`$GLOBALS['ismake']='1'`（切进静态 URL 分支），`ac2=wap` 时把视图根换成 `mob_template_dir/mob_html_dir`。每个方法执行完 `exit`，靠 `mac_jump(url(...))` 前端自动跳下一批——**这是浏览器驱动的分页爬虫，不是循环**。

### 4.2 前置条件：静态模式没开就报错

```php
if($GLOBALS['config']['view'][$this->_param['tab'].'_type'] < 2){
    mac_echo(lang('admin/make/view_model_static_err')); exit;
}
```

`info()` 同理：art 要 `view.art_detail>=2`；vod 要 `vod_detail`、`vod_play`、`vod_down` 三个都 `<2` 才报错——只开播放页静态也能跑，跑出来只有播放页。**生成前先把对应页 `view.*` 设成 2 或 3**。

### 4.3 每批大小：`app.makesize`

出厂 `'30'`。`type()` 每批最多 30 个「页」；`info()` 每批 30 **条数据**，`page_count = ceil(data_count/makesize)`。⚠️ API 入口下 `info()` 把 makesize 强改成 999，跑完当前一批就结束，不会自动续跑；单次定时任务最多生成 999 条详情，更多数据要多调几次或反复跑增量。

### 4.4 增量：`*_time_make`

`info()` 结束时把本批 ID 的 `vod_time_make` / `art_time_make` 写成 `time()`：

| `ac2` | 选取条件 |
| --- | --- |
| `day` | `{tab}_time > strtotime(date('Y-m-d'))`，今天更新的 |
| `nomake` | `{tab}_time_make < {tab}_time`，内容比静态文件新的 |
| 空 | 按 `type_id` / `ids` 全量 |

增量式计划任务的正确组合是 `ac=info & ac2=nomake`：编辑过的、新采的都会被重生成，没动的不碰。`type()` 侧增量靠 `ac2=day`。

### 4.5 文件落哪儿

`buildHtml()` → `reset_html_filename()`：补 `/index`、补 `.{path.suffix}`、砍掉 `?` 后面、拼 `./` 前缀、把 `.{MAC_PATH}` 换成 `./`；目录不存在时 `mkdir(...,0777,true)`。静态文件直接落在网站根目录（本项目根=代码根），如 `vodhtml/123/index.html`、`vodplayhtml/123/index.html`、`rss/baidu.xml`。真实文件优先于伪静态/路由，这是静态化的收益来源。

## 5. 模板语法速查

| 写法 | 作用 |
| --- | --- |
| `{$maccms.site_name}` | 取变量（全局 `$maccms` 数组） |
| `{:mac_url_vod_detail($obj)}` | 调函数 |
| `{include file="public/head"}` | 引入片段（相对视图根）；可传参 |
| `{volist name="list" id="vo"}` | 遍历（`key=` 是序号，`$key` 是数组键） |
| `{if condition="..."}` / `{notempty name="x"}` | 条件 |
| `{php}...{/php}` | 允许（`tpl_deny_php=false`），但后台模板编辑器会拦；块内不要用裸 `$` 变量 |

出厂约定两条容易出事：模板里不留注释；`{php}` 块里不用裸 `$` 变量。
