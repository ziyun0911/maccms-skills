# MacCMS Skills

为 [maccms12](https://github.com/ziyun0911/maccms12)（ThinkPHP 8 / PHP ≥ 8.0.2）影视内容管理系统打造的 AI Agent Skills 合集。Skills 是打包好的指令与参考文档，用于扩展 AI 编程助手在本仓库上的开发、对接、配置与运维能力。

Skills 遵循 [Agent Skills](https://agentskills.io/) 格式，每个技能一个目录，含 `SKILL.md`（执行指令）与 `references/`（协议、清单、速查手册）。

> 本合集陈述的是 maccms12 **当前代码树可核对的现状**；文中路径均相对站点根目录（docroot）。完整依据见 [maccms12 仓库](https://github.com/ziyun0911/maccms12) 的 `说明文档/` 手册，技能里只做提炼与跳转，冲突时以代码与手册为准。

## 运行环境基线

| 项 | 要求 |
| --- | --- |
| PHP | ≥ 8.0.2（本机验证 8.3.8），ThinkPHP 8.1.4 |
| 数据库 | MySQL 5.7 / 8.0+，表前缀 `mac_`，编码 `utf8mb4` |
| 必需扩展 | PDO、pdo_mysql、GD、curl、openssl、mbstring、xml |
| 可选扩展 | zip（插件包安装/卸载、xlsx 导入导出）、fileinfo、zlib |
| Web 服务器 | Apache / nginx / IIS 7+ / PHP 内置服务器 |

## 可用 Skills

### maccms-addon-dev
开发站点插件（`addons/`）与扩展驱动（`app/common/extend/`）。由 AI 完成包结构设计、主类生命周期、钩子实现、控制器鉴权与配置页 schema。

适用场景：
- 给站点加一块完整功能（登录背景、AI 内容、社交模块等）
- 新增上传 / 短信 / 支付 / 推送 / 短信 /  UrlSend 等服务商驱动
- 排查「插件不生效 / 钩子没跑 / 插件页 404」

涵盖能力：
- 插件包结构、`info.ini`、主类基类、`install.sql`、生命周期方法
- 6 个真实钩子插槽、参数引用语义、异常吞没规则、插件路由与安全闸门
- 七类驱动的契约与新增步骤；播放器 / 服务器 / 下载器注册表机制

### maccms-template-dev
开发前台模板与模板标签。AI 完成目录结构、`{maccms:xxx}` 标签编写、URL 生成、静态化与缺页兜底。

适用场景：
- 新建或改版前台模板、楼层片段、组件
- 写标签取数、分页、分类字典、SEO 链接
- 排查「标签不出数 / URL 不对 / 静态文件没生成 / 改模板不生效」

涵盖能力：
- 模板目录与五个路径常量、PC/手机选择链、控制器→模板三级映射、缺页兜底
- 20 个标签、属性生效判定规则、`$maccms` 全局变量、三层标签缓存
- `mac_url()` URL 出口、路由与伪静态、`Make` 静态生成与增量模式

### maccms-api-integration
对接开放接口、对外供数、站外入库与主动采集。AI 完成鉴权核对、字段映射、供出口与入库门禁校验。

适用场景：
- 第三方客户端 / 站点对接 `api.php` 读取接口
- 把本站数据供出去（provide 聚合 / RSS），或把外部数据收进来（receive 入库）
- 配置资源站采集规则、排查采集 `code 9001`

涵盖能力：
- 五种鉴权（P / L / I / A / ADM）、JWT、限流与白名单
- 读取类 / 聚合出口返回格式、`mac_filter_tags()` 强制净化
- provide 参数清单、receive 必填字段与三道门禁、`cjflag = md5(cjurl)` 约定

### maccms-site-config
站点配置与后台运营。AI 协助定位配置键、判断生效层级、核对后台菜单与破坏性操作。

适用场景：
- 改某个站点开关、找不到对应后台入口、改了不生效
- 内容管理共性、分类与 `mid`、播放地址三段格式
- 多语言（界面语言 / 内容多语言 / 模板短语 / 前台短语包）配置

涵盖能力：
- 配置三层结构（框架层 / 站点层 / 数据层）、`app/extra/` 回写机制与幂等补写
- 后台菜单地图、内容编辑共性、播放地址格式、破坏性动作清单
- 四层多语言机制与加一门语言的步骤

### maccms-ops-security
定时任务、缓存、日志监控与安全部署自检。AI 协助排查计划任务不跑、缓存不失效、暴露面与权限风险。

适用场景：
- 配置 crontab、排查计划任务截断 / 不执行 / 无并发锁
- 「改了数据页面不变」的缓存定位、日志与监控
- 上线前安全自检：登录、权限、CSRF、内部文件拦截、免登录口令入口

涵盖能力：
- 计划任务端点、四条调度判定、14 个执行文件、`exit` 截断与增量任务
- 三层缓存与键拼法、清除缓存口径、日志位置与命令行工具
- 后台权限模型、双令牌 CSRF、核心文件哈希闸门、拦截名单单一来源、现状缺口清单

## Skill 结构

每个 Skill 包含：

- `SKILL.md` — AI Agent 的执行指令（前置元数据、行为准则、工作流程、骨架与速查）
- `references/` — 参考文档（协议细节、清单、对照手册）

```
.
├── README.md
└── skills/
    ├── maccms-addon-dev/
    │   ├── SKILL.md
    │   └── references/
    │       ├── addon-structure.md
    │       ├── addon-hooks-routing.md
    │       └── extend-drivers.md
    ├── maccms-template-dev/
    │   ├── SKILL.md
    │   └── references/
    │       ├── template-structure.md
    │       ├── tag-reference.md
    │       └── url-and-static.md
    ├── maccms-api-integration/
    │   ├── SKILL.md
    │   └── references/
    │       ├── api-auth-and-format.md
    │       └── provide-receive-collection.md
    ├── maccms-site-config/
    │   ├── SKILL.md
    │   └── references/
    │       ├── config-layers.md
    │       └── admin-operations.md
    └── maccms-ops-security/
        ├── SKILL.md
        └── references/
            ├── timming-and-crontab.md
            ├── cache-and-log.md
            └── security-checklist.md
```

## 使用

技能放在本仓库 `skills/` 目录下，供具备本地 Skill 加载能力的 AI 助手读取。当任务命中上述场景时，先读对应 `SKILL.md`，再按需打开 `references/` 与 maccms12 仓库 `说明文档/` 中的原始手册核对。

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

| 技能 | 主要依据手册 |
| --- | --- |
| maccms-addon-dev | `说明文档/10-插件与扩展手册.md`、`app/data/addon/docs/` |
| maccms-template-dev | `说明文档/04-前台模板与静态化手册.md`、`05-模板标签手册.md` |
| maccms-api-integration | `说明文档/06-接口与采集手册.md` |
| maccms-site-config | `说明文档/02-站点配置参考.md`、`03-后台操作手册.md`、`08-多语言手册.md` |
| maccms-ops-security | `说明文档/07-定时任务与运维手册.md`、`09-安全与权限手册.md`、`01-安装与升级手册.md` |

## 许可证

沿用仓库主许可证 Apache-2.0（见根目录 `LICENSE`）。
