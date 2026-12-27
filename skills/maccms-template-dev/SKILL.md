---
name: maccms-template-dev
description: >
    开发 maccms12 前台模板与模板标签（template/ 下的 .html 片段、{maccms:xxx} 标签、
    mac_url() 链接与静态化）。当用户要求新建/改版模板、写楼层取数标签、调整 URL 结构、
    生成静态页，或排查标签不出数、链接 404、改模板不生效时使用。
---

# MacCMS 前台模板与标签开发

模板引擎是 think-template，定界符 `{` `}`；标签库 `Maccms` 通过 `taglib_pre_load` 预加载，模板里必须带 `maccms:` 前缀；`{volist}` `{if}` `{foreach}` `{include}` `{php}` 等原生语法无需前缀。

参考文档：
- [references/template-structure.md](references/template-structure.md)：目录结构、五个路径常量、PC/手机选择链、控制器→模板三级映射、缺页兜底
- [references/tag-reference.md](references/tag-reference.md)：20 个标签、属性生效判定、`$maccms` 全局变量、标签缓存与隐式行为
- [references/url-and-static.md](references/url-and-static.md)：`mac_url()` 出口、路由与伪静态、`Make` 静态生成与增量模式

## 行为准则

1. **属性是否生效只看模型读不读**：标签 `attr` 声明在运行时零作用，写错、多写、漏写都不报错；唯一可靠判定是对应模型 `listCacheData()` 里有没有读这个键。
2. **不臆造标签和变量**：`{maccms:plot}` 不存在；`$maccms.manga_extend_class` 不存在；`__TPL__` / `__STATIC__` 常量替换不存在。拼路径用 `{$maccms.path}` / `{$maccms.path_tpl}`。
3. **改完先想缓存**：模板改动不生效分两套——编译缓存 `runtime/temp/`（改 `.html`）与业务列表/整页缓存（见 `references/tag-reference.md` §6）；定位错了清缓存也没用。
4. **模板里不留注释**：本仓库自有模板已剥离 HTML 注释；新增说明写进 `说明文档/`，别写进 `.html`。`{php}` 块里不要用裸 `$` 变量（编译会吞裸变量产出非法 PHP）。
5. **后台模板编辑器只当查看器**：其保存黑名单会把 `{$`、`{:`、`file` 等正常模板字符替换成 `*` 并拒绝保存；上线改模板走文件/FTP/Git。

## 工作流程

1. **认准出数路径**：首页楼层可能走三条互不相通的路径——模板 SSR 标签、悬停 ajax 接口、懒加载楼层配置；先定位楼层属于哪条，再改对应位置（`references/template-structure.md` §5）。
2. **收集需求**：页面类型（首页/分类列表/详情/播放/下载/演员…）、模板目录、PC 与移动端是否分开、需要的标签与排序。
3. **定位模板文件**：按「控制器名=子目录，方法名=文件名」找到默认模板；分类级覆写字段（`type_tpl` / `type_tpl_list` / `type_tpl_detail` / `type_tpl_play` / `type_tpl_down`）优先。
4. **写标签与片段**：按 `references/tag-reference.md` 选标签、填属性；片段用 `{include file="..."}`，可传参。
5. **写链接**：内容链接一律走 `{:mac_url(...)}` 族；ajax/用户态端点用 TP 原生 `{:url(...)}`。
6. **验证**：浏览器核对渲染、取数、分页、空态；改静态资源带 `mac_tpl_asset_ver()` 版本参数；必要时清 `runtime/temp/` 与业务缓存。
7. **交付**：模板目录清单、依赖的分类覆写字段、静态化/伪静态配套项。

## 最小片段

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

## 关键约定

- **`id=` 不是记录 ID**：标签库内复用为 volist 循环变量名（默认 `vo`）；按 ID 取数用 `ids=`。
- **返回契约固定**：列表标签模型返回 `['code','msg','page','pagecount','limit','total','list','pageurl','half']`；模板可见 `$__LIST__`（循环入口 `$__LIST__['list']`）、`$__PAGING__`（仅 `paging="yes"`）、循环变量与下标名。
- **非分页标签 `total` 恒为 0**：不能用它判断分类有无数据；判空用 `$__TAG_COUNT__`（部分标签生成）`lt 1`。
- **通用默认值**：`num=20`、`start=0`（1-based 偏移）、`paging=no`、`order=desc`、`by=time`、`half=5`、`cachetime` 留空取 `app.cache_time`。
- **强制条件**：`type` 只取 `type_status=1`，`vod` 只取 `vod_status=1`；没有开关能让标签取到未审核数据。
- **搜索后端会改取数路径**：启用 `VodSearch` / Meilisearch 时，`wd/name/tag/class/actor/director` 走外部检索，缓存键随之变化。

## 排障速查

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
