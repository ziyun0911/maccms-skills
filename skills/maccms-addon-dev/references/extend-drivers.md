# 扩展驱动与注册表

本文提炼自 `说明文档/10-插件与扩展手册.md` §10–§11。

## 1. 四种扩展形态先分清

| 形态 | 代码位置 | 怎么被发现 | 后台入口 | 落盘产物 |
| --- | --- | --- | --- | --- |
| 插件（addon） | 根 `addons/<name>/` | 目录扫描 + 钩子登记表 `app/extra/addons.php` | 应用 →「本地应用」 | 纯文件；只有带 `install.sql` 时才写库 |
| 驱动（extend） | `app/common/extend/<flag>/Xxx.php` | `mac_extends_list()` 目录扫描，**没有注册表** | 网站参数各子页下拉框 | 站点配置 `app/extra/maccms.php` 对应分区 |
| 注册表类（播放器/服务器/下载方式） | `app/extra/vodplayer.php`、`vodserver.php`、`voddowner.php` | 后台直接 `config()` 读文件，**无数据库表** | 基础数据 → 播放器/服务器/下载器管理 | 注册表文件 +（仅播放器）`static/player/<from>.js` |
| 采集规则 | 数据库 | 后台 CRUD | 采集 → 规则管理 | 库表 |

模板主题不是插件，在 `template/` 下，由「模板管理」页和 `app/extra/mctheme.php` 管。

## 2. 七类驱动现状

发现机制只有一条：`mac_extends_list($flag)` 对 `app/common/extend/<flag>/*.php` 做非递归 `glob`，逐个 `new`。列表标签取语言键 `admin/extend/<flag>_<小写类名>`，没有译文就用类的 `$name` 属性；存在 `app/admin/view/extend/<flag>/<小写类名>.html` 时其渲染结果拼进 `ext_html`（可选配置表单）。

| flag | 现有类 | 调用方 | 配置落点 |
| --- | --- | --- | --- |
| `editor` | Ckeditor、Kindeditor、Tinymce、Ueditor、Umeditor | 性能优化页 | `app.editornum` |
| `upload` | Alibaba、Ftp、Qiniu、S3、Uomg、Upyun、Weibo | 附件参数配置 | `upload` |
| `pay` | Alipay、Codepay、Epay、Jeepay、Weixin、Zhapay | 下单 / 支付回调 | `pay` |
| `email` | Phpmailer | 邮件配置 | `email` |
| `sms` | Aliyun、Qcloud | 短信配置 | `sms` |
| `push` | Dingtalk、PushHttp、Serverchan、Telegram、Webhook、Wecom | 监控告警与 Web 推送 | `push`、`monitor` |
| `urlsend` | Baidu、Baidufast | 推送提交 | `urlsend` |

`push` 与 `urlsend` 不走动态实例化路径时，也可被直接按类名调用（如 `PushHttp::guardUrl()` 的 SSRF 守卫）。

## 3. 新增一个驱动的四步

1. **放文件**：`app/common/extend/upload/Myservice.php`，命名空间 `app\common\extend\upload`，类名与文件名一致。
2. **声明属性与方法**：至少给 `public $name = 'Myservice';`（决定下拉框文字）和 `$ver`；再实现该 flag 约定的方法——方法名由调用方写死，抄同类现有实现最快：
   - `editor`：`front()` / `back()`
   - `push`：`submit($title, $content, $context, $config)`
   - `upload`：`submit($file_path)`
   - `urlsend`：`send()`
3. **配置表单（可选）**：加 `app/admin/view/extend/upload/myservice.html`（文件名必须全小写）。
4. **中文标签（可选）**：在 `app/lang/zh-cn.php` 加 `admin/extend/upload_myservice`；不加就显示 `$name`。

**没有注册步骤、没有开关、不写任何登记表**——文件一进目录就出现在下拉里，删文件就消失。选择结果存在站点配置里，换驱动是改配置，不是改代码。

### 3.1 上传驱动的坑

`app/common/model/Upload.php` 的分支：

| `upload.remote` / 模式值 | 实际走 |
| --- | --- |
| `2` | `extend\upload\Upyun` |
| `3` | `extend\upload\Qiniu` |
| `4` | `extend\upload\Ftp` |
| `5` | `extend\upload\Weibo` |
| 其它非本地值 | `new app\common\extend\upload\<Ucfirst(驱动名)>` 再 `submit()` |

- 返回的 URL 里 `http:` / `https:` 会被改写成 `mac:` 协议前缀交给播放器统一处理；排查「图片地址奇怪」先想到这里。
- `Alibaba`、`S3`、`Uomg` 没有被模式号绑定，只能靠驱动名直接指定；`Alibaba` 直接调 `curl_init()`，缺 curl 扩展时不会给友好提示。

## 4. 播放器 / 服务器 / 下载器：注册表而非插件

三个后台页对应控制器 `Vodplayer.php`、`Vodserver.php`、`Voddowner.php`，共用「控制器 `_pre` = 配置文件名」的老写法：列表页直接 `config('vodplayer')` 读文件，库里没有对应表，也没有模型类。

| 项 | 播放器 | 服务器 / 下载器 |
| --- | --- | --- |
| 注册表 | `app/extra/vodplayer.php` | `app/extra/vodserver.php`、`voddowner.php` |
| 保存动作 | 写注册表**且**把代码体写到 `static/player/<from>.js`（新增/编辑/复制成对写） | 只写注册表 |
| `from` 约束 | 纯数字自动补下划线；含 `.` `/` `\` 直接拒绝（要拼进文件名） | 无 js 文件，不受此约束 |
| 排序 | 保存前按 `sort` 倒序 `array_multisort` | 同 |

前端实际读两份生成的 JS：

- `static/js/playerconfig.js` 的 `//参数开始 //参数结束` 块 ← 网站参数「播放器参数配置」保存时写入 `MacPlayerConfig = {play 分区}`。
- 同文件 `//缓存开始 //缓存结束` 块 ← 后台「清除数据」等路径重生成 `player_list / downer_list / server_list` 三份 JSON。该块只有目标文件存在才写；文件缺失时去读 `playerconfig.js.bak`，读不到静默跳过——播放器列表改了不生效，先确认这两份文件。

前台页面按 `MAC_PATH.'static/js/playerconfig.js?t=…'` 加载，改完要清运行时缓存并强刷浏览器。批量维护走 `BatchPlayer`（应用 →「批量播放器管理」），同样用 `mac_arr2file` 整文件回写 `vodplayer.php`。

## 5. 常被当成「扩展」的其它东西

- **模板主题**：`template/<主题>/`，注册表 `app/extra/mctheme.php`；云端主题下载走 `TemplateCloudService`（有内置验签公钥，同样依赖 `ZipArchive`）。
- **采集规则 / 资源站**：自定义规则与「自定义接口」在数据库；资源站节点表 `mac_cj_node`；站外入库字段映射与门禁见 `maccms-api-integration` 技能。
- **`.wpm` 模板包**：全仓代码零处引用，后台没有导入入口，只是随包历史素材，别指望自动生效。
