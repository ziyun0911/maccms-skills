# 插件包结构、命名与生命周期

本文提炼自 `说明文档/10-插件与扩展手册.md` §2–§5 与 `app/data/addon/docs/addon-developer.md`。路径相对站点根目录。

## 1. 目录与命名约束

- 安装位置：站点根 `addons/<name>/`，常量 `MAC_ADDON_PATH`；助手函数用 `root_path('addons')` 拼路径。
- 命名空间 `addons\` 已在 `composer.json` 按 PSR-4 映射到该目录，**新装插件不需要 `composer dump-autoload`**。
- 目录名 / 插件名必须匹配 `^[a-z][a-z0-9_]{0,31}$`（`AddonSecureInstaller::isValidName`）。扫描用稍宽的 `^[a-z][a-z0-9_]*$`；带中划线、大写字母、纯数字开头的目录会被彻底无视。
- 主类名由 `addon_class()` 推断：依次试 `addons\<name>\<Ucfirst(name)>`、全小写、下划线转驼峰，取第一个 `class_exists` 的。新插件统一用 `ucfirst(name).php`。
- 主类必须继承 `app\common\addon\Addon`；插件名从类的命名空间第二段反推，放错目录会拿到空名字。

## 2. 最小包结构

```
addons/mytool/
├── info.ini                 # 必需，缺了 addon_info() 返回空数组
├── Mytool.php               # 必需，主类（本地上传还专门校验这个文件存在）
├── config.php               # 可选，配置页字段 schema
├── config.values.php        # 可选，程序生成的值文件，别手改、别打进包
├── install.sql              # 可选，安装时执行
├── controller/              # 可选，插件自己的页面/接口
├── model/  service/  view/  lang/  assets/   # 可选，插件自定义
└── static/                  # 可选，随包带的静态资源（运行期由插件自己部署）
```

参照内置三个插件：`adminloginbg`（最小钩子）、`aicontent`（配置 / SQL / 控制器 / 模型 / 视图 / 语言包 / 静态资源部署）、`socialws`（多钩子 + 控制器）。

## 3. `info.ini`

读法：`@parse_ini_file($file, false, INI_SCANNER_TYPED)`，**不解析分节**；值里出现 `= [ ] " ; #` 需要加引号。

| 键 | 说明 |
| --- | --- |
| `name` | 与目录名一致；读取时会被强制覆写成目录名 |
| `state` | **唯一开关**：缺省 `0`；只有 `1` 才注册钩子、才能访问插件页面 |
| `version` | 升级比对、云市场列表，字符串 |
| `title` / `intro` / `author` / `website` / `image` / `url` | 只用于后台列表展示，程序不解释 |
| `install` | 不来自文件：`info.ini` 读成功即硬置 `1`，表示包已就位 |
| `config` | 装完回填；有没有 `config.php` 决定列表页是否显示「设置」 |

**写回会丢注释**：启停插件时 `addon_save_info()` 用 `key = value` 逐行重生成整个文件，分节、注释、数组/对象值一律丢失。不要在 `info.ini` 里写说明文字。

## 4. 主类基类提供的成员

| 成员 | 说明 |
| --- | --- |
| `$info` | 构造时从 `info.ini` 合并 |
| `$addon_path` / `$addon_dir` | `root_path('addons') . {name} . DS`（单数 `addon_path`，v10 文档写的 `addons_path` 不存在） |
| `getName()` | 从命名空间第 2 段取小写插件名 |
| `getInfo($name = null)` | 取整个 `info` 或单个键 |
| `getConfig($name = null, $default = null)` | 转 `addon_config()` |
| `install()` / `uninstall()` | 默认 `return true`，可覆写 |

`enable()` / `disable()` / `upgrade()` 不在基类里，由 `Service::enable()` / `disable()` 用 `method_exists()` 探测；写了就必须在返回 `false` 时自己已经清理好，否则启停被判失败。

## 5. 生命周期：谁调什么

| 动作 | 调用顺序 |
| --- | --- |
| 本地 zip 安装 | `check()` 主类必须存在 → `install()` → 有 `install.sql` 才执行 → `refresh()`；异常整目录清空回滚 |
| 卸载 | 主类存在则调 `uninstall()` → 递归删除 `addons/<name>/` 目录 → `reset()` + `refresh()`；删之前先打 zip 备份到 `runtime/addons/backup/`，备份失败即中止 |
| 启用 / 停用 | 实例化主类，`enable()`/`disable()` 返回 `false` 则抛异常 → 写 `state` 并重写 `info.ini` → `AddonManager::reset()` → `refresh()` 重写登记表 + 删缓存 |
| 保存配置 | 渲染并保存配置页 schema，值落 `config.values.php` |

三条结论：

1. **表结构清理不会被自动做**。核心只删目录，DROP 语句必须写在 `uninstall()` 里。
2. **安装后是禁用态**（本地安装强制 `state=0`），必须手动启用；不要假设 `install()` 执行时钩子已经在跑。
3. `install()` 之后核心紧接着 `Service::importsql()`，所以 `install()` 里自己再跑一遍 `install.sql` 是重复执行——只有全靠 `CREATE TABLE IF NOT EXISTS` 才不出错。

## 6. `install.sql` 口径

- 前缀占位：`__PREFIX__` 替换为 `config('database.connections.mysql.prefix')`（本站 `mac_`）。
- 按 `;` 切句、`trim`、跳过空串后逐条 `Db::execute()`。
- **没有**注释剥离、**没有** `INSERT` → `INSERT IGNORE` 改写、**没有** `DELIMITER` 支持。
- 不要写 `-- xxx` / `/* xxx */` 注释行；不要写存储过程 / 触发器；每条语句必须完整、独立、可重跑（配 `IF NOT EXISTS`）。

```sql
CREATE TABLE IF NOT EXISTS `__PREFIX__demo_item` (
  `item_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `item_name` varchar(100) NOT NULL DEFAULT '',
  `item_time` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`item_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

卸载示例（前缀从配置取）：

```php
public function uninstall(): bool
{
    $pre = (string) config('database.connections.mysql.prefix');
    \think\facade\Db::execute('DROP TABLE IF EXISTS `' . $pre . 'demo_item`');
    $dir = ROOT_PATH . 'static' . DS . 'addons' . DS . 'demo';
    if (is_dir($dir)) { /* 自行递归删除 */ }
    return true;
}
```

## 7. 配置页 schema（`config.php`）

`config.php` 返回**索引数组**，每项字段：

| 字段 | 含义 |
| --- | --- |
| `name` | 字段名，必须 `^[a-zA-Z_][a-zA-Z0-9_]*$`，也是存进 `config.values.php` 的键 |
| `title` | 表单标签；留空时用 `name` |
| `type` | 只允许 13 个：`string text number datetime array checkbox radio select selects image images file files bool`，写别的直接报「类型错误」 |
| `content` | 选项字典（`radio/select/selects` 用它校验取值合法性） |
| `value` | 默认值；运行时被 `config.values.php` 覆盖 |
| `rule` | 只识别里面有没有 `required`，其它 TP 校验规则不生效 |
| `msg` `tip` `ok` `extend` | 展示 / 透传给模板 |

保存时：`checkbox`、`selects` 多值 `implode(',')` 成字符串；`array` 收 JSON 文本；`bool` 归一 `'1'/'0'`；单值上限 65535 字节。

读取：

```php
$cfg  = $this->getConfig();               // 主类内，name => value
$val  = $this->getConfig('api_key', '');  // 单键 + 默认值
$cfg  = addon_config('demo');             // 全局函数
$rows = addon_full_config('demo');         // 完整 schema 数组
```

读的是请求内缓存（`$GLOBALS['__addon_config_cache']`），改完文件要下一个请求才生效。**打包发布时不要带 `config.values.php`**。

## 8. 登记表 `app/extra/addons.php`

`Service::refresh()` 每次启停 / 装 / 卸 / 存配置都整文件重生成：

```php
return [
    'autoload' => true,   // 恒为 true
    'hooks'    => [ 'app_init' => ['aicontent'] ],
    'route'    => [],     // 恒为空（历史遗留）
];
```

- `hooks` 来自反射：把每个**已启用**插件主类的 public 方法名转 snake_case，排除静态方法、基类自带方法、`install/uninstall/enable/disable/upgrade` 五个生命周期方法。
- 全仓没有代码读 `config('addons')`：钩子是否生效取决于「`state=1` + 主类有同名方法」，`AddonManager` 每次请求现场反射。
- 改主类钩子方法后下一个请求就认，**不需要** refresh 或重新启用。
- 手工编辑这个派生文件会被下一次 `refresh()` 覆盖。
