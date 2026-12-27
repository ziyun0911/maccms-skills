# 配置三层结构与回写机制

本文提炼自 `说明文档/02-站点配置参考.md` §1–§4。

## 1. 三层先分清

| 层 | 位置 | 谁来改 | 回写方式 | 缓存 |
| --- | --- | --- | --- | --- |
| **框架层** | `config/*.php`（`app/` 内） | 手改，无后台入口 | 不自动回写 | 启动期加载 |
| **站点层** | `app/extra/*.php` | 后台页面回写 | `var_export` 整文件重生成 | 无配置缓存，改完下一个请求生效 |
| **数据层** | 数据库表 | 后台 CRUD | SQL 增删改 | 受业务缓存与整页缓存影响 |

站点层文件由 `mac_load_extra()` 非递归 `glob('app/extra/*.php')` 扫出，每个文件注册成同名配置命名空间。**不能在 `app/extra/` 下建子目录**：挪进子目录的文件不再被加载。

## 2. 站点层文件清单与分区

| 文件 | 后台归属 | 分区（一级键） |
| --- | --- | --- |
| `maccms.php` | 网站参数（多 Tab） | `site` `view` `app` `cache` `security` `urlsend` `search` `ai_search` `vod` `art` `actor` `website` `role` `topic` `manga` `live` `provider` `anti_scrape_index` `anti_scrape_api` `record` `referer` `seo` `ads` `ads_file` `ads_position` `template` `playerconfig` `popedom` `popedom_pay` `comment` `gbook` `interaction` `watermark` `player` `editor` `captcha` `email` `sms` `pay` `upload` `push` `monitor` `security_csrf` `security_published` `security_content` `redlimit` `censored` `content_lang` `social` `download` `admin` `openai` `share` `domain` `datacenter` `spider` `providers` `member` `recommend` `reader` `crawler` `ai_config` `sms_captcha` `flash` `plugin` |
| `timming.php` | 计划任务 | `status` `interval` `tasks[]`（每条含 `file/name/status/interval/param`） |
| `vodplayer.php` | 播放器管理 | 按播放器 `from` 键的条目数组 |
| `vodserver.php` | 服务器管理 | 按 `server` 键 |
| `voddowner.php` | 下载方式管理 | 按 `downer` 键 |
| `mctheme.php` | 模板管理 | `theme` 主题位、`icon_l/icon_b` 等 38 条默认槽位 |
| `domain.php` | 站群管理 | `domain[]` 站点覆盖条目 |
| `addons.php` | 插件系统派生 | `autoload` `hooks` `route`（见插件与扩展驱动方向） |

## 3. 两种读取口径（容易踩）

- `config('maccms.xxx')`：读 `app/extra/maccms.php` 里**文件真实存在**的键；文件缺失/键缺失返回 `null`。
- `$GLOBALS['config']['xxx']`：中间件 `Init.php` 把站点配置兜底合并进全局后的那份。线上配置键缺失时，`config()` 拿 `null`、`$GLOBALS` 拿兜底默认值，两者不一致——**新代码统一走 `config()`，并把键真落进文件**，别依赖 `Init` 兜底。

## 4. 回写机制

### 4.1 整文件回写

站点层保存时，控制器先读旧数组 `array_merge($旧, $新)`，再 `var_export` 整份写回。结论：

- 已存在的键保留原位置；新分区追加到文件末尾。
- **文件里手写的注释、空行、排版会被抹掉**；`var_export` 不保留任何注释。不要在 `app/extra/*.php` 里写说明。
- 多语言回写分两步：`system/configlang` 只改 `app.lang`；保存配置页走常规 `system/config` 流程（对 `app.lang` 单独做了跳过保护）。

### 4.2 新增键：幂等补写

给代码补一个新配置键，按现成 `mac_load_extra` 周边的既有写法：

1. `isset($arr['key']) || array_key_exists(...)` 判断；
2. 只在缺失时填默认值；
3. 用 `$changed` 标志决定是否落盘；
4. 不要把整份 `config()` dump 回去覆盖——线上可能有手工改过的键。

### 4.3 缺键在线上静默取空

旧文档说的「缺键报错」不存在：线上缺键读出 `null`，不报错、不写日志。报「未配置/未配置」类提示时，先确认该键在文件里真实存在；进对应后台页面保存一次可补齐。

## 5. 关键分区速查（改配置前先定位分区）

| 想改什么 | 分区 / 文件 | 备注 |
| --- | --- | --- |
| 站点标题、Logo、ICP、关闭提示、移动端开关、模板目录 | `site` | `site.install_dir` 决定子目录前缀 |
| 页面浏览模式（动态/静态）、404 页、单页缓存 | `view` | 静态化见前台模板与标签方向 |
| 调试开关、JWT、模板 PHP 块、哈希闸门、内容模型、搜索后端 | `app` | `app.cache_core` 是缓存总闸 |
| 列表/整页/接口缓存时长、缓存键前缀 | `cache` | 改 `cache_flag` 可一次性让旧缓存失效 |
| 后台 IP 白名单、会话/口令、敏感词、拦截名单 | `security` | 见运维与安全自检方向 |
| 播放器参数、播放器列表、编辑器、水印 | `player` / `playerconfig` / `editor` / `watermark` | `playerconfig` 同时生成 `static/js/playerconfig.js` |
| 权限、试看、付费、评论留言、互动 | `popedom` / `popedom_pay` / `comment` / `gbook` / `interaction` | |
| 邮件、短信、支付、上传、推送、监控 | `email` / `sms` / `pay` / `upload` / `push` / `monitor` | 驱动选择见插件与扩展驱动方向 |
| 多语言（界面/内容） | `app.lang` / `content_lang` | 见后台运营参考文档 §4 |
| 采集来源、API 开关、外链过滤 | `provider` / `anti_scrape_*` / `referer` | 见接口对接与采集方向 |
| 反爬（页面/接口两套）、风控封禁、记录 | `anti_scrape_index` / `anti_scrape_api` / `redlimit` / `record` | |
| 定时任务 | `timming.php` | 见运维与安全自检方向 |

## 6. 生效口径

- **站点层**：无配置缓存，文件保存后下一个请求即生效；不生效先看是不是改到了不被读取的死键。
- **框架层**：改 `config/` 后若有运行中的常驻进程/OPcache，需刷新；普通 PHP-FPM 请求自然生效。
- **数据层**：业务列表/详情/整页缓存可能盖住新数据；清缓存或改 `cache_flag` 验证。
- **模板与静态**：模板编译缓存 `runtime/temp/`；静态 HTML 需重生成。
- **浏览器**：静态资源带 `mac_tpl_asset_ver()` mtime 版本参数；改了 css 里引用的图片而没动 css，参数不变，老访客仍取旧缓存。
