# 模板目录、选择链与模板映射

本文提炼自 `说明文档/04-前台模板与静态化手册.md` §2–§4、§13。

## 1. 目录结构

```
template/
└── default/                  ← 一个模板 = 一个目录（当前只随包提供 default）
    ├── info.ini              ← 模板名/日期/版本，后台模板列表读它
    ├── html/                 ← 视图根目录（= site.html_dir）
    │   ├── index/ map/ rss/ label/ vod/ art/ actor/ role/ plot/ topic/
    │   ├── manga/ website/ live/ search/ special/ user/ gbook/ comment/
    │   ├── public/           ← 头尾、弹窗、错误页、分页条
    │   ├── ads/              ← 广告位模板
    │   ├── module/           ← 首页/栏目楼层片段
    │   └── widget/          ← 小组件片段
    ├── ads/                  ← site.ads_dir 指向这里，出厂空目录
    ├── asset/                ← css / js / img / fonts / lottie / pwa / language
    └── images/               ← 图片，按 home/ layout/ user/ nav/ content/ error/ login/ la 分目录
```

图片目录三条硬约束：

- **深色态同目录并存，靠后缀区分**：`home-icon1.png` ↔ `home-icon1-black.png`；历史拼写带着 `balck`，别顺手改。
- **`nav/` 不能拆**：`all_menu.html` 用 `images/nav/nav{$key}.png` 动态拼名，`nav1..10.png` 必须成组留在 `nav/`。同理 `images/layout/` 被 JS 当目录字面量拼接。
- **后台槽位默认值是第二份路径来源**：`app/extra/mctheme.php` 的 `icon_l` / `icon_b` 等 38 条默认值写死完整路径；移动图片必须同步这两处，否则后台槽位图 404。

## 2. 五个路径常量

引导期一次性算出，全部在 `app/common/middleware/Init.php`：

| 常量 | 拼法 | 用途 |
| --- | --- | --- |
| `MAC_PATH` | `site.install_dir` | 站点安装前缀（装在子目录时是 `/子目录/`） |
| `MAC_ROOT_TEMPLATE` | `ROOT_PATH/template/{template_dir}/{html_dir}/` | **磁盘**上的视图根，静态生成读写它 |
| `MAC_PATH_TEMPLATE` | `MAC_PATH/template/{template_dir}/` | **URL** 上的模板根 |
| `MAC_PATH_TPL` | `MAC_PATH_TEMPLATE + {html_dir}/` | URL 上的视图根 |
| `MAC_PATH_ADS` | `MAC_PATH_TEMPLATE + {ads_dir}/` | URL 上的广告目录 |

同一份值写进 `$GLOBALS`，模板里通过 `$maccms.path` / `$maccms.path_tpl` / `$maccms.path_ads` 取用。

实测口径：

- **广告位模板不在 `ads_dir` 里**：`{include file="ads/ads_banner1"}` 的相对基准是视图根 `template/default/html/`，命中 `html/ads/*.html`；`$maccms.path_ads`（= `template/default/ads/`）在随包模板里零引用。加 JS 广告位脚本建在 `ads/` 下，改展示结构改 `html/ads/*.html`。
- **没有 `__TPL__` / `__STATIC__` 替换**：`tpl_replace_string` 是空数组；用 `$maccms.path_tpl` 和 `$maccms.path + 'static/'`。
- **`asset/` 资源引用要带版本参数**：`mac_tpl_asset_ver('css/xxx.css')` 只取被引用文件本身的 mtime，取不到退回 `version.code`。改了 css 里 `url()` 指向的图片而没动 css，参数不变，老访客会照缓存旧 URL 取已不存在的文件——顺手改 css 或 `touch` 一次。

## 3. PC / 手机 / 多域名选择链

每次请求在 `Init.php` 按下面顺序定出 `template_dir` + `html_dir` + `ads_dir`：

1. **UA 嗅探**：命中 `nokia|sony|...|iphone|wap|mobile|android` 即视为移动设备。唯一判据，**不看屏幕宽度**。
2. **域名匹配**：`HTTP_HOST` 去 `app/extra/domain.php` 找条目；找到就用条目站点参数覆盖全局，条目 `template_dir` 为空或 `no` 时回退全局值。
3. **是否走 wap 目录**：只有第 1 步命中移动设备才可能进 wap——

| `site.mob_status` | 无域名条目时 | 有域名条目时 |
| --- | --- | --- |
| `0` 关闭 | 始终 PC 模板 | 始终 PC 模板 |
| `1` 按 wap 域名 | `HTTP_HOST === site_wapurl` 才 wap | 该条目本身是 wap 域名才 wap |
| `2` 按设备 | 移动设备即 wap | 条目配了移动模板才 wap |

4. 判定为 wap 时改用 `mob_template_dir` / `mob_html_dir` / `mob_ads_dir`，否则用 PC 三键。
5. `MAC_MOB` 常量记录结果（`0`/`1`），并参与整页缓存键。

出厂 `mob_status='0'` 且 `mob_*` 三键与 PC 三键完全相同，移动端和 PC 渲染同一套自适应模板。想分开：复制 `template/default` → `template/mwap`，把 `mob_*` 指过去，再把 `mob_status` 设 `1` 或 `2`。

## 4. 控制器 → 模板：三级决定

### 4.1 默认映射

前台视图根是 `template/{tpl}/{html}/`，`auto_rule=1`、`view_suffix='html'`、`view_depr=DIRECTORY_SEPARATOR`。控制器名=子目录，方法名=文件名：

```
index.php/vod/detail/id/1  →  app\index\controller\Vod::detail()  →  vod/detail.html
index.php/user/login        →  app\index\controller\User::login()    →  user/login.html
```

### 4.2 分类级覆盖（实际生效的一级）

列表/详情类模板不写死，先读该分类设置字段，空则回退默认：

```php
$this->label_fetch( mac_tpl_fetch('vod', $info['type_tpl'], 'type') );
// 拼出 'vod/' . (type_tpl 为空 ? 'type' : type_tpl)
```

| 分类字段 | 覆盖哪一类页面 | 缺省模板 |
| --- | --- | --- |
| `type_tpl` | 分类列表页 | `{模块}/type` |
| `type_tpl_list` | 筛选页 | `{模块}/show` |
| `type_tpl_detail` | 详情页 | `{模块}/detail` |
| `type_tpl_play` | 播放页 | `{模块}/play` |
| `type_tpl_down` | 下载页 | `{模块}/down` |

字段在 `mac_type` 表上，后台分类编辑页填写（模板文件名，不带 `.html`，相对模块子目录）。

### 4.3 缺页兜底（本项目加的，官方没有）

`All::renderFetch()` 渲染前查文件是否存在，顺序：

1. 目标模板在当前模板目录存在 → 正常渲染。
2. 不存在，但 `template/default/html/` 下有同名文件 → 临时切 `view_path` 到 default，`$maccms.path_tpl`/`path_ads` 也改成 default，渲染完 `finally` 复原。第三方模板可以只放改过的页面，其余自动借用 default。
3. 两处都没有，且当前模板有 `public/404` → 渲染 `public/404.html`，置 `$GLOBALS['__tpl_not_found']=true`。
4. 连 `public/404` 都没有 → 交给 ThinkPHP 抛「模板不存在」。

第 2 步只在 `ENTRANCE==='index'` 且模板名不含 `@` 时生效，后台视图不走这套兜底。

### 4.4 前台提示页

| 场景 | 模板 |
| --- | --- |
| 站点关闭（`site.site_status=0`）/ 非大陆 IP 拦截 | `public/close.html` |
| 浏览器跳转（`app.browser_junmp=1`） | `public/browser.html` |
| 参数错误 / 跳转提示 / 404 | `public/jump.html`，或 `public/{app.page_404}.html` |
| 框架分发成功/失败提示 | `public/jump.html` |

`app.page_404` 出厂 `404`，保存时校验只允许字母数字下划线连字符、≤64 字符（防 `../../xxx` 越界）。

## 5. 首页楼层的三条取数路径

首页每个楼层「显示几条、按什么排」落在三个完全不同的地方，改之前先认准：

| 楼层 | 出数路径 | 数量与排序落点 |
| --- | --- | --- |
| 热门推荐（tab 1） | 模板渲染 | 海报位 `{maccms:vod num="10" order="desc" by="score"}`；文字位 `{maccms:vod num="12" type="1" start="10" order="desc" by="score"}`。`start` 必须等于海报条数，否则同一部片各出一次 |
| 热门电影/电视剧/短剧/动漫（tab 2–5）及漫画、资讯 tab | 悬停取数：`#latest-focus` 的 `data-hot-tab-url` → `Ajax::buildVodHotTabData()` | vod tab 在 `buildVodHotTabData()`；漫画/资讯各自的条数在 `buildMangaHotTabData()` / `buildArtHotTabData()`，别一起改 |
| 最新楼层、荧幕热星、直播、排行 | 懒加载楼层：`js-home-lazy-section` + `data-section` / `data-api-action` / `data-num` / `data-start`，前端 JS 打 `api.php/*` | 最新楼层 `data-num` 取自 `app/extra/mctheme.php` 的 `theme.vod.hnum`；明星 ID 白名单 `theme.actor.id`（留空=不限）；明星排序键走模板 `data-by` |

三条硬约束：

- **`by` 合法值由模型白名单决定**，不是标签 `attr` 说明文字：`Vod::listCacheData` 只认 `id,time,time_add,score,hits,hits_day,hits_week,hits_month,up,down,level,rnd`，不认一律回落 `time`。
- **`data-ids` 只有白名单语义，没有开关语义**：`theme.actor.id` 留空是「不过滤」，楼层开关另有 `theme.actor.hbtn`。
- **骨架屏张数要跟真实条数一致**：对不上首屏会跳一次高度。
