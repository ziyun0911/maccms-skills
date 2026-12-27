---
name: maccms-addon-dev
description: >
    开发 maccms12 站点插件（addons/）与扩展驱动（app/common/extend/）。
    当用户要求新建/修改/排查 MacCMS 插件、钩子、控制器、配置页 schema，
    或新增上传/短信/支付/推送/UrlSend 等服务商驱动、播放器/服务器注册表时使用。
---

# MacCMS 插件与扩展驱动开发

maccms12 的插件系统是仓库**自实现**的（`app/common/addon/`），不依赖 v10 时代的 `karsonzhang/fastadmin-addons`；`think\Addons`、`think\addons\Route`、`Hook::listen()` 一类 v10 写法都不要照抄。

参考文档：
- [references/addon-structure.md](references/addon-structure.md)：包结构、命名约束、`info.ini`、生命周期、`install.sql`、配置读写（写代码前必读）
- [references/addon-hooks-routing.md](references/addon-hooks-routing.md)：6 个钩子插槽、参数与异常语义、插件路由、控制器鉴权、本地包安全闸门
- [references/extend-drivers.md](references/extend-drivers.md)：七类驱动契约、新增步骤、播放器/服务器/下载器注册表

## 行为准则

1. **不照抄 v10 插件写法**：本仓库没有 `fastadmin-addons`、没有 `bootstrap.js` 合并机制、没有 `get_addon_config()` 等旧函数；一律以 `app/common/addon/` 现有实现为准。
2. **代码位置不能错**：插件代码在仓库根 `addons/<name>/`；`app/data/addon/` 只放开发者文档，解压到那里后台列表看不见。
3. **敏感动作必须自带鉴权**：插件页面路由不经过后台登录态与 `auth.php` 权限校验；后台型控制器要在 `_initialize()` 里自己判登录、自己校验 CSRF。
4. **包里不带运行期数据**：`config.values.php`、安装后生成的静态资源副本、语言包加载产物都不打进发布包。
5. **结论要能核对**：涉及行为约定先看 `references/` 与仓库 `说明文档/10-插件与扩展手册.md`；写不出依据的句子不要写。
6. **不写注释进配置/代码产物**：`info.ini`、`config.values.php` 这类整文件回写的文件不能写注释；仓库自有代码已剥离注释，知识点写进文档。

## 工作流程

1. **分清扩展形态**：先判断需求属于哪一种（依据 `references/extend-drivers.md` §1）——
   - 一块完整功能（页面、接口、登录/社交增强）→ **插件** `addons/<name>/`；
   - 换一家服务商（OSS/七牛上传、短信、收银台、推送、UrlSend）→ **驱动** `app/common/extend/<flag>/`；
   - 加解析播放器 / 资源线路 / 下载方式 → **注册表** `app/extra/vodplayer.php` 等；
   - 接资源站 → **采集规则**（数据库，归 `maccms-api-integration` 技能）。
   没有第五种形态：模板主题不是插件，在 `template/` 下。
2. **收集需求**：插件/驱动名（小写字母数字下划线）、要挂的钩子、是否需要后台页面、是否建表、是否需要配置项。
3. **搭骨架**：按 `references/addon-structure.md` §2 建目录与主类；`info.ini` 的 `name` 对齐目录名。
4. **实现生命周期与钩子**：`install()` / `uninstall()` / `enable()` / `disable()`；钩子方法只实现现有插槽（`references/addon-hooks-routing.md` §2）。需要新插槽必须先把 `addon_hook()` 合进主库并登记，不能假设未合入的钩子存在。
5. **实现控制器与视图**：后台型控制器先过鉴权；静态资源、语言包由插件自己在 `appInit()` / `install()` / `enable()` 里部署加载，`uninstall()` 里清理。
6. **本地验证**：装（zip 或手工放目录）→ 启用 → 触发钩子/访问页面 → 停用 → 卸载 → 查表与静态资源是否清干净；再换自定义表前缀跑一遍 SQL。
7. **交付**：给出目录清单、安装/启用步骤、依赖的扩展（如 zip）与安全自检项。

## 插件骨架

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

## 关键约定

- **命名**：目录名 / 插件名匹配 `^[a-z][a-z0-9_]{0,31}$`；带中划线、大写字母、纯数字开头的目录会被彻底无视，后台不出现也不报错。主类文件名用 `ucfirst(name).php`（如 `Demo.php`）。
- **启用才生效**：装完强制 `state=0`，必须手动启用；只有 `state=1` 的插件参与钩子调度与插件 URL 访问。
- **钩子返回值被丢弃**：调度器最后返回传进来的原始 `$params`；想改字符串/数组内容，参数必须写 `&` 引用；对象（如 `Request`）属性改动直接可见。
- **异常被吞**：钩子抛任何 `Throwable` 都会被 `catch` 后记 `Log::error('[addon] hook … failed: …')`，页面照常返回；排错第一现场是 `runtime/log/`。
- **配置读取**：主类内 `$this->getConfig('字段名', '默认')`；读的是请求内缓存，改完文件要下一个请求才生效。
- **SQL**：`install.sql` 用 `__PREFIX__` 占位；不写注释行、不写存储过程/触发器；DDL 全部 `IF NOT EXISTS`。`install()` 里不要再跑一遍 `install.sql`（核心紧接着自动导入）。
- **卸载不删表不删数据**：`install.sql` 建的表、`upload/` 的文件全部保留；DROP 语句与资源清理必须写在 `uninstall()` 里。

## 排障速查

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

更多排障项见 `说明文档/10-插件与扩展手册.md` §13；安全边界见 `maccms-ops-security` 技能。
