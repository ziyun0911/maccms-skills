# 安全与权限自检清单

本文提炼自 `说明文档/09-安全与权限手册.md`。安全结论以当前代码为准；本清单随版本可能变化，上线前逐条核对。

## 1. 入口与框架闸门

| 入口 | 用途 | 鉴权 |
| --- | --- | --- |
| `index.php` | 前台 | 分页面（会员/试看/付费等） |
| `admin.php` | 后台 | 每个请求过 `app/admin/controller/Base.php` |
| `api.php` | 开放接口 + 采集 + 定时 | 分接口，见接口对接与采集方向 |
| `install.php` | 安装器 | 已安装则直接 exit（锁 `app/data/install/install.lock`）；仅 step5 需 `__token__` |
| `img.php` | 图片代理（不引导框架） | 自带 SSRF 守卫（§6.3） |
| `router.php` | 仅 `php -S` 的 router 脚本，生产不用 | 拦截名单见 §7 |

PHP < 8.0.2 时四个 TP 入口直接 die。

## 2. 后台登录

- 表单 → `Index::login` → `Admin` 模型校验。
- **验证码**：受 `app.admin_login_verify` 控制，默认 `'1'`（开启），`'0'` 才跳过。
- **密码**：bcrypt（`password_hash`，`mac_hash_password`）。校验 `mac_verify_password` 先认 `$2` 开头 bcrypt，否则回退 md5/明文比对（兼容 v10 老数据）；登录成功后若 `mac_password_needs_rehash()` 为真会惰性升级哈希。
- **列宽陷阱**：写密码前探列宽，`admin_pwd` 列 < 60 字符只能存 md5；升级老库先确认 `admin_pwd` 是 `varchar(60)` 以上，否则 bcrypt 被静默降级。
- **会话**：`session('admin_auth')==='1'` + `session('admin_info')`。Cookie 自动登录 `checkLogin2()` 判据 `md5(admin_random-name-id-client_ip)`——换 IP 会失效；多层代理后把可信代理配到 `trusted_proxies`，否则 IP 判定不可靠。
- 锁屏：后台锁定后需重新验密码。

> ⚠️ **后台登录没有防爆破/失败锁定/频率限制**（全仓未找到 admin 登录失败计数、锁定或限流；前台会员登录有）。唯一减速手段是验证码，而它可被关掉。处置：保持验证码开启，或在 `admin.php` 前加 Web 层限制 / 改入口文件名 / 走 VPN 或 IP 白名单。

## 3. 权限模型（两套，别混）

| | 后台管理员 | 前台会员 |
| --- | --- | --- |
| 权限存储 | `mac_admin.admin_auth`（逗号串，`,vod/data,vod/info,`） | `mac_group.group_popedom` |
| 判定函数 | `Base::check_auth()` | `All::check_user_popedom()` |
| 动作目录 | `app/admin/common/auth.php`（16 个顶级分组） | 模板 + 分类 `type_popedom` |

要点：

- **`admin_id == 1` 无条件放行**；其余按 `strpos($auths, ',控制器/动作,')`。
- 权限串保存时补前后逗号，是**精确子串匹配**，不是前缀匹配。
- `auth.php` 的 `show=1` **只决定左菜单是否出现**，不决定权限；`show=0` 照样存在、照样要授权。「菜单里没有」≠「动作不可调用」。
- 勾选框 value 是 `{$sub.controller}/{$sub.action}`，**不含 `param`**：靠 `param` 区分的子集页（`repeat/url/status/points/plot` 等）与主列表共用同一条权限，勾一次全放开，无法只授权某个子集。
- 固定放行动作：`index/index`、`index/welcome`、`index/logout`、`index/unlocked` 拼在 `$auths` 尾部。
- 特例：`upload/ueditor_ai*` 恒放行；`assistant/chat|ping` 受 `admin_assistant.access_scope` 控制（`super`=仅 `admin_id=1`）；`safety/fix`、`database/uploadstorage`、`addon/cloudcatalog`、`*contentlangtranslate`、`system/index` 各有等价判定。
- 工具型控制器 `Base` 本身不允许被直接路由访问；`protected` 在 TP8 路由下挡不住外部调用，必须靠控制器名拦。

## 4. CSRF：两套令牌并存

| 令牌 | 生命周期 | 存放 | 来源 |
| --- | --- | --- | --- |
| `__token__` | 一次性，校验通过即销毁 | Session | ThinkPHP 框架 `Request::checkToken` |
| `admin_csrf` | 稳定，整会话复用、不消耗 | Session `admin_csrf` | `mac_admin_csrf_token()` |

- 页面输出 `<meta name="mac-admin-csrf">`；AJAX 自动带头 `X-CSRF-Token`（`$.ajaxSetup`）。
- 合并校验在 `app/common/validate/Token.php`：先拿 body 的 `__token__` 或 `X-CSRF-Token` 头与稳定的 `Session['admin_csrf']` 做 `hash_equals`，命中即通过且**不消耗**；认不出才退回框架一次性校验。
- 第 4 参 `failException=false` 是关键——否则校验失败抛异常走 500 调试页而不是回到登录/错误提示。
- 全局强制：`security_csrf_admin='1'` 时 `AdminCsrf::enforce()` 在后台构造阶段校验 POST/PUT/PATCH/DELETE；先比 `Session['admin_csrf']`，再比一次性 `Session['__token__']`，不消费一次性令牌；GET/HEAD/OPTIONS 放行。豁免来自 `security_csrf_admin_exempt`（默认 `upload/*,aicontent/*`）；`upload/ueditor*`、`assistant/chat` 硬豁免。
- 三个配置键：`app.security_csrf_admin`（默认 `'1'`）、`security_csrf_admin_exempt`、`security_csrf_http_code`（默认 `'403'`）。`AdminCsrf` 只做前置拦截，不替代各 action 自己的 `Token` 校验器。
- 前台会员侧另有一套 `csrf_token`（session/cookie），只在 `index`/`api` 入口生效。

## 5. 核心文件哈希闸门

`Base.php` 除 `Update` 控制器外，每个后台请求比较 `md5_file(app/admin/controller/Update.php)` 与 `config('version.update_hash')`（`app/extra/version.php`）。不匹配 → `exit(lang('admin/update/core_file_error'))`：**整站后台一行白字，无 500、无日志**。

- 保护对象是升级入口 `Update.php` 本身（防被替换后门）。
- **改了 `Update.php`（哪怕只动空格或注释）就必须重算哈希**，否则后台挂死，只能手工重基线。该文件头部声明由官方升级流程维护，站长不应手改。

## 6. 文件与网络操作

### 6.1 上传

- **扩展名白名单硬编码**在 `Upload.php`，**没有配置项**：图片 `jpg jpeg png gif webp`；文件 `doc docx xls xlsx ppt pptx pdf wps txt rar zip torrent`；媒体 `rm rmvb avi mkv mp4 mp3`。
- MIME 为 `text/x-php` 直接拒；base64 路径同样按图片白名单。
- **没有「最大字节」配置键**：普通附件上传尺寸只受 PHP `upload_max_filesize`/`post_max_size` 约束；唯一显式上限是后台批量导入 20 MB（`csv,txt,xlsx`）。
- `upload/` 目录故意保持可 HTTP 访问；它的 PHP 执行拦截依赖扩展名白名单，**没有目录级 `.htaccess` 或 `.user.ini` 禁 PHP 执行**。若担心，在 Web 层给 `upload/` 加 `php_flag engine off` / `Location` 禁解析。

### 6.2 插件包安装

`AddonSecureInstaller`：黑名单路径前缀（`app/ config/ route/ static/ vendor/ template/ runtime/ addons/` 等）、扩展名（`phtml phar php3-7 asp jsp…`）、文件名（`.htaccess .htpasswd .user.ini web.config`）；解压上限条目 ≤5000、总字节 ≤50MB、单文件 ≤10MB；先全量校验再落盘；zip-slip 由 `normalizeZipEntryRelPath()` 拦；写盘后 `realpath` 二次边界校验 + 失败 `purgeDir` 回滚。签名：`package.manifest.json` + `package.sig`，逐文件 sha256 `hash_equals`，OpenSSL 验签；是否强制由 `addon.require_local_signature` 决定。

### 6.3 出网请求

- `img.php`：只允许 http/https、禁 userinfo、端口限 80/443；解析后拒绝私网/保留/CGNAT/链路本地/IPv6 特殊段；`CURLOPT_RESOLVE` 固定解析防 DNS 重绑定；禁自动跳转、手动跟跳 ≤3 跳；响应 ≤5MB；魔数只放 GIF/PNG/JPEG/WEBP；带 `X-Content-Type-Options: nosniff`。
- ⚠️ **未做同等守卫的出网点**：后台「检测反链」`mac_check_back_link()` 用 `mac_curl_get()` 拉任意 URL，**没有内网 IP 拦截**。缓解：该动作仅登录后台可调，不要把这个账号交给不可信的人。推送侧有端点白名单与 IP 阻断守卫。

## 7. 内部文件不外泄：一份名单，五处派生

拦截名单只有**一个**可信来源——`app/common/util/BlocklistRules.php` 的五个常量：`DIRS`、`EXTENSIONS`、`BACKUP_SUFFIXES`、`ROOT_FILES`、`DOT_EXEMPT`。其余五份文件（根 `.htaccess`、示例 `.htaccess`、`maccms.conf`、`web.config`、`router.php`）中的拦截段全是它的渲染产物。

- 改名单**只改一处**：编辑常量 → `php vendor/bin/think blocklist:sync` → `--check` 复验。围栏（`# >>> maccms:blocklist:<名> >>>` … `# <<< … <<<`）外手写规则不被覆盖；`missing-file/no-fence/broken-fence/drift` 四种异常态报错并返回 1。
- 拦截内容：内部目录（`说明文档|runtime|vendor|config|app|extend`）、隐藏文件与目录（除 `.well-known`）、危险后缀（`md/sql/log/lock/wpm/sh/ps1/py`）、备份后缀（`.bak/.old/.orig` 及其日期变体）、根级点名（`composer.json/lock`、旧入口 `think`、`.user.ini`、`router.php`）。
- 框架层补充：`config/app.php` 的 `deny_module_list`（`common/data/extra/lang`）禁止 TP 把这四个目录当模块解析。
- 换 Web 服务器时手工补齐等价规则；`config/`、`runtime/`、`vendor/`、`extend/`、`upload/` 都没有自带 `.htaccess`，全靠根规则与 `router.php`。
- 名单变严是**单向**的：别只改一份「测试一下」，`--check` 会报 `drift`，`doctor` 也会。

## 8. 现状清单：有 / 没有

**已实现**：后台逐请求鉴权、CSRF 双令牌、bcrypt + 惰性重哈希、登录验证码（默认开）、前台会员登录限流、反爬与 IP 封禁中间件、后台操作审计、XSS 输入净化中间件、搜索参数过滤、API JWT。

**未实现 / 需在别处补**：

1. 后台登录防爆破、失败锁定、频率限制——无。
2. 上传最大字节的配置键——无。
3. `upload/` 目录禁 PHP 执行的目录级规则——无（靠扩展名白名单）。
4. 后台入口文件自动改名机制——无；只有文案建议手动改。
5. 接口签名（HMAC）校验——无；开放接口靠 IP 白名单 + `interface.pass` 口令。
6. `mac_check_back_link()` 的 SSRF 守卫——无。

## 9. 免登录口令类入口（务必逐条核对）

| 用途 | 键 | 强度要求 |
| --- | --- | --- |
| 站外入库 `/api.php/receive/*` | `interface.status`、`interface.pass` | `status=1` 且 pass 长度 ≥16；后台保存同样限长；安装时随机生成 16 位 |
| 监控定时任务 `/api.php/monitor/cron` | `monitor.cron_token` | 未配置/为空 → 403；后台可重置（32 位随机） |
| 聚合/采集出口 `/api.php/provide/*`、`/api.php/{vod|art|...}/*` | `api.{type}.status/charge/auth`、`api.publicapi.*` | `charge=1` 时按 `#` 分隔域名/IP 白名单；`127.0.0.1` 始终放行 |

存放 `app/extra/maccms.php`（已 gitignore，连同 `config/database.php`、`app/extra/translate.php`、`app/extra/timming.php`）。**任何文档、提交信息、聊天里都不要再出现这些值**；改这些文件前先备份到 docroot 外。

## 10. 部署自检清单

- [ ] 装完立刻删掉/改名 `install.php`，或确认 `app/data/install/install.lock` 存在。
- [ ] `app.admin_login_verify` 保持非 `'0'`（除非 admin 面已有 Web 层限流）。
- [ ] 重设 `admin` 口令（出厂弱口令不可用于公网）、`interface.pass`、`monitor.cron_token`、`api_jwt_secret`。
- [ ] 若 `/api.php/receive/*` 不对外供数，把 `interface.status` 置 `0`（默认即 `0`）。
- [ ] 多管理员站：给每个角色勾 `auth.php` 具体动作，别依赖 `show` 字段当权限；`admin_id=1` 只留一个。
- [ ] Web 服务器按 §7 核对拦截名单（nginx 尤其要自己补 `location`）。
- [ ] `upload/` 加禁 PHP 执行规则；核对 `upload.img_api` / `upload.img_key` 防盗链配置。
- [ ] 改过 `app/admin/controller/Update.php` → 重算 `app/extra/version.php` 的 `update_hash`，否则后台白屏。
- [ ] `runtime/`、`config/`、`app/` 目录权限最小化；`runtime/temp` 会缓存模板最后渲染字节，取证后再清。
- [ ] 生产环境把 `config/app.php` 的 `app_debug`、`show_error_msg` 改成 `false`。
- [ ] 跑一次 `php vendor/bin/think doctor`，核对 FAIL/WARN 项。
