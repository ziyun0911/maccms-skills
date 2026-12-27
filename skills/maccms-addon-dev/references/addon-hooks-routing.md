# 钩子、插件路由与安全闸门

本文提炼自 `说明文档/10-插件与扩展手册.md` §6–§8 与 `app/data/addon/docs/addon-developer.md` §5/§7/§8。

## 1. 钩子触发方式

调用方一律写成 `addon_hook('钩子名', $参数)`（helpers 函数），内部转 `AddonManager::dispatch()`。全仓 `\think\Hook` / `Hook::listen` 零调用。

钩子名 → 主类方法映射：`_` 和 `-` 转驼峰、首字母小写，即 `admin_login_init` ↔ `adminLoginInit`。反方向由 `Service::refresh()` 用正则把驼峰转回 `_` 连接。

## 2. 现有插槽一览（这就是能用的全部）

当前代码里真实存在的插槽只有 6 个；插件里多写的 public 方法会进登记表，但**没有对应 `addon_hook()` 调用点就永远不会执行**——登记表不是事件总线。

| 钩子名 | 主类方法名 | 触发点 | 参数 |
| --- | --- | --- | --- |
| `app_init` | `appInit()` | `app/common/middleware/AddonInit.php`（全局中间件，每请求） | 无 |
| `action_begin` | `actionBegin()` | `app/common/controller/All.php` | `think\Request` |
| `view_filter` | `viewFilter()` | `All.php`、`addon/Controller.php` | 渲染后的 HTML 字符串 |
| `admin_login_init` | `adminLoginInit()` | `app/admin/controller/Index.php` | `think\Request` |
| `social_broadcast` | `socialBroadcast()` | 社交模型：弹幕、聊天室、关注、动态、私信、分享日志 | 数组 |
| （自定义） | — | 没人调 = 不触发 | — |

业务代码想加新插槽，必须把 `addon_hook('新钩子名', $参数)` 合进主库并登记；插件不能假设未合入的钩子存在。

## 3. 三条必须记住的语义（都在 dispatch 里）

1. **返回值一律被丢弃**：调度器直接调方法、不接返回值，最后返回传进来的原始 `$params`。插件想改字符串/数组内容，参数**必须按引用接收**（如 `viewFilter(&$content)`、`actionBegin(&$params)`）。写成 `viewFilter($content)`，改动的 HTML 会被静默丢掉。传对象（`Request`）不受此限，对象属性改动直接可见。
2. **异常被吞**：插件抛任何 `Throwable` 都会被 `catch` 后写 `Log::error('[addon] hook … failed: …')`，页面照常返回。主类构造失败也只记一行 `[addon] load … failed` 后当插件不存在。「插件好像没生效但没报错」的第一现场是 `runtime/log/`。
3. **只有 `state=1` 的插件参与**，handler 列表按请求缓存；静态方法和基类自身声明的方法不会被当成钩子。

## 4. 插件页面与接口路由

路由定义在根 `route/addons.php`，三条 `Route::any`：

| URL | 解析结果 |
| --- | --- |
| `/addons/<name>` | `controller=index`、`action=index` |
| `/addons/<name>/<controller>` | `action=index` |
| `/addons/<name>/<controller>/<action>` | 全参数 |

段内正则：插件名 `[a-z][a-z0-9_]*`、控制器/动作 `[A-Za-z][A-Za-z0-9_]*`；不合规名字在路由匹配阶段就被挡。

分发由 `Dispatcher::run()` 完成，四道检查依次：参数正则 → **`state` 必须为真，否则 404** → 类 `addons\<name>\controller\<Ucfirst(controller)>` 存在 → 方法存在；最后先调 `_initialize()` 再调动作，返回值不是 `think\Response` 时套一层 `response()`。

URL 由 `route/addons.php` 直接命中，不依赖 ThinkPHP 控制器/方法名解析。生成链接用 `addon_url($name, $params = [])`，拼的是「当前入口文件 + `/addons/` + 路径」。

### 4.1 关键安全区别：插件页面不经过任何权限校验

- 它不在后台 `auth.php` 体系里，也不查后台登录态。
- 插件自带的 `controller/Admin.php` 想保护后台动作，得自己在 `_initialize()` 里实现（参考 `aicontent/controller/Admin.php`：判 `session('admin_auth') === '1'` 且 `session('admin_info')` 非空；POST 用 `hash_equals` 比对会话内 CSRF 令牌）。
- 子管理员权限同理不会自动继承，插件页要自己收敛。
- 全局 `AdminCsrf` 只在 `security_csrf_admin='1'` 时做前置兜底拦截，豁免可在 `security_csrf_admin_exempt` 配；插件自己的登录/权限/令牌仍不可省。
- **写插件时把敏感动作放进 `controller/`，就等于放进公网**；上线前把 `/addons/<name>/<controller>/<action>` 拿浏览器直接访问一次，验证是否 404/403 而不是执行成功。

### 4.2 控制器基类

```php
<?php
namespace addons\demo\controller;

use app\common\addon\Controller;

class Index extends Controller
{
    public function index()
    {
        return $this->fetch(); // 模板根 = addons/demo/view/
    }
}
```

`app\common\addon\Controller` 提供：`$this->request`、`$this->addon`、`_initialize()`（覆写时记得 `parent::_initialize()`）、`fetch($template, $vars)`（把 `view_path` 指到插件 `view/`，输出统一过 `view_filter` 钩子）、`assign()` / `success()` / `error()`。`$noNeedLogin` / `$noNeedRight` 只是插件自己的习惯命名，核心完全不读。

视图里可引用后台模板：`{extend name="admin@..." /}`、`{include file="admin@..." /}` 由 `resolveCrossModule()` 换算。

## 5. 静态资源与语言包：核心不搬，自己搬

- **静态资源**：常量 `MAC_ADDON_PATH_STATIC` 指向 `static/addons/`，但核心没有任何复制逻辑。插件 `assets/` 放那儿不会自动生效，需要自己在 `install()` / `enable()` 里复制（参考 `Aicontent::deployAssets()` + `copyDir()`，按 `filemtime` 增量覆盖），并在 `uninstall()` 里删掉 `static/addons/{name}`。
  注意 `static/addons/` 在本地安装屏蔽前缀清单里：**zip 包里不能带 `static/...` 条目**，静态资源只能由插件代码运行期复制出去。
- **语言包**：`All.php` 只加载 `app/lang/{语言}.php`，不碰 `addons/{name}/lang/`。要插件文案跟着语言走，在 `appInit()` 里自己 `Lang::load()`（从 `think_lang` cookie 取 locale，找不到回落 `zh-cn`/`en`）。界面语言集合见 `config/lang.php`。

## 6. 本地上传 zip 的安全闸门

入口 `Addon::local()`。流程与限制按代码顺序：

1. POST + `__token__`；文件只接受 zip，上限 10 240 000 字节（≈9.8 MB）。
2. 原始包落 `runtime/addons/<uniqid>.zip`，解压暂存 `runtime/addons/stage_<uniqid>/`。
3. `extractZipSafe()` 校验：
   - 没有 `ZipArchive` 类 → 直接返回 `zip_unavailable`；
   - 条目数 > 5000、单文件 > 10 MB、解压总大小 > 50 MB 任一击穿即拒绝；
   - 路径规范化 + zip-slip 检查（`normalizeZipEntryRelPath`）；
   - **黑名单目录前缀**：`application/ app/ config/ route/ static/ thinkphp/ extend/ vendor/ template/ public/ runtime/ addons/`；
   - **黑名单扩展名**：`phtml phar php3 php4 php5 php7 phps shtml asp aspx jsp`（普通 `.php` 不在黑名单，插件本来就要带 PHP 代码）；
   - **黑名单文件名**：`.htaccess .htpasswd .user.ini web.config`。
4. 读暂存目录 `info.ini` 拿 `name`，再过一次 `isValidName`。
5. 可选签名：包内既无 `package.manifest.json` 也无 `package.sig` → 默认放行（`skip`）；只放半个签名 → `sig_incomplete`；有完整签名但没配公钥 → `sig_pubkey_missing`。校验为 manifest 逐文件 sha256 `hash_equals`，盘上多出的文件也算失败，最后 `openssl_verify` SHA256。
6. 暂存目录必须有 `<Ucfirst(name)>.php` 主类文件，且 `addons/<name>/` 不能已存在（否则 `haved_err`，重装先卸载）。
7. 拿安装锁 → `rename` 暂存目录进 `addons/<name>` → `Service::check()` → **强制 `state=0`** → `install()` → `importsql()` → `refresh()`；任何异常递归删掉刚建好的目录并回滚。

## 7. 不要在插件里做的事

- 关闭 SSL 校验、写死密钥、往 `addons/` 之外的目录写文件。
- 用 `eval` / 动态拼函数名绕过屏蔽清单。
- 改核心 `auth.php`：升级会覆盖，也无法随包分发；插件要出现在左侧菜单属于合入核心的需求。
- 往 `template/`、`static/`、`app/` 里塞插件文件；后台 UI 改动只碰 `app/admin/view/`，插件自己的 view 在 `addons/{name}/view/`。
- 后台「应用」菜单在核心权限表里，与具体业务插件无关；插件入口推荐用 `info.ini` 的 `url` 指向插件后台页，或只做钩子增强。

## 8. 排障速查

| 现象 | 依据 |
| --- | --- |
| 本地上传报「未启用 zip」 | `php -m \| grep zip`；缺扩展时安装/卸载回滚都失败 |
| 点卸载报「备份失败」，插件没被删 | 备份 zip 是卸载前置条件；临时办法是手工删目录后触发一次 `refresh()` |
| 插件页 404 | `state` → 目录名正则 → 控制器文件名首字母 → `_initialize()` 是否抛错 |
| 钩子跑了但改动丢失 | 参数没写 `&` |
| 上传 zip 被判定含危险文件 | 命中目录/扩展名/文件名黑名单（尤其包内放了 `.htaccess` 或 `public/`） |
| 云市场目录一直空 | `maccms.addon_cloud.status` 必须为 `1`；`mock` / `catalog_url` 逐项核；验签公钥是空常量时目录返回 `error='signature'` |
