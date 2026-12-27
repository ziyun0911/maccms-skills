# MacCMS Skills

面向 [maccms12](https://github.com/ziyun0911/maccms12)（ThinkPHP 8 / PHP ≥ 8.0.2）影视内容管理系统的 AI Agent Skill，把插件、模板、接口、配置、运维安全五个方向的开发与排查经验整理成可直接调用的指令和参考文档。

格式遵循 [Agent Skills](https://agentskills.io/) 约定：一个技能目录，`SKILL.md` 是执行指令（含五方向路由），`references/` 是协议、清单和速查手册。

> 文中描述的是 maccms12 **当前代码树可核对的现状**，路径均相对站点根目录（docroot）。完整依据见 [maccms12 仓库](https://github.com/ziyun0911/maccms12) 的 `说明文档/` 手册；本技能只做提炼和跳转，有冲突以代码与手册为准。

## 运行环境基线

| 项 | 要求 |
| --- | --- |
| PHP | ≥ 8.0.2（本机验证 8.3.8），ThinkPHP 8.1.4 |
| 数据库 | MySQL 5.7 / 8.0+，表前缀 `mac_`，编码 `utf8mb4` |
| 必需扩展 | PDO、pdo_mysql、GD、curl、openssl、mbstring、xml |
| 可选扩展 | zip（插件包安装/卸载、xlsx 导入导出）、fileinfo、zlib |
| Web 服务器 | Apache / nginx / IIS 7+ / PHP 内置服务器 |

## 方向划分

技能目录 `skills/maccms-skills/`，`SKILL.md` 顶部方向索引按问题类型路由到对应章节与参考文档：

| 方向 | 适用场景 | 参考文档 |
| --- | --- | --- |
| §1 插件与扩展驱动 | 完整功能插件、服务商驱动、播放器/服务器/下载器注册表 | `addon-structure.md`、`addon-hooks-routing.md`、`extend-drivers.md` |
| §2 前台模板与标签 | 模板目录、楼层片段、`{maccms:xxx}` 标签、URL 生成、静态化 | `template-structure.md`、`tag-reference.md`、`url-and-static.md` |
| §3 接口对接、供数与采集 | 第三方对接、provide/RSS 供数、receive 入库、资源站采集 | `api-auth-and-format.md`、`provide-receive-collection.md` |
| §4 站点配置与后台运营 | 配置键定位与生效层级、后台菜单、内容共性、播放地址、多语言 | `config-layers.md`、`admin-operations.md` |
| §5 定时任务、缓存、日志与安全自检 | 计划任务、三层缓存、日志监控、上线前安全核对 | `timming-and-crontab.md`、`cache-and-log.md`、`security-checklist.md` |

各方向覆盖的能力：

- **§1 插件与扩展驱动**：插件包结构、`info.ini`、主类基类、`install.sql`、生命周期方法；6 个真实钩子插槽、参数引用语义、异常吞没规则、插件路由与安全闸门；七类驱动契约与新增步骤，播放器/服务器/下载器注册表机制。
- **§2 前台模板与标签**：模板目录与五个路径常量、PC/手机选择链、控制器→模板三级映射、缺页兜底；20 个标签、属性生效判定规则、`$maccms` 全局变量、三层标签缓存；`mac_url()` URL 出口、路由与伪静态、`Make` 静态生成与增量模式。
- **§3 接口对接、供数与采集**：五种鉴权（P / L / I / A / ADM）、JWT、限流与白名单；读取类/聚合出口返回格式、`mac_filter_tags()` 强制净化；provide 参数清单、receive 必填字段与门禁、`cjflag = md5(cjurl)` 约定。
- **§4 站点配置与后台运营**：配置三层结构（框架层/站点层/数据层）、`app/extra/` 回写机制与幂等补写；后台菜单地图、内容编辑共性、播放地址格式、破坏性动作清单；四层多语言机制与加一门语言的步骤。
- **§5 定时任务、缓存、日志与安全自检**：计划任务端点、四条调度判定、14 个执行文件、`exit` 截断与增量任务；三层缓存与键拼法、清除缓存口径、日志位置与命令行工具；后台权限模型、双令牌 CSRF、核心文件哈希闸门、拦截名单单一来源、现状缺口清单。

## Skill 结构

- `SKILL.md` — 执行指令（前置元数据、五方向行为准则、工作流程、骨架与速查）
- `references/` — 参考文档（协议细节、清单、对照手册）

```
.
├── README.md
└── skills/
    └── maccms-skills/
        ├── SKILL.md
        └── references/
            ├── addon-structure.md
            ├── addon-hooks-routing.md
            ├── extend-drivers.md
            ├── template-structure.md
            ├── tag-reference.md
            ├── url-and-static.md
            ├── api-auth-and-format.md
            ├── provide-receive-collection.md
            ├── config-layers.md
            ├── admin-operations.md
            ├── timming-and-crontab.md
            ├── cache-and-log.md
            └── security-checklist.md
```

## 使用

技能放在本仓库 `skills/` 目录下，供具备本地 Skill 加载能力的 AI 助手读取。任务命中上述场景时，先读 `SKILL.md` 定位方向章节，再按需打开对应 `references/`，并对照 maccms12 仓库 `说明文档/` 里的原始手册核实。

示例提示词：

```
帮我写一个 maccms12 插件，后台登录页换背景
```
```
这个资源站怎么配进采集规则，cjflag 怎么算
```
```
首页楼层改了数量不生效，帮我定位是哪条出数路径
```
```
上线前帮我过一遍安全自检清单
```

## 仓库内对应手册

| 方向 | 主要依据手册 |
| --- | --- |
| §1 插件与扩展驱动 | `说明文档/10-插件与扩展手册.md`、`app/data/addon/docs/` |
| §2 前台模板与标签 | `说明文档/04-前台模板与静态化手册.md`、`05-模板标签手册.md` |
| §3 接口对接、供数与采集 | `说明文档/06-接口与采集手册.md` |
| §4 站点配置与后台运营 | `说明文档/02-站点配置参考.md`、`03-后台操作手册.md`、`08-多语言手册.md` |
| §5 定时任务、缓存、日志与安全自检 | `说明文档/07-定时任务与运维手册.md`、`09-安全与权限手册.md`、`01-安装与升级手册.md` |

## 许可证

沿用仓库主许可证 Apache-2.0（见根目录 `LICENSE`）。
