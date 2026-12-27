---
name: maccms-ops-security
description: >
    maccms12 定时任务、缓存、日志监控与安全部署自检。当用户配置 crontab、排查计划任务
    不跑/截断/无并发锁、定位缓存不失效、查日志与监控，或上线前核对登录、权限、CSRF、
    内部文件拦截、免登录口令入口等风险时使用。
---

# MacCMS 定时任务、缓存、日志与安全自检

计划任务由后台规则驱动 `api.php/timming/*`；缓存分列表标签、分类字典、整页 HTML 三层；安全边界集中在登录态、权限组、CSRF、核心文件哈希闸门与内部目录/后缀拦截。

参考文档：
- [references/timming-and-crontab.md](references/timming-and-crontab.md)：计划任务端点、四条调度判定、14 个执行文件、`exit` 截断与并发锁、增量口径
- [references/cache-and-log.md](references/cache-and-log.md)：三层缓存与键拼法、清除缓存口径、日志位置、监控告警与命令行工具
- [references/security-checklist.md](references/security-checklist.md)：登录与会话、权限模型、双令牌 CSRF、哈希闸门、拦截名单单一来源、现状缺口清单

## 行为准则

1. **计划任务不按系统 cron 周期自动触发**：系统按上次执行时间 + 配置间隔判断是否该跑；不打端点就不会有任何自动动作。
2. **不假设命令行/API 入口有独立鉴权**：`api.php/timming/*` 与多个 `command.php/*` 命令省略登录检查；URL 暴露面必须用 Web 服务器规则或口令收敛。
3. **改缓存口径先分清是哪一层**：模板编译缓存、业务列表缓存、整页 HTML 缓存，处置方式不同（见 `references/cache-and-log.md`）。
4. **安全结论以代码现状为准**：技能里标注的「现状缺口」随版本可能变化；上线前逐条核对当前代码与 `说明文档/09-安全与权限手册.md`。
5. **口令/密钥不写进交付文档**：只写键名与去哪填。

## 工作流程

### 排障：计划任务不跑 / 截断 / 不并发

1. 确认入口可达：`GET api.php/timming/index`（或带 `?name=`），HTTP 200 只是端点活着，不代表任务跑了。
2. 核对四条调度判定：站点未关闭、任务 `status=1`、间隔到点、执行文件存在；任一不过直接跳过。
3. 看 `runtime/log/` 与任务日志；每个执行方法跑完 `exit`，API 单进程递归翻页，截断多为超时/分页/未续跑。
4. 并发：多个任务在同一轮串行执行；进程内锁按任务名，跨进程/跨机依赖数据库锁；多次命中不重复跑。
5. 增量任务用 `ac2=nomake/day`，不要全量反复跑。

### 排障：改了数据页面不变

1. 改的是 `.html` → 清 `runtime/temp/` 编译缓存。
2. 列表/详情取不到新数据 → 业务列表/详情缓存（改 `cache_flag` 或临时 `cache_core=0` 验证）。
3. 整页还是旧 HTML → 整页 HTML 缓存（`app.cache_page=1` 时生效）。
4. 静态化站点 → 静态文件需重生成。

### 上线安全自检

1. 登录：后台入口改名/隐藏、口令强度、会话与 Cookie 属性、登录失败限流。
2. 权限：超管之外的账号逐页核对权限组；高危动作（数据库、update、批量播放器、站群）只留运维本人。
3. CSRF：确认 `security_csrf_admin=1`；豁免名单最小化；`__token__` 与 JWT 双令牌口径核对。
4. 暴露面：`app/`、`runtime/`、`vendor/`、`composer.json` 等内部目录与敏感后缀在 Apache/nginx/IIS 三层规则里都被 deny。
5. 免登录口令入口：开放接口白名单、入库口令、监控 cron token、JWT 密钥、回调免鉴权动作逐项核对。

## 关键约定

- **计划任务端点无鉴权**：`timming/index` 不校验登录；`monitor/cron` 用 `monitor.cron_token`（GET `?token=`）。
- **任务配置落 `app/extra/timming.php`**：`status/interval/tasks[]`；`tasks[].file/name/status/interval/param`。
- **缓存总闸**：`app.cache_core`（`'0'` = 不读不写，直查库）；各层 TTL 由 `cache_time` / `cache_time_page` 等控制。
- **日志**：`runtime/log/` 按日分文件；`runtime/` 不可被 Web 直接访问。
- **核心文件哈希闸门**：后台 `Base.php` 启动先对核心文件算哈希，不符直接白页；改核心代码前先备份，改完同步闸门（见安全清单）。

## 排障速查

| 现象 | 先查 |
| --- | --- |
| 任务一直不跑 | 端点有没有被定时打；任务 `status`；间隔；执行文件存在；站点是否关闭 |
| 跑到一半停 | 超时/内存；单批大小 `app.makesize`；API 入口 `info()` 单批 999；未续跑增量 |
| 两个进程同时跑同一任务 | 跨进程/跨机锁口径；进程内锁不挡外部进程 |
| 改数据前台不变 | 按上面四层缓存顺序定位；接口结果缓存同口径 |
| 后台整站白页 | 核心文件哈希闸门不过（改过 `Update.php` 等核心文件） |
| 访问后台跳安装页 | `app/data/install/install.lock` 是否存在 |
| 登录后回登录页 | 会话/Cookie 域与 SameSite；反向代理是否丢 scheme |
| 监控告警收不到 | `push` 驱动配置、`monitor` 开关、`monitor.cron_token` |

更多见 `说明文档/07-定时任务与运维手册.md`、`09-安全与权限手册.md`。
