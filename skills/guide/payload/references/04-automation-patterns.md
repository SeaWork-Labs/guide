# 04 — 定时任务与工作流配置指南

> **版本**：v1.4 (2026-10-28) — 4.6b 补企微推送；4 处「自动化设置」统一为「定时任务设置」
> **目标**：把重复操作沉淀为定时任务
> **适用**：使用 `automation_update` 工具创建/管理定时任务

> 📛 **术语说明**：5.5.4 起官方将「自动化」统一更名为「**定时任务**」，本文档已跟随新术语；文件名保留 automation 旧称仅作历史标识。

---
## 问题诊断决策树

```
定时任务不执行？
    │
    ▼
[1] 检查状态
    ├── status 是 "PAUSED"？ → 改成 "ACTIVE"
    └── status 是 "ACTIVE" → 继续排查 ▶

[2] 检查时间
    ├── rrule 写对了吗？→ 用在线 RRULE 验证器检查
    ├── BYHOUR 是 UTC 还是本地时间？→ 确认时区
    ├── validFrom/validUntil 过了有效期？
    └── 刚创建需要等几分钟 → 调度器有轮询间隔

[3] 检查执行记录
    ├── automation_runs 表有记录吗？
    ├── 有记录但输出不对 → 改 prompt
    └── 无记录 → 检查 cwds（工作目录）是否存在

[4] 检查模型配置
    ├── modelId 指定的模型还可用吗？
    └── 没有指定 → 使用默认模型
```

---
## 4.1 定时任务类型速查

| 类型 | scheduleType | 适用场景 | 示例 |
|------|-------------|---------|------|
| 循环执行 | `"recurring"` | 每日/每周/每月定时任务 | 每日邮件摘要、每周报告 |
| 一次性 | `"once"` | 单次延迟执行 | 明天下午3点提醒开会 |

---
## 4.2 定时任务配置结构

```json
{
  "name": "任务名称",
  "prompt": "要执行的任务描述（保持自给自足，不依赖交互）",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYHOUR=9;BYMINUTE=0",
  "cwds": "工作目录（逗号分隔多个）",
  "status": "ACTIVE",
  "modelId": "使用的模型ID（可选，不填用默认）",
  "modelIsThinking": false,
  "validFrom": "2026-03-18",
  "validUntil": "2026-03-22"
}
```

**⚠️ 创建前检查清单：**
```
□ prompt 是否自给自足？（不依赖与用户交互）
□ rrule 时间是否正确？（注意时区）
□ cwds（工作目录）是否存在？
□ status 是否设为 "ACTIVE"？
□ 如是一次性任务，用 scheduleType="once" + scheduledAt
□ 如是循环任务，用 scheduleType="recurring" + rrule
```

---
## 4.3 RRULE 语法速查

### 4.3.1 基础规则

| 规则 | 说明 | 示例 |
|------|------|------|
| `FREQ=DAILY` | 每天 | `FREQ=DAILY;BYHOUR=9;BYMINUTE=0` |
| `FREQ=HOURLY` | 每小时 | `FREQ=HOURLY;BYMINUTE=0` |
| `FREQ=WEEKLY` | 每周 | `FREQ=WEEKLY;BYDAY=MO` |
| `FREQ=MONTHLY` | 每月 | `FREQ=MONTHLY;BYMONTHDAY=1` |
| `FREQ=YEARLY` | 每年 | `FREQ=YEARLY;BYMONTH=1;BYMONTHDAY=1` |

> 5.4.0 起定时任务支持**每月多日期执行**：`BYMONTHDAY` 逗号分隔多个日期，如 `FREQ=MONTHLY;BYMONTHDAY=1,15,28;BYHOUR=9;BYMINUTE=0`（每月 1/15/28 号 9 点执行）。

### 4.3.2 BYDAY 星期对照

| 缩写 | 全称 |
|------|------|
| MO | 周一 Monday |
| TU | 周二 Tuesday |
| WE | 周三 Wednesday |
| TH | 周四 Thursday |
| FR | 周五 Friday |
| SA | 周六 Saturday |
| SU | 周日 Sunday |

### 4.3.3 常用组合模板

```json
// 每天9:30执行
{"scheduleType": "recurring", "rrule": "FREQ=DAILY;BYHOUR=9;BYMINUTE=30"}

// 工作日（周一到周五）每天9:00
{"scheduleType": "recurring", "rrule": "FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=9;BYMINUTE=0"}

// 每周一、三、五9:00执行
{"scheduleType": "recurring", "rrule": "FREQ=WEEKLY;BYDAY=MO,WE,FR;BYHOUR=9;BYMINUTE=0"}

// 每月1号8:00执行
{"scheduleType": "recurring", "rrule": "FREQ=MONTHLY;BYMONTHDAY=1;BYHOUR=8;BYMINUTE=0"}

// 每小时执行一次
{"scheduleType": "recurring", "rrule": "FREQ=HOURLY;BYMINUTE=0"}

// 工作日（周一到周五）每小时执行
{"scheduleType": "recurring", "rrule": "FREQ=HOURLY;BYDAY=MO,TU,WE,TH,FR"}

// 有效期：3月18日到3月22日
{"validFrom": "2026-03-18", "validUntil": "2026-03-22"}

// 每季度第一天 9:00（1月1日、4月1日、7月1日、10月1日）
{"scheduleType": "recurring", "rrule": "FREQ=MONTHLY;BYMONTH=1,4,7,10;BYMONTHDAY=1;BYHOUR=9;BYMINUTE=0"}
```

### 4.3.4 RRULE 常见错误

| 错误写法 | 正确写法 | 说明 |
|---------|---------|------|
| `BYDAY=Monday` | `BYDAY=MO` | 必须用双字母缩写 |
| `BYHOUR=9:30` | `BYHOUR=9;BYMINUTE=30` | 时间分两个字段 |
| `FREQ=WEEKLY;BYDAY=MO-FR` | `FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR` | WEEKLY不能BYDAY=多天范围，用DAILY |
| `BYMONTH=Jan` | `BYMONTH=1` | 月份用数字 |

---
## 4.4 拿来即用定时任务模板

> 以下 6 个模板可直接复制使用，只需修改 prompt 中的具体参数（如邮箱、关键词、时间），不需要理解 RRULE 语法。

### 模板 1：每日晨报（信息聚合）

```json
{
  "name": "每日晨报",
  "prompt": "聚合以下内容生成今日晨报：\n1. 天气：查询当前城市今日天气（温度/空气质量/是否适合外出）\n2. 日程：查看今日日历事件\n3. 邮件：检查最近12小时未读邮件，标出需要回复的\n4. 待办：列出今日到期的待办事项\n输出格式：\n## 今日晨报（{日期}）\n### 🌤️ 天气\n### 📅 日程\n### 📧 邮件（X 封未读）\n### ✅ 待办\n按优先级排列，需要决策的标⚠️",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYHOUR=7;BYMINUTE=30",
  "status": "ACTIVE"
}
```

### 模板 2：定时提醒（单次/周期）

```json
{
  "name": "每周五提交周报提醒",
  "prompt": "提醒用户：现在是周五下午4点，请在下班前提交本周周报。周报模板：\n1. 本周完成\n2. 下周计划\n3. 需要支持\n4. 风险项",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=WEEKLY;BYDAY=FR;BYHOUR=16;BYMINUTE=0",
  "status": "ACTIVE"
}
```

### 模板 3：周期巡检（健康检查）

```json
{
  "name": "WorkBuddy 环境巡检",
  "prompt": "运行环境诊断：\n1. 检查代理状态（curl http://127.0.0.1:51103/health）\n2. 检查各连接器连接状态\n3. 检查最近错误日志\n如有异常，输出异常项和建议修复操作；如无异常，输出'环境正常'。",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYHOUR=9;BYMINUTE=0",
  "status": "ACTIVE"
}
```

### 模板 4：文件监控（变更检测）

```json
{
  "name": "工作区文件变更监控",
  "prompt": "检查工作目录中最近24小时内被修改的文件：\n1. 列出被修改的文件路径和修改时间\n2. 标记出 >1MB 的大文件变更\n3. 标记出配置文件（.json/.yaml/.toml）变更\n输出格式：Markdown 表格，按修改时间倒序",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYHOUR=18;BYMINUTE=0",
  "cwds": "D:/workstore",
  "status": "ACTIVE"
}
```

### 模板 5：数据同步（定时拉取）

```json
{
  "name": "股票每日收盘数据",
  "prompt": "使用 westock-data 查询以下股票今日收盘数据：\n- 持仓股票列表（需用户指定）\n输出内容：股票代码/名称/收盘价/涨跌幅/成交量\n格式：Markdown 表格\n如有涨跌幅超过 ±5% 的标⚠️",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=16;BYMINUTE=0",
  "status": "ACTIVE"
}
```

### 模板 6：定时汇报（周期总结）

```json
{
  "name": "每周工作总结",
  "prompt": "生成本周工作总结：\n1. 本周完成的任务（从对话历史和文件变更推断）\n2. 本周创建/修改的文件统计\n3. 时间分配分析\n4. 下周建议关注的重点\n输出格式：\n## 周报（{起始日期} ~ {结束日期}）\n### 📋 完成任务\n### 📁 文件变更\n### ⏱️ 时间分析\n### 🎯 下周建议",
  "mode": "create",
  "scheduleType": "recurring",
  "rrule": "FREQ=WEEKLY;BYDAY=FR;BYHOUR=17;BYMINUTE=0",
  "status": "ACTIVE"
}
```

---

## 4.4b 模板使用说明

```
使用方法：
1. 选择最接近你需求的模板
2. 复制整个 JSON
3. 修改 prompt 中的具体内容（名称/关键词/时间等）
4. 修改 rrule 中的触发时间（BYHOUR/BYMINUTE/BYDAY）
5. 发给 AI 说"用这个配置创建定时任务"

注意：
- cwds（工作目录）字段按需添加，不填默认当前目录
- 时间使用系统本地时间
- 模板中的 prompt 仅供参考，可按需调整
```

---
## 4.5 Prompt 编写规范

### 必须包含的四大要素

```
1. 明确的任务目标：
   "查看邮箱最近24小时的邮件"
   （而不是"处理邮件"）

2. 使用的工具/技能：
   "使用邮箱连接器"
   （让AI知道用什么工具）

3. 输出格式要求：
   "生成Markdown表格，包含发件人、主题、时间、重要性"
   （不给格式就会随意输出）

4. 边界约束：
   "只统计最近24小时，超过24小时的不计入"
   "如果某类数据为空，输出'无'而不是省略该部分"
```

### 编写检查清单

```
□ 任务是自给自足的吗？（不依赖用户交互）
□ 输出格式是否明确？（Markdown/表格/JSON/纯文本？）
□ 时间范围/数据范围是否指定？（避免返回过多数据）
□ 失败场景是否考虑？（如果工具不可用怎么做？）
□ 输出量是否受控？（避免每次输出几十页数据）
```

---
## 4.6 定时任务管理命令

```json
// 查看所有定时任务
{"mode": "list"}

// 查看单个定时任务详情
{"mode": "view", "id": "automation-id"}

// 创建定时任务
{"mode": "create", "name": "任务名", "prompt": "任务描述", ...}

// 更新定时任务（只传需要修改的字段）
{"mode": "update", "id": "automation-id", "status": "PAUSED"}

// 暂停/恢复
{"mode": "update", "id": "automation-id", "status": "PAUSED"}   // 暂停
{"mode": "update", "id": "automation-id", "status": "ACTIVE"}   // 恢复

// 删除定时任务
{"mode": "delete", "id": "automation-id"}
```

**⚠️ 删除注意事项**：
- 必须使用 `automation_update` 工具的 `delete` 模式
- **严禁**使用 `rm`、`sqlite3` 或文件系统操作删除
- 删除是软删除，数据保留但隐藏，可由支持工具恢复

---
## 4.6b 定时任务专属页面（5.7.0 起）

5.7.0 起定时任务有了**专属页面**：集中查看**任务模板、配置与运行记录**，任务失败时更容易定位原因（不再只藏在对话里翻）。

**5.7.5 起再升级**：
- **汇总页**：同一任务的历次运行按**时间线**展示，集中查看执行结果和产物——排查「这次跑了没/产物在哪」不用翻历史会话
- **产物系统通知**：定时任务产出后发系统通知，**点提醒即可打开对应产物**

> 与 `automation_update` 的关系：命令行/对话管理的是"规则"，专属页面看的是"运行历史与产物"，两者互补。

> 5.8.0 起定时任务**通知可直达对应结果**，运行记录里成功、失败和产物状态的展示也更准确——收到通知点一下就能跳到对应产物。

> 5.8.0 起（企微互通）定时任务还可**推送到企业微信**：配置时打开「企业微信」连接器并开启「消息推送到企业微信」开关，任务完成结果自动发到企微。详见 `10-interaction-modes.md` 企业微信深度互通一节。

---
## 4.7 定时任务故障排查

### 4.7.1 任务不执行

```
排查顺序：
1. status = "PAUSED"？→ 改成 "ACTIVE"
2. 刚创建不到5分钟？→ 调度器有轮询间隔，再等一会
3. validFrom 是未来时间？→ 等到那个时间才触发
4. validUntil 是过去时间？→ 已过期，修改有效期
5. cwds（工作目录）不存在？→ 检查目录是否正确
6. modelId 指定的模型不可用？→ 去掉 modelId 用默认模型
```

### 4.7.2 任务执行了但结果不对

```
排查顺序：
1. prompt 不够具体？→ 补全"工具+格式+约束"
2. 输出被截断？→ 精简 prompt，减少输出量
3. 时间范围理解错误？→ 明确写清楚"最近24小时"而非"今天"
4. 依赖的skill/连接器不可用？→ 检查prompt中引用的工具
```

### 4.7.3 任务秒失败（耗时不到 1 秒，任务正文零执行）

**现象**：任务确实被触发（状态 ACCEPTED），但运行记录里 `error="automation-run-failed"`，
耗时只有几百毫秒，`resultEvidence="none"`——prompt 里的活一步都没干。

**一级原因**：定时任务支持**连接器依赖注入**（任务配置里勾选「连接器」）。运行前会做一次
依赖预检，**绑定的连接器全部不可用**时直接 fail-fast，不进入任务正文。

**关键判据（记住这条边界，一眼定性）**：

| 绑定连接器的可用情况 | 结果 |
|---|---|
| 部分可用 | 不可用的降级成 `warnings`，任务**照常跑完**（success=1） |
| 全部不可用 | **硬失败**（success=0），任务零执行 |

**为什么"总是失败"**：多数任务只勾了 1 个连接器 → 该连接器一挂，可用率归零 → 每次触发必崩。
而绑定多个连接器的任务往往只是打个警告、照跑不误，容易误判成"连接器问题不影响任务"。

**排查三步**：
1. 看运行记录里的告警：`Connector "xxx" failed to connect (may require re-authentication)`
2. 查该任务绑定了哪些连接器（定时任务设置里的「连接器」项）
3. 对照连接器管理页的实际状态：是否被禁用 / 解绑 / 授权过期

**修复（二选一，或都做）**：
- **任务其实不需要该连接器** → 在定时任务设置里把它从依赖中移除（最快的恢复手段）
- **任务确实需要** → 到连接器管理页重新启用并完成授权。自检：连接器配置文件中该 server
  若为 `"disabled": true`，即为被禁用状态

> ⚠️ **改依赖目前只能在界面手动做**：`automation_update` 工具支持改名称 / prompt / 时间 / 状态 /
> 工作目录，但**不支持改连接器依赖字段**。要增删依赖，请到客户端的定时任务设置界面操作。
> 若让 AI 改，它会改不动——这不是它不听指令，是工具没这个能力。

**先确认"依赖是不是真的被用到"**：移除依赖前，值得花一分钟看任务实际走的是哪条通道。
常见反例——任务绑了某连接器，但执行流程早已改走 HTTP API / 本地凭证，连接器纯属历史遗留，
此时移除依赖零风险，反而是"修连接器"在浪费时间。判断依据：看任务调用的技能文档里
有没有写明"不要依赖 XX 连接器"。不确认就删，和不敢删一样糟。

**验证**：手动触发一次「测试运行」，确认运行记录里 `warnings` 消失、结果 success=1。

**⚠️ 常见误判**：看到"任务失败"就去改 prompt。**只要耗时是几百毫秒，问题一定在依赖预检，
不在 prompt**——prompt 写得再好，预检不过也不会执行。改 prompt 属于白费功夫。

**连带影响**：同一连接器被多个任务依赖时，会**一起挂**。排查时按连接器反查任务清单，
一次修完，别逐个任务去试。

### 4.7.4 时区问题

```
RRULE 中 BYHOUR 通常使用系统本地时间
如需确认：创建一个简单的测试定时任务（如5分钟后执行），观察是否按时触发
```

---
## 4.8 推荐定时任务配置

| 名称 | 频率 | 用途 | 优先级 |
|------|------|------|-------|
| 工作日晨间规划 | 工作日7:30 | 查看今日待办，生成优先级排序 | ⭐⭐⭐ |
| 每日邮件摘要 | 每天9:00 | 汇总过去24小时邮件 | ⭐⭐⭐ |
| AI行业日报 | 每天8:30 | 汇总AI领域最新动态 | ⭐⭐ |
| 周末工作复盘 | 每周五18:00 | 回顾一周工作，分析效率 | ⭐⭐ |
| 投资日历提醒 | 每周日20:00 | 预告下周重要财经事件 | ⭐ |

---
## 4.9 扩展阅读

- `05-quick-cards.md` 卡片3：定时任务配置的即查即用步骤
- `troubleshooting.md` — 定时任务的跨领域诊断决策树
- 官方文档：

---
## 4.10 踩坑经验

- 定时任务 prompt 必须自给自足，不能依赖用户交互（没有人在线回答）
- **任务耗时几百毫秒就标失败 → 先查连接器依赖，别急着改 prompt**（详见 4.7.3）。
  依赖预检在 prompt 之前执行，绑定连接器全部不可用时任务正文零执行
- 定时任务设置里勾连接器 = 声明**硬依赖**。只为"可能用得上"而勾选，等于给自己埋雷：
  该连接器一挂，任务立刻失效。**只勾任务真正会调用的连接器**
- rrule 的 BYHOUR 是系统本地时间，测试时注意时区
- 删除定时任务只能用 automation_update delete 模式，绝不能用 rm/sqlite3
- 刚创建的定时任务可能5分钟内不触发，调度器有轮询间隔
- cwds 必须是有效存在的目录，否则任务会失败
- 一次性任务用 scheduleType="once"，不要用 recurring+validUntil
