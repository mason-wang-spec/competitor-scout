# 竞品情报 CompetitorScout · 全量技术分析报告

> **目的**：为「另起炉灶重写 macOS 原生版（Swift/SwiftUI）」提供完整的逻辑与技术底稿。
> **分析范围**：全部源码约 1.2 万行 —— `electron/`（主进程 + 15 个 service）、`src/`（前端单体 app.js 4288 行 + three.js 可视化 1031 行）、`scripts/`（4 个测试脚本）。
> **报告结构**：第 0 部分是执行摘要与重写蓝图；第一/二/三部分是三份逐文件的深度分析（后端骨架与数据层、AI 与算法层、前端 UI 与可视化），可照抄级别，含全部公式、prompt、魔法数字与代码行号。
> **生成日期**：2026-07-19

---

# 第 0 部分 · 执行摘要与 macOS 重写蓝图

## 0.1 这个软件是什么

竞品情报是一个本地运行的 Electron 桌面应用：用户描述自己的产品，应用通过 OpenAI 兼容的 LLM 完成「找竞品 → 威胁评分 → 参数对比 → 生成击败路径 → 定时盯盘」的闭环。所有数据（API Key、竞品库）存在本地。

**技术本质一句话**：一个「LLM 编排层」+「本地可解释评分算法（8 维规则向量 + BM25 + RAG 融合）」+「JSON 文件持久化」+「HTML 单页 UI」的组合。没有服务端、没有真实联网搜索、没有 embedding 模型。

## 0.2 总体架构

```
┌────────────────────────── 渲染进程（src/）──────────────────────────┐
│  app.js（4288 行单体：7 页 UI + 状态 + 部分业务逻辑混入）              │
│  threat-viz.js（three.js 3D 威胁星图 / 卡片 / 表格三视图）            │
└──────────────── window.api（preload，40 方法 + 7 个事件订阅）─────────┘
                      │ 47 个 ipcMain.handle（全部 {ok,data,error} 信封）
┌────────────────────────── 主进程（electron/）───────────────────────┐
│  main.js（IPC 路由 + 服务装配 + 生命周期）                            │
│                                                                    │
│  编排层   search-agent（扫描流水线）  loop-engine（node-cron 定时）    │
│  智能层   threat-analyzer（RAG 融合评分）  roadmap-agent（击败路径）   │
│          spec-parser（PDF/Word/Excel → LLM 结构化）                  │
│  算法层   vector-matcher（8 维规则向量）  bm25（中文 bigram 检索）      │
│          param-compare（确定性参数对齐，与判定隔离）                    │
│  基础层   llm（OpenAI 兼容客户端）  database（JSON 全量落盘"数据库"）    │
│          products / validate / readiness / export / errors          │
│  存储     electron-store（配置）+ 自研 JSON 文件 DB（竞品/历史/路线图）  │
└────────────────────────────────────────────────────────────────────┘
```

**核心数据流（智能扫描）**：
```
discover（1 次 LLM，纯参数化知识回忆，无真实搜索）
  → enrich（每候选 1 次 LLM，串行）
  → score（每候选：8 维规则分 + BM25 证据召回 + RAG LLM 判定 → 置信度加权融合）
  → verify（威胁分前 3 名交叉审核 + 重打分）
  → 入库（pending 待人工确认；满足三条件自动 confirmed）
```
默认 8 个候选一轮 ≈ 23 次串行 LLM 调用 —— 这是「扫描要 3–10 分钟」的根因，也是原生版最大的体验优化点（并发化）。

## 0.3 核心资产：值得原样带走的东西

1. **威胁评分算法**（第二部分 §3）：8 维权重（0.20/0.15/0.20/0.15/0.15/0.08/0.04/0.03）、各维计算式、RAG 融合公式 `ragW = 0.55 + confidence × 0.30`、`rule_score`/`rag_score` 双留存的可解释性设计。全部可写成纯函数 + 单测。
2. **全套 prompt 设计**（第二部分 §2/§3.4/§6.7/§8.2）：discover/enrich/verify/RAG 判定/规格抽取/击败路径六套 prompt 的原文与输出 schema，直接可复刻。
3. **「判定 vs 分析」职责分离**（第二部分 §7.7）：威胁判定（LLM 参与、写库）与参数对比（纯确定性、不写回）的硬边界，三处代码显式声明，是最值得固化为 Swift 类型系统的架构原则。
4. **47 个 IPC 通道契约**（第一部分 §2）：重写后端 service 层的完整 API 清单。
5. **3D 可视化的全部视觉参数**（第三部分 §4）：坐标映射、威胁分→视觉属性、相机控制参数（phi 钳制、灵敏度 0.0045、缩放 1.07/0.93 等），可 1:1 移植 SceneKit。
6. **测试固化的五条产品级不变量**（第三部分 §7.4）：入库即自动评分；多产品取最高威胁并记 primary_product；Loop 并发保护；LLM 失败不崩溃；参数对比不写回威胁分。

## 0.4 现存 bug 与技术债汇总（重写时不要照搬）

三个分析视角共发现约 30 处问题，重写时应当作「修复清单」而非「兼容清单」。最重要的：

**数据层（第一部分 §7.1）**
| 严重度 | 问题 |
|---|---|
| 🔴 | `store` defaults 里 `ui` 键重复定义，`{lang:'zh'}` 被 `{theme:'dark'}` 静默覆盖 —— 语言设置实际失效，与近期双语化改动直接冲突 |
| 🔴 | macOS 关窗触发 `loopEngine.stop()` 并把 `loop.enabled` 持久化为 false —— 关窗即永久关掉定时盯盘 |
| 🔴 | 全量备份丢失 `products`（多产品主存储）；导出/导入白名单不对称共 4 处 |
| 🟡 | JSON DB 全量落盘 O(全库)，解析失败静默降级为空库并被覆盖（无备份回滚）；渠道 competitor_count 只增不减 |

**算法层（第二部分 §9.5）**
| 严重度 | 问题 |
|---|---|
| 🔴 | `cos(v, [0.7]×8)` 是常数向量余弦 = 向量「平坦度」，系统性抬高弱竞品、压低尖锐竞品 —— 建议直接删除该 15% 加成项 |
| 🔴 | 去重只有名称精确匹配（「小米手环 8」≠「小米手环8」） |
| 🟡 | `price=0` 被当作未知；两套分词实现不一致；`"IP67/IP68"` 被数值比较成 6768；参数对比缺「极性表」无法判「谁更强」 |
| 🟡 | 头注释写融合权重 0.7/0.3，代码实为 0.55+conf×0.3（以代码为准） |

**前端（第三部分 §8）**
| 严重度 | 问题 |
|---|---|
| 🔴 | `buildRoadmapVizModel()` 把产品能力量化模型写在 UI 层，且靠**中文正则**匹配 LLM 输出的 gap 领域 —— 换英文输出即失效 |
| 🔴 | `const t = new Date()` 遮蔽翻译函数 `t()`，扫描日志不翻译（运行时 bug） |
| 🟡 | LLM Provider 预设表两份且不一致；事件监听器无退订泄漏；compareMatrix 缓存永不失效；整页 innerHTML 重渲染丢焦点 |

## 0.5 macOS 原生重写蓝图

### 0.5.1 技术选型对照总表

| 现有（Electron） | macOS 原生 | 备注 |
|---|---|---|
| HTML 单页 + 手写路由（7 页） | SwiftUI `NavigationSplitView` | sidebar + detail；竞品详情用 `.inspector` |
| 全局可变 `state` 对象 | 多个 `@Observable` store（AppState/ScanState/CompetitorStore/…） | 拆分方案见第三部分 §8.9 |
| 47 个 IPC + `{ok,data,error}` 信封 | 直接方法调用 + Swift `throws` | 信封整套删除 |
| 7 个进度推送频道 | `AsyncStream<ScanProgress>` | 绑定视图生命周期自动退订 |
| electron-store（配置） | `UserDefaults` + Codable 派生缓存 | `productCompare` 等派生数据单独存 |
| 自研 JSON 文件 DB | **GRDB 或 SwiftData（SQLite）** | 消除 O(全库) 写与静默清库风险 |
| apiKey 明文 + `••••` 掩码往返 | **Keychain** | 整套脆弱脱敏逻辑可删除 |
| `fetch` + AbortController | `URLSession` async/await + `Task.cancel()` | 保留 JSON 降级链（本地模型仍需要） |
| enrich 串行 for 循环 | `withThrowingTaskGroup` 限流并发（3–4） | ⭐ 扫描从 ~N×20s 压到 ~20s，最大体验增量 |
| pdf-parse | **PDFKit** + **Vision OCR** | ⭐ 免费补上扫描件 OCR，原生版真实功能增量 |
| mammoth（docx） | `NSAttributedString(.officeOpenXML)` | |
| adm-zip 裸解 xlsx | 正经 xlsx 解析库 | 现状丢失全部行列结构 |
| 手写中文 bigram 分词 ×2 套 | `CFStringTokenizer` 统一一套 | 必须同时替换 BM25 与 positioning 两处 |
| three.js 3D 星图 | SceneKit（相机参数 1:1 移植） | 标签用 SwiftUI overlay + `projectPoint`，顺手补碰撞避让 |
| node-cron 7 档预设 | `NSBackgroundActivityScheduler` / Timer | 无需 cron 解析器 |
| 自绘通知抽屉 | `UserNotifications` 系统通知 | |
| 中文当 key 的 i18n | String Catalog（`.xcstrings`） | 绝不复制现方案（已产生实际 bug） |
| smoke/system/e2e 测试脚本 | XCTest 单测 + `enum Page: CaseIterable` 编译期约束 | 行为契约见第三部分 §7 |

### 0.5.2 建议的模块结构

```
CompetitorScout/
├─ Core/
│  ├─ Models/          Product, Competitor(30字段), ScanHistory, Roadmap, ThreatJudgement
│  ├─ Storage/         GRDB 仓储 + Keychain + UserDefaults 包装
│  └─ LLM/             LLMClient 协议 + OpenAICompatibleClient（超时/降级链）
├─ Intelligence/
│  ├─ ThreatScoring/   Dimension enum(8维+权重) + VectorMatcher 纯函数 + 融合器
│  ├─ Retrieval/       BM25Index（建一次复用）+ CFStringTokenizer 分词
│  ├─ ScanPipeline/    discover/enrich/score/verify + AsyncStream 进度
│  ├─ SpecParser/      PDFKit + Vision OCR + LLM 结构化
│  ├─ ParamCompare/    纯 struct，不入主库（职责分离固化为类型）
│  └─ Roadmap/         prompt 组装 + Codable 归一化（含 CapabilityModel，从 UI 层下沉）
├─ Features/           七页 SwiftUI + ThreatGalaxy(SceneKit) + Onboarding
└─ Services/           LoopScheduler, NotificationService, ExportService
```

### 0.5.3 建议的重写顺序（每步都可验证）

1. **Core + 算法层**（纯 Swift、零 UI）：Models → VectorMatcher → BM25 → 融合器，把第二部分的公式逐条写成单测（含 §9.2 的 18 条边界条件）。这是全项目最容易「照抄且能验证对错」的部分。
2. **LLM 客户端 + 扫描流水线**：六套 prompt 平移，enrich/score 并发化，AsyncStream 进度。
3. **存储层**：GRDB schema + 从 Electron 版 JSON 备份导入的迁移器（注意第一部分 §3.10 的导出格式与已知不对称）。
4. **UI 骨架**：NavigationSplitView 七页 + 竞品库三视图（先卡片/表格，后 SceneKit）。
5. **Loop + 通知 + 导入导出**，最后补 SceneKit 星图。

### 0.5.4 与订阅版（Cloudflare AI 转发）的接口预留

你计划做「免费自带 Key / 付费走 Cloudflare 转发」两条线。重写时把这条产品线直接设计进 `LLMClient` 协议：

```swift
protocol LLMClient {
    func research(prompt: String, systemExtra: String, ...) async throws -> JSON
}
// 实现一：BYOKClient        — 用户自己的 baseUrl + Key（免费版，现有行为）
// 实现二：RelayClient       — 你的 Cloudflare Worker 端点 + 订阅授权码（¥45/月版）
```

转发端只需一个 Cloudflare Worker：验证订阅码 → 注入真实上游 Key → 反代 `/chat/completions`（可加 AI Gateway 做用量统计与限流）。客户端仅这一层不同，其余全部代码两版共用 —— 比在 Electron 老代码上开分支干净得多。

### 0.5.5 需要尽早拍板的产品决策

1. **是否接入真实 Web Search**：当前「智能扫描」完全是 LLM 参数化知识回忆，`source_urls` 由模型编造/留空。原生重写是引入真实搜索（并让 verify 阶段核对来源）的最佳时机，也是订阅版最有说服力的增值点。
2. **参数极性表**：要不要做「对方更强/我方更强」的自动判定（当前只有纯数值大小比较，刻意不判好坏）。
3. **平坦度加成的去留**：建议删（见 0.4 算法层第一条）。

---

*以下三个部分为逐文件深度分析，由三个并行分析进程分别产出，行号均指向现有 Electron 版源码。*

---

# 第一部分 · 后端骨架与数据层


> 分析对象：`electron/main.js`(1067) · `preload.js`(138) · `services/{database,products,export,errors,validate,readiness,loop-engine}.js` · `package.json`
> 运行时：Electron 33.2.1 / electron-store 8.2.0 / node-cron 3.0.3 / uuid 11.0.3。**无原生模块**（刻意避开 better-sqlite3）。

---

## 1. 进程架构与启动流程

### 1.1 模块顶层副作用（require 阶段即执行，早于 app.whenReady）

执行顺序严格如下，**顺序本身是行为契约**：

| # | 位置 | 动作 |
|---|---|---|
| 1 | `main.js:7-17` | 判定 `app.isPackaged`。**未打包**时把 userData 重定向到 `<项目根>/.data`；打包时用系统 userData |
| 2 | `main.js:20-34` | GPU 开关：win32 全量禁用硬件加速；mac/linux 仅 `disable-gpu-shader-disk-cache`。共用 `disk-cache-size=1`、`no-sandbox` |
| 3 | `main.js:37-41` | `requestSingleInstanceLock()`，失败则 `app.quit()`（**不 process.exit**） |
| 4 | `main.js:43-58` | require 全部 service 模块 |
| 5 | `main.js:60-76` | `startup.log` 路径 + `logBoot()`；挂 `uncaughtException` / `unhandledRejection` |
| 6 | `main.js:99-110` | 从旧 Roaming 目录 `competitor-intel/` 拷贝一次配置 |
| 7 | `main.js:107` | `migrateLegacyDataFiles(userDataDir)` |
| 8 | `main.js:112-160` | **构造 `Store` 单例**（defaults 在此物化到磁盘） |

**userData 双路径**（`main.js:7-17`）：开发态 `<repo>/.data`，打包态系统 userData。macOS 打包后为 `~/Library/Application Support/CompetitorScout/`（`productName`，`package.json:45`）。**重写时注意**：Swift 版若沿用 `~/Library/Application Support/`，bundle id 应对齐 `com.wangyaominde.competitor-scout`（`package.json:44`）。

### 1.2 whenReady 主流程（`main.js:1006-1048`）

```
gotLock ? app.whenReady()
  → initServices()      // main.js:1012
  → registerIpc()       // main.js:1014
  → createWindow()      // main.js:1016
  → if (store.get('loop.enabled')) loopEngine.start()   // main.js:1019-1025
  → app.on('activate', …)  // main.js:1040
```

整个 try 块被 catch 包裹：失败时 `dialog.showErrorBox('启动失败', …+logPath)`，**延迟 500ms 再 quit**（`main.js:1037`，保证错误框可见）。

### 1.3 服务实例化依赖图（`initServices`，`main.js:301-359`）

```
store (electron-store, 全局单例)
  │
  ├─► Database(userData/competitor-scout.json)          main.js:305
  ├─► Products.migrate(store)                           main.js:307   [纯函数模块，非类]
  ├─► LLMService(() => store.get('llm'))                main.js:309   ← 惰性读配置（关键）
  │      │
  ├─► VectorMatcher()                                   main.js:311   [无依赖]
  ├─► ThreatAnalyzer(vectorMatcher, llm)                main.js:312
  ├─► RoadmapAgent(llm)                                 main.js:313
  ├─► SpecParser(llm)                                   main.js:314
  ├─► SearchAgent(llm, db, threatAnalyzer, store)       main.js:315
  └─► LoopEngine({store, searchAgent, db, on*})         main.js:317-357
```

**关键设计点**：`LLMService` 接收的是 **getter 闭包 `() => store.get('llm')`**（`main.js:309`），不是配置快照 —— 用户改设置后无需重建服务，下一次调用自动取新值。Swift 重写时对应 `@Published` / actor 内每次读 UserDefaults，**不要在 init 时捕获配置**。

`ThreatAnalyzer` 同时依赖 `vectorMatcher` 和 `llm`，`SearchAgent` 依赖三者 + store —— 依赖图是 DAG，无循环。唯一的循环依赖规避手段在 `readiness.js:6`：`computeReadiness` 内部**函数体内 `require('./products')`**，而非顶层 require。

### 1.4 LoopEngine 回调 → 渲染进程（`main.js:317-357`）

| 回调 | 副作用 |
|---|---|
| `onProgress(p)` | `sendToRenderer('scan:progress', {...p, source:'loop'})` |
| `onScanComplete(r)` | ① `store.set('onboarding.firstScanDone', true)` ② push `loop:scan-complete` ③ push `scan:progress`(stage=done, percent=100) ④ 有 `newThreats` → 高优先级通知；否则 `newCount>0` → 普通通知 |
| `onError(err)` | push `loop:error` + `scan:progress`(stage=error) |

整个 `onScanComplete` 包在 try/catch 内（`main.js:345-347`），异常只写日志不外抛。

### 1.5 窗口创建（`createWindow`，`main.js:190-256`）

复用逻辑优先：窗口存在且未销毁 → restore/show/focus 后直接 return（`main.js:191-196`）。

| 参数 | 值 |
|---|---|
| width / height | `1320` × `880` |
| minWidth / minHeight | `1024` × `680` |
| title | `'竞品情报 · CompetitorScout'` |
| backgroundColor | `'#0b0d13'` |
| titleBarStyle | mac `'hiddenInset'`，其他 `'default'` |
| trafficLightPosition | mac `{x:16, y:18}` |
| roundedCorners | `true` |
| show | **`true`（直接显示）** —— 注释明说规避 `ready-to-show` 在部分 Win/GPU 环境不触发导致「秒退」错觉（`main.js:221-222`） |
| webPreferences | `contextIsolation:true`, `nodeIntegration:false`, `sandbox:false`, `webSecurity:true` |

加载 `src/index.html`（`loadFile`，非 URL）。`--dev` 参数 → `openDevTools({mode:'detach'})`（`main.js:247-249`）。

> **macOS 重写映射**：`hiddenInset` + `trafficLightPosition{16,18}` 意味着 SwiftUI 侧需要预留 traffic-light 安全区（原注释 `main.js:208`）。对应 `NSWindow.titlebarAppearsTransparent = true` + `.titleVisibility = .hidden`，内容顶部 padding ≈ 52pt。

### 1.6 生命周期钩子

| 事件 | 位置 | 行为 |
|---|---|---|
| `second-instance` | `main.js:995-1004` | 唤起已有窗口；无窗口则 `createWindow()` |
| `activate` | `main.js:1040-1042` | 窗口数为 0 时重建 |
| `window-all-closed` | `main.js:1050-1067` | `loopEngine.stop()` → `db.close()` → 非 darwin 才 `app.quit()` |

⚠️ **重大行为副作用**：`window-all-closed` 调用 `loopEngine.stop()`，而 `stop()` 内部执行 `this.store.set('loop.enabled', false)`（`loop-engine.js:74`）。**在 macOS 上关闭窗口不退出进程，但 `loop.enabled` 已被持久化写成 `false`** —— 用户下次启动时 `main.js:1019` 的自动启动判断失效，Loop 静默关闭。这是一个真实的持久化 bug，重写时必须区分「用户主动停止」与「进程生命周期停止」。

### 1.7 preload 暴露的 API 面（`preload.js:32-138`）

`contextBridge.exposeInMainWorld('api', {...})`，共 **40 个方法 + 1 个 `on()` 订阅器**。全部经 `ipcRenderer.invoke`，**不透传 `ok/data/error` 解包**（注释说「此处再包一层 unwrap」，但代码实际直接 return `invoke(...)`，渲染进程拿到的是完整信封 —— 注释与实现不符，`preload.js:3-10`）。

特殊逻辑 —— `pathsFromFiles`（`preload.js:13-30`）：Electron 32+ 用 `webUtils.getPathForFile(f)` 取本地路径，失败回落 `f.path`。`parseSpecFiles(input)` 三态分发（`preload.js:58-73`）：
- `null` → `{}`（触发系统文件选择框）
- `string[]` → `{paths}`
- `File/FileList` → `pathsFromFiles()`，取不到路径时**不发 IPC**，直接 `Promise.resolve({canceled:true, error:'无法读取拖入文件的本地路径'})`

`on(channel, cb)` 白名单**硬编码 7 个频道**（`preload.js:124-132`），非白名单返回空函数 `() => {}`（静默失败，无报错）。返回值是 unsubscribe 闭包。

---

## 2. 完整 IPC 通道清单（API 契约）

**全部 47 个通道均为 `ipcMain.handle`（请求-响应）；`ipcMain.on` 数量为 0。** 所有通道经 `handle()` 包装器（`main.js:174-188`）：

```js
try { const data = await fn(...);
      if (data && typeof data==='object' && 'ok' in data && 'error' in data) return data;  // 透传
      return ok(data); }
catch (err) { console.error(`[ipc:${channel}]`, err); return fail(err); }
```

> **透传规则**（`main.js:179-181`）：业务返回值若同时含 `ok` 和 `error` 两个 key，则不再包装 —— 避免双层嵌套。`loop-engine.js:111` 的注释专门提到这一约定。

### 2.1 Bootstrap / Onboarding

| 通道 | 入参 | 返回 `data` | Service 调用 | 错误 |
|---|---|---|---|---|
| `app:bootstrap` | — | `{version, platform, readiness, onboarding, product, products, activeProductId, llm(脱敏), loop, notifications}` | `computeReadiness` + `Products.stripId/getActive/list/getState` + `maskLlm` | 无显式抛出 |
| `app:readiness` | — | `Readiness` 对象（见 §4.2） | `computeReadiness(store, db)` | — |
| `onboarding:get` | — | `store.get('onboarding')` | — | — |
| `onboarding:save` | `partial: object` | 合并后的 onboarding | 浅合并 `{...old, ...partial}` | 无校验（任意 key 可写入） |
| `onboarding:complete` | — | onboarding | 强制 `completed:true, step:99` | — |

`app:bootstrap` 的 `product` 字段回退链（`main.js:375`）：`Products.stripId(Products.getActive(store)) || store.get('product')`。注意 `stripId` 会**剥掉 `id`**，而同一响应的 `products` 数组**保留 id**。

### 2.2 Settings

| 通道 | 入参 | 返回 `data` | Service | 错误 |
|---|---|---|---|---|
| `settings:get` | — | `{llm(脱敏), product, loop, notifications, ui}` | `maskLlm` | — |
| `settings:get-full` | — | 同上但 **llm 为明文含 apiKey** | — | — |
| `settings:save` | `partial:{llm?,product?,loop?,notifications?,ui?}` | `{saved:true, readiness}` | `validateLlm` / `Products.upsert` / `loopEngine.reload()` | `VALIDATION_ERROR` |
| `llm:test` | — | `{reply:string, stats}` | `llm.chat([{role:'user',content:'Reply with exactly: OK'}])` | `PRECONDITION_FAILED` / `LLM_ERROR` |

⚠️ `settings:get-full`（`main.js:412-418`）**明文返回 API Key**，是脱敏机制的绕过口。Swift 版若沿用，需评估是否仍需要该通道（用于设置页回填）。

`settings:save` 的 llm 分支（`main.js:421-428`）：先 `{...current, ...partial.llm}` 合并，**若合并后 apiKey 以 `••••` 开头则回退为 current.apiKey**，再过 `validateLlm`。这是脱敏往返的关键补偿逻辑。

`partial.product` 分支（`main.js:429-435`）走 `Products.upsert`，`id` 取自 `Products.getActive(store)?.id` —— **即通过 settings:save 保存产品永远作用于当前 active 产品**，无法新建。

`partial.loop` 分支后立即 `loopEngine.reload()`（`main.js:438`）。

### 2.3 Products

| 通道 | 入参 | 返回 `data` | Service | 错误 |
|---|---|---|---|---|
| `product:get` | — | `Product \| null` | `Products.getActive` ‖ `store.get('product')` | — |
| `product:list` | — | `{products[], activeId, active}` | `Products.list/getState/getActive` | — |
| `product:save` | `product: object` | `{products, active, product, readiness}` | `Products.upsert` | `VALIDATION_ERROR`(名称空/超长) · `NOT_FOUND`(带 id 但不存在) |
| `product:delete` | `id: string` | `{products, active, readiness}` | `Products.remove` | `NOT_FOUND` |
| `product:set-active` | `id: string` | `{products, active, product, readiness}` | `Products.setActive` | `NOT_FOUND` |
| `product:parse-spec-files` | `{paths?: string[]}` | `{canceled:true}` ‖ `{canceled:false, sources, preview, truncated, structured, fields, confidence, notes}` | `dialog.showOpenDialog` + `specParser.parseFiles` | 透传 parser 异常，**抛出前先 push `product:parse-progress`(stage=error)** |
| `product:apply-spec-fields` | `{fields[], productId?, asNew?, sources?}` | `{products, active, product, applied:string[], readiness}` | `specParser.applyFields` + `Products.upsert` | `VALIDATION_ERROR` ×3 |

`product:parse-spec-files`（`main.js:489-533`）流程：`payload.paths` 有值直接用（拖拽）；否则弹 `showOpenDialog`（`multiSelections`，filters 来自 `SUPPORTED_EXT`，见 §3.5）。过程中 push 3 个 progress 事件：`extract` → `llm` → `done`。

`product:apply-spec-fields` 的三道校验（`main.js:537-568`）：
1. `fields` 非数组或空 → `'没有可应用的字段'`
2. `fields.filter(f=>f.selected)` 为空 → `'请至少勾选一项要导入的信息'`
3. 合并后 `patch.name` 为空 → `'产品名称不能为空，请勾选名称或先填写名称'`

`sources` 存在时追加描述备注 `规格书导入: <filenames>`，用 `\n` 拼接到 `patch.description`（`main.js:558-564`）。

### 2.4 Competitors

| 通道 | 入参 | 返回 `data` | Service | 错误 |
|---|---|---|---|---|
| `competitors:list` | `filters:{status?,minThreat?,q?,limit?}` | `Competitor[]` | `db.listCompetitors` | — |
| `competitors:get` | `id` | `Competitor` | `db.getCompetitor` | `NOT_FOUND` `'竞品不存在'` |
| `competitors:upsert` | `data: object` | `Competitor`（含重算后的威胁字段） | `validateCompetitor` → `db.upsertCompetitor` → `threatAnalyzer.scoreAgainstProducts` → `db.updateThreatScore` → `db.getCompetitor` | `VALIDATION_ERROR` |
| `competitors:delete` | `id` | `{deleted:true}` | `db.deleteCompetitor` | `NOT_FOUND` |
| `competitors:confirm` | `id` | `Competitor` | `db.confirmCompetitor` | `NOT_FOUND` |
| `competitors:reject` | `id` | `{rejected:true}` | `db.rejectCompetitor` | `NOT_FOUND` |

`competitors:upsert`（`main.js:592-622`）是**唯一带自动威胁重算的写入路径**：
- `validateCompetitor(data, {partial: Boolean(data.id)})` —— 有 id 走部分校验
- 若 `Products.list()` 非空：取全库 `corpus`，`scoreAgainstProducts(products, row, {corpus, useRag:true, topK:5, ragProductIds: active?.id ? [active.id] : [products[0].id]})`
- 回写 9 个威胁字段（`main.js:608-618`），注意 `rag_evidence: scored.rag_evidence || scored.bm25` 的**双字段名兼容**
- 无产品时直接返回未评分的 row

⚠️ `data` 为 `null/undefined` 时 `data.id` 直接抛 TypeError（`main.js:593`），被 `handle` 兜成 `INTERNAL_ERROR`。

### 2.5 Scan & Agent

| 通道 | 入参 | 返回 `data` | Service | 错误 |
|---|---|---|---|---|
| `scan:run` | `options: object` | `{found, newCount, newThreats[], competitors[], historyId, readiness}` | 前置 `computeReadiness` 门禁 → `searchAgent.runScan({...options, trigger:'manual', onProgress})` → `store.set('onboarding.firstScanDone', true)` | `PRECONDITION_FAILED` 带 `details:{readiness}` |
| `agent:confirm-batch` | `ids: string[]` | `{results: (Competitor \| {id,error})[]}` | 循环 `searchAgent.verifyCompetitor` | **逐项 try/catch，不中断**；未找到 push `{id, error:'未找到'}` |
| `agent:verify-one` | `id` | `{competitor}` | `searchAgent.verifyCompetitor` | `NOT_FOUND` `'未找到竞品'` |
| `history:list` | `limit?` (默认 `20`) | `ScanHistory[]`（剥离 logs/details） | `db.listScanHistory` | — |
| `history:get` | `id` | `ScanHistory`（完整含 logs） | `db.getScanHistory` | `NOT_FOUND` `'扫描记录不存在'` |
| `channels:list` | — | `Channel[]` | `db.listChannels` | — |

`scan:run` 门禁（`main.js:644-652`）：`!readiness.canScan` → 抛 `PRECONDITION`，message 为 `请先完成：${readiness.next.title}`，无 next 时 `'尚未满足扫描条件'`。抛前 push `scan:progress`(stage=start, percent=2, source='manual')。

### 2.6 Threat

| 通道 | 入参 | 返回 `data` | 是否写回 DB | 错误 |
|---|---|---|---|---|
| `threat:analyze-all` | — | `{ranked[], productCount, competitorCount}` | ✅ 逐条 `updateThreatScore` | `PRECONDITION`(无产品) |
| `threat:match` | `id: string \| {id}` | `ScoreResult` | ✅ `updateThreatScore` | `NOT_FOUND` / `PRECONDITION` |
| `threat:compare-matrix` | — | `{type:'param-compare', updatedAt, products[], competitorCount, productCount, paramRowCount, pairs[], rows[]}` | ❌ **不写回判定**，只 `store.set('productCompare', matrix)` | `PRECONDITION` ×2 |
| `threat:compare-get` | — | `store.get('productCompare') \| null` | — | — |
| `threat:bm25-rank` | `topK?` (默认 `50`) | BM25 排序结果 | ❌ | `PRECONDITION` `'请先配置我的产品'` |

`threat:analyze-all`（`main.js:705-753`）：竞品库为空时**提前返回** `{ranked:[], productCount, competitorCount:0}` 而不抛错（`main.js:709`）。调用 `rankAll(products[0], all, {useRag:true, topK:5, products, ragProductIds})`。

⚠️ **架构分层要点**：`threat:analyze-all` / `threat:match` 属于「判定」，写回 `threat_score`；`threat:compare-matrix` 属于「参数对比」，**独立分析、绝不写回**（`main.js:799-802` 注释明确）。这是两条并行的分析链路，重写时不能合并。

`threat:compare-matrix` 结果落在 store 的 `productCompare` 键（`main.js:823`）—— **该键未在 defaults 中声明**（见 §3.1 隐藏键）。

### 2.7 Roadmap

| 通道 | 入参 | 返回 `data` | Service | 错误 |
|---|---|---|---|---|
| `roadmap:generate` | `{focusProductId?, horizon?, goal?}` | 保存后的 Roadmap（含 `status:'ready'`） | `roadmapAgent.generate` → `db.saveRoadmap` | `PRECONDITION` ×2 |
| `roadmap:latest` | — | `Roadmap \| null` | `db.getLatestRoadmap` | — |
| `roadmap:list` | `limit?` (默认 `20`) | `Roadmap[]` | `db.listRoadmaps` | — |
| `roadmap:get` | `id` | `Roadmap` | `db.getRoadmap` | `NOT_FOUND` `'路线图不存在'` |
| `roadmap:delete` | `id` | `{deleted:true}` | `db.deleteRoadmap` | — |

**竞品筛选规则**（`main.js:848-856`，易被忽略）：
```js
preferred = competitors.filter(c => c.status==='confirmed' || (c.threat_score||0) >= 0.4)
if (preferred.length >= 3) competitors = preferred      // 阈值 3
```
即：优选池 ≥3 个才启用筛选，否则退回全量。默认 `horizon = '12m'`，`focusProductId` 默认 `Products.getState(store).activeId`。

### 2.8 Loop

| 通道 | 入参 | 返回 `data` | 错误 |
|---|---|---|---|
| `loop:status` | — | `LoopStatus`（见 §5.1） | — |
| `loop:start` | — | `LoopStatus` | `PRECONDITION` `'请先完成 LLM 与产品配置，再启动 Loop'` |
| `loop:stop` | — | `LoopStatus` | — |
| `loop:run-now` | — | `runScan` 结果 | `PRECONDITION` `'请先完成 LLM 与产品配置'` · `BUSY`(并发) |

### 2.9 Dashboard / Export / Shell

| 通道 | 入参 | 返回 `data` | 备注 |
|---|---|---|---|
| `dashboard:stats` | — | `{...db.getStats(), readiness, llmStats}` | `llmStats = {calls, failures, lastError, lastLatencyMs}` (`llm.js:17`) |
| `export:competitors` | `format='json'\|'csv'` | `{canceled:true}` ‖ `{canceled:false, path, count}` | `showSaveDialog` + `fs.writeFileSync` |
| `export:backup` | — | `{canceled:true}` ‖ `{canceled:false, path}` | 全量快照 |
| `import:backup` | — | `{canceled:true}` ‖ `{canceled:false, stats, readiness}` | `showOpenDialog` → `JSON.parse` → `db.restoreSnapshot` → `loopEngine.reload()` |
| `shell:open-external` | `url` | `{opened:true}` | **正则白名单 `/^https?:\/\//i`**；非法 URL 静默不打开但仍返回 `{opened:true}`（`main.js:989-992`） |

### 2.10 主进程 → 渲染进程 推送频道（7 个）

| 频道 | payload | 触发点 |
|---|---|---|
| `scan:progress` | `{stage, message, percent?, source:'manual'\|'loop', historyId?}` | `main.js:322,327,510,653,662,684,698` |
| `threat:progress` | `{stage, message, percent, productCount?, competitorCount?, competitorName?, source?}` | `main.js:712,725,742,765,790,811,820,825` |
| `loop:scan-complete` | `runScan` 结果 | `main.js:327` |
| `loop:error` | `{message}` | `main.js:350` |
| `notification:push` | `{id:Date.now().toString(), title, body, level, time:ISO}` | `notifyUser`，`main.js:283-289` |
| `roadmap:progress` | `{stage, message}` | `main.js:858,875` |
| `product:parse-progress` | `{stage:'extract'\|'llm'\|'done'\|'error', message}` | `main.js:510,516,521,527` |

`sendToRenderer`（`main.js:258-262`）统一做 `mainWindow && !isDestroyed()` 守卫。

---

## 3. 数据模型与持久化

### 3.1 electron-store Schema（`main.js:112-160`）

文件：`<userData>/competitor-scout-config.json`（`name:'competitor-scout-config'`, `cwd: userDataDir`）

```
llm: {
  provider     : 'openai'
  baseUrl      : 'https://api.openai.com/v1'
  apiKey       : ''
  model        : 'gpt-4o-mini'
  temperature  : 0.3
  timeoutMs    : 120000          // 注释：research 任务至少 180s
}
product: {                        // legacy 单产品，仍被双写维护
  name:'', category:'', description:'', price:null,
  specs:{}, channels:[], keywords:[]
}
products: {                       // 多产品主存储
  items: []                       // Product[]
  activeId: null
}
loop: {
  enabled          : false
  cron             : '0 */6 * * *'
  threatThreshold  : 0.65
}
notifications: {
  desktop   : true
  minThreat : 0.65               // ⚠️ 从未被读取，见 §7
}
ui: { lang: 'zh' }               // ⚠️ 行 147-149，被下方覆盖
onboarding: {
  completed     : false
  step          : 0
  firstScanDone : false
  skippedAt     : null
}
ui: { theme: 'dark' }            // ⚠️ 行 156-158，**实际生效值**
```

🔴 **`ui` 键重复定义**（`main.js:147-149` 与 `main.js:156-158`）。JS 对象字面量后者覆盖前者，因此 **`ui` 的实际默认值是 `{theme:'dark'}`，`lang` 字段根本不存在**。而 `settings:get` / `settings:get-full` 的回退写法 `store.get('ui') || {lang:'zh'}`（`main.js:409,417`）因 `store.get('ui')` 返回真值 `{theme:'dark'}` 而**永不触发回退** —— 前端拿到的 `ui` 对象没有 `lang`。考虑到最近 4 个 commit 都在做 zh/en 语言切换，这很可能是一个**活跃的语言持久化 bug**。Swift 重写时应合并为 `ui: {lang:'zh', theme:'dark'}`。

**隐藏键**（不在 defaults，运行时动态写入）：

| 键 | 写入点 | 内容 |
|---|---|---|
| `productCompare` | `main.js:823` | 参数对比矩阵全量快照（可能很大：`pairs` × `rows`） |

### 3.2 Product 实体（`products.js`）

```
Product {
  id          : uuidv4()                    // products.js:81
  name        : string   (必填, ≤120)
  category    : string   (≤80, 默认 '')
  description : string   (≤4000, 默认 '')
  price       : number|null  (≥0)
  specs       : object   (默认 {})
  channels    : string[] (默认 [])
  keywords    : string[] (默认 [])
  created_at  : ISO string   // 仅新建时写
  updated_at  : ISO string   // 每次 upsert 更新
}
```

**关键行为**：

- `migrate(store)`（`products.js:10-32`）：若 `store.get('products')` 已有 `items` 数组则**立即 return**。
  🔴 **由于 electron-store 的 `defaults` 在构造时即物化到磁盘**（Conf 的 `this.store = {...defaults, ...fileStore}`），`products` 恒为 `{items:[], activeId:null}`，`Array.isArray(ps.items)` 恒真 —— **legacy `store.product` → `products.items` 的迁移分支（`products.js:16-28`）是事实上的死代码**。影响面：`import:backup` 恢复只含 legacy `product` 的旧备份时（`main.js:976-977`），`Products.migrate` 不会把它转成 items，产品数据静默丢失。

- `getActive(store)`（`products.js:42-54`）：**getter 带写副作用** —— 找到 active 后执行 `store.set('product', stripId(active))`（`products.js:50`），同步 legacy 字段。回退链 `find(id===activeId) || items[0] || null`（activeId 失效时自动落到首个）。Swift 重写时这种「读操作触发写」必须显式拆开，否则在 SwiftUI 的 body 求值中会引发状态循环。

- `upsert`（`products.js:66-99`）：有 `input.id` 但找不到 → 抛 `NOT_FOUND '产品不存在'`；新建时**若 `activeId` 为空则自动设为新 id**（`products.js:88`）。

- `remove`（`products.js:101-124`）：删除 active 时 `activeId = items[0]?.id || null`；**清空后把 legacy `product` 重置为完整默认对象**（`products.js:111-119`，字面量再次列出 7 个字段）。

- `resolveForScan(store, {productId, mode})`（`products.js:141-152`）：`mode==='all'` → 全部；`productId` → 单个（找不到抛 `NOT_FOUND`）；否则 active，**active 为空时回退全部**（`products.js:151`）。

### 3.3 Competitor 实体（`database.js:142-173`）—— 30 个字段

```
Competitor {
  // 身份
  id                    : uuidv4()
  name                  : string        (必填)
  company               : string|null
  category              : string|null
  description           : string|null
  website               : string|null   (须 http(s)://)

  // 价格
  price                 : number|null
  price_unit            : string        默认 'CNY'
  price_range           : string|null

  // 结构化
  specs                 : object        默认 {}
  channels              : string[]      默认 []
  source_urls           : string[]      默认 []
  tags                  : string[]      默认 []
  notes                 : string|null
  vector                : number[]      默认 []

  // 状态机
  status                : 'pending'|'confirmed'|'rejected'   默认 'pending'

  // 威胁判定
  threat_score          : number        默认 0     (0~1)
  threat_dimensions     : object        默认 {}
  threat_reason         : string|null
  threat_method         : string|null
  threat_confidence     : number|null
  rag_evidence          : any|null
  threat_vs             : Array|null    // 多产品对比明细
  primary_product_id    : string|null
  primary_product_name  : string|null
  rule_score            : number        // ⚠️ 仅 updateThreatScore 写入，新建时不初始化
  rag_score             : number        // ⚠️ 同上

  // 时间戳
  first_seen_at         : ISO   // 仅新建
  last_seen_at          : ISO   // 每次 upsert 刷新
  confirmed_at          : ISO|null
  created_at            : ISO   // 仅新建
  updated_at            : ISO   // 每次写操作
}
```

⚠️ `rule_score` / `rag_score` 出现在 `updateThreatScore`（`database.js:214-215`）但**不在新建 row 的字段列表中**（`database.js:142-173`）—— schema 不完整，Swift 的强类型模型需显式声明为 optional。

**状态机**（三态，无中间态）：

```
                 ┌──────────────────────────────────────┐
                 │                                      │
  [新建] ──► pending ──confirmCompetitor──► confirmed ──┤
                 │        (写 confirmed_at)             │
                 └──rejectCompetitor──► rejected ───────┘
                          (不写 confirmed_at)
```
- `confirmCompetitor`（`database.js:181-189`）：写 `status='confirmed'` + `confirmed_at` + `updated_at`，返回 clone；找不到返回 `null`
- `rejectCompetitor`（`database.js:191-197`）：写 `status='rejected'` + `updated_at`，**无返回值**（void）
- 状态可通过 `upsertCompetitor` 任意跳转（`validateCompetitor` 只校验枚举合法性，`validate.js:88-93`），**无状态转移约束**
- `upsertCompetitor` 合并时 `status: data.status || existing.status`（`database.js:134`）—— 空字符串会退回旧值

### 3.4 数据库持久化（`database.js`）

文件：`<userData>/competitor-scout.json`。构造时 `.db` 后缀自动改写为 `.json`（`database.js:11-13`，历史遗留兼容）。

**顶层结构**（4 个集合）：
```json
{ "competitors": [], "scan_history": [], "channels": [], "roadmaps": [] }
```

**写入策略**（`database.js:45-51`）：**全量序列化 + 原子替换**
```js
fs.writeFileSync(dbPath + '.tmp', JSON.stringify(this.data, null, 2))
fs.renameSync(tmp, dbPath)
```
每次写操作都是 O(全库)。`JSON.stringify(..., null, 2)` 带缩进 —— 文件体积约为紧凑格式的 1.5~2 倍。

**加载容错**（`database.js:23-43`）：解析失败时**静默降级为空库**（只 `console.error`），⚠️ 随后任何写操作都会用空数据覆盖原文件 —— **无备份、无恢复**。这是重写时必须修复的数据丢失风险。

**读取隔离**：所有返回值经 `_clone()`（`JSON.parse(JSON.stringify())`，`database.js:57-60`）深拷贝，调用方修改不影响内存态。

**容量上限（魔法数字全列）**：

| 集合 | 上限 | 位置 | 策略 |
|---|---|---|---|
| `scan_history` | **200** | `database.js:279` | `unshift` 后 `slice(0,200)` —— 新的在前 |
| `scan_history[].logs` | **300** | `database.js:294` | `slice(-300)` —— 保留最近 |
| `roadmaps` | **50** | `database.js:395` | `unshift` 后 `slice(0,50)` |
| `competitors` | 无上限 | — | — |
| `channels` | 无上限 | — | — |

**日志落盘节流**（`database.js:295-299`）：`appendScanLog` 用 `_logDirty` 计数器，**每累计 3 条才 `_save()`**，或 `entry.forceSave` 为真时立即落盘。⚠️ 进程崩溃会丢最多 2 条日志。`_logDirty` 是内部字段，在 `getScanHistory`（`database.js:306`）和 `finishScanHistory`（`database.js:325`）中被 `delete`，在 `listScanHistory` 中被解构剔除（`database.js:332`）—— 但**它会被 `getSnapshot()` 原样导出到备份文件**。

### 3.5 ScanHistory 实体（`database.js:257-282`）

```
ScanHistory {
  id            : uuidv4()
  started_at    : ISO
  finished_at   : ISO|null
  query         : string          默认 ''
  trigger       : 'manual'|'loop' 默认 'manual'
  product_name  : string|null
  product_id    : string|null
  found_count   : number   默认 0
  new_count     : number   默认 0
  threat_count  : number   默认 0
  status        : 'running'|'done'|...   默认 'running'
  summary       : string|null
  error         : string|null
  logs          : [{at, stage, message, percent}]
  found_names   : string[]
  new_names     : string[]
  threats       : []
  details       : object|null
  _logDirty     : number    // 内部字段，泄漏进备份
}
```

`listScanHistory(limit=20)`（`database.js:329-340`）剥离 `logs`/`details`/`_logDirty`，替换为 `log_count` + `has_detail:true`（**硬编码 true，无论是否真有 detail**）。完整数据需走 `getScanHistory(id)`。

`finishScanHistory`（`database.js:310-327`）用条件写：`found_names`/`new_names`/`threats`/`details`/`query` 仅在 data 中存在时才覆盖，其余字段无条件写（缺省回落 `0`/`'done'`/`null`）。

**规格文档支持扩展名**（`SUPPORTED_EXT`，`spec-parser.js:8-25`，共 15 种）：
`.txt .md .csv .json .html .htm .xml .log .pdf .docx .doc .xlsx .xls .pptx .rtf`

### 3.6 Channel 实体（`database.js:223-255`）

```
Channel { id: uuidv4(), name, type: 'other', url: null, competitor_count: 1, updated_at: ISO }
```

🔴 **`_syncChannels` 计数只增不减**（`database.js:234`）：`existing.competitor_count = (existing.competitor_count||0) + 1`。每次 `upsertCompetitor` 都对该竞品的每个渠道 +1 —— **同一竞品重复 upsert（扫描/威胁重算/verify 都会触发）会让计数无限膨胀**，且删除竞品时无递减逻辑（`deleteCompetitor` 不碰 channels，`database.js:199-202`）。`competitor_count` 语义上应为「关联竞品数」，实际是「历史写入次数」。重写时应改为按 competitors 实时聚合，不做冗余计数。

渠道名大小写不敏感匹配（`database.js:231`），支持 `string` 和 `{name, type}` 两种输入形态（`database.js:227-229`）。

### 3.7 upsertCompetitor 的合并语义（`database.js:101-179`）

**匹配顺序**：`data.id` 精确匹配 → 否则 `data.name` **小写不敏感**匹配（`database.js:107-108`）→ 否则新建。

字段合并策略分三类：

| 策略 | 字段 | 写法 |
|---|---|---|
| **并集去重** | `source_urls` | `[...new Set([...existing, ...data])]`（`database.js:119-121`）；data 为空时保留 existing |
| **`??` 覆盖**（null/undefined 才回退） | `specs`, `channels`, `tags`, `threat_dimensions`, `threat_method`, `threat_confidence`, `rag_evidence`, `threat_vs`, `primary_product_id`, `primary_product_name`, `vector` | `data.x ?? existing.x ?? 默认` |
| **`\|\|` 覆盖**（假值即回退） | `confirmed_at`, `status` | `data.x \|\| existing.x` |
| **强制刷新** | `last_seen_at`, `updated_at` | `= now` |

⚠️ 只有 `source_urls` 做并集，`channels`/`tags`/`specs` 都是**整体替换** —— 增量扫描传入部分 channels 会丢掉历史渠道。

### 3.8 getStats（`database.js:342-382`）

```
{
  total, pending, confirmed,
  highThreat   : count(threat_score >= 0.65),      // 硬编码阈值 database.js:347
  avgThreat    : 仅对 confirmed 求均值, Math.round(x*100)/100, 空集为 0,
  recentScans  : count(started_at >= now - 7*24*3600*1000),   // 7 天窗口 database.js:354
  coverage     : { price, channels, specs }  // 百分比整数，total=0 时全 0
  topThreats   : listCompetitors({status:'confirmed', limit:5}),
  pendingList  : listCompetitors({status:'pending', limit:8})
}
```

`coverage.price` 判据：`c.price != null || c.price_range`（两者之一即算覆盖，`database.js:360`）。

**`highThreat` 的 0.65 与 `loop.threatThreshold`/`notifications.minThreat` 的 0.65 是三处独立的硬编码**，无单一来源 —— 用户改 loop 阈值不会影响 Dashboard 的 highThreat 统计。

### 3.9 listCompetitors 过滤与排序（`database.js:62-87`）

过滤器：`status`（精确）、`minThreat`（`>=`）、`q`（对 `name+company+description` 拼接后小写 `includes`）、`limit`（**最后应用**，先排序再截断）。

排序（`database.js:79-83`）：`threat_score` 降序 → 相同则 `updated_at` **字符串 localeCompare 降序**（ISO 8601 字典序等价时间序，可行但脆弱）。

### 3.10 导出格式（`export.js`）

**CSV**（`exportCompetitors(list,'csv')`，`export.js:19-37`）：
- 文件名 `competitors-YYYYMMDD-HHmm.csv`
- **BOM 前缀 `﻿`**（`export.js:15`）—— Excel 中文兼容必需
- 11 列固定：名称/公司/品类/价格/价格区间/渠道/状态/威胁指数/威胁说明/官网/描述
- `channels` 用 `' | '` 连接（`export.js:29`）
- 转义规则（`export.js:5-10`）：对象 → `JSON.stringify`；含 `["\n\r,]` 时包双引号并将 `"` 转义为 `""`

**JSON**（`export.js:39-52`）：`{exportedAt, version:1, count, competitors}`

**全量备份**（`exportFullBackup`，`export.js:55-78`）：
```json
{
  "exportedAt": ISO, "version": 1, "app": "competitor-scout",
  "settings": { "llm": {...含明文 apiKey...}, "product", "loop", "notifications", "onboarding" },
  "data": { "competitors", "scan_history", "channels", "roadmaps" }
}
```
文件名 `competitor-scout-backup-YYYYMMDD-HHmm.json`。

⚠️ 备份**明文包含 apiKey**（代码注释 `export.js:65` 自己承认："never dump raw secrets... still include for backup"）。

⚠️ **备份不含 `products`**（多产品主存储）—— `main.js:948` 传入 `products: store.get('products')`，但 `exportFullBackup` 的 settings 对象（`export.js:64-70`）**只挑了 llm/product/loop/notifications/onboarding 五个键，`products` 被丢弃**。这意味着**全量备份会丢失所有多产品数据，只保留 legacy 单产品**。

⚠️ 备份也不含 `ui` 与 `productCompare`。

**`dateStamp()`**（`export.js:80-84`）使用**本地时区**（`getFullYear/getMonth/getDate/getHours/getMinutes`），而所有 `exportedAt` 用 UTC ISO —— 文件名与内容时区不一致。

### 3.11 导入还原（`import:backup`，`main.js:965-987`）

```js
raw.settings.llm           → store.set('llm', {...current, ...raw.llm})       // 浅合并
raw.settings.products      → store.set('products', raw.products)              // 整体替换
raw.settings.product       → store.set('product', raw.product)                // 整体替换
Products.migrate(store)                                                        // 死代码，见 §3.2
raw.settings.loop          → store.set('loop', {...current, ...raw.loop})     // 浅合并
raw.settings.notifications → 浅合并
data = raw.data || raw     → db.restoreSnapshot(data)                          // 整体覆盖
loopEngine.reload()
```

🔴 **导出/导入不对称**（4 处）：
1. 导出**写入** `onboarding`，导入**不读取** → 恢复后引导流程状态丢失
2. 导出**不写入** `products`（§3.10），导入**却尝试读取** `raw.settings.products` → 该分支永远拿不到数据
3. `ui` 两边都无 → 主题/语言不随备份迁移
4. `productCompare` 两边都无

🔴 `restoreSnapshot`（`database.js:424-436`）**无版本校验**，仅检查是否为 object，直接整体覆盖内存并 `_save()` —— **不可撤销，无回滚**。`raw.settings.llm` 的浅合并会用备份里的明文 key 覆盖当前 key。

---

## 4. 配置校验逻辑

### 4.1 validate.js 全量规则

**原子校验器**：

| 函数 | 规则 | 位置 |
|---|---|---|
| `requireString(v, field, {min=1, max=200})` | `String(v).trim()`；`<min` → `${field} 不能为空`；`>max` → `${field} 过长（最多 ${max} 字）` | `:3-8` |
| `optionalString(v, field, {max=2000})` | `null`/`''` → 返回 `''`；trim 后 `>max` → `${field} 过长` | `:10-15` |
| `optionalNumber(v, field)` | `null`/`''` → `null`；非有限数 → `${field} 必须是数字`；`<0` → `${field} 不能为负` | `:17-23` |
| `optionalObject(v, field)` | `null`/`''` → `{}`；字符串先 `JSON.parse`（失败 → `${field} 不是合法 JSON`）；非对象或数组 → `${field} 必须是对象` | `:25-38` |
| `stringList(v)` | 数组 → 逐项取 `string` ‖ `x.name` ‖ `String(x)`，过滤假值；字符串 → **按 `/[,，]/` 分割**（中英文逗号），trim + 过滤空；其他 → `[]` | `:40-52` |

**`validateProduct(input)`**（`:54-64`）—— 返回**恰好 7 个字段**，多余字段被丢弃：

| 字段 | 规则 |
|---|---|
| `name` | 必填，≤**120** |
| `category` | 可选，≤**80** |
| `description` | 可选，≤**4000** |
| `price` | 可选数字，≥0 |
| `specs` | 对象（支持 JSON 字符串） |
| `channels` | stringList |
| `keywords` | stringList |

⚠️ 因返回值是白名单构造，`Products.upsert` 中 `{...ps.items[idx], ...cleaned}` 才能保住 `id`/`created_at`（`products.js:74-79`）。

**`validateCompetitor(input, {partial=false})`**（`:66-96`）—— 逐字段条件写入，未出现的键**不进入结果对象**（配合 `upsertCompetitor` 的 `??` 合并实现真正的 PATCH 语义）：

| 字段 | 触发条件 | 规则 |
|---|---|---|
| `name` | `!partial \|\| input.name != null` | 必填，≤120 |
| `company` | `!= null` | ≤120 |
| `category` | `!= null` | ≤80 |
| `description` | `!= null` | ≤4000 |
| `price` | `!== undefined` | 数字，≥0（**注意用 `!==undefined`，null 会被处理**） |
| `price_range` | `!= null` | ≤80 |
| `price_unit` | `!= null` | ≤8，空值兜底 `'CNY'` |
| `specs` | `!== undefined` | 对象 |
| `channels` | `!== undefined` | stringList |
| `website` | `!= null` | ≤500，非空时必须匹配 `/^https?:\/\//i`，否则 `'官网需以 http(s):// 开头'` |
| `tags` | `!== undefined` | stringList |
| `notes` | `!= null` | ≤4000 |
| `status` | `!= null` | 必须 ∈ `['pending','confirmed','rejected']`，否则 `'无效状态'` |
| `id` | truthy | `String(id)` |

⚠️ **`!= null` 与 `!== undefined` 混用**是刻意的：`price`/`specs`/`channels`/`tags` 用后者，允许显式传 `null` 来清空；其余用前者，`null` 等价于「不修改」。Swift 重写时对应 `Optional<Optional<T>>` 或显式 `.unset/.null/.value` 三态枚举。

**`validateLlm(input)`**（`:98-125`）：

| 字段 | 规则 |
|---|---|
| `provider` | 可选 ≤40，**空值兜底 `'custom'`**（注意与 defaults 的 `'openai'` 不同） |
| `baseUrl` | 必填 ≤300，必须 `^https?://`，**结尾 `/` 被剥除**（`.replace(/\/$/,'')`） |
| `apiKey` | `null` → `''`，否则 `String()`。**无长度/格式校验** |
| `model` | 必填 ≤80 |
| `temperature` | 空 → `0.3`；否则须 `0 ≤ t ≤ 2` 且有限，越界 → `'Temperature 需在 0–2 之间'` |
| `timeoutMs` | 空 → `120000`；否则须 `15000 ≤ t ≤ 600000`，越界 → `'请求超时需在 15–600 秒之间'`；通过后 `Math.round()` |

`llm.js` 侧另有三个常量（`llm.js:3-8`）：`DEFAULT_TIMEOUT_MS=120000`、`RESEARCH_TIMEOUT_MS=180000`、`MIN=15000`、`MAX=600000` —— 与 validate 边界一致。

### 4.2 readiness.js 就绪判定（`readiness.js:4-95`）

**5 项检查，总权重 100**：

| id | title | done 判据 | weight | cta |
|---|---|---|---|---|
| `llm` | 配置大模型 | `baseUrl && model && (apiKey \|\| /localhost\|127\.0\.0\.1/i.test(baseUrl))` | **30** | settings |
| `product` | 完善产品画像 | `products.length>0 && products.some(p => p.name && (p.category \|\| p.description \|\| p.price != null))` | **30** | product |
| `product_rich` | 规格与渠道（推荐） | `products.some(p => channels.length \|\| Object.keys(specs).length \|\| keywords.length)` | **15** | product |
| `first_scan` | 完成首次扫描 | `stats.total>0 \|\| stats.recentScans>0 \|\| onboarding.firstScanDone` | **15** | scan |
| `confirm` | 确认至少 1 个竞品 | `stats.confirmed > 0` | **10** | competitors |

**本地模型豁免**（`readiness.js:17`）：baseUrl 含 `localhost` 或 `127.0.0.1` 时**不要求 apiKey** —— Ollama 等本地部署场景。此规则与 `llm.js:29` 的 `_isLocal()` 校验呼应。

**派生字段**：
```js
score   = Σ(done ? weight : 0)                                       // readiness.js:68
next    = checks.find(c => !c.done) || null                          // :69  首个未完成项
canScan = checks.find(c=>c.id==='llm').done && checks.find(c=>c.id==='product').done   // :70
complete= checks.every(c => c.done)                                  // :72
ready   = score >= 60 && canScan                                     // :78
```

⚠️ `canScan`（`readiness.js:70`）用 `checks.find(...).done` **无空值保护** —— 若 checks 数组被改动会抛 TypeError。

**返回结构**：
```
{ score, maxScore:100, percent:score, ready, complete, canScan,
  checks[], next,
  productName, productCount,
  products: [{id, name, active}],       // active = p.id === activeId
  loopEnabled,
  stats: {total, pending, confirmed, highThreat},
  onboardingCompleted }
```

⚠️ `computeReadiness` 每次调用都触发 `db.getStats()`（全库遍历 + 两次 `listCompetitors` 排序）和 `Products.getActive()`（**含 store 写操作**，见 §3.2）。它被 **13 个 IPC 通道**调用，其中 `product:save`/`product:delete`/`product:set-active`/`settings:save` 每次都会连带一次磁盘写。高频路径上的隐性 I/O，Swift 版应缓存或改为纯函数。

`product_rich` 的 hint 是动态的（`readiness.js:33-35`）：`products.length > 1 ? '已配置 N 个产品，可继续补充' : '至少添加 1 个产品…'` —— 但这个三元判断挂在 **`product` 项**上（`readiness.js:33`），文案与 `product_rich` 项的语义有交叉。

---

## 5. Loop 引擎（`loop-engine.js`）

### 5.1 状态模型

```
LoopEngine {
  store, searchAgent, db,
  onScanComplete, onError, onProgress,   // 默认空函数 (:12-14)
  task      : cron.ScheduledTask | null,
  running   : boolean,
  lastRunAt : ISO | null,
  lastResult: {at, found, newCount, threatCount, historyId} | null,
  lastError : string | null,
}
```

`getStatus()`（`:22-35`）返回：
```
{ enabled, cron, threatThreshold, isScheduled: !!task, isRunning: running,
  lastRunAt, lastResult, lastError, nextHint }
```
配置读取带兜底：`cfg.cron || '0 */6 * * *'`、`cfg.threatThreshold ?? 0.65`。

### 5.2 调度机制

`start()`（`:50-67`）：
1. **先 `this.stop()`**（幂等，防重复调度）—— ⚠️ 但 `stop()` 会写 `loop.enabled=false`，随后第 60 行再写 `true`，产生**两次磁盘写**
2. `cron.validate(expr)` 失败 → 设 `lastError = '无效的 cron: ${expr}'`，触发 `onError`，**直接 return（不抛异常）**
3. `store.set('loop.enabled', true)`
4. `this.task = cron.schedule(expr, () => this.runOnce().catch(...))`

⚠️ `cron.schedule` **未传 options** —— 无 `timezone` 指定（使用系统时区），无 `scheduled:false`（创建即启动）。

`stop()`（`:69-75`）：`task.stop()` + `task = null` + `store.set('loop.enabled', false)`。
`reload()`（`:77-81`）：读 `cfg.enabled`，真则 `start()`，假则 `stop()`。被 `settings:save`（`main.js:438`）和 `import:backup`（`main.js:985`）调用。

### 5.3 cron 人类可读映射（`_humanCron`，`:37-48`）

**硬编码 7 条**，未命中则原样返回表达式：

| 表达式 | 中文 |
|---|---|
| `0 * * * *` | 每小时 |
| `0 */2 * * *` | 每 2 小时 |
| `0 */4 * * *` | 每 4 小时 |
| `0 */6 * * *` | 每 6 小时 **(默认)** |
| `0 */12 * * *` | 每 12 小时 |
| `0 9 * * *` | 每天 09:00 |
| `0 9 * * 1` | 每周一 09:00 |

> macOS 重写建议：这 7 个预设完全可由 `Timer` / `DispatchSourceTimer` 或 `NSBackgroundActivityScheduler` 覆盖，无需引入 cron 解析器。仅当需要支持任意 cron 表达式时才需第三方库。`NSBackgroundActivityScheduler` 更符合 macOS 能耗规范（系统可延迟执行以省电）。

### 5.4 runOnce 执行流（`:83-120`）

```
if (running) throw Error('扫描正在进行中') with err.code='BUSY'    // 并发互斥 :84-88
running = true; lastError = null; lastRunAt = now
try:
  threshold = store.get('loop.threatThreshold') ?? 0.65
  result = await searchAgent.runScan({ threatThreshold, trigger:'loop', onProgress })
  lastResult = { at, found, newCount, threatCount: newThreats?.length||0, historyId||null }
  onScanComplete(result)
  return result           // 不包 {ok}，交给 main 的 handle 统一包装 (:111 注释)
catch: lastError = err.message; onError(err); throw
finally: running = false
```

⚠️ **`BUSY` 用的是原生 `Error` + `err.code='BUSY'`，不是 `AppError`** —— 经 `fail()`（`errors.js:36-48`）处理时**不匹配 `instanceof AppError`**，降级为 `{code:'INTERNAL_ERROR', message:'扫描正在进行中'}`，`BUSY` 码丢失。前端无法据此做「正在扫描中」的特化 UI。重写时应统一为业务错误类型。

### 5.5 通知机制（`notifyUser`，`main.js:264-290`）

```js
const settings = store.get('notifications');
if (!settings.desktop) return;                        // ⚠️ 无空值保护
if (Notification.isSupported()) {
  new Notification({ title, body, urgency: level==='high' ? 'critical' : 'normal' })
    .on('click', () => { restore + focus })
    .show();
}
sendToRenderer('notification:push', {id: Date.now().toString(), title, body, level, time: ISO});
```

**触发规则**（`main.js:336-344`，仅在 loop 的 `onScanComplete` 中）：
- `result.newThreats?.length` → `notifyUser('发现高威胁竞品：${top.name}', '威胁指数 ${(score*100).toFixed(0)}% · ${reason || '多维匹配命中'}', 'high')`
- 否则 `result.newCount > 0` → `notifyUser('竞品扫描完成', '新发现 N 个竞品候选，请确认入库', 'info')`
- 否则不通知

🔴 **`notifications.minThreat`（默认 0.65）在全代码库中从未被读取** —— 过滤实际发生在 `searchAgent` 内部（用 `loop.threatThreshold`）。该配置项是死配置，UI 上暴露给用户会造成「改了没用」的困惑。

⚠️ 手动扫描（`scan:run`）**不发桌面通知** —— 只有 Loop 触发的扫描才通知。这是有意设计（前台操作无需通知），重写时需保留。

---

## 6. 错误体系（`errors.js`）

### 6.1 AppError（`:4-19`）

```js
class AppError extends Error {
  constructor(code, message, details = null)
  name = 'AppError'; code; details
  toJSON() → { code, message, details }
}
```

### 6.2 错误码分类（`Codes`，`:21-29`）

| 常量 | 字面值 | 语义 | 主要抛出点 |
|---|---|---|---|
| `VALIDATION` | `'VALIDATION_ERROR'` | 入参校验失败 | `validate.js` 全部（13 处）、`main.js:538,542,567` |
| `NOT_FOUND` | `'NOT_FOUND'` | 实体不存在 | `main.js:588,625,632,637,696,760,884`、`products.js:73,105,129,147` |
| `PRECONDITION` | `'PRECONDITION_FAILED'` | 前置条件未满足（配置缺失/库为空） | `main.js:648,707,761,805,807,838,846,897,911`、`llm.js:27,30,33` |
| `LLM` | `'LLM_ERROR'` | 模型调用失败 | `llm.js` |
| `SCAN` | `'SCAN_ERROR'` | 扫描流程失败 | `search-agent.js` |
| `QUOTA` | `'LIMIT_REACHED'` | 配额/限流 | ⚠️ **定义但未使用** |
| `INTERNAL` | `'INTERNAL_ERROR'` | 兜底 | `fail()` 对非 AppError 的降级 |

> 注意 `QUOTA` 的常量名与字面值不一致（`QUOTA` → `'LIMIT_REACHED'`），Swift 侧建议直接用字面值做 enum rawValue。

### 6.3 响应信封（`:31-48`）

```js
ok(data = null)  → { ok: true,  data,       error: null }
fail(err)        → { ok: false, data: null, error: {code, message, details} }
```

`fail()` 的降级路径（`:39-47`）：非 `AppError` 一律转 `{code:'INTERNAL_ERROR', message: err?.message || '未知错误', details:null}` —— **原始 stack 丢失**（仅 `main.js:184` 的 `console.error` 保留）。

`assert(condition, code, message, details)`（`:50-52`）：定义了但**全代码库无调用**。

### 6.4 贯穿方式

```
Service 层抛 AppError(Codes.X, '中文消息', details?)
      ↓
main.js handle() 包装器 try/catch                  (main.js:174-188)
      ↓  console.error(`[ipc:${channel}]`, err)
      ↓
fail(err) → { ok:false, data:null, error:{code, message, details} }
      ↓
preload invoke 原样返回（不解包）                    (preload.js:8-10)
      ↓
渲染进程自行判断 res.ok
```

**唯一带 `details` 的错误**：`scan:run` 的前置检查（`main.js:647-651`）附带 `{readiness}`，前端可据此直接渲染待办清单。

🔴 **所有错误消息硬编码中文**（`validate.js`、`products.js`、`main.js` 共约 40 条）。项目最近 4 个 commit 正在做 zh/en 双语化（`c3f995e` "bilingual backend progress and error messages"），但 `validate.js`/`products.js`/`errors.js` **仍是纯中文**。Swift 重写应从一开始就用 `LocalizedError` + `String(localized:)`，错误码作为唯一标识，消息交给 `.strings` 文件。

---

## 7. 重写注意点（易忽略但影响行为）

### 7.1 必须修复的缺陷（按严重度）

| # | 缺陷 | 位置 | 影响 |
|---|---|---|---|
| 🔴1 | **`ui` 键重复定义**，`{lang:'zh'}` 被 `{theme:'dark'}` 覆盖 | `main.js:147-149` vs `156-158` | 语言设置无默认值；`store.get('ui') \|\| {lang:'zh'}` 回退永不触发 |
| 🔴2 | **`window-all-closed` 持久化关闭 Loop** | `main.js:1052-1058` → `loop-engine.js:74` | macOS 关窗后 `loop.enabled=false`，下次启动不自动恢复 |
| 🔴3 | **全量备份丢失 `products`** | `export.js:64-70` 白名单未含 products | 多产品数据无法备份/迁移 |
| 🔴4 | **导入不恢复 `onboarding`/`ui`** | `main.js:973-982` | 导出/导入不对称 |
| 🔴5 | **`_syncChannels` 计数只增不减** | `database.js:234` | `competitor_count` 随 upsert 次数膨胀，删除竞品不递减 |
| 🔴6 | **DB 解析失败静默清空** | `database.js:39-42` | 文件损坏 → 下次写入永久覆盖，无备份 |
| 🟡7 | **`Products.migrate` legacy 分支死代码** | `products.js:12-14` + electron-store defaults 物化 | 旧版单产品备份恢复后产品丢失 |
| 🟡8 | **`notifications.minThreat` 死配置** | `main.js:145`，无任何读取点 | UI 暴露但改了无效 |
| 🟡9 | **`BUSY` 错误码丢失** | `loop-engine.js:86` 用原生 Error | 降级为 `INTERNAL_ERROR` |
| 🟡10 | **`competitors:upsert` 未防 null** | `main.js:593` `data.id` | TypeError → `INTERNAL_ERROR` |
| 🟡11 | **`_logDirty` 泄漏进备份** | `database.js:295` + `getSnapshot()` | 内部字段污染导出文件 |
| 🟡12 | **`rule_score`/`rag_score` 未在 schema 初始化** | `database.js:142-173` vs `214-215` | 字段不一致 |

### 7.2 脱敏逻辑 maskLlm —— 完整往返链路

```
存储:    apiKey = 'sk-abc...xyz9'          (明文落盘 competitor-scout-config.json)
   ↓ maskLlm()                              main.js:292-299
读取:    apiKey = '••••••••xyz9'  (8个 U+2022 + 后4位)
         hasKey = Boolean(key)              ← 额外注入字段，原对象没有
   ↓ 用户在 UI 编辑其他字段后提交
写入:    if (merged.apiKey.startsWith('••••')) merged.apiKey = current.apiKey   main.js:424-426
```

**关键细节**：
- 掩码字符是 **U+2022 BULLET `•`**，固定 **8 个**，后接**真实后 4 位**（`key.slice(-4)`）
- 空 key → 返回 `''`（不是 `'••••••••'`），`hasKey: false`
- 检测前缀只匹配 **4 个 `•`**（`startsWith('••••')`），比生成的 8 个宽松 —— 容错设计
- **`maskLlm` 只用于 2 处**：`app:bootstrap`（`main.js:378`）、`settings:get`（`main.js:405`）
- **绕过口**：`settings:get-full`（`main.js:412`）、`export:backup`（`main.js:946`）返回/写入明文

> **macOS 重写强烈建议**：apiKey 存入 **Keychain**（`kSecClassGenericPassword`）而非 UserDefaults/plist，`hasKey` 由 Keychain 查询得出，UI 层永远不回传密钥（用「已配置 / 清除 / 重新输入」三态替代掩码往返）。这样可彻底删掉 `startsWith('••••')` 这类脆弱的哨兵逻辑，`settings:get-full` 通道也可取消。

### 7.3 数据迁移链（3 层，全部在启动前完成）

```
① Roaming 旧目录 → 当前 userData             main.js:99-110  (仅 config，仅一次)
   %APPDATA%/competitor-intel/competitor-intel-config.json
   → <userData>/competitor-scout-config.json

② 同目录文件改名（品牌重命名遗留）             main.js:79-96  (调用 2 次: 启动时 + initServices)
   competitor-intel-config.json → competitor-scout-config.json
   competitor-intel.json        → competitor-scout.json
   规则: 源存在 && 目标不存在 → copyFileSync（保留源文件，非移动）

③ .db 后缀自动改 .json                        database.js:11-13

④ store.product → store.products.items       products.js:16-28  ⚠️ 实际为死代码
```

`migrateLegacyDataFiles` 被调用两次（`main.js:107` 和 `main.js:304`），第二次是幂等空操作。所有迁移失败都只 `logBoot` 不中断启动（`main.js:92-94, 108-110`）。

> Swift 重写若不需要兼容 Electron 版数据，①②③④ 全部可删。若需要，只需实现「读取旧 JSON → 映射到新模型」的一次性导入器，并保留 `competitor-scout.json` 的读取能力。

### 7.4 默认值 / 魔法数字总表

| 值 | 含义 | 位置 |
|---|---|---|
| `'https://api.openai.com/v1'` | LLM baseUrl 默认 | `main.js:118` |
| `'gpt-4o-mini'` | LLM model 默认 | `main.js:121` |
| `0.3` | temperature 默认（validate 与 defaults 一致） | `main.js:122` / `validate.js:109` |
| `120000` | timeoutMs 默认 | `main.js:123` / `validate.js:117` / `llm.js:4` |
| `180000` | RESEARCH_TIMEOUT_MS | `llm.js:6` |
| `15000` / `600000` | timeout 上下界 | `validate.js:119` / `llm.js:7-8` |
| `0` / `2` | temperature 上下界 | `validate.js:111` |
| `'0 */6 * * *'` | loop cron 默认（每 6 小时） | `main.js:140` / `loop-engine.js:26,33,53` |
| `0.65` | loop.threatThreshold 默认 | `main.js:141` / `loop-engine.js:27,95` |
| `0.65` | notifications.minThreat（**未使用**） | `main.js:145` |
| `0.65` | getStats.highThreat 阈值（**独立硬编码**） | `database.js:347` |
| `0.4` | roadmap 竞品优选威胁阈值 | `main.js:851` |
| `3` | roadmap 优选池启用最小数量 | `main.js:853` |
| `'12m'` | roadmap horizon 默认 | `main.js:868` |
| `5` | threat topK | `main.js:604,723,775` |
| `50` | bm25Rank 默认 topK | `main.js:839` |
| `20` | history:list / roadmap:list 默认 limit | `main.js:880,923` |
| `200` | scan_history 上限 | `database.js:279` |
| `300` | 单次扫描 logs 上限 | `database.js:294` |
| `3` | 日志落盘节流计数 | `database.js:296` |
| `50` | roadmaps 上限 | `database.js:395` |
| `5` / `8` | topThreats / pendingList 条数 | `database.js:379-380` |
| `7*24*3600*1000` | recentScans 时间窗（7 天） | `database.js:354` |
| `60` | readiness.ready 分数门槛 | `readiness.js:78` |
| `30/30/15/15/10` | readiness 五项权重 | `readiness.js` |
| `99` | onboarding.complete 的 step 值 | `main.js:398` |
| `'CNY'` | price_unit 默认 | `database.js:149` / `validate.js:76` |
| `1320×880` / `1024×680` | 窗口尺寸 / 最小尺寸 | `main.js:201-204` |
| `'#0b0d13'` | 窗口背景色 | `main.js:207` |
| `{x:16,y:18}` | mac traffic light 位置 | `main.js:210` |
| `500` / `300` | 启动失败退出延迟(ms) | `main.js:1037,1046` |
| `1200` | spec-parser preview 截断长度 | `spec-parser.js:82` |
| 长度上限 | 120(name) / 80(category) / 4000(description) / 500(website) / 8(price_unit) / 300(baseUrl) / 80(model) / 40(provider) | `validate.js` |

### 7.5 边界与容错行为（Swift 侧需显式实现）

1. **`handle()` 的契约透传**（`main.js:179-181`）：返回值含 `ok`+`error` 时不二次包装。若 Swift 用 `Result<T, Error>` 则天然规避，但要注意 `loop:run-now` 返回的 `runScan` 结果**碰巧不含这两个 key**，所以会被包装 —— 行为依赖于返回值形状，脆弱。

2. **深拷贝隔离**（`database.js:57-60`）：所有 DB 读返回 `JSON.parse(JSON.stringify())`。Swift 的 `struct` 值语义天然满足，无需额外处理 —— 这是重写的净收益。

3. **原子写**（`database.js:48-50`）：tmp + rename。Swift 用 `FileManager.replaceItemAt` 或 `Data.write(options: .atomic)`。

4. **`getActive` 的写副作用**（`products.js:48-52`）必须拆解 —— 在 SwiftUI 中 getter 触发状态写会导致 "Modifying state during view update" 运行时警告。

5. **`computeReadiness` 的隐性 I/O**：被 13 个通道调用，每次触发 `getStats()`（全库两次排序）+ `getActive()`（一次磁盘写）。Swift 版应改为纯计算 + `@Published` 缓存失效。

6. **cron 时区未指定**（`loop-engine.js:61`）：使用系统本地时区。macOS 用 `NSBackgroundActivityScheduler` 时需注意系统可能延迟执行以省电 —— 若严格要求整点触发需用 `Timer` + 计算下次触发点。

7. **`shell:open-external` 的宽松返回**（`main.js:989-992`）：URL 不匹配 `^https?://` 时**不打开但仍返回 `{opened:true}`** —— 前端无法感知失败。Swift 版应返回真实结果。

8. **`preload.on()` 白名单静默失败**（`preload.js:133`）：非法频道返回空函数，无任何报错。

9. **listCompetitors 的 limit 在排序后应用**（`database.js:79-85`）—— 是 "top N by threat"，不是 "first N"。

10. **`upsertCompetitor` 的 name 去重是大小写不敏感的**（`database.js:107-108`）—— "Sony WH-1000XM5" 与 "sony wh-1000xm5" 视为同一条。Swift 用 `caseInsensitiveCompare` 或统一 `.lowercased()` 作为字典键。

11. **CSV 的 BOM**（`export.js:15`）：`'﻿' + content`，Excel 中文兼容必需，不可省略。

12. **`dateStamp()` 用本地时区，`exportedAt` 用 UTC**（`export.js:80-84` vs `:45`）—— 同一文件内时区不一致。

### 7.6 架构层面的重写建议

| Electron 实现 | macOS 原生对应 | 备注 |
|---|---|---|
| electron-store（JSON plist） | `UserDefaults` + `Codable`，或 `.plist` | apiKey 单独走 Keychain |
| `database.js` 全量 JSON 读写 | **SwiftData / Core Data** 或 GRDB | 现有实现每次写 O(全库)，竞品数上千后明显卡顿；原生 SQLite 无 Electron 的原生模块编译顾虑，应直接采用 |
| `ipcMain.handle` × 47 | Swift `actor` / `@MainActor` service 方法 | 47 个通道可归并为 8 个 service：App/Settings/Product/Competitor/Scan/Threat/Roadmap/Loop |
| `sendToRenderer` × 7 频道 | `AsyncStream` / `Combine.PassthroughSubject` / `@Published` | progress 事件天然适合 `AsyncStream<ScanProgress>` |
| `{ok, data, error}` 信封 | `Result<T, AppError>` / `throws` | Swift 原生错误传播，信封可完全取消 |
| node-cron | `NSBackgroundActivityScheduler` 或 `Timer` | 7 个预设不需要 cron 解析器 |
| `Notification` (Electron) | `UNUserNotificationCenter` | 需请求授权（Electron 版无此步骤） |
| `dialog.showOpenDialog/showSaveDialog` | `NSOpenPanel` / `NSSavePanel` | 沙盒化后需 security-scoped bookmark |
| `webUtils.getPathForFile` 拖拽取路径 | `NSItemProvider` / `onDrop` + `URL` | 沙盒下拖入文件自动获得访问权 |
| `shell.openExternal` | `NSWorkspace.shared.open(_:)` | 保留 https 白名单校验 |
| 单实例锁 | macOS 天然单实例（LSMultipleInstancesProhibited） | `second-instance` 逻辑可删 |

**沙盒化提醒**：若上架 Mac App Store，`NSOpenPanel` 选中的规格书路径需转 security-scoped bookmark 才能跨会话访问；当前 Electron 版直接存明文路径的做法不可移植。

---

## 附：IPC 通道快速索引（47 条）

```
app:bootstrap            main.js:368     product:parse-spec-files  main.js:489
app:readiness            main.js:384     product:apply-spec-fields main.js:535
onboarding:get           main.js:386     competitors:list          main.js:584
onboarding:save          main.js:388     competitors:get           main.js:586
onboarding:complete      main.js:394     competitors:upsert        main.js:592
settings:get             main.js:404     competitors:delete        main.js:624
settings:get-full        main.js:412     competitors:confirm       main.js:630
settings:save            main.js:420     competitors:reject        main.js:636
llm:test                 main.js:452     scan:run                  main.js:643
product:get              main.js:458     history:get               main.js:668
product:list             main.js:463     agent:confirm-batch       main.js:674
product:save             main.js:469     agent:verify-one          main.js:694
product:delete           main.js:477     threat:analyze-all        main.js:705
product:set-active       main.js:482     threat:match              main.js:756
threat:compare-matrix    main.js:803     loop:status               main.js:892
threat:compare-get       main.js:834     loop:start                main.js:894
threat:bm25-rank         main.js:836     loop:stop                 main.js:903
roadmap:generate         main.js:843     loop:run-now              main.js:908
roadmap:latest           main.js:879     dashboard:stats           main.js:917
roadmap:list             main.js:880     history:list              main.js:923
roadmap:get              main.js:881     channels:list             main.js:924
roadmap:delete           main.js:886     export:competitors        main.js:927
export:backup            main.js:943     import:backup             main.js:965
shell:open-external      main.js:989
```

---

# 第二部分 · AI 与算法层


> 分析对象：`/Users/wangyaominde/Downloads/项目代码/web_dev/竟品调研分析`
> 覆盖文件：`llm.js`(222) / `search-agent.js`(545) / `threat-analyzer.js`(458) / `roadmap-agent.js`(232) / `spec-parser.js`(520) / `param-compare.js`(248) / `bm25.js`(199) / `vector-matcher.js`(250) + `errors.js` / `main.js` 相关 IPC
> 目的：为 macOS 原生（Swift/SwiftUI）完全重写提供可照抄级别的算法与 prompt 规格

---

## 1. LLM 客户端（`electron/services/llm.js`）

### 1.1 协议
标准 OpenAI Chat Completions，硬编码路径 `POST {baseUrl}/chat/completions`（`llm.js:87`）。`baseUrl` 末尾斜杠会被剥掉（`llm.js:37`）。

```
Headers: Content-Type: application/json
         Authorization: Bearer {apiKey}
Body:    { model, messages, temperature, [response_format: {type:'json_object'}] }
取值:    data.choices[0].message.content
```

无 streaming、无 tool calling、无 function calling、无 usage 统计。响应只取 `content`，`content == null` 抛「LLM 返回空内容」（`llm.js:131-135`）。

### 1.2 配置校验（`llm.js:24-43`）

| 检查 | 失败错误 |
|---|---|
| `!baseUrl` | `PRECONDITION` 「请先配置 LLM Base URL」 |
| `!apiKey && !isLocal(baseUrl)` | `PRECONDITION` 「请先在设置中配置 LLM API Key」 |
| `!model` | `PRECONDITION` 「请先配置 LLM Model」 |

本地判定：`/localhost|127\.0\.0\.1|0\.0\.0\.0/i`（`llm.js:53`）。本地时 apiKey 缺省填字面量 `'ollama'`（`llm.js:38`）。默认 `temperature = 0.3`（`llm.js:40`）。

### 1.3 超时策略（四档常量，`llm.js:4-8`）

```
DEFAULT_TIMEOUT_MS  = 120_000   // 普通 chat
RESEARCH_TIMEOUT_MS = 180_000   // research() 下限
MIN_TIMEOUT_MS      =  15_000   // clamp 下界
MAX_TIMEOUT_MS      = 600_000   // clamp 上界
```

```
clampTimeout(ms):
    n = Number(ms)
    if !isFinite(n): return 120_000
    return min(600_000, max(15_000, round(n)))

chat 超时      = clamp(options.timeoutMs ?? cfg.timeoutMs ?? 120_000)
research 超时  = clamp(options.timeoutMs ?? max(cfg.timeoutMs, 180_000))
```

实现用 `AbortController` + `setTimeout`，`finally` 里 `clearTimeout`（`llm.js:84-98`）。**没有重试、没有退避。**

### 1.4 JSON 模式降级链（`chatJson`，`llm.js:140-168`）

```
try:  chat(json:true) → _parseJson
catch err:
    if err.details.timeout        → 直接抛（不重试，注释：避免连续卡两倍时间）
    if err.details.status === 400 → chat(json:false) → _parseJson   // 模型不支持 response_format
    if /无法解析/.test(msg)        → 直接抛（JSON 坏了，重试无用）
    if /无法连接|超时/.test(msg)   → 直接抛
    else → 兜底再试一次 chat(json:false)，失败则抛**原始** err（非 e2）
```

`_parseJson` 四级解析（`llm.js:170-196`）：
1. trim
2. 剥 ` ```json ... ``` ` 围栏：`/```(?:json)?\s*([\s\S]*?)```/i`
3. `JSON.parse(text)`
4. 正则捞第一个 `{...}` → parse；再捞 `[...]` → parse
5. 全失败 → `AppError(LLM, '无法解析 LLM JSON 响应', {preview: text.slice(0,200)})`

### 1.5 错误分类 → 用户提示映射

| 触发 | code | 用户可见文案 | details |
|---|---|---|---|
| AbortError / `/aborted\|timeout/i` | `LLM_ERROR` | `LLM 请求超时（>{N}s）。可在设置中提高「请求超时」，或检查网络/API 线路` | `{timeout:true, timeoutMs, baseUrl}` |
| fetch failed / ECONNRESET / ETIMEDOUT / ENOTFOUND / ECONNREFUSED / network | `LLM_ERROR` | `无法连接 LLM 服务：{msg}` | `{timeout:false}` |
| HTTP 401 | `LLM_ERROR` | `API Key 无效或未授权` | `{status, body:前300字符}` |
| HTTP 429 | `LLM_ERROR` | `请求过于频繁，请稍后重试` | 同上 |
| HTTP 404 | `LLM_ERROR` | `接口地址或模型不存在，请检查 Base URL / Model` | 同上 |
| 其它非 2xx | `LLM_ERROR` | `LLM 请求失败 ({status})` | 同上 |
| content == null | `LLM_ERROR` | `LLM 返回空内容` | — |

统计对象（`llm.js:17`）：`{calls, failures, lastError, lastLatencyMs}`，成功时 `lastError` 置 null。

`Codes` 枚举（`errors.js`）：`VALIDATION_ERROR / NOT_FOUND / PRECONDITION_FAILED / LLM_ERROR / SCAN_ERROR / LIMIT_REACHED / INTERNAL_ERROR`。IPC 统一 `{ok, data, error:{code,message,details}}` 信封。

### 1.6 `research()` 统一入口（`llm.js:201-219`）

所有业务 Agent 只走这一个方法。固定 system 前缀 + 调用方 `systemExtra` 拼接，`temperature` 默认 **0.2**：

> 你是专业的竞品情报分析师（Competitor Scout Agent）。
> 你的任务是搜集、结构化并验证竞品信息。
> 输出必须严格为 JSON，不要包含解释性文字。
> 关注维度：产品名、公司、价格、规格参数、销售渠道、官网、差异点、威胁点。
> `{systemExtra}`

**重写要点**：Swift 侧只需实现一个 `research(prompt:systemExtra:temperature:timeout:)`，其它 6 个 Agent 全部是它的调用者。

---

## 2. 智能扫描流水线（`search-agent.js`）

### 2.1 完整流程图

```
runScan(options)                                    [search-agent.js:38]
  │
  ├─ products = Products.list(store) ?? [store.get('product')]      :19-36
  │  若全空 → throw '请先在「我的产品」中配置至少一个产品'            :41-43
  │
  ├─ query = options.query ?? _buildQuery(product)                  :48-49
  │     _buildQuery = [name, category, ...keywords].join(' ')
  │                   + ' 竞品 同类产品 价格 渠道'                    :315-322
  ├─ historyId = db.createScanHistory(query, {trigger, product_*})  :52
  │
  ├─ [5%]  stage:'start'        「开始扫描（后台 Loop|手动）· 基准：{name}」forceSave
  ├─ [8%]  stage:'discover'     「正在调用 LLM 研究竞品（目标 N 个，可能需 30–180s）…」
  ├─ [12%] stage:'discover'     「研究查询：{query 截断120字}」
  │
  ├─ ① DISCOVER  _discover(product, query, limit=8)   1 次 LLM      :91 / :324
  │      → candidates[]
  ├─ [30%] stage:'discover-done'「发现 N 个候选：{前8个名字顿号连接}」forceSave
  │
  ├─ existingAll = db.listCompetitors({})   // 全量作为 BM25 语料底  :105
  │
  ├─ ② ENRICH   for each candidate (串行)  N 次 LLM                 :117-140
  │      [30% + i/N*25%] stage:'enrich' 「补全情报 (i/N): {name}」
  │      成功 → 「已补全 (i/N): {name} · 标价 X · 渠道 K」
  │      失败 → stage:'enrich-warn' 「补全失败，保留初稿: {name}」（吞异常，保留原候选）
  │
  ├─ draftCorpus = [...existingAll, ...enriched.map(加临时 id `draft-{i}-{name}`)]  :151-159
  │
  ├─ [55%] stage:'rag' 「开始威胁判定：共 N 个候选（BM25 召回 + RAG）」
  ├─ ③ SCORE    for each enriched (串行)                            :161-236
  │      [55% + i/N*30%] stage:'rag' 「威胁判定 (i/N): {name}」
  │      existing = db.findByName(name);  isNew = !existing
  │      scored = threat.scoreAgainstProducts(scanProducts, target, {
  │                 corpus: draftCorpus, useRag:true, topK:5,
  │                 ragProductIds:[activeProductId] })              :182-187
  │      db.upsertCompetitor({...})                                 :189-215
  │      stage:'scored' 「{name} 威胁 XX% · 新增|更新」
  │      若 scored.threatScore >= threshold 且 (isNew || 旧分 < 新分-0.1)
  │           → newThreats.push({id,name,threatScore,reason})       :225-234
  │
  ├─ [88%] stage:'verify' 「Agent 正在交叉校验候选质量…」
  ├─ ④ VERIFY   取 status==='pending' 按 threat_score 降序 **前 3 个**  :239-250
  │      verifyCompetitor(item) —— 每个 1 次 LLM + 1 次重打分（含 LLM）
  │      异常吞掉（non-fatal）
  │
  ├─ [100%] stage:'done' 「扫描完成：发现 F，新增 N，高威胁 T」forceSave
  └─ db.finishScanHistory(historyId, {...details})                  :259-282

catch → appendScanLog({stage:'error'}) + finishScanHistory(status:'error') + rethrow  :291-312
```

**LLM 调用总次数** ≈ `1 (discover) + N (enrich) + N×P_rag (score) + 3×2 (verify)`，全部**串行**。N=8 时约 8+1+8+6 = **23 次** —— 这是「扫描要 3–10 分钟」的根因。

**返回值**：`{found, newCount, newThreats, competitors: db.listCompetitors({limit:50}), historyId}`

**进度事件通道**（`logProgress`，`:58-66`）：双写 —— `db.appendScanLog(historyId, p)`（异常吞掉）+ `onProgress({...p, historyId, trigger})`。`forceSave:true` 标记见于 start / discover-done / done / error 四处。事件 stage 全集：
`start | discover | discover-done | enrich | enrich-warn | rag | scored | verify | agent-verify | done | error`

### 2.2 Discover prompt（`:324-385`）

**systemExtra**：
> 你具备市场与产品研究能力。若某字段不确定，用 null 或空数组，**不要编造精确到分的虚假价格**；可用合理价格区间。

**user prompt 核心指令（原文）**：
> 请基于你的知识与公开市场信息，列出与下列产品最相关的竞品（最多 `{limit}` 个）。
> 搜索意图: `{query}`
> 己方产品: 名称 / 品类 / 描述 / 价格 / 关键词（缺省填「未填」）
> 要求:
> 1. 必须是真实存在或市场常见的竞品/替代品
> 2. 覆盖直接竞品与跨界替代
> 3. 尽量包含价格区间、主要渠道

**输出 schema**（`{competitors:[...]}`）：

```
name, company, category, description,
price(数字|null), price_range("如 ¥99-199"), price_unit("CNY"),
specs{关键规格:值}, channels[天猫|京东|官网|线下],
website, source_urls[], tags["直接竞品"], notes("为何相关")
```

**解析容错**（`:365`）：接受 `data.competitors || data.items || data.results`；非数组返回 `[]`；`filter(c => c && c.name)` → `slice(0, limit)` → 逐字段类型归一（`price` 走 `Number()`，`specs` 必须 object，`channels/source_urls/tags` 必须 Array，否则给默认空值）。

> ⚠️ **本产品没有真实联网搜索。** 所谓「智能扫描」= LLM 参数化知识回忆。`source_urls` 由模型编造/留空。macOS 重写时这是最大的产品决策点（是否接入真实 Web Search）。

### 2.3 Enrich prompt（`:387-430`）

**systemExtra**：
> 补全公开市场常见信息；不确定则保留 null。confidence 表示信息可信度 0-1。

**user prompt**：塞入 `己方产品参考`、`竞品名`、`公司`，以及 `已知: JSON.stringify(candidate)`（**整个候选对象序列化回灌**），要求返回同构 JSON + 多一个 `confidence: 0.0` 字段。

**合并策略**（`:416-429`）：`{...candidate, ...data}` 浅覆盖，再对 5 个字段做「LLM 值不合法就回退候选值」保护：

```
name         = data.name || candidate.name
specs        = isObject(data.specs)      ? data.specs      : candidate.specs
channels     = isArray(data.channels)    ? data.channels   : candidate.channels
source_urls  = isArray(data.source_urls) ? data.source_urls: candidate.source_urls
price        = (data.price != null && !== '') ? Number(data.price) : candidate.price
```

### 2.4 Verify prompt（`verifyCompetitor`，`:435-542`）

**systemExtra**：
> 严格审核：非竞品应 valid=false 或 is_competitor=false。corrections 只填需要修正的字段。

**user prompt**：`己方产品 JSON`（name/category/price/description）+ `待确认竞品 JSON`（name/company/category/description/price/price_range/specs/channels/website/**threat_score**）。

**输出 schema**：

```json
{ "valid": true, "is_competitor": true, "confidence": 0.0,
  "corrections": { "price":null,"price_range":null,"specs":{},"channels":[],
                   "description":null,"website":null,"company":null },
  "recommend_status": "confirmed|pending|rejected",
  "verify_notes": "审核说明" }
```

**修正应用规则**（`:486-502`，每条都有非空守卫）：
- `price != null` → `Number()`
- `price_range` truthy → 覆盖
- `specs` 非空对象 → **浅合并** `{...旧specs, ...corrections.specs}`
- `channels` 非空数组 → **整体替换**（非合并）
- `description / website / company` truthy → 覆盖

**否决路径**（`:504-508`）：`is_competitor === false || valid === false` → `status='rejected'`，notes 追加 `verify_notes`，**直接 upsert 返回，跳过重打分**。

**通过路径**：合并后用**全库语料**重打分（`corpus = db.listCompetitors({})`，`useRag:true, topK:5`；注意此处**不传 `ragProductIds`**，故多产品时只对 `list[0]` 走 RAG）。

**自动确认三条件全满足**（`:534-539`）：

```
data.recommend_status === 'confirmed'
&& Number(data.confidence) >= 0.8
&& scored.threatScore     >= 0.7
→ status='confirmed', confirmed_at=ISO now
```

否则保持 pending，交人工确认。

### 2.5 去重逻辑

**只有一处**：`db.findByName(enriched.name)`（`:169`）—— **名称精确匹配**。没有大小写归一、没有模糊匹配、没有别名表、没有 website/域名去重。「小米手环 8」与「小米手环8」会入库两条。

`draftCorpus` 用临时 id `draft-{i}-{name}`（`:154`）避免 BM25 索引 id 冲突，但同一轮内两个同名候选仍会各自成文档。

**重写建议**：加一层 normalize（去空格/全半角/大小写）+ website host 匹配 + 编辑距离兜底。

### 2.6 候选入队 / 高威胁告警队列

```
threshold = options.threatThreshold
         ?? store.get('loop.threatThreshold')
         ?? 0.65

入队条件: score >= threshold
       && ( isNew  ||  existing.threat_score < score - 0.1 )
```

`- 0.1` 是**抖动抑制常量**：已有竞品必须涨 10 个百分点以上才重新告警，避免 LLM 每轮小幅波动刷屏（`:225-234`）。

---

## 3. 威胁评分（`threat-analyzer.js` + `vector-matcher.js`）—— 核心算法

### 3.1 总体结构（三层融合）

```
                  ┌──────────────────────────────┐
product ─┬───────▶│ ① 规则层 VectorMatcher.score │──▶ base{threatScore, dimensions[8], vector[8], reason}
         │        └──────────────────────────────┘
competitor        ┌──────────────────────────────┐
         ├───────▶│ ② BM25 召回 _retrieveEvidence │──▶ evidence{query, selfBm25, neighbors[topK=5]}
corpus ──┘        └──────────────────────────────┘
                                 │
                  ┌──────────────▼───────────────┐
                  │ ③ RAG 判定 _ragJudge (LLM)   │──▶ {threatScore, dimensions, confidence, ...}
                  └──────────────┬───────────────┘
                                 ▼
                    ④ 置信度加权融合 + positioning 校准
```

### 3.2 ① 规则层：8 维加权（`vector-matcher.js:16-25`）

```
DIMENSIONS = [
  { price,        '价格竞争力',  weight 0.20 },
  { category,     '品类重合',    weight 0.15 },
  { features,     '规格/功能',   weight 0.20 },
  { channels,     '渠道重合',    weight 0.15 },
  { positioning,  '定位相似',    weight 0.15 },
  { price_edge,   '价格压制',    weight 0.08 },
  { channel_edge, '渠道广度',    weight 0.04 },
  { completeness, '情报完整度',  weight 0.03 },
]                                   Σ = 1.00
```

#### 各维度计算式

**price — 价格接近度**（`:119-126`）

```
num(v) = isFinite(Number(v)) && Number(v) > 0 ? Number(v) : null
a = num(ourPrice); b = num(theirPrice)
if a == null || b == null:  return 0.35          ← 未知时「中性偏弱」魔法数
ratio = min(a,b) / max(a,b)
return ratio ^ 0.8                               ← 指数 0.8，压平衰减
```

**category — 品类重合**（`:137-146`）

```
score = 0
if ourCat && theirCat && (ourCat.includes(theirCat) || theirCat.includes(ourCat)):
    score += 0.7                                  ← 子串双向包含
blob = lower(competitor.name + ' ' + competitor.description + ' ' + theirCat)
hits = keywords.filter(k => blob.includes(k))
if keywords.length:      score += 0.3 * (hits.length / keywords.length)
else if blob.includes(ourCat): score += 0.3
return min(1, score)
```

**features — 规格/功能重合**（`:148-183`）

```
pKeys = keys(ourSpecs); cKeys = keys(theirSpecs)
if pKeys.length && cKeys.length:
    // (a) 键集 Jaccard（小写归一）
    score = |pSet ∩ cSet| / |pSet ∪ cSet|
    // (b) 共有键的值接近度
    valHits = 0; valTotal = 0
    for k in pKeys where 存在大小写无关同名 ck in cKeys:
        valTotal++
        if lower(str(pv)) == lower(str(cv)):  valHits += 1
        else if 双方可转数字:                  valHits += min(|pv|,|cv|) / max(|pv|,|cv|)
    if valTotal > 0:
        score = score*0.6 + (valHits/valTotal)*0.4    ← 6:4 混合
else:
    score = textSimilarity(ourDesc, theirDesc) * 0.7  ← 无 specs 时降级并打 0.7 折
return min(1, score)
```

**channels — 渠道重合**（`:185-194`）

```
a = normalize(ourChannels); b = normalize(theirChannels)   // 支持 string 或 {name}
if !a.length || !b.length:
    return b.length ? 0.25 : 0.15                 ← 两个魔法兜底值
inter = count( x∈a : ∃y∈b, y.includes(x) || x.includes(y) )   ← 双向子串匹配
return min(1, inter / max(a.length, 1))           ← 分母是**我方**渠道数
```

**positioning — 定位相似**（`:59-62` + `_textSimilarity :213-234`）

```
textA = [ourName, ourCat, ourDesc, ...ourKeywords].join(' ')
textB = [theirName, theirCompany, theirCat, theirDesc].filter(Boolean).join(' ')
positioning = Jaccard(tokens(textA), tokens(textB))
    tokens(s): latin  = s.match(/[a-z0-9]{2,}/g)          ← 注意：≥2 字符
               cjk    = s.replace(/[^一-鿿]/g,'') ← 全串拼接后取 bigram
               bigrams(cjk)
    若任一 token 集为空 → return 0.1                       ← 魔法兜底
```

**price_edge — 对方低价压制**（`:128-135`）

```
if a==null || b==null: return 0.2
if b >= a:             return 0.1                 ← 对方不便宜，几乎不构成压制
discount = (a - b) / a
return min(1, discount * 1.5)                     ← ×1.5 放大：便宜 66.7% 即打满
```

**channel_edge — 对方渠道更广**（`:196-202`）

```
a = ourChannelCount; b = theirChannelCount
if b == 0:  return 0.1
if b <= a:  return 0.2
return min(1, 0.3 + (b - a) * 0.15)               ← 每多 1 个渠道 +0.15，起点 0.3
```

**completeness — 情报完整度**（`:204-211`，纯累加，满分 1.0）

```
price != null || price_range  → +0.30
specs 非空                     → +0.30
channels 非空                  → +0.25
website 非空                   → +0.15
```

#### 规则层最终合成（`:67-80`）

```
vector = [price, category, features, channels, positioning, price_edge, channel_edge, completeness]

weighted = Σ(dims[k] * w_k) / Σ(w_k)              // Σw = 1.0，除法实为 no-op
weighted = clamp(weighted, 0, 1)

base_vec = [0.7 × 8]
cos      = cosine(vector, base_vec)
threatScore = min(1, weighted * 0.85 + cos * 0.15)
threatScore = round(threatScore * 1000) / 1000    // 三位小数
```

> ⚠️ **算法陷阱（必须在重写时决策）**：`base = [0.7]*8` 是**常数向量**，余弦对标量缩放不变，因此
> `cos(v, [0.7]*8) = cos(v, [1]*8) = Σvᵢ / (‖v‖·√8) = mean(v)/rms(v)`
> 这不是「与基准的相似度」，而是**向量的「平坦度」**。后果：一个各维都是 0.05 的极弱竞品，cos = 1.0，白拿 **+0.15** 底分；而一个「品类 1.0、其余 0」的强单点竞品，cos = 1/√8 ≈ 0.354，只得 +0.053。**该项系统性抬高弱竞品、压低尖锐竞品。** Swift 重写时建议直接删掉这一项或改成真正的基准向量。

`reason` 生成（`:236-247`）：取 dims 降序前 3 且 **v ≥ 0.4** 的维度 → `主要威胁来自：品类重合85%、规格/功能72%。`；一个都不满足 → `{name} 与本品重合度有限，暂为观察级竞品。`

### 3.3 ② BM25 证据召回（`threat-analyzer.js:285-331`）

**查询构造**（`_buildQuery :285-295`）：

```
query = productToQuery(product) + ' ' + competitor.name
      + ' ' + competitor.category + ' ' + competitor.description
```

**证据检索**（`_retrieveEvidence :297-331`）：

```
docs = corpus.filter(c => c.id || c.name).map(competitorToDoc)
if 当前竞品不在 docs 中: docs.push(competitorToDoc(competitor))   ← 保证语料非空
index = new BM25Index(docs)                        ← 每次调用**全量重建索引**
hits  = index.search(query, {topK, excludeIds:[competitor.id]})

// 自身相关度：单文档索引单独算
selfOnly  = new BM25Index([competitorToDoc(competitor)])
selfBm25  = round(selfOnly.score(query, selfOnly.docs[0]) * 1000)/1000

return { query: query.slice(0,500),
         selfBm25,
         neighbors: hits.map(h => ({id, name, score(3位小数), scoreNorm,
                                    snippet: text.slice(0,220), price, category})) }
```

### 3.4 ③ RAG 判定 prompt（`_ragJudge`，`:333-400`）

**systemExtra**：
> 仅输出 JSON。这是 RAG 威胁评估：以证据为准，结构化维度为辅。

**user prompt 五段式结构**：

```
## 己方产品      名称/品类/描述/价格/规格(JSON)/渠道(JSON)/关键词(JSON)
## 待评估竞品    名称/公司/品类/描述/价格(price ?? price_range ?? '未知')/规格/渠道/网站
## 规则基线分（可参考，勿盲从）   threatScore / dimensions(JSON) / rule_reason
## BM25 检索证据（库内相关竞品）
     自身与查询相关度 selfBm25: {值}
     [证据i] {name} | BM25={score} | 品类={cat} | 价格={price} | 摘要={snippet 220字}
     （无邻居时填「（语料库中暂无其它相关竞品证据）」）
## 判定要求
```

**判定要求原文（最值得复刻的部分）**：
> 1. 威胁分 0~1，越高越危险（直接竞品、同价位、同渠道、功能重叠高 → 高威胁）
> 2. 必须引用检索证据或结构化字段，**禁止编造不存在的价格/参数**
> 3. 若证据不足，**降低分数**并在 reason 中说明不确定性
> 4. dimensions 给出 0~1 细分

**输出 schema**：

```json
{ "threatScore": 0.0, "reason": "一句话结论（含关键证据）",
  "dimensions": { "price":0,"category":0,"features":0,"channels":0,
                  "positioning":0,"price_edge":0,"channel_edge":0,"completeness":0 },
  "confidence": 0.0, "evidence_used": ["用到的证据简述"],
  "is_direct_competitor": true }
```

注意 `dimensions` 的 8 个键与 `VectorMatcher.DIMENSIONS` 完全对齐 —— 这是「LLM 覆写规则维度」得以成立的契约。

### 3.5 ④ 融合公式（`:402-428`）—— **最核心的 20 行**

```
ragScore = Number(data.threatScore)
conf     = isFinite(Number(data.confidence))
             ? clamp(Number(data.confidence), 0, 1)
             : 0.7                                  ← LLM 没给 confidence 时的默认值

// 置信度驱动的动态权重
ragW  = 0.55 + conf * 0.30                          ∈ [0.55, 0.85]
ruleW = 1 - ragW                                    ∈ [0.15, 0.45]

blended = isFinite(ragScore)
            ? clamp(ragScore * ragW + base.threatScore * ruleW, 0, 1)
            : base.threatScore                      ← LLM 分数非法则完全退回规则分

// 维度融合：RAG 覆盖优先，逐键
dims = { ...base.dimensions }
for (k, v) of data.dimensions:
    if isFinite(Number(v)): dims[k] = clamp(Number(v), 0, 1)

// BM25 自相关度对 positioning 的轻微校准（仅当 RAG 也没给出足够 positioning）
if selfBm25 > 0 && (dims.positioning == null || dims.positioning < 0.3):
    bump = min(0.25, log1p(selfBm25) / 10)
    dims.positioning = min(1, (dims.positioning || 0) + bump)

threatScore = round(blended * 1000) / 1000
```

**权重速查表**：

| LLM confidence | ragW | ruleW |
|---|---|---|
| 0.0 | 0.55 | 0.45 |
| 0.5 | 0.70 | 0.30 |
| **0.7（默认）** | **0.76** | **0.24** |
| 0.8 | 0.79 | 0.21 |
| 1.0 | 0.85 | 0.15 |

> ⚠️ 文件头注释（`:16`）写的是「RAG 为主（0.7），规则为辅（0.3）」，与实际代码 `0.55 + conf*0.3` **不一致**。以代码为准。

**返回对象**（`:430-454`）：

```
{ threatScore, dimensions, vector[8](按固定顺序从 dims 取，缺失填 0),
  reason(RAG 的，缺则回退规则 reason), method:'rag_bm25', confidence,
  is_direct_competitor(!== false 即 true), evidence_used[],
  bm25: evidence, rag_evidence: evidence,
  rule_score: base.threatScore, rag_score: ragScore | null }
```

`rule_score` / `rag_score` **同时留存**，UI 可展示「规则 vs AI」的分歧 —— 重写时应保留这个可解释性字段对。

### 3.6 `method` 字段状态机（可解释性关键）

| method | 触发条件 | 位置 |
|---|---|---|
| `rules` | `useRag === false` 或 `!product.name` | `:39-46` |
| `rag_bm25` | RAG 成功 | `:437` |
| `rules_fallback` | RAG 抛异常，reason 追加「（RAG 不可用：{msg}）」，并带 `rag_error` | `:51-59` |

### 3.7 多产品判定：取最高（`scoreAgainstProducts`，`:106-166`）

```
list = products.filter(p => p && p.name)

if list.length == 0:  → scoreOne({name:''}, competitor, {useRag:false})   // 纯规则
if list.length == 1:  → scoreOne(list[0], ...) + threat_vs 单元素数组

else (多产品):
    ragIds = options.ragProductIds ? Set(ragProductIds)
           : options.ragAll        ? Set(所有 p.id)
           :                         Set([list[0].id])     ← 默认只给第一个产品跑 RAG
    for p in list:
        useRag = (options.useRag !== false) && ragIds.has(p.id)
        vs.push(scoreOne(p, competitor, {useRag}))
    vs.sort(desc by score)
    best = vs[0]
    return { ...best._full,
             threatScore: best.score,
             reason: `【相对 {best.productName}】{best.reason}`,
             threat_vs: vs(剥掉 _full),
             primary_product_id / primary_product_name }
```

**设计含义**：「威胁 = 对我方产品组合中**任一**产品的最大威胁」。RAG（贵）只打在 active 产品上，其余产品走纯规则 —— 这是**成本 vs 精度**的显式折中。

`threat_vs` 每项字段：`{productId, productName, score, reason, dimensions, method, confidence, rag_evidence, vector, rule_score, rag_score}`。

> ⚠️ 边界：若产品无 `id`（`undefined`），`Set([undefined])` 会让**所有**无 id 产品都命中 RAG（`:134`）。Swift 重写用非可选 `UUID` 即可规避。

### 3.8 分数区间与等级划分（`docs/js/app.js:895-906`）

```
score >= 0.65  → 高威胁 (threat-high, #fb7185 / #f43f5e)
score >= 0.40  → 中威胁 (threat-mid)
else           → 低威胁 (threat-low)
```

同一组阈值复用于：Loop 告警阈值默认 `0.65`（`scripts/smoke-test.js:134`）、Roadmap 竞品预筛 `>= 0.4`（`main.js:806`）、自动确认 `>= 0.7`（`search-agent.js:536`）。

### 3.9 `compareMatrix` —— 对比矩阵（`:173-260`）

与判定路径**并行且隔离**的第二条通路。默认 `useRag = (options.useRag === true)` 即**默认关闭 RAG**（`:177`，注释「默认规则+多维特征，细致且快」）。行=竞品、列=我方产品，逐 cell 调 `scoreOne`；每行标 `bestProductId/bestProductName/bestScore`，并带 `libraryThreat: c.threat_score` 作对照。**不写回 DB。**

返回：`{updatedAt, useRag, dimMeta, products[], rows[], productCount, competitorCount}`

### 3.10 `rankAll` / `rankByBm25`

- `rankAll`（`:63-100`）：全库串行重打分，`corpus = 竞品列表自身`，每个发 `stage:'competitor'` 进度（含 `competitorIndex/Total/Name/percent`），最终按 `threatScore` 降序。`main.js` 的 `threat:analyze-all` 逐条 `db.updateThreatScore` 落库。
- `rankByBm25`（`:265-283`）：**不调 LLM**，纯 BM25 排序，`buildCompetitorIndex(全库)` + `productToQuery(product)`，返回 `{id, name, bm25Score, bm25Norm, competitor}`，默认 topK=50。

---

## 4. BM25 实现（`bm25.js`）

### 4.1 参数

```
k1 = options.k1 ?? 1.5
b  = options.b  ?? 0.75        // 全项目从未覆写，恒为默认值
```

### 4.2 IDF（`:48-52`）

Robertson–Spärck Jones 平滑变体，`log(1 + ...)` 保证**恒为正**（避免经典 BM25 在 n > N/2 时出现负 IDF）：

```
idf(t) = ln( 1 + (N - df(t) + 0.5) / (df(t) + 0.5) )
```

### 4.3 打分（`:54-69`）—— 含**非标准**查询词频项

```
score(query, doc):
    qTokens = tokenize(query)
    if !qTokens.length || !doc.len: return 0
    qtf = 词频表(qTokens)
    s = 0
    for (term, qCount) in qtf:
        f = doc.tf.get(term) || 0
        if f == 0: continue
        denom = f + k1 * (1 - b + b * (doc.len / (avgdl || 1)))
        s += idf(term) * (f * (k1 + 1) / denom) * (1 + ln(1 + qCount))
                                                  └─ 非标准扩展：查询侧词频加权
    return s
```

### 4.4 检索（`:75-99`）

```
search(query, {topK=5, excludeIds=[]}):
    过滤 excludeIds → 逐 doc 打分 → 丢弃 score <= 0 → 降序
    max = 首位分数 || 1
    return top-K.map(r => ({...r, scoreNorm: round(r.score/max * 1000)/1000}))
                                    └─ 按**本次结果集最大值**归一，首位恒为 1.0
```

### 4.5 中文分词（`tokenize`，`:105-125`）—— **重写时最需小心的一段**

```
s = lower(text)

// (1) 拉丁/数字：允许内含 + . - / （便于捕获型号如 "usb-c" "a15" "2.4ghz"）
latin = s.match(/[a-z0-9][a-z0-9+.\-/]{0,40}/g) || []
push 全部（长度 >= 1）

// (2) 中文：**先剥掉所有非 CJK 字符再拼接**，然后滑窗 bigram
cjk = s.replace(/[^一-鿿]/g, '')
for i in 0..cjk.length-2:  push(cjk[i..i+2])

// (3) 短串单字兜底
if cjk.length == 1:              push(cjk)
if 2 <= cjk.length <= 4:         push(每个单字)
```

> ⚠️ **两个必须知道的行为**：
> 1. **跨词边界污染**：`"小米手环 华为手表"` → cjk = `"小米手环华为手表"` → 产生伪 token `"环华"`。文档越长、字段越多，噪声 token 越多。
> 2. **单字兜底几乎永不触发**：条件是**整篇文档拼接后**的 CJK 总长 ≤ 4。对 `competitorToDoc` 生成的文档（含描述+规格+渠道）恒为几百字，故 (3) 只在极短查询/极简竞品时生效。
>
> Swift 重写可用 `CFStringTokenizer`（系统自带中文分词）替换，但**必须同时替换 `vector-matcher._tokens`**（它是另一份独立实现：latin 要求 `{2,}`、无单字兜底），否则两处分词不一致会让 positioning 与 BM25 打架。

### 4.6 语料构建

**`competitorToDoc(c)`**（`:130-167`）：

```
specs    = Object.entries(specs).map(([k,v]) => `${k}:${v}`).join(' ')
channels = channels.map(ch => typeof ch === 'string' ? ch : ch?.name || '').join(' ')
text     = [name, company, category, description,
            price != null ? `价格${price}` : '',      ← 数字前贴中文前缀，便于 bigram 命中
            price_range, specs, channels, notes, ...tags]
           .filter(Boolean).join(' ')
id       = c.id || c.name                              ← id 缺失时以 name 兜底
meta     = { name, company, category, price, price_range, status }
```

**`productToQuery(product)`**（`:169-187`）：同构，但用 `keywords` 替代 `tags/notes`，无 company/status。

**`buildCompetitorIndex(list)`**（`:189-191`）：一次性建全库索引，仅被 `rankByBm25` 使用。

**权重设计缺失**：所有字段**等权拼接**，无字段级 boost（BM25F）。名称命中和 notes 命中同分。重写时可考虑对 `name`/`category` 重复注入或实现真正的 BM25F。

---

## 5. vector-matcher 的「向量」本质

**结论：完全本地、零 API、无 embedding 模型。**

- 「向量」= 手工设计的 **8 维可解释特征向量**（`:16-25`），每维由确定性规则函数产出，**不是语义 embedding**。
- 唯一的相似度计算是 `cosine(a, b)`（`:92-104`），标准实现，长度不等或任一模长为 0 时返回 0。
- 它在算法中**只被用了一次**：与常数向量 `[0.7]*8` 求余弦，作为 15% 的「平坦度加成」（见 §3.2 陷阱）。
- 「语义相似度」的真实来源是 `_textSimilarity` —— **token 集 Jaccard**（`:213-221`），不是余弦、不是 embedding。

**阈值/魔法数字清单**：

| 位置 | 值 | 含义 |
|---|---|---|
| `:78` | `0.7` | 基准向量常数（对结果无实质影响，见陷阱） |
| `:80` | `0.85 / 0.15` | 加权分 vs 余弦 的混合比 |
| `:122` | `0.35` | 价格未知时的中性分 |
| `:125` | `0.8` | 价格比的指数 |
| `:131` | `0.2` | price_edge 价格未知 |
| `:132` | `0.1` | 对方不便宜 |
| `:134` | `1.5` | 折扣放大系数 |
| `:140` | `0.7` | 品类子串命中 |
| `:143/144` | `0.3` | 关键词命中上限 |
| `:177` | `0.6 / 0.4` | features 键集 vs 值接近度 |
| `:180` | `0.7` | 无 specs 时的降级折扣 |
| `:188` | `0.25 / 0.15` | 渠道单边缺失兜底 |
| `:199/200/201` | `0.1 / 0.2 / 0.3 + 0.15·Δ` | channel_edge 三档 |
| `:206-209` | `0.3/0.3/0.25/0.15` | completeness 四项累加 |
| `:216` | `0.1` | 文本相似度空集兜底 |
| `:241` | `0.4` | reason 只展示 ≥0.4 的维度 |

**Swift 重写建议**：这 8 维直接映射成 `struct ThreatVector` + `enum Dimension: CaseIterable { var weight: Double }`，权重放 enum 关联值，全部计算为纯函数、可单测。是整个项目最容易「照着重写且能写单测验证」的部分。

---

## 6. 规格解析（`spec-parser.js`）

### 6.1 限制常量

```
MAX_TEXT_CHARS  = 28_000              // 送 LLM 前的正文截断
MAX_FILE_BYTES  = 15 * 1024 * 1024    // 15MB
```

### 6.2 文件类型分派（`extractText`，`:91-178`）

| 扩展名 | 处理方式 | `method` | 备注 |
|---|---|---|---|
| `.txt .md .csv .log .rtf .xml` | `readFileSync(utf8)`，剥 ` ` | `text` | RTF 未解控制字 |
| `.html .htm` | 正则剥 script/style/标签 + 反转义 `&nbsp; &lt; &gt; &amp;` + 空白折叠 | `html` | 无 DOM 解析 |
| `.json` | `JSON.parse` → `stringify(_, null, 2)`；失败原样返回 | `json` / `json-raw` | |
| `.pdf` | **`pdf-parse`** | `pdf-parse` | 见 §6.3 |
| `.docx` | **`mammoth.extractRawText({path})`** | `mammoth` | 见 §6.4 |
| `.doc` | 不解析 | `unsupported` | 「旧版 .doc 请另存为 .docx 或 PDF 后上传」 |
| `.xlsx .xls` | **`adm-zip` 裸解 XML** | `xlsx-xml` | 见 §6.5 |
| `.pptx` | 不解析 | `unsupported` | 「暂不支持 PPT，请导出 PDF/Word/TXT」 |
| 其它 | 读前 200 字节，无控制字符则当 utf8 文本 | `text-fallback` | 否则抛 `VALIDATION` |

前置校验：文件不存在 → `NOT_FOUND`；`size > 15MB` → `VALIDATION`。

> `SUPPORTED_EXT`（`:8-24`）列了 15 种，但 `.doc/.pptx` 实际只返回空文本+warning。`supportedLabel()` 的对外文案更保守：`'PDF / Word(.docx) / Excel(.xlsx) / TXT / MD / CSV / JSON / HTML'`。

### 6.3 `pdf-parse` 的角色（`:180-220`）—— **双版本兼容分支**

```
mod = require('pdf-parse')
if (mod.PDFParse):                        // v2+ 类式 API
    parser = new mod.PDFParse({data: buf})
    result = await parser.getText()
    text   = result.text || result        // 兼容返回 string 或 {text}
    finally: await parser.destroy()       // 必须释放，否则泄漏
else:                                     // v1 函数式 API
    pdfParse = mod.default || mod
    text = (await pdfParse(buf)).text

text = text.replace(/\s+\n/g, '\n').trim()
warning = text.length < 20 ? 'PDF 文本很少，可能是扫描件（需 OCR）' : null
异常 → AppError(INTERNAL, `PDF 解析失败: {msg}。可另存为 TXT/Word 再试。`)
```

**明确不支持 OCR**（`:68` 的错误文案也再次声明）。

> **macOS 重写红利**：`PDFKit`（`PDFDocument.string`）原生替代 pdf-parse，且 `Vision` 框架的 `VNRecognizeTextRequest` 可**免费补上 OCR** —— 这是原生版相对 Electron 版的真实功能增量。

### 6.4 `mammoth` 的角色（`:222-238`）

仅用 `extractRawText`（**不要** `convertToHtml`）—— 只要纯文本，不保留样式/表格结构。`result.messages` 数组拼成 warning 回传。异常 → `AppError(INTERNAL, 'Word 解析失败: ...')`。

> macOS 替代：`.docx` 是 zip+XML，可用 `ZIPFoundation` + `XMLParser` 抽 `word/document.xml` 的 `<w:t>`；或直接 `NSAttributedString(url:options:[.documentType:.officeOpenXML])`。

### 6.5 xlsx 的「伪解析」（`:240-287`）

`adm-zip` 缺失时优雅降级（返回 `xlsx-unavailable` + warning，不抛）。存在时遍历 zip entry，匹配 `sharedStrings.xml` 或 `/xl\/worksheets\/sheet\d+\.xml$/i`，**正则剥标签**得到裸文本。

**代价**：完全丢失行列结构，共享字符串与单元格引用不再对应 —— 送给 LLM 的是一坨无序词串。重写时建议用真正的 xlsx 解析。

### 6.6 抽取 → 结构化流程（`parseFiles`，`:38-89`）

```
for fp in filePaths:
    extracted = await extractText(fp)
    sources.push({path, filename, ext, bytes, chars, method, warning})
    if extracted.text:
        textParts.push(`\n\n===== 文件: {basename} ({method}) =====\n{text}`)   ← 多文件带分隔头

combined = textParts.join('\n').trim()
if !combined || combined.length < 8:
    throw VALIDATION '未能从文件中提取有效文本。请上传 PDF/Word/TXT 等可读规格书；扫描件图片暂不支持 OCR。'

clipped = combined.length > 28000
            ? combined.slice(0,28000) + '\n\n…(正文过长，已截断)'    ← 头部截断，尾部丢弃
            : combined

structured = await structureWithLlm(clipped, filenames)
fields     = toConfirmFields(structured)

return { sources, preview: clipped.slice(0,1200), truncated, structured, fields,
         confidence: structured.confidence ?? null,
         notes: structured.notes || structured.parse_notes || '' }
```

### 6.7 LLM 结构化 prompt（`structureWithLlm`，`:289-328`）

**systemExtra**：
> 仅输出 JSON。specs 尽量扁平键值；价格只填正文明确数字。

**user prompt 核心指令**：
> 你是产品规格书信息抽取助手。请从下列文档正文中提取「**一个主产品**」的结构化信息。
> **不确定的字段填 null 或空，不要编造。**
> 文件名: `{filenames}`
> `--- 正文开始 ---` … `--- 正文结束 ---`

**输出 schema**：

```json
{ "name":"产品名称或型号", "category":"品类",
  "description":"产品描述/卖点摘要（2-5句）",
  "price":null, "price_range":null, "price_unit":"CNY",
  "keywords":["关键词"], "channels":["销售/渠道若文中有"],
  "specs":{"规格名":"规格值"}, "company":"厂商/品牌若有",
  "confidence":0.0, "notes":"抽取说明与不确定点",
  "field_confidence": { "name":0.0,"category":0.0,"description":0.0,
                        "price":0.0,"keywords":0.0,"channels":0.0,"specs":0.0 } }
```

**`field_confidence` 是产品设计上的亮点** —— 逐字段置信度直接驱动 UI 的「人工确认清单」排序/预勾选。

### 6.8 人工确认清单（`toConfirmFields`，`:334-448`）

产出项结构：`{id, key, label, value, display, type, confidence, selected, group}`

`push()` 三重空值守卫（`:339-343`）：`value == null || ''` / 空数组 / 空对象 → 跳过。默认 `selected: true`（`item.selected !== false`）。

| key | label | type | group | confidence 来源 |
|---|---|---|---|---|
| `name` | 产品名称 | string | basic | `fc.name` |
| `category` | 品类 | string | basic | `fc.category` |
| `company` | 品牌/公司 | string | basic | `fc.name`（**复用 name 的，疑似笔误**） |
| `description` | 产品描述 | text | basic | `fc.description` |
| `price` | 标价 | number | basic | `fc.price` |
| `price_range` | 价格区间 | string | basic | `fc.price` |
| `keywords` | 关键词 | list | basic | `fc.keywords` |
| `channels` | 渠道 | list | basic | `fc.channels` |
| `spec.{k}` | `规格 · {k}` | spec | **specs** | `fc.specs`（所有规格共享一个分） |

规格项 id 为 `spec:{k}`，key 为 `spec.{k}`（**分隔符不同**，`:437-438`）。

### 6.9 回写产品（`applyFields`，`:453-510`）

只处理 `f.selected === true` 的项。`keywords/channels` 支持数组或字符串（按 `/[,，]/` 中英逗号切分）。规格键提取：`f.key.startsWith('spec.') ? key.slice(5) : label.replace(/^规格\s*·\s*/,'')`。

两条**副作用式**降级（`:498-507`）：`company` 与 `price_range` 在产品模型里**没有独立字段**，因此被追加进 `description`：

```
description += '\n品牌/公司: {company}'      （若 description 未含该串）
description += '\n价格区间: {price_range}'    （仅当 price == null）
```

> 重写时应给产品模型补上 `company` / `priceRange` 一等字段，去掉这个 hack。

---

## 7. 参数对比（`param-compare.js`）

### 7.1 键归一化（对齐算法的基础，`:6-12`）

```
normalizeKey(k) = String(k)
    .toLowerCase()
    .replace(/（[^）]*）|\([^)]*\)/g, '')     ← 剥中英文括号及其内容（「重量（含电池）」→「重量」）
    .replace(/[_\s\-/·.]+/g, '')             ← 去 _ 空格 - / · .
    .trim()
```

**纯字符串归一，无同义词表、无模糊匹配。**「续航时间」vs「电池续航」对不上。

### 7.2 参数抽取（`collectParams`，`:27-80`）

统一把实体压成 `{key, norm, value, raw, group}` 行：

**base 组（4 项，固定顺序）**：
1. `标价` — `value = stringifyVal(price) + ' ' + price_unit`，`raw = price`（数值比较用原始值）
2. `价格区间` — 仅 `price_range` truthy
3. `品类`
4. `渠道` — 仅非空数组，`stringifyVal` 用 `、` 连接

**specs 组**：`Object.entries(specs)`，跳过空 key 与空 value，`raw` 保留原值。

`stringifyVal`（`:14-24`）：数组 → 元素取 `string` 或 `.name` 或 `JSON.stringify` 后用 `、` 连接；对象 → `JSON.stringify`；其它 → `String().trim()`。

### 7.3 对齐算法（`comparePair`，`:112-169`）

```
ours   = collectParams(product)
theirs = collectParams(competitor)

theirByNorm = Map<norm, row>                    ← **首个占位，重复 norm 后来者被忽略**（:118）
usedTheir   = Set<norm>

// Pass 1：以我方为主序遍历
for o in ours:
    t = theirByNorm.get(o.norm)
    if t: usedTheir.add(t.norm)
    params.push({ param: o.key,
                  paramAlt: (t && t.key !== o.key) ? t.key : null,   ← 保留对方原始键名
                  ourValue: o.value, theirValue: t?.value ?? '',
                  status: pickStatus(...), group: o.group })

// Pass 2：补对方独有
for t in theirs where !usedTheir.has(t.norm):
    params.push({ param: t.key, ourValue:'', theirValue: t.value,
                  status: pickStatus('', t.value, null, t.raw) })   ← 恒为 'theirs_only'
```

输出顺序 = **我方参数序 + 对方独有参数序**，保证我方视角优先。

### 7.4 判定逻辑（`pickStatus`，`:82-97`）

```
o = ourValue.trim(); t = theirValue.trim()

if !o && !t            → 'empty'         '—'
if  o && !t            → 'ours_only'     '仅我方'        ← 「我们有对方没有」
if !o &&  t            → 'theirs_only'   '仅竞品'        ← 「对方有我们没有」
if lower(o) == lower(t)→ 'same'          '相同'

// 数值比较：优先 raw，否则从字符串剥出数字
on = Number(ourRaw   ?? o.replace(/[^\d.-]/g, ''))
tn = Number(theirRaw ?? t.replace(/[^\d.-]/g, ''))
if isFinite(on) && isFinite(tn) && (o 或 t 含数字):
    if on == tn        → 'same'
    return on > tn ? 'ours_higher' : 'theirs_higher'

→ 'diff'                                 '不同'
```

`STATUS_LABEL`（`:99-107`）：
`same:'相同', diff:'不同', ours_only:'仅我方', theirs_only:'仅竞品', ours_higher:'我方数值高', theirs_higher:'竞品数值高', empty:'—'`

> ⚠️ **重要语义边界**：`ours_higher` / `theirs_higher` 是**纯数值大小**，**不含好坏判断**。价格上「竞品数值高」是好事，续航上「竞品数值高」是坏事 —— 代码刻意不做这个判断（也没有单位/极性元数据）。Swift 重写若想做「对方更强」的自动判定，**必须新增一张「参数极性表（higher-is-better / lower-is-better / neutral）」**，这是当前代码完全缺失的能力。
>
> 另一个坑：`replace(/[^\d.-]/g,'')` 对 `"5000mAh"` → `5000` ✅，但 `"IP67/IP68"` → `"6768"`（`/` 被剥），会产生**荒谬的数值比较**。重写时需要正经的「数值+单位」解析器。

### 7.5 统计口径（`:151-158`）

```
total      = params.length
same       = count(status == 'same')
diff       = count(status ∈ {diff, ours_higher, theirs_higher})   ← 三态归一为「不同」
oursOnly   = count(status == 'ours_only')
theirsOnly = count(status == 'theirs_only')
```

注意 `same + diff + oursOnly + theirsOnly ≠ total`（漏了 `empty`）。

### 7.6 全量矩阵（`buildParamCompareMatrix`，`:175-240`）

双层循环 **产品外层 × 竞品内层**（与 `compareMatrix` 的竞品外层相反）。每 cell 发一次进度事件：`{stage:'param-compare', productIndex/Total, competitorIndex/Total, message:'参数对比 (d/total): {p} × {c}', percent: round(done/total*100)}`。

返回：

```
{ type:'param-compare', updatedAt: ISO,
  products:[{id,name}], competitorCount, productCount, paramRowCount,
  pairs: [comparePair 结果...],          ← 分块明细
  rows:  [扁平行...] }                    ← 表格直用，每行冗余带 productName/competitorName/company
```

### 7.7 为什么不回写威胁分（**职责分离设计**）

三处代码/注释显式声明这条边界：
- `param-compare.js:1-4`：「独立于威胁判定：只做细致字段遍历，输出表格数据，**不写 threat_score**」
- `threat-analyzer.js:103-105`：「注意：这是判定路径；细致的「逐产品对比表」请用 `compareMatrix`，**不写回判定标准**」
- `main.js` `threat:compare-matrix` handler：注释「独立分析，**不写回** threat_score / 判定标准」，结果存 `store.set('productCompare', matrix)`（**配置存储，非 DB**），完成提示特意写「参数对比完成：{N} 行（**未改判定**）」

**设计动机（可复刻的架构原则）**：
1. **可信度隔离** —— 威胁分是 LLM 参与的概率性判定（`method: rag_bm25`），参数对比是**纯确定性**的字段遍历（无 LLM、无随机）。混在一起会让「为什么这个分是 0.72」不可解释。
2. **幂等与可重跑** —— 参数对比可任意重跑而不污染 DB 状态；威胁判定每次重跑都会写 `db.updateThreatScore`。
3. **存储分层** —— 判定结果进 SQLite 竞品表（有历史、有 `threat_vs`），对比矩阵进 `electron-store` 单键覆盖（无历史，视为派生缓存）。
4. **性能分层** —— 参数对比是**同步纯 CPU**（无 await），可瞬时完成 P×C 全量；威胁判定含串行 LLM，是分钟级任务。二者若耦合，快的会被慢的拖住。
5. **`compareMatrix` 的对照字段** `libraryThreat: c.threat_score`（`threat-analyzer.js:235`）—— 只**读**判定分做并列展示，绝不写回。

> Swift 重写应把这条边界固化为类型：`ThreatJudgement`（可持久化、含 provenance）vs `ParamComparison`（`struct`，纯函数产物，不可持久化到主库）。

---

## 8. 击败路径（`roadmap-agent.js`）

### 8.1 输入组装

**上游预筛（`main.js:800-807`）**：

```
competitors = db.listCompetitors({})
preferred   = competitors.filter(c => c.status === 'confirmed' || (c.threat_score||0) >= 0.4)
if preferred.length >= 3:  competitors = preferred     ← 少于 3 个则退回全量，保证信息量
```

**Agent 内组装（`:14-41`）**：

```
if !products.length:     throw '请先配置至少一个己方产品'
if !competitors.length:  throw '竞品库为空，请先扫描或添加竞品再生成路线图'

focus      = products.find(p => p.id === focusProductId) || products[0]
topThreats = [...competitors].sort(desc by threat_score||0).slice(0, 12)   ← 硬编码 Top-12
horizon    = input.horizon || '12m'
goal       = input.goal || '在目标市场击败主要竞品，形成可感知的差异化优势并提升转化'

payload = { focusProduct: slim(focus),
            portfolio:    products.map(slim),        ← 全量产品组合，不截断
            threats:      topThreats.map(slimC),
            horizon, goal }
```

**字段裁剪（控 token）**：
- `_slimProduct`（`:160-171`）：`id, name, category, description, price, specs, channels, keywords`
- `_slimCompetitor`（`:173-189`）：`name, company, category, description, price, price_range, specs, channels, threat_score, threat_reason, threat_dimensions, primary_product_name, status`
  —— **威胁判定三件套（分数/理由/维度）原样喂给 Roadmap Agent**，这是本产品「情报 → 战略」闭环的关键接缝。

`horizon` 文案映射（`:48`）：`'6m'→'6 个月'`，`'18m'→'18 个月'`，其它 →`'12 个月'`。

### 8.2 Prompt 结构（`:43-149`）

**systemExtra**：
> 仅输出合法 JSON。这是击败路径模拟，要具体、可落地、**可被打脸验证**。

**角色**：「你是资深产品战略 / 竞品打击顾问。」

**四段上下文**：`## 目标`（goal + 时间跨度）→ `## 当前基准产品（主打）`（focusProduct JSON，2 空格缩进）→ `## 我方产品组合` → `## 高威胁竞品（已按威胁分排序，含价格/规格/渠道/威胁原因）`

**六条要求（原文，最值得复刻的部分）**：
> 1. 结论必须可执行，避免空话（「提升体验」要落到具体功能/指标）
> 2. 明确「打谁」「在哪打赢」「凭什么赢」
> 3. 分阶段：近（0-3月）/ 中（3-6月）/ 远（6-12月或到 horizon）
> 4. 覆盖：功能规格、价格带、渠道、营销卖点、成功指标
> 5. 指出必须跟进的竞品能力 vs 必须差异化的能力
> 6. 引用具体竞品名称与字段，不要编造不存在的参数

### 8.3 输出 schema（完整字段表）

| 字段 | 类型 | 子字段 | 归一化默认值 |
|---|---|---|---|
| `title` | string | — | `` `{focus.name} · 击败路径` `` |
| `summary` | string | 3-5 句战略摘要 | `''` |
| `northStar` | string | 北极星指标一句话 | `''` |
| `positioning` | object | `statement, targetUser, battlefield(品类/场景/价位), winTheme` | `{}` |
| `beatList` | array | `competitor, threatScore, howToBeat, avoidCopying(不要盲目抄的点)` | `[]` |
| `gaps` | array | `area(功能\|价格\|渠道\|体验\|品牌), current, target, priority(P0\|P1\|P2), against` | `[]` |
| `mustHave` | array | `name, reason, priority(P0\|P1)` | `[]` |
| `differentiators` | array | `name, reason, moat(护城河 弱\|中\|强)` | `[]` |
| `priceStrategy` | object | `band, logic, vsCompetitors` | `{}` |
| `channelStrategy` | object | `priorityChannels[], actions[]` | `{}` |
| **`phases`** | array | `id, name, theme, goals[], deliverables[], metrics[], risks[]` | **3 个空壳阶段** |
| `kpis` | array | `name, baseline, target, when` | `[]` |
| `nextActions` | array | `action(本周可做的事), owner(产品\|研发\|市场\|销售), urgency(高\|中\|低)` | `[]` |
| `assumptions` | array | 关键假设 | `[]` |
| `confidence` | number | 0-1 | **`0.6`** |

**`phases` 默认骨架**（`:195-199`，LLM 未返回或返回空数组时）：

```
p1 '近程 0-3 月' / p2 '中程 3-6 月' / p3 '远程 6-12 月'
每个 { id, name, theme:'', goals:[], deliverables:[], metrics:[], risks:[] }
```

**`_normalize`（`:191-229`）的防御模式**：所有数组字段一律 `Array.isArray(d.x) ? d.x : []`，所有对象字段 `d.x || {}`，`confidence` 走 `isFinite ? clamp(0,1) : 0.6`。**结构永远完整，UI 不需要判空** —— 值得原样搬到 Swift（带默认值的 `Codable` + `decodeIfPresent`）。

**`meta` 溯源块**（`:219-227`）：`focusProductId, focusProductName, productCount, competitorCount, horizon, goal, generatedAt(ISO)` —— 每份 roadmap 自带生成上下文，可追溯。

### 8.4 持久化

`main.js:869-874`：`db.saveRoadmap({...plan, status:'ready'})`，配套 `roadmap:latest / list(默认20) / get / delete`。**Roadmap 有完整历史**（与 param-compare 的单键覆盖形成对比）。

---

## 9. 重写注意点

### 9.1 魔法数字总表（按重要性排序）

**判定阈值（直接影响用户可见结论）**

| 值 | 位置 | 用途 |
|---|---|---|
| `0.65` | `search-agent.js:225`, `docs/js/app.js:897,903` | 高威胁阈值 / Loop 告警默认 |
| `0.40` | `docs/js/app.js:898,904`, `main.js:806` | 中威胁下界 / Roadmap 竞品预筛 |
| `0.70` | `search-agent.js:536` | 自动确认的威胁分门槛 |
| `0.80` | `search-agent.js:535` | 自动确认的 LLM confidence 门槛 |
| `0.10` | `search-agent.js:226` | 重复告警的分数抖动抑制 |
| `3` | `search-agent.js:242` | 每轮扫描 verify 的候选数上限 |
| `3` | `main.js:807` | Roadmap 预筛生效的最小竞品数 |

**融合权重**

| 值 | 位置 | 用途 |
|---|---|---|
| `0.55 + conf*0.30` | `threat-analyzer.js:408` | RAG 权重区间 [0.55, 0.85] |
| `0.70` | `threat-analyzer.js:405` | LLM 未给 confidence 时的默认值 |
| `0.85 / 0.15` | `vector-matcher.js:80` | 加权分 vs 余弦平坦度 |
| `0.60 / 0.40` | `vector-matcher.js:177` | features 键集 vs 值接近度 |
| `min(0.25, log1p(selfBm25)/10)` | `threat-analyzer.js:426` | positioning 的 BM25 校准上限 |
| `0.30` | `threat-analyzer.js:425` | 触发 positioning 校准的门槛 |

**8 维权重**：`0.20 / 0.15 / 0.20 / 0.15 / 0.15 / 0.08 / 0.04 / 0.03`（`vector-matcher.js:17-24`）

**检索/规模**

| 值 | 位置 | 用途 |
|---|---|---|
| `k1=1.5, b=0.75` | `bm25.js:11-12` | BM25，全项目未覆写 |
| `topK=5` | `search-agent.js:185`, `main.js:722,773`, `threat-analyzer.js:33` | RAG 证据数 |
| `topK=50` | `main.js:840` | `rankByBm25` 默认 |
| `limit=8` | `search-agent.js:91` | discover 候选数默认 |
| `12` | `roadmap-agent.js:28` | Roadmap 输入的竞品上限 |
| `50` | `search-agent.js:288` | runScan 返回的竞品列表上限 |
| `28000 / 15MB` | `spec-parser.js:5-6` | 正文截断 / 文件大小 |
| `220 / 500 / 1200 / 300 / 200 / 120` | 多处 | snippet / query / preview / errorBody / jsonPreview / query日志 的截断长度 |

**超时**：`120s / 180s / 15s / 600s`（`llm.js:4-8`）

### 9.2 边界条件清单（重写时必须逐条覆盖单测）

1. **空语料**：`_retrieveEvidence` 会把当前竞品自身塞进 docs 保证索引非空（`threat-analyzer.js:302-305`）。BM25 单文档时 N=1，`idf = ln(1+0.5/1.5) = 0.2877`（几乎无区分度）。
2. **无产品**：`scoreAgainstProducts([])` → `scoreOne({name:''}, ...)` 且强制 `useRag:false`（`:107-110`）。
3. **product.name 为空**：`scoreOne` 提前返回 `method:'rules'`（`:39`）。
4. **产品 id 为 undefined**：`Set([undefined])` 让所有无 id 产品都跑 RAG（`:134`）。Swift 用非可选 `UUID` 规避。
5. **LLM 返回非法 threatScore**：`blended` 完全退回 `base.threatScore`（`:410-412`）。
6. **RAG 抛异常**：`method:'rules_fallback'`，reason 追加错误信息，**不中断流水线**（`:51-59`）。
7. **enrich 失败**：吞异常保留初稿候选（`search-agent.js:133-138`）。
8. **verify 失败**：`catch {}` non-fatal（`:247-249`）。
9. **`appendScanLog` 失败**：吞异常，不影响主流程（`:60-62`）。
10. **cosine 退化**：长度不等或任一模长为 0 → 返回 0（`vector-matcher.js:93,102`）。
11. **除零**：`_channelOverlap` 用 `max(a.length, 1)`；BM25 用 `avgdl || 1`；`_priceSimilarity` 已由 `num()` 保证 `> 0`。
12. **归一化除零**：`search` 中 `max = scored[0]?.score || 1`（`bm25.js:93`）。
13. **`price = 0`**：`_num` 判定 `n > 0`，故 **0 元被当作 null**（`vector-matcher.js:108`）—— 免费竞品会走「价格未知」分支拿 0.35。**这是个真实的语义 bug。**
14. **id 缺失**：`competitorToDoc` 用 `c.id || c.name` 兜底（`bm25.js:156`）；`draftCorpus` 造 `draft-{i}-{name}`。
15. **重复 norm 键**：`comparePair` 的 `theirByNorm` 首个占位，后来者进 Pass 2 成 `theirs_only`（会重复出现）。
16. **`.doc/.pptx`**：不抛错，返回空 text + warning，若全部文件都空则在 `parseFiles` 汇总处抛 `combined.length < 8`。
17. **中文 bigram 跨词污染**：见 §4.5。
18. **`_tokens` vs `tokenize` 两套分词不一致**：`vector-matcher._tokens` 要求 latin `{2,}` 且无单字兜底；`bm25.tokenize` 允许 1 字符 latin 且有单字兜底。**重写时必须统一。**

### 9.3 性能考量：同步 vs 异步

**主进程同步纯 CPU（无 await，可瞬时完成）**

| 模块 | 复杂度 | 说明 |
|---|---|---|
| `VectorMatcher.score` | O(specs + channels + tokens) | 微秒级 |
| `BM25Index.rebuild` | O(D × L) | D=文档数，L=平均 token 数 |
| `BM25Index.search` | O(D × Q) | Q=查询 token 数 |
| `buildParamCompareMatrix` | O(P × C × params) | **完全同步**，P×C 全量遍历零 IO |
| `param-compare` 全链 | 同上 | `main.js:817` 直接同步调用，无 await |

**异步（LLM，串行，分钟级）**

| 调用点 | 次数 | 备注 |
|---|---|---|
| `_discover` | 1 | ~30-180s |
| `_enrich` | N (=候选数) | **串行 for 循环**，无并发 |
| `_ragJudge` | N × P_rag | 扫描时 P_rag=1（只 active 产品） |
| `verifyCompetitor` | 3 × (1 verify + 1 rescore) | 每轮固定 |
| `rankAll` | 全库 C 个，串行 | `threat:analyze-all` 是最慢的操作 |
| `roadmap.generate` | 1 | 单次大 prompt |

**已识别的性能债（重写时应修）**

1. **BM25 索引 O(N²) 重建**：`_retrieveEvidence` 每次调用都 `new BM25Index(docs)`（`threat-analyzer.js:307`）+ 再 `new BM25Index([selfDoc])`（`:315`）。`rankAll` 对 N 个竞品各调一次 → **N 次全量重建、每次 N 篇文档**。1000 个竞品时是 10⁶ 次 tokenize。
   → **Swift 方案**：索引建一次复用，`excludeIds` 在 search 时过滤即可；`selfBm25` 若要保留「不受语料 IDF 影响」的语义则单独缓存。

2. **enrich 串行**：N 个候选完全独立，可并发。
   → Swift 用 `withThrowingTaskGroup` 并发（建议限流 3-4 避免 429），可把扫描时间从 ~N×20s 压到 ~20s。**这是原生版最显著的体验增量。**

3. **`compareMatrix` 的 P×C 次 `scoreOne`**：默认 `useRag:false` 所以是纯 CPU，但每个 cell 仍会重建 BM25 索引 → P×C 次重建。

4. **进度事件双写**：`logProgress` 每次都 `db.appendScanLog`（同步 SQLite 写）。高频事件（enrich 每候选 2 次、score 每个 1-2 次）造成大量小写入。`forceSave` 标记暗示 db 层有节流，仍建议 Swift 侧批量/异步落盘。

5. **`main.js` 的 `handle` 全在主进程**：Electron 版把 CPU 密集的 param-compare 放主进程会卡 UI（Node 单线程）。Swift 天然可用 `Task.detached` / 后台队列，不必照搬。

### 9.4 macOS 原生重写的映射建议

| Electron | macOS 原生 |
|---|---|
| `fetch` + AbortController | `URLSession` + `URLRequest.timeoutInterval` / `Task.cancel()` |
| `response_format: json_object` + 正则兜底 | 同样保留降级链（本地模型仍需要） |
| `pdf-parse` | **`PDFKit`**（`PDFDocument.string`）+ **`Vision`** 补 OCR ⭐ |
| `mammoth` | `NSAttributedString(url:options:[.documentType:.officeOpenXML])` 或 ZIPFoundation+XMLParser |
| `adm-zip` 裸解 xlsx | 真正的 xlsx 解析库 |
| `bm25.tokenize` 手写 bigram | **`CFStringTokenizer`**（系统中文分词）⭐，需同步改 `_tokens` |
| `VectorMatcher` 8 维 | `enum Dimension: CaseIterable` + 纯函数，**可完整单测** |
| `electron-store` (`productCompare`) | 派生缓存，`FileManager` + `Codable` |
| SQLite（竞品/历史/roadmap） | `GRDB` 或 `SwiftData` |
| `sendToRenderer` 进度事件 | `AsyncStream<ScanProgress>` / Combine `PassthroughSubject` |
| 串行 enrich for 循环 | `withThrowingTaskGroup` 限流并发 ⭐ |

### 9.5 必须一并做的算法决策（不建议无脑照搬）

1. 删除或修正 `cos(v, [0.7]*8)` 平坦度加成（§3.2 陷阱）—— 它系统性抬高弱竞品。
2. `price = 0` 被当 null（§9.2 #13）。
3. 统一两套分词实现（§9.2 #18）。
4. 加真实的名称去重（§2.5）。
5. `param-compare` 需要「参数极性表」才能真正判定「对方更强」（§7.4），并需要「数值+单位」解析器。
6. 决定是否接入**真实 Web Search** —— 当前 discover 完全是 LLM 参数化知识，`source_urls` 不可信（§2.2）。这是产品层面最大的决策点。
7. 修正 `threat-analyzer.js:16` 的注释与代码不一致（0.7/0.3 vs 0.55+conf*0.3）。
8. `toConfirmFields` 中 `company` 误用 `fc.name` 作为置信度（§6.8）。

---

# 第三部分 · 前端 UI 与可视化


> 分析对象：`/Users/wangyaominde/Downloads/项目代码/web_dev/竟品调研分析`
> 已完整读取：`src/index.html`(133) / `src/js/app.js`(4288) / `src/js/threat-viz.js`(1031) / `src/styles/app.css`(2415) / `scripts/smoke-test.js`(354) / `scripts/system-test.js`(559) / `scripts/e2e-runtime.js`(532) / `electron/preload.js`
> 目标：为 macOS 原生（Swift/SwiftUI）重写提供信息架构、交互流、状态模型与视觉规格

---

## 1. 页面信息架构

### 1.1 应用外壳层级树

```
index.html (src/index.html:24-128)
├─ #boot 启动遮罩 (src/index.html:25-32)
│  └─ brand-mark「竞」+ boot-title + boot-sub + boot-bar(无限滑动条)
└─ #app (启动完成后移除 .hidden，src/js/app.js:4263-4264)
   ├─ .titlebar-drag  macOS 红绿灯安全区拖拽条 (src/index.html:36)
   ├─ aside.sidebar (src/index.html:38-75)
   │  ├─ .brand 品牌区（竞 / 竞品情报 / Competitor Scout）
   │  ├─ #ready-mini 就绪度迷你进度条（100% 时整块隐藏，app.js:991-992）
   │  ├─ nav#nav 7 个导航项
   │  └─ .sidebar-footer
   │     ├─ .lang-switch 中文 / EN 双按钮
   │     └─ #loop-pill Loop 状态药丸（app.js:1034-1047）
   ├─ main.main
   │  ├─ header.topbar
   │  │  ├─ #page-title / #page-sub（由 titles 表驱动，app.js:254-262）
   │  │  └─ .topbar-actions: #btn-notify-toggle(🔔+badge) / #btn-export / #btn-quick-scan
   │  └─ #content  ← 唯一渲染插槽，整页 innerHTML 替换
   ├─ #toasts 吐司容器（右下角栈）
   ├─ #notify-drawer 通知抽屉（右侧滑出）
   ├─ #modal 全局单例模态（#modal-card 内容由各页注入）
   └─ #onboarding 首次配置引导遮罩（4 步）
```

**关键架构特征**：单窗口 + 单 `#content` 插槽 + 字符串模板 `innerHTML` 全量重绘，**没有组件化、没有虚拟 DOM、没有路由库**。`navigate(page)` (app.js:1071-1081) → `renderPage()` (app.js:1083-1132) 是唯一的页面切换路径。模态、抽屉、引导都是全局单例 DOM，通过 `.hidden` 类切换。

### 1.2 七个页面 / 每页区块

| 导航 key | 标题 / 副标题 (app.js:254-262) | 渲染函数 |
|---|---|---|
| `dashboard` | 仪表盘 / 威胁态势、就绪度与待确认事项 | `pageDashboard()` app.js:1135-1271 |
| `competitors` | 竞品库 / 三维威胁空间·卡片·高维表·人工筛选 | `pageCompetitors()` app.js:1438-1510 |
| `scan` | 智能扫描 / LLM 研究 + BM25/RAG 自动威胁 + 待人工筛选 | `pageScan()` app.js:2554-2601 |
| `product` | 我的产品 / 多产品·规格书上传解析·人工确认后入库 | `pageProduct()` app.js:2673-2818 |
| `roadmap` | 击败路径 / AI 模拟：要打败竞品，产品应做成什么样 | `pageRoadmap()` app.js:3169-3255 |
| `loop` | Loop 引擎 / 定时扫描，发现高威胁即通知 | `pageLoop()` app.js:3513-3602 |
| `settings` | 设置 / 模型、通知、备份与导出 | `pageSettings()` app.js:3699-3815 |

**① 仪表盘 dashboard**
```
├─ banner 就绪度横幅（checklistComplete 时整块消失，app.js:1141-1151）
│  └─ canScan ? 「就绪度 N% — 还可继续完善配置」+ 查看清单
│              : 「尚未就绪（N%）— <next.title>」+ 去完成
├─ .grid.stats 4 张统计卡 (app.js:1218-1239)
│  ├─ 竞品总量（副：已确认 N · 待确认 M）
│  ├─ 高威胁（染 --danger，副：威胁指数 ≥ 65%）
│  ├─ 平均威胁（副：已确认竞品均值）
│  └─ 情报完整度 = (cov.price + cov.channels + cov.specs)/3
├─ .grid.two
│  ├─ 配置清单卡（readiness.checks，完成后整卡不渲染，app.js:1245-1248）
│  └─ 待确认队列卡（每行内联「确认 / 忽略」按钮，app.js:1181-1196）
└─ .grid.two
   ├─ 最具威胁卡（+ #btn-reanalyze 全库重算判定）
   └─ 扫描历史表（6 条；列：时间/状态+来源chip/发现/新增/高威胁/摘要，行可点）
```

**② 竞品库 competitors**
```
├─ banner「判定：BM25+RAG · 对比表：规格参数逐项对齐（不改判定）」
│  └─ #btn-compare-matrix 参数对比表 / #btn-rag-rerank 全库重算判定
├─ #threat-progress-bar 重算/对比进度条（默认 hidden）
├─ .toolbar
│  ├─ #comp-search 搜索（名称/公司/描述）
│  ├─ #comp-status 全部状态 | 待人工确认 | 已确认 | 已忽略
│  ├─ #comp-threat 全部威胁 | 极高≥75% | 高威胁≥65% | 中高≥40%
│  ├─ #comp-method 全部方法 | RAG+BM25 | 仅规则 | 规则回退
│  ├─ #view-tabs 空间图 | 卡片 | 高维表 | 参数对比
│  └─ 导出 / 手动添加 / 去扫描
└─ #comp-main（renderCompMain，app.js:1512-1578）四选一：
   ├─ space  → .viz-panel（3D/2D/1D 段选 + XYZ 轴 select + #viz-baseline 空间基准
   │            + #viz-canvas WebGL 画布 + 图例 + 提示）
   │            + #comp-cards-mini 下方 6 张卡片缩略 (app.js:1542-1544)
   ├─ cards  → .comp-grid 全量卡片
   ├─ table  → 14 列高维表（竞品/综合威胁/价格/品类/规格/渠道维/定位/价格压制/
   │            渠道广/完整度/标价/销售渠道/状态/操作）
   └─ compare→ renderCompareMatrixHtml（6 列 + 产品/状态筛选）
```
空态（list 为空）：`emptyState('◎','竞品库是空的','运行智能扫描，或手动添加第一家竞品','去扫描')` + 手动添加按钮 (app.js:1450-1457)。

**③ 智能扫描 scan**
```
├─ banner warn（仅 !readiness.canScan 时，带「去配置」跳 readiness.next.cta）
├─ .scan-hero-card → renderScanPipelineMarkup() (app.js:2337-2376)
│  ├─ 头部：流水线状态 / #scan-stage 阶段文案
│  │        实时行：#scan-live-dot + #scan-live-text + #scan-elapsed + #scan-activity
│  │        右侧 #scan-pct-num %
│  ├─ #scan-pipeline-track 6 盏灯（启动 cyan→发现 violet→补全 amber→威胁 rose
│  │   →校验 teal→完成 lime）+ 连接线 + .scan-pipeline-sweep 扫光
│  └─ .scan-progress-bar 百分比条
└─ .scan-layout（左右分栏，980px 塌陷）
   ├─ 发起扫描卡：#scan-query 搜索意图 textarea（留空自动生成）
   │              #scan-limit 候选数量 5|8|12（默认 8）
   │              #btn-run-scan（!canScan 时 disabled）
   └─ 运行日志卡：#scan-console（时间 + 阶段徽章 + 消息，上限 200 行，自动滚底）
```

**④ 我的产品 product**
```
├─ banner「支持上传规格书（PDF/Word/Excel/TXT…）→ AI 抽取 → 逐项人工确认」
│  + #btn-upload-spec 选择文件
├─ #spec-drop-zone 拖拽上传区（tabindex=0，Enter/Space 可触发，drag-over/busy 态）
├─ .grid.two
│  ├─ 产品组合卡
│  │  ├─ #btn-new-product + 添加产品
│  │  └─ #product-list：每项 头像/名称(+当前基准 chip)/品类·价格
│  │                    + 设为基准[非active] / 编辑 / 删除
│  └─ 产品表单卡（#product-form-title 在「新建产品」「编辑产品」间切）
│     ├─ .grid.form：产品名称* / 品类 / 标价 / 关键词（逗号分隔）
│     ├─ 产品描述 textarea
│     ├─ 销售渠道（逗号分隔）
│     ├─ 规格 JSON textarea（mono 字体）
│     └─ #p-save-msg + 清空表单 / 保存修改|添加产品
└─ #spec-parse-panel 规格书解析·人工确认（默认 hidden）
   ├─ #spec-parse-status 状态文案（由 product:parse-progress 事件驱动）
   ├─ #spec-parse-sources 来源 chips（filename · method，warning 加 ⚠）
   ├─ #spec-parse-notes 抽取说明 / 「正文过长已截断后解析」
   ├─ 全选 / 全不选 / 仅高置信(≥70%) + #spec-parse-count「已选 N / M 项」
   ├─ #spec-field-list 两组：基础信息 / 规格参数（每项 checkbox + label + confidence chip + 值）
   ├─ #spec-as-new「导入为新产品」勾选框
   ├─ #btn-spec-to-form 仅填入表单 / #btn-spec-apply 确认写入产品
   └─ details 原文预览 #spec-preview
```

**⑤ 击败路径 roadmap**
```
├─ banner 说明
├─ .grid.two
│  ├─ 生成击败路径卡
│  │  ├─ #rm-focus 主打产品 select（空时「请先添加产品」）
│  │  ├─ #rm-horizon 时间跨度 6m | 12m(默认) | 18m
│  │  ├─ #rm-goal 战略目标 textarea（回填 latest.meta.goal）
│  │  ├─ #rm-status + #btn-gen-roadmap（无产品时 disabled）
│  │  └─ 历史版本 .rm-history（8 条，data-rm-id）
│  └─ 使用建议卡（3 条静态 check-item：先配齐 / 选定主打 / 生成后人工裁剪）
└─ #rm-result → renderRoadmapDoc(doc) (app.js:3264-3451)
   ├─ .rm-hero：「AI 模拟击败路径 · 置信 N%」kicker / 标题 / 摘要 / 北极星
   │            + .rm-meta-card（主打产品/对标竞品数/跨度/生成时间）
   ├─ roadmapVizShell() 多维能力空间 3D 图（app.js:227-252）
   │  └─ 3D/2D/1D 段选 + XYZ 轴 select + #rm-viz-canvas + 图例 + 提示
   ├─ .grid.three：定位（statement/用户/战场/赢法）
   │              / 价格策略（band/logic/vsCompetitors）
   │              / 渠道策略（priorityChannels chips + actions）
   ├─ 分阶段路线 .rm-timeline（每阶段：序号/名称/theme + 目标/交付·功能/指标/风险）
   ├─ .grid.two：能力差距表（优先级/领域/现状/目标/对标）
   │            / 打谁·怎么赢 .rm-beat-grid（竞品名+威胁药丸+howToBeat+avoidCopying）
   ├─ .grid.two：Must-have（优先级 chip+名称+理由）/ 差异化（moat chip+名称+理由）
   ├─ .grid.two：本周可行动作表（紧急/动作/角色）/ KPI 表（指标/基线/目标/节点）
   └─ 关键假设（有才渲染）
```

**⑥ Loop 引擎 loop**
```
├─ banner「后台扫描也会写完整日志与明细…」
├─ .grid.two
│  ├─ 引擎状态卡：调度(chip 运行中|已停止) / 执行中(#loop-running-flag 是|否)
│  │              / 频率(nextHint||cron) / 威胁阈值 / 上次运行 / 上次结果 / 错误
│  │  + #btn-loop-start（已调度时文案「重启调度」）/ #btn-loop-stop（未调度 disabled）
│  │  / #btn-loop-now 立即执行一轮 / #btn-loop-last-detail 上次详情[有 historyId 时]
│  └─ 调度配置卡：#loop-cron（7 档）/ #loop-threshold（4 档）/ #btn-loop-save
└─ .grid.two
   ├─ 实时日志卡：#loop-live-stage + #loop-live-progress + #loop-live-console
   └─ 扫描历史表（15 条；时间/来源/状态/发·新·危/摘要/详情按钮，max-height 320px）
```

**⑦ 设置 settings**
```
├─ 界面语言卡（中文 / English，切换即生效并记忆）
└─ .grid.two
   ├─ 左列 llmCard：
   │  ├─ [非 Demo] LLM 配置卡
   │  │  Provider 预设(9: openai/minimax/minimax-intl/kimi/kimi-intl/deepseek/qwen/ollama/custom)
   │  │  / Base URL / API Key(password) / Model / Temperature(0-2 step .1)
   │  │  / 请求超时(60|120推荐|180|300 秒) / 测试连接 / 保存 / #llm-test-msg
   │  └─ [Demo] 浏览器 Demo 说明卡（指向 GitHub Releases）
   └─ 右列
      ├─ 通知卡：#n-desktop 桌面通知开关 + #n-min 通知最低威胁(50|65|75%) + 保存通知
      └─ 数据卡：导出 JSON / 导出 CSV / 完整备份 / 恢复备份
```

### 1.3 页面间跳转关系

```
boot() ──onboarding未完成──> #onboarding(4步) ──完成──> canScan ? scan : dashboard
      └──已完成──────────────────────────────────────> dashboard

dashboard ──#btn-goto-next──────> readiness.next.cta (settings|product|scan|competitors)
          ──.check-item[data-cta]> 各清单项自己的 cta
          ──#dash-to-scan / 空态> scan
          ──list-item[data-open]─> Modal: openCompetitor
          ──tr[data-history-id]──> Modal: openScanHistory
competitors ──#btn-goto-scan / #empty-to-scan──> scan
            ──#btn-add-manual──> Modal: showManualAdd ──保存──> navigate('competitors')
            ──任意 [data-open] / [data-open-card] / 对比表行──> Modal: openCompetitor
            ──3D 球体/标签点击──> Modal: openCompetitor
            ──3D 我方菱形点击──> setActiveProduct（不跳页，toast 反馈）
scan  ──#scan-fix-setup──> readiness.next.cta
loop  ──[data-history-id]──> Modal: openScanHistory
topbar #btn-quick-scan ──> scan（任意页可用）
Modal: openScanHistory ──入库明细「详情」──> closeModal() → openCompetitor
```

**约束**：模态无法堆叠。`openScanHistory` 内点竞品详情必须先 `closeModal()` 再 `openCompetitor()` (app.js:1405-1411)。macOS 重写可用 sheet/popover 栈天然支持嵌套。

---

## 2. 前端状态管理

### 2.1 全局 state 形状

唯一全局对象，IIFE 闭包内 (app.js:3-24)，另有运行时动态挂载字段：

```js
const state = {
  page: 'dashboard',              // 当前页 key
  lang: localStorage['cs_lang'] || 'zh',
  notifications: [],              // 最多 50 条，unshift 新增 (app.js:938-944)
  // —— 扫描进度 ——
  scanRunning: false,             // 幂等锁
  scanLastStage: null,            // 切页回来恢复流水线态
  scanLastMessage: null,
  scanLastPercent: 0,
  scanStartedAt: 0,               // 心跳计时基准
  scanLastProgressAt: 0,          // 静默检测基准
  scanHeartbeatTimer: null,       // setInterval 句柄，1s tick
  scanLastPulseAt: 0,             // 心跳日志节流（15s）
  // —— 威胁重算进度 ——
  threatRunning: false,           // 互斥锁：全库重算/单条重算/参数对比共用
  threatLastPercent: 0,
  // —— 数据缓存 ——
  compareMatrix: null,            // 参数对比矩阵缓存（永不失效）
  readiness: null,                // 就绪度对象 {percent, canScan, complete, checks[], next}
  bootstrap: null,                // 启动数据 {demo, llm, product, readiness, onboarding}
  onboardingStep: 0,
  threatViz: null,                // ThreatViz 实例（竞品库）
  compView: 'space',              // space | cards | table | compare
  compCache: [],                  // 当前视图数据
};
// —— 运行时追加（未声明在初始字面量，重写易漏）——
state.roadmapViz        // app.js:33   击败路径 ThreatViz 实例
state.compAll           // app.js:1440 未过滤的全量竞品
state.editingProductId  // app.js:2677 产品表单当前编辑对象
state.specParse         // app.js:2879 规格书解析结果（fields[].selected 就地改写）
state._obPrevStep       // app.js:3984 Demo 模式引导步骤方向判定
```

### 2.2 与主进程的同步方式

全部经 `window.api`（`electron/preload.js` contextBridge 注入），统一 `{ ok, data, error }` 信封。`call()` (app.js:864-878) 解包，失败时把 `error.message` 经 `t()` 翻译后抛 `Error`（附 `code` / `details`）。

**app.js 实际调用的全部 api 方法**：

| 域 | 调用 | app.js 位置 |
|---|---|---|
| Bootstrap | `bootstrap()` / `getReadiness()` | 4254 / 4105 |
| Onboarding | `saveOnboarding(partial)` / `completeOnboarding()` | 4112,4142 / 4103 |
| Settings | `getSettingsFull()` / `saveSettings(partial)` / `testLlm()` | 3515,3700,4258 / 808,3623,3640,3875,3915,4086 / 3903 |
| Products | `listProducts()` / `saveProduct()` / `deleteProduct()` / `setActiveProduct()` | 172,1802,2674,3172 / 3018,4090 / 2991 / 1825,1849,2976 |
| 规格书 | `parseSpecFiles(input)` / `applySpecFields(payload)` | 3050 / 3152 |
| Competitors | `listCompetitors(filters)` / `getCompetitor` / `upsertCompetitor` / `deleteCompetitor` / `confirmCompetitor` / `rejectCompetitor` | 177,1439,1989 / 2133 / 2111 / 2269 / 1278,2066,2256 / 1289,2262 |
| Scan/Agent | `runScan(options)` / `verifyOne(id)` | 2641 / 2078,2277 |
| Threat | `analyzeAllThreats()` / `matchThreat(id)` / `compareProductsMatrix()` / `getCompareMatrix()` | 1316,1928 / 2292 / 1889 / 1445 |
| Roadmap | `generateRoadmap()` / `latestRoadmap()` / `listRoadmaps(n)` / `getRoadmap(id)` | 3478 / 3176,3463 / 3177 / 3498 |
| Loop | `getLoopStatus()` / `startLoop()` / `stopLoop()` / `runLoopNow()` | 1036,3514 / 3648 / 3657 / 3671 |
| Dashboard | `getStats()` / `listHistory(n)` / `getHistory(id)` | 1136 / 1138,3517 / 1334 |
| Export | `exportCompetitors(fmt)` / `exportBackup()` / `importBackup()` | 1874,3930,3938,4125 / 3946 / 3955 |
| Shell | `openExternal(url)` | 2253 |

**preload 暴露但前端未使用**：`getSettings`、`getProduct`、`getOnboarding`、`confirmBatch`、`bm25Rank`、`deleteRoadmap`、`listChannels`。重写时可裁掉或补 UI（`confirmBatch` 批量确认、`deleteRoadmap` 删除历史版本是明显的缺失功能）。

**特殊：`parseSpecFiles(input)` 三态多态**（preload.js:52-71）
- `null` → 弹系统文件选择框
- `string[]` → 直接按路径解析
- `File / File[] / FileList` → 经 `webUtils.getPathForFile()` 提取本地路径（Electron 32+），失败回退 `f.path`，都拿不到则返回 `{canceled:true, error:'无法读取拖入文件的本地路径'}`

### 2.3 事件 / 进度订阅

`api.on(channel, cb)` 白名单 7 个频道（preload.js:120-129），返回退订函数。

| 频道 | 订阅位置 | UI 效果 |
|---|---|---|
| `scan:progress` | app.js:4177-4220 | 写 `state.scanLast*` + `scanLastProgressAt`；`page==='scan'` → `setScanPipeline()` 点灯 + `appendScanLog()`；`page==='loop'` → 进度条 + 阶段文本 + `#loop-running-flag` + console 追加（`p.source==='loop'` 加 `[Loop]` 前缀） |
| `threat:progress` | app.js:4154-4175 | `showThreatProgress()` 顶部条；扫描页额外写日志（跳过 `stage==='product-match'`）；`done/error` 后 2.2s 自动隐藏 |
| `loop:scan-complete` | app.js:4222-4234 | `refreshLoopPill()`；在 dashboard/loop 页整页重绘；`newCount>0` 时 `pushNotify` |
| `loop:error` | app.js:4236-4244 | `pushNotify` level=high |
| `notification:push` | app.js:4246 | `pushNotify` |
| `roadmap:progress` | **app.js:3507（bindRoadmap 内）** | 更新 `#rm-status` 文案 |
| `product:parse-progress` | **app.js:3031-3036（bindProduct 内）** | 更新 `#spec-parse-status` |

前 5 个集中在 `bindGlobal()`（只在 `boot()` 里调用一次，app.js:4265）。

**⚠️ 缺陷**：`bindRoadmap` / `bindProduct` 每次 `renderPage()` 都重新 `api.on(...)` 注册，**从不退订**（`unsub` 在 app.js:3031 赋值后从未被调用）。反复进出这两页会导致监听器泄漏、回调重复执行。SwiftUI 用 Combine/AsyncStream 时必须绑定视图生命周期。

**双通道进度模型**：`scan:progress` 驱动流水线灯（6 阶段离散状态机），`threat:progress` 驱动通用百分比条。扫描期间两者同时推送，扫描页把 threat 事件也塞进同一日志流（app.js:4160-4166）。

### 2.4 心跳机制（防「假死」感知）

`startScanHeartbeat()` (app.js:2393-2424) 每秒 tick：
- 更新 `#scan-elapsed` 耗时（`formatElapsed`：<60s 显示 `Ns`，否则 `Mm SSs`，app.js:2378-2384）
- 静默 >12s → `#scan-live-text` 切「等待模型响应」，`#scan-activity` 切「仍在处理 · 已静默 Xs（非卡死）」
- 静默期每 15s 往日志写一条 `level:'pulse'` 心跳行

针对 LLM 长耗时（研究任务 ≥180s）的**用户信心设计**，macOS 重写应保留。

---

## 3. 关键交互流

### a) 首次配置引导（Onboarding）

```
1. boot() → call(api.bootstrap()) → state.bootstrap                     app.js:4254
2. 读 getSettingsFull().ui.lang 覆盖语言偏好
   → setLang(pref, {persist:false, rerender:false})                     app.js:4257-4261
3. setReadiness(bootData.readiness) → 侧栏就绪度条                       app.js:4262
4. #boot.hidden = true; #app 显示; bindGlobal()                          app.js:4263-4265
5. if (!bootData.onboarding?.completed) showOnboarding(step)             app.js:4270-4272
6. renderOnboardingStep()  总 4 步，进度条 = (step+1)/4                   app.js:3978-4060
   step0 欢迎（4 个特性卡：LLM 研究扫描 / Agent 二次确认 / 多维向量威胁 / Loop 定时巡检）
   step1 连接大模型：#ob-preset 快速预设(8 档) → change 时自动填 Base URL + Model
         ⚠ Demo 模式跳过此步：前进落 1 → 跳 2；后退落 1 → 回 0        app.js:3980-3983
   step2 定义产品：名称* / 品类 / 标价 / 一句话描述
   step3 一切就绪（3 条建议路径）
   #ob-back 在 step0 时 visibility:hidden；#ob-next 末步文案变「进入应用」
7. #ob-next → onboardingNext()                                          app.js:4062-4117
   step1：从 baseUrl 正则推断 provider
          (/minimax/ → minimax，/moonshot|kimi/ → kimi，/deepseek/ → deepseek,
           /dashscope|qwen/ → qwen，/11434|ollama/ → ollama，else openai)
          → api.saveSettings({llm})；apiKey 为空则不写入（保留已有 key）
   step2：api.saveProduct({...})
   step>=3：api.completeOnboarding() → hideOnboarding() → getReadiness()
            → setReadiness → toast「配置完成，开始使用吧」
            → navigate(readiness.canScan ? 'scan' : 'dashboard')
   其余：state.onboardingStep++ → api.saveOnboarding({step}) 持久化断点 → 重渲染
8. #ob-skip → saveOnboarding({completed:true, skippedAt}) → navigate('dashboard')
                                                                        app.js:4141-4145
9. #ob-back → onboardingStep-- → renderOnboardingStep()（不回写后端）    app.js:4146-4151
```

### b) 智能扫描：点击 → 候选出现

```
前置：pageScan() 检查 state.readiness.canScan
      false → 顶部 warn banner + 按钮 disabled                          app.js:2555-2586

 1. 点 #btn-run-scan → 若 state.scanRunning 直接 return（幂等锁）        app.js:2617
 2. scanRunning=true；按钮 disabled + .is-loading，文案「扫描中…」        app.js:2618-2623
 3. resetScanPipeline()（灯全灭、进度 0、「就绪·等待发起扫描」）           app.js:2624
 4. 清空 #scan-console                                                   app.js:2625-2626
 5. setScanPipeline('start','启动中…',5) → 第 1 盏灯 active               app.js:2627-2630
 6. startScanHeartbeat() 启动 1s 计时器                                   app.js:2631
 7. appendScanLog ×2：「开始扫描任务」
    「威胁判定：基准产品 RAG + 多产品取最高（对比表不在此生成）」          app.js:2632-2639
 8. await call(api.runScan({query?, limit}))   ← 长任务，期间靠事件驱动 UI
 9. 主进程持续推 scan:progress → app.js:4177：
      更新 state.scanLast{Stage,Message,Percent} + scanLastProgressAt=now
      setScanPipeline(stage,...) → mapScanStageToStep() 映射 (app.js:2325-2335)：
        start                    → 灯1 启动
        discover | discover-done → 灯2 发现
        enrich   | enrich-warn   → 灯3 补全
        rag      | scored        → 灯4 威胁
        verify   | agent-verify  → 灯5 校验
        done                     → 灯6 完成（所有灯置 done，容器 .done）
        error                    → 当前灯变红 .error，之前的置 done
      灯状态规则 (app.js:2522-2529)：idx 之前 .done，idx 处 .active
      appendScanLog(level 从 stage 推断，app.js:4186-4193)：
        error→err  done→ok  含'warn'→warn  scored|discover-done→item
        enrich|rag|verify→work  其他→info
      threat:progress 也写入同一日志流（stage 强制标 'threat'）           app.js:4160-4166
10. 若 12s 无进度 → 心跳接管文案 + 每 15s 写 pulse 日志                   app.js:2406-2417
11. resolve：res = {found, newCount, newThreats[], readiness?}
      setReadiness(res.readiness)                                       app.js:2646
      setScanPipeline('done', `完成 · 发现 N · 新增 M`, 100)             app.js:2647
      appendScanLog 汇总行（含耗时）+ toast「扫描完成，新增 N 个竞品」     app.js:2650-2655
12. reject：setScanPipeline('error', msg) + err 日志 + toast error        app.js:2656-2659
13. finally：scanRunning=false; stopScanHeartbeat(); 按钮恢复
      （disabled 重新取决于 readiness.canScan）                          app.js:2660-2669
```

**候选不在扫描页出现** —— 扫描只把结果入库为 `pending`，用户须去 竞品库 或 仪表盘「待确认队列」查看。这是刻意的「人工确认闸门」产品设计。

**跨页保持**：扫描中切走再切回，`bindScan()` 用 `state.scanLast*` 重建流水线并重启心跳（app.js:2608-2614），但 `#scan-console` 日志**已随 DOM 销毁而丢失**，只能靠历史「详情」找回。

### c) 候选确认入库 / 忽略

三处入口，行为一致：

```
入口 1 — 仪表盘待确认队列（bindDashboard，app.js:1275-1296）
  确认 → api.confirmCompetitor(id) → toast「已确认入库」→ renderPage() 整页重绘
  忽略 → api.rejectCompetitor(id)  → toast「已忽略」    → renderPage()
  （行本身 [data-open] 打开详情；按钮区 onclick="event.stopPropagation()" 阻止冒泡）

入口 2 — 竞品库卡片（compCard，确认按钮仅 status==='pending' 时渲染，app.js:1755）
  wireCompActions() app.js:2053-2086
    [data-open-card] → openCompetitor
    [data-open]      → e.stopPropagation() + openCompetitor
    [data-confirm]   → confirmCompetitor → toast「已确认」→ renderPage()
    [data-verify]    → toast「Agent 确认中…」→ api.verifyOne(id)
                       → toast「Agent 确认完成」→ renderPage()

入口 3 — 竞品详情模态（openCompetitor，app.js:2131-2308）
  #c-confirm  → confirmCompetitor → closeModal() → renderPage()          app.js:2255-2260
  #c-reject   → rejectCompetitor  → closeModal() → renderPage()          app.js:2261-2266
  #c-delete   → window.confirm(t('确定删除该竞品？此操作不可撤销。'))
                → deleteCompetitor → closeModal → renderPage             app.js:2267-2273
  #c-verify   → verifyOne → openCompetitor(id) 重新打开模态刷新           app.js:2274-2283
  #c-rescore  → threatRunning 互斥检查 → showThreatProgress
                → api.matchThreat(id)
                → toast「判定已更新 N%（相对 <primary_product_name>）」
                → openCompetitor(id) 重开                                app.js:2284-2304
```

**状态机**：`pending → confirmed | rejected`，无回退 UI（rejected 后不再显示确认按钮）。三态文案见 `statusText()` (app.js:921-923)。

**竞品详情模态内容结构**（openCompetitor，app.js:2175-2247）：
```
├─ 头部：名称 / 公司·品类 | 威胁药丸 + 判定方法 + 置信度
├─ .kv：价格(+price_range) / 状态(+「（人工）」) / 自动判定(方法+规则基线+RAG 分)
│        / 官网(linkish → api.openExternal) / self BM25 / 最近更新
├─ 描述段
├─ RAG 威胁结论卡：threat_reason
│  + 「最高威胁相对我方：<primary_product_name>」
│  + threat_vs 列表（逐产品分数 + 方法，primary 标「判定最高」chip）
├─ BM25 检索证据（rag_evidence.neighbors：名称 + BM25 分 + snippet）
├─ 多维威胁画像（8 条 dim-row 进度条，来自 dimLabels 顺序）
├─ 规格 chips / 渠道 chips
├─ 备注 / Agent（notes，pre-box）
└─ 操作区：删除 / 忽略[pending] | 关闭 / Agent 确认 / 重算判定 / 人工确认入库[非confirmed]
```

### d) 参数对比操作流

```
1. 进入竞品库时后台预取缓存：
   if (!state.compareMatrix) state.compareMatrix = await api.getCompareMatrix()
                                                                        app.js:1443-1449
2. 两个入口进入 compare 视图：
   a) banner #btn-compare-matrix → state.compView='compare' → renderPage()  app.js:1940-1943
   b) #view-tabs「参数对比」标签 → state.compView=... → applyCompFilter(false)
                                                                        app.js:2030-2035
3. renderCompareMatrixHtml(matrix) 三分支：                              app.js:1581-1678
   ├─ 旧版缓存（matrix.dimMeta && matrix.type !== 'param-compare'）
   │   → 「检测到旧版对比缓存，请重新生成参数级对比表」+ #btn-run-compare
   ├─ 无数据（!matrix || !rows.length）
   │   → 说明卡（强调「不写入威胁判定分」）+ #btn-run-compare
   └─ 有数据 → 工具栏 + 6 列表格
      工具栏：「参数对比 · N 我方 × M 竞品」/ 更新时间 · 共 K 行参数 · 不改威胁判定
              + #compare-filter-product + #compare-filter-status + 重新生成
      表格列：我方产品(sticky-col) | 竞品(名+公司) | 参数(名+paramAlt竞品键+base|specs chip)
              | 我方值 | 竞品值 | 对比状态(param-status st-{status})
      行 class：param-row status-{st}，data-open=competitorId
                data-product=productId, data-status=st
4. 生成：runCompareMatrix()                                             app.js:1880-1905
   ├─ state.threatRunning 互斥 → 占用时 toast「任务进行中…」并 return
   ├─ showThreatProgress(true,'参数逐项对比中…',0) + toast
   ├─ await api.compareProductsMatrix()
   ├─ state.compareMatrix = matrix; state.compView = 'compare'
   ├─ toast「参数对比完成：N 行（P 产品 × C 竞品，未改判定）」
   ├─ showThreatProgress(true,'完成',100) → renderPage()
   └─ finally: threatRunning=false; 2.5s 后隐藏进度条
5. 筛选：applyCompareFilters() 纯客户端 display:none                     app.js:1907-1919
   产品：tr.dataset.product === pid
   状态：tr.dataset.status === st
        或 st==='diff' 且 status ∈ ['diff','ours_higher','theirs_higher']
   状态下拉选项：全部状态 / 不同·数值差(diff) / 相同(same) / 仅我方有(ours_only)
                / 仅竞品有(theirs_only)
6. 点任意行 → openCompetitor(row.dataset.open)                          app.js:1947-1949
```

### e) 击败路径生成与展示

```
1. pageRoadmap() 拉三份数据（后两者 .catch 容错，不阻塞）:
   listProducts() / latestRoadmap() / listRoadmaps(8)                   app.js:3170-3179
   focusId = pl.activeId || plist[0]?.id
2. bindRoadmap() 若 #rm-viz-canvas 已存在（latest 已渲染）
   → 异步 latestRoadmap() → mountRoadmapViz(doc)                        app.js:3462-3468
3. 点 #btn-gen-roadmap：                                                app.js:3470-3493
   btn.disabled=true；#rm-status →「生成中，可能需要 30–90 秒…」
   toast「AI 正在推演击败路径…」
   await api.generateRoadmap({focusProductId, horizon, goal})
   期间 roadmap:progress 事件更新 #rm-status                            app.js:3507-3510
4. 成功 → showDoc(doc)：                                                app.js:3454-3459
   #rm-result.innerHTML = renderRoadmapDoc(doc)
   requestAnimationFrame(() => mountRoadmapViz(doc))  ← 等 canvas 拿到尺寸
   #rm-status →「已生成：<时间>」；toast「击败路径已生成」
5. 失败 → toast error；#rm-status →「生成失败」
6. finally → btn.disabled = false
7. 历史版本 [data-rm-id] → api.getRoadmap(id) → showDoc(doc)
   → toast「已加载历史版本」                                            app.js:3495-3505
```

**renderRoadmapDoc 消费的完整文档结构**（app.js:3264-3451），SwiftUI 需完整建模：
```
{ title, summary, northStar, confidence,
  meta: { focusProductId, focusProductName, competitorCount, horizon, generatedAt, goal },
  positioning:    { statement, targetUser, battlefield, winTheme },
  priceStrategy:  { band, logic, vsCompetitors },
  channelStrategy:{ priorityChannels[], actions[] },
  phases:         [{ name, theme, goals[], deliverables[], metrics[], risks[] }],
  gaps:           [{ priority, area, current, target, against }],
  beatList:       [{ competitor, threatScore, howToBeat, avoidCopying }],
  mustHave:       [{ priority, name, reason }],
  differentiators:[{ moat, name, reason }],
  nextActions:    [{ urgency, action, owner }],
  kpis:           [{ name, baseline, target, when }],
  assumptions:    [] }
```
优先级 chip 配色 `priorityChip()` (app.js:3257-3262)：`P0|高` → red，`P1|中` → orange，其余默认。

### f) Loop 配置

```
1. pageLoop() 并发：getLoopStatus() / getSettingsFull() / listHistory(15)  app.js:3513-3517
2. 保存配置 #btn-loop-save                                               app.js:3620-3636
   → api.saveSettings({loop:{cron, threatThreshold}})
   → setReadiness(res.readiness) → toast「配置已保存」→ renderPage()
3. 启动 #btn-loop-start（已调度时按钮文案「重启调度」）                   app.js:3637-3654
   ① saveSettings({loop:{enabled:true, cron, threatThreshold}})
   ② api.startLoop()                        ← 两步 IPC，非原子
   → toast「Loop 已启动」→ renderPage()
4. 停止 #btn-loop-stop（未调度时 disabled）→ api.stopLoop() → renderPage() app.js:3655-3663
5. 立即执行 #btn-loop-now                                                app.js:3664-3689
   toast「正在执行…」；#loop-live-console 重置为「// 开始后台一轮…」
   await api.runLoopNow() → toast「完成：新增 N」
   有 historyId → setTimeout(renderPage, 400)（留时间看完成日志）
   失败 → 往 console 追加 .line.err
6. 侧栏 Loop 药丸 refreshLoopPill()（每次 renderPage() 末尾调用）         app.js:1034-1047,1131
   isScheduled || enabled → .on 类；isRunning ? '扫描中…' : `Loop · ${nextHint||'运行中'}`
   否则 → 'Loop 未启动'
7. cron 选项 7 档（cronOptions，app.js:3604-3617）：
   0 * * * *    每小时
   0 */2 * * *  每 2 小时
   0 */4 * * *  每 4 小时
   0 */6 * * *  每 6 小时
   0 */12 * * * 每 12 小时
   0 9 * * *    每天 09:00
   0 9 * * 1    每周一 09:00
   阈值 4 档：50% / 65%(推荐) / 75% / 85%
```

---

## 4. 威胁可视化（threat-viz.js）

### 4.1 模块契约与加载竞态

ES Module，`import * as THREE from '../vendor/three.module.min.js'`（本地 vendor，CSP 禁外链）。末尾挂全局：
```js
window.ThreatViz     = ThreatViz;      // threat-viz.js:1030
window.ThreatVizDims = DIM_OPTIONS;    // threat-viz.js:1031
```
`index.html:130-131` 先 `<script type="module" src="js/threat-viz.js">` 后 `<script src="js/app.js">`，但 module 是 defer 语义，**app.js 先执行**。因此两处挂载都做重试：
- `mountThreatViz` 检测 `!window.ThreatViz` → 显示「Three.js 可视化加载中…请稍后切换视图重试」，400ms 后若仍在竞品库 space 视图则重试（app.js:1789-1798）
- `mountRoadmapViz` 同理，显示「可视化加载中…」（app.js:162-167）
- `dimOptsHtml()` 也对 `window.ThreatVizDims` 做了 fallback 硬编码副本（app.js:1417-1436）

### 4.2 场景结构（3D 视觉规格）

| 元素 | 参数 | 位置 |
|---|---|---|
| Scene 背景 | `0x080a12` | viz:288 |
| 雾 | `FogExp2(0x0a0c16, 0.055)` | viz:289 |
| 相机 | `PerspectiveCamera(fov 42, aspect w/h, near 0.1, far 80)`，初始 `(3.2, 2.1, 3.6)` | viz:291-292 |
| 渲染器 | `WebGLRenderer{antialias:true, alpha:false, powerPreference:'high-performance', failIfMajorPerformanceCaveat:false}`，`pixelRatio = min(devicePixelRatio, 2)`，`SRGBColorSpace` | viz:295-311 |
| 灯光栈 | `AmbientLight(0x8b9dc3, 0.35)` / `HemisphereLight(0x9ec5ff, 0x0a0c14, 0.55)` / key `DirectionalLight(0xffffff, 0.85)@(4,6,3)` / rim `DirectionalLight(0x7aa2ff, 0.35)@(-3,2,-4)` / fill `PointLight(0x5b8cff, 0.45, dist 12)@(0,1.2,0)` — fill 强度随时间呼吸 `0.4 + sin(t*1.2)*0.08` | viz:331-343, 997-999 |
| 地板圆盘 | `CircleGeometry(4.5, 64)`，`0x06080f` opacity 0.85，`rotation.x=-π/2`，y=-1.72 | viz:349-360 |
| 3D 网格 | `GridHelper(4.2, 14, 0x2d3850, 0x1e2638)`，y=-1.65，opacity 0.5 | viz:507-515 |
| 包围盒 | `EdgesGeometry(BoxGeometry(3.4,3.4,3.4))`，`0x2a3548` opacity 0.35 | viz:518-526 |
| 中心辉光 | `SphereGeometry(0.55, 32, 32)`，`0x1a2a55` opacity 0.18，`depthWrite:false` | viz:467-476 |
| 坐标轴 | 长度 L=1.75，末端 `ConeGeometry(0.045, 0.14, 12)` 箭头（`MeshStandardMaterial` emissive 同色 intensity 0.35）；X=`0x6b9bff` Y=`0x5eead4` Z=`0xc4b5fd` | viz:573-606 |
| 2D 平面网格 | `_drawPlaneGrid(3.6, 8, 0)` + `_rectFrame(1.8, 1.8, 0x243044)` | viz:499-503, 529-561 |
| 1D 基线 | 横线 `(-2.1,0,0)→(2.1,0,0)` 色 `0x334155` opacity 0.9 + 5 个刻度短线 `0x475569` | viz:478-496 |
| 标签层 | `div.viz-labels` HTML 覆盖层（**非 3D 文字**） | viz:362-364 |
| 轴 HUD | `div.viz-axis-hud`，「X · 价格竞争力」等，按 mode 显示 1/2/3 条 | viz:366-368, 419-435 |

### 4.3 竞品 → 空间坐标映射

**九个维度**（`DIM_OPTIONS`，viz:7-17；与 app.js:264-273 `dimLabels` 对应）：

| key | 中文标签 |
|---|---|
| `threat_score` | 综合威胁 |
| `price` | 价格竞争力 |
| `category` | 品类重合 |
| `features` | 规格/功能 |
| `channels` | 渠道重合 |
| `positioning` | 定位相似 |
| `price_edge` | 价格压制 |
| `channel_edge` | 渠道广度 |
| `completeness` | 情报完整度 |

**取值** `dimValue(c, key)` (viz:39-42)：`threat_score` 取顶层字段，其余取 `c.threat_dimensions[key]`，一律 `clamp01`（NaN → 0）。

**坐标公式** `_coordsFromDims()` (viz:225-249)，`SCALE = 1.55`：
```
1d: x = (vx - 0.5) * 3.1,  y = 0,                 z = 0
2d: x = (vx - 0.5) * 3.1,  y = (vy - 0.5) * 3.1,  z = 0
3d: x = (vx - 0.5) * 3.1,  y = (vy - 0.5) * 3.1,  z = (vz - 0.5) * 3.1
```
维度值 0 → -1.55，0.5 → 0，1 → +1.55。**空间中心 = 各维度 0.5**。

**两种布局模式**（`this.layout`，viz:179-181）：

| layout | 使用页 | 我方产品定位 | 说明 |
|---|---|---|---|
| `relative`（默认） | 竞品库 | **强制钉在原点 (0,0,0)**（viz:637-644）；其他我方产品沿半径 0.62 椭圆轨道分布（y 压扁 0.55×；3D 下 `z = sin(ang*1.2)*0.248`；1D 下改为 `x=((i+1)/(n+1)-0.5)*1.4, y=0.28`）viz:646-667 | 竞品按真实维度散点，视觉语义为「离我方多远」 |
| `absolute` | 击败路径 | 我方产品**也按能力维度定位**（viz:620-635） | 配合目标点与击败路径曲线 |

### 4.4 威胁分 → 视觉属性映射

**颜色梯度** `threatColor(score)` (viz:44-68)，5 段线性插值：
```
0.00 → rgb( 56,189,248)  天蓝 sky
0.35 → rgb( 52,211,153)  翠绿 emerald
0.55 → rgb(251,191, 36)  琥珀 amber
0.78 → rgb(251,113,133)  玫红 rose
1.00 → rgb(244, 63, 94)  红   red
```

**竞品球体**（`_drawCompetitors`，viz:880-962）：

| 视觉属性 | 公式 / 值 |
|---|---|
| 主球半径 | `0.055 + threat * 0.1` → [0.055, 0.155] |
| 主球几何 | `SphereGeometry(radius, 28, 28)` |
| 主球材质 | `MeshStandardMaterial{ color, emissive: color×0.35, emissiveIntensity: 0.45 + threat*0.35, metalness 0.25, roughness 0.35 }` |
| 外辉光壳 | `SphereGeometry(radius*1.55, 20, 20)`，`MeshBasicMaterial` opacity `0.12 + threat*0.12`，`depthWrite:false` |
| 高威胁旋转环 | **threat ≥ 0.75** 时加 `TorusGeometry(radius*1.45, 0.01, 8, 32)`，色 `0xff6b8a` opacity 0.65，**持续旋转** speed 0.8 |
| 原点连线 | **threat ≥ 0.65 且 layout==='relative'** 时画 `(0,0,0)→球心` 线段，色 `0xff6b8a` opacity 0.18（统一为一个 LineSegments） |
| HTML 标签 | `.viz-label-comp`，threat ≥ 0.65 追加 `.hot`；内容 = 名称 + 百分比 |

**我方产品菱形**（`_addSelfMarker`，viz:803-878）：

| 属性 | primary（当前基准） | 其他我方产品 |
|---|---|---|
| 几何 | `OctahedronGeometry(0.13, 0)` | `OctahedronGeometry(0.085, 0)` |
| 颜色 | `0x6b9bff` 蓝 | `0x2dd4bf` 青 |
| emissive | `0x3b6fff`，intensity 0.7 | `0x0f766e`，intensity 0.45 |
| 材质 | `metalness 0.55, roughness 0.22` | 同 |
| 光晕球 | `SphereGeometry(size*2.2)` opacity 0.12，脉动 amp 0.08 phase 1 | opacity 0.08，phase 0.7 |
| 旋转环 | `TorusGeometry(size*1.55, 0.012, 12, 48)` opacity 0.7，speed 0.4 | 无 |
| 光柱 | 3D 模式下 `CylinderGeometry(0.008, 0.028, 1.1, 10)` opacity 0.2，y=0.55 | 无 |
| 浮动 | amp 0.03 phase 1.1 | amp 0.02 |
| 徽章 | relative:「基准」/ absolute:「现状」 | 「我方」（teal 徽章） |
| 标签 class | `.viz-label-self` | `.viz-label-self.secondary` |

**模拟目标点**（`_addTargetMarker`，viz:677-747），主色 `0xfbbf24` 金：
- 光晕：`SphereGeometry(0.32, 24, 24)` opacity 0.14，脉动 amp 0.1 phase 1.3
- 旋转环：`TorusGeometry(0.2, 0.014, 12, 48)` opacity 0.85，speed 0.55（3D 下 `rotation.x = π/2`）
- 核心：`OctahedronGeometry(0.12, 0)`，emissive `0xb45309` intensity 0.75，metalness 0.5 roughness 0.2
- 叠加 spike：同几何、色 `0xfde68a`、emissive `0xfbbf24` intensity 0.4、`rotation.y = π/4`、`scale 0.72`、opacity 0.85 → **双八面体交叉造型**
- 浮动：amp 0.04 phase 1.5
- 标签 `.viz-label-target`：金色「目标」徽章 + 名称 + 百分比，title「AI 模拟的目标产品能力画像」

**击败路径连线**（`_drawRoadmapPaths`，viz:749-801），仅 `pathLinks && layout==='absolute'`：
- 现状点 → 目标点：`QuadraticBezierCurve3(from, mid, to)`，`mid = lerp(from,to,0.5)` 且 `mid.y += 0.25` 抬高，采样 24 点，色 `0xfbbf24` opacity 0.55
- 目标点前 0.12 处放箭头锥 `ConeGeometry(0.05, 0.14, 10)`，emissive `0xb45309` intensity 0.5，朝向 dir
- 目标点 → **威胁分 Top 3 竞品**虚线段，色 `0xfb7185` opacity 0.22

### 4.5 交互规格

**相机控制 `SimpleOrbit`**（viz:78-165，自研，未用 OrbitControls）：

| 交互 | 实现 |
|---|---|
| 拖拽旋转 | `pointerdown/move/up`；`theta -= dx*0.0045`，`phi -= dy*0.0045`，phi 钳制 `[0.25, π-0.25]` |
| 2D/1D 拖拽 | `rotate=false` 时改为平移 target：`target.x -= dx*0.0035`，`target.y += dy*0.0035` |
| 滚轮缩放 | `radius *= (deltaY>0 ? 1.07 : 0.93)`，钳制 `[1.6, 10]`，`{passive:false}` + `preventDefault` |
| 自动旋转 | `autoSpeed = 0.0012` rad/frame，**首次 pointerdown 后永久关闭**（viz:97） |
| 拖拽/点击区分 | `_moved` 标志：`\|dx\|+\|dy\| > 2` 判为拖拽；`wasDrag()` 阻止拖拽后误触发选中（viz:965） |
| 光标 | 默认 `grab`，按下 `grabbing` |
| 事件绑定 | pointerdown/wheel 挂 canvas；pointerup/pointermove 挂 **window**（保证拖出画布仍跟手） |

**模式切换** `setMode(mode)` (viz:386-406) 重置相机球坐标 `(radius, phi, theta)`：
```
3d: (5.2, 1.05, 0.75), target(0, 0.15, 0), rotate=true,  autoRotate=true
2d: (4.2, π/2,  0),    target(0, 0, 0),    rotate=false
1d: (3.8, π/2,  0),    target(0, 0, 0),    rotate=false
```
随后 `renderData()` 全量重建场景。

**点击拾取** `_onClick` (viz:964-976)：NDC 换算 → `Raycaster.intersectObjects(this._points, false)`（`raycaster.params.Points.threshold = 0.08`，viz:371）→ 按首个命中的 `userData` 分派：
```
u.competitor  → onSelect(c)        → app.js: openCompetitor(c.id)
u.ownProduct  → onSelectProduct(p) → app.js: setActiveProduct + toast「已切换基准：<name>」
                                      竞品库还会同步 #viz-baseline select 值
u.target      → onSelectTarget(t)  → app.js: toast(meta.winTheme || name)
```
**`_points` 只收录**主球（viz:921）、我方菱形（viz:862）、目标核心（viz:732）。辉光壳、环、光柱、箭头**不参与拾取**。

**HTML 标签跟随**（渲染循环末尾，viz:1003-1017）：
每帧对每个标签取 `mesh.getWorldPosition()` → `project(camera)` 得 NDC → 换算屏幕坐标 → `transform: translate(-50%, -130%) translate(Xpx, Ypx)`。视锥外（`v.z > 1` 或 `x < -50 || y < -30 || x > w+50 || y > h+30`）→ `display:none`。
**标签自身可点**（viz:741, 872, 941），与 3D 拾取是两条并行路径。**无碰撞避让、无遮挡排序、无 z-index 深度排序** —— 密集数据时标签会重叠。macOS 重写建议补一个简单的贪心避让或按深度淡出。

**动画驱动** `_loop` (viz:978-1018)：`requestAnimationFrame`，`_pulse` 数组四种效果：
```
float : position.y = sin(t * phase * 1.4) * amp
rot   : rotation.z = t * speed          （3D 模式强制 rotation.x = π/2）
base  : scale = 1 + sin(t * 1.6 * phase) * amp
fill light: intensity = 0.4 + sin(t * 1.2) * 0.08
```

**响应式**：`ResizeObserver` 监听容器，更新 `camera.aspect` + `updateProjectionMatrix()` + `renderer.setSize()`（viz:375-383）。

**资源生命周期**：
- `renderData()` 每次遍历 `root.children` 逐个 `geometry.dispose()` + `material.dispose()`（viz:442-451），清空 `labelLayer.innerHTML` 与 `_labels`/`_points`/`_pulse`
- `dispose()` 取消 rAF、断开 ResizeObserver、销毁 controls 与 renderer、清空容器（viz:1020-1027）
- app.js 侧 `disposeThreatViz()` (app.js:26-39) 同时销毁 `state.threatViz` 与 `state.roadmapViz`，在每次 `navigate()`（app.js:1072）和视图切换 `paintCompView()`（app.js:1976）前调用

**降级路径**（viz:266-308）：
1. 先创建离屏 canvas 试探 `webgl2 → webgl → experimental-webgl`，全失败 → `_showEmpty('3D 空间图不可用', '当前环境无法创建 WebGL 上下文。macOS 请确认未禁用 GPU；Windows 安全模式可能关闭了硬件加速。')` 并置 `_disposed=true`
2. `try{}` 包裹整个探测，抛异常 → `_showEmpty('3D 空间图不可用', 'WebGL 初始化失败。')`
3. `new WebGLRenderer()` 抛异常 → `_showEmpty('3D 渲染器创建失败', err.message)`

### 4.6 卡片视图与表格视图的排序 / 筛选逻辑

**重要结论：三个非空间视图共享同一份已筛选列表，本身不做排序。**

- **数据源顺序**：完全由 `api.listCompetitors()` 返回顺序决定，前端不排序。唯一的前端排序发生在两处 3D 逻辑：`_drawRoadmapPaths` 取 Top3（viz:785-787）、`buildRoadmapVizModel` 取 Top16（app.js:136-143），均按 `threat_score` 降序。
- **筛选双通道**（`bindCompetitors`，app.js:1951-2005）：
  - **服务端**（`applyCompFilter(true)`）：搜索框（250ms 防抖，app.js:2038-2041）、状态、威胁阈值 → `api.listCompetitors({q, status, minThreat})`，结果存 `state.compAll`
  - **客户端**：`threat_method` 精确匹配（app.js:1996-1998）
  - `filterList()` (app.js:1951-1966) 是纯客户端全条件版本，**视图切换时走这条**（`applyCompFilter(false)`），不重新请求
  - 搜索匹配字段：`name + company + description` 拼接后小写子串匹配（app.js:1961）
- **卡片视图** `compCard()` (app.js:1718-1759)：
  ```
  头像 + 名称(title=全称) + 公司|品类 + 威胁药丸(整数%)
  → 威胁进度条 .threat-bar
  → 4 格 meta：价格(priceCardHtml，主价 + price_range 截断 56 字)
              / 状态(status-dot + 中文态)
              / 方法(methodLabel)
              / 价·规·渠（三维百分比 `P/F/C` 紧凑显示）
  → 渠道 chips（最多 3 个，名称 clampText(18)）；无则「无渠道」
  → 操作：详情 / 确认[仅 pending] / Agent
  ```
- **空间图下方**额外渲染 `list.slice(0, 6)` 张卡片作为缩略（app.js:1542-1544）
- **高维表** `dimRow()` (app.js:1761-1783)：14 列；综合威胁 ≥0.65 时数字染 `var(--danger)`；渠道只显示前 2 个用「、」连接；表尾提示「高维（≥4）用表呈现各维度分值；1–3 维请用「空间图」。」
- **威胁分级阈值**（`threatClass` / `threatLabel`，app.js:895-906）：`≥0.65 高威胁` / `≥0.4 中威胁` / `<0.4 低威胁`
- **判定方法标签** `methodLabel()` (app.js:1680-1688)：`rag_bm25→RAG+BM25` / `rules→规则` / `rules_fallback→规则回退`

---

## 5. 双语 i18n 机制

> **这是整个项目里最需要在重写时彻底推翻的部分。**

### 5.1 三层机制并存

**① 静态 DOM 属性驱动**（`applyShellI18n`，app.js:835-861）
HTML 元素标注 `data-i18n-zh` / `data-i18n-en` / `data-i18n-title-zh` / `data-i18n-title-en`，切换时遍历替换 `textContent` / `title`。导航项特殊处理：先取出 `.nav-icon` 子元素，清空后重新 append icon + 文本节点（app.js:840-847）。另外硬编码更新 `.brand-text strong/span`、`document.title`、`.boot-title`、`.boot-sub`。

**② 中文→英文字典查表**（`EN` 对象，app.js:287-766，约 480 条）
键是**中文原文**，值是英文译文。`t(zh)` (app.js:772-783)：
```js
if (state.lang !== 'en') return s;   // 中文模式原样返回
if (EN[s] != null) return EN[s];     // 整串命中
let out = s;                          // 否则按长度降序做子串替换
for (const k of EN_PARTIAL_KEYS) if (out.includes(k)) out = out.split(k).join(EN[k]);
return out;
```
`EN_KEYS` 按长度降序排列（app.js:767），`EN_PARTIAL_KEYS` 过滤掉单字符和 `是否无高低强弱` 七个字（app.js:769），以减少误伤。
`L(zh, en)` (app.js:786-788) 是显式双语辅助：英文模式优先用传入的 en，缺省回退 `t(zh)`。

**③ HTML 字符串批量替换**（`trHtml`，app.js:790-797）
对整段已渲染好的 HTML 字符串做同样的最长优先子串替换。在 `renderPage()` 中对 dashboard / competitors / product / roadmap / loop / settings 六页统一应用（app.js:1089-1114）；**`scan` 页例外，未包 `trHtml`**（app.js:1097-1098）。另外 `showManualAdd`、`openScanHistory`、`openCompetitor`、`renderOnboardingStep` 也各自调用 `trHtml`。

### 5.2 已知缺陷（必须记录）

| 问题 | 位置 | 影响 |
|---|---|---|
| `trHtml` 对整段 HTML 做 `split/join` | app.js:790-797 | **连属性值和用户数据一起改**；竞品名/产品名含「价格」「渠道」「品类」等词会被误译 |
| `t()` 被同名局部变量遮蔽 | app.js:2447 `const t = new Date()...` vs 2453 `t(message)` | `appendScanLog` 里的 `t(message)` 实际调用的是 Date 字符串 → **运行时行为错误，日志消息不翻译** |
| 时间格式硬编码 `toLocaleString('zh-CN')` | app.js:915（fmtTime）、2447 | 英文模式下时间仍是中文格式 |
| 单字符黑名单不完备 | app.js:769 | 仅排除 7 个字，「条」「个」等仍会替换 |

`money()` (app.js:880-893) 是唯一正确跟随语言的格式化函数：`Intl.NumberFormat(lang==='en' ? 'en-US' : 'zh-CN', {style:'currency', currency: unit})`，支持 CNY/USD/EUR，失败回退 `¥N`。

### 5.3 持久化与切换

```
localStorage['cs_lang']                  ← setLang() 写入          app.js:801
api.saveSettings({ui:{lang}})            ← 同时写后端（persist 时）app.js:808
index.html <head> 内联脚本提前读 localStorage 设 <html lang>       index.html:17-20
boot() 时后端 settings.ui.lang 优先级高于 localStorage             app.js:4256-4261
```

`setLang(lang, {persist=true, rerender=true})` (app.js:799-824) 副作用链：
写 localStorage → 设 `documentElement.lang`（`en` / `zh-CN`）→ `applyShellI18n()` → 更新所有 `.lang-btn.active` → [persist] 写后端 → [rerender] 更新页标题/副标题 + `renderPage()` + `refreshLoopPill()` + 若引导可见则 `renderOnboardingStep()`。

**切换入口两处**：侧栏 `.lang-switch`（index.html:66-69，绑定 app.js:4266-4268）与 设置页语言卡（app.js:3771-3774，绑定 app.js:3818-3820）。

### 5.4 Demo 模式（GitHub Pages）耦合

`isDemo()` (app.js:827-833)：`state.bootstrap.demo || body.classList.contains('demo-web') || window.DEMO`。影响三处 UI：
- `setReadiness` 过滤掉 `id==='llm'` 的清单项，并把 `next` 改指向下一个未完成项（app.js:975-984）
- `navigate('settings')` 副标题改为「通知、备份与导出（Demo 无需配置大模型）」（app.js:1078）
- `pageSettings` 用「浏览器 Demo」说明卡替换整个 LLM 配置卡（app.js:3704-3715）
- `renderOnboardingStep` 跳过 step1（app.js:3980-3983）

macOS 原生版**不需要 Demo 模式**，这套分支可全部删除。

---

## 6. 视觉体系

### 6.1 主题 Token（app.css:1-26）

```css
:root {
  /* 背景层次（4 级） */
  --bg:          #0b0d13;   /* 应用底 */
  --bg-elevated: #12151f;   /* 抬升面 */
  --bg-card:     #161a27;   /* 卡片 */
  --bg-hover:    #1e2436;   /* 悬浮 */

  /* 描边（2 级，白色低透明度） */
  --border:        rgba(255,255,255,0.07);
  --border-strong: rgba(255,255,255,0.12);

  /* 文字（3 级） */
  --text:           #eef1f8;
  --text-secondary: #9aa3b8;
  --text-muted:     #6b7389;

  /* 语义色 + 对应 soft 底（统一 14% alpha） */
  --primary: #5b8cff;  --primary-hover: #7aa2ff;  --primary-soft: rgba(91,140,255,0.14);
  --success: #3dd68c;                             --success-soft: rgba(61,214,140,0.14);
  --warning: #f5b942;                             --warning-soft: rgba(245,185,66,0.14);
  --danger:  #ff6b7a;                             --danger-soft:  rgba(255,107,122,0.14);
  --accent:  #a78bfa;

  /* 形状 */
  --radius:    14px;   /* 卡片 / 模态 / 抽屉 */
  --radius-sm: 10px;   /* 按钮 / 输入 */
  /* .btn.sm 另用硬编码 8px (app.css:388) — 未纳入 token */

  --shadow: 0 16px 48px rgba(0,0,0,0.45);
  --sidebar-w: 248px;
  --font: "Segoe UI","PingFang SC","Microsoft YaHei",system-ui,sans-serif;
  --mono: "Cascadia Code","SF Mono",Consolas,monospace;
}
```

**chip 语义色扩展**（app.css:604-616, 1338-1339）：`.chip.blue`(primary-soft) / `.chip.purple`(rgba(167,139,250,.15)) / `.chip.green`(success-soft) / `.chip.orange`(warning-soft) / `.chip.red`(danger-soft)。

**间距体系：无 token，全靠硬编码**。实际使用的隐式刻度是 `4 / 6 / 8 / 10 / 12 / 14 / 16 / 18 / 20 / 24`px。仅两个近似 token：`.grid { gap: 14px }`（app.css:406）、`.section-gap { margin-top: 16px }`（app.css:2361）。**重写时应显式定义 spacing scale。**

**字号：无排版比例系统**。body 14px / line-height 1.5（app.css:35-36）；`.btn.sm` 12px；其余大量内联 `font-size: 11|12|13|18|20px`。

### 6.2 布局体系

```
html, body { height:100%; overflow:hidden }                  app.css:31-45
#app { display:flex; height:100vh }                          app.css:76
  + 两层 radial-gradient 环境光
    (1200px 600px at 8% -12%, rgba(91,140,255,.10))
    (900px  500px at 100% 0%, rgba(167,139,250,.07))
.sidebar  固定宽 var(--sidebar-w) = 248px                     app.css:121
.main     flex:1，纵向 flex                                    app.css:291
  .topbar   横向 flex-between                                  app.css:299
  .content  flex:1，overflow:auto  ← 唯一滚动容器               app.css:345
```

**栅格**（app.css:406-415）：
```css
.grid       { display:grid; gap:14px }
.grid.stats { grid-template-columns: repeat(4, 1fr) }
.grid.two   { grid-template-columns: 1.15fr 1fr }   /* 非等分，主次分明 */
.grid.three { grid-template-columns: repeat(3, 1fr) }
.grid.form  { grid-template-columns: 1fr 1fr; gap:16px }

@media (max-width: 1100px) {
  .grid.stats, .grid.three { grid-template-columns: repeat(2, 1fr) }
  .grid.two                { grid-template-columns: 1fr }
}
```

**全部响应式断点**（仅 5 处 `@media`，全部 `max-width`）：
| 断点 | 影响 | 位置 |
|---|---|---|
| 1100px | `.grid.stats/.three` → 2 列，`.grid.two` → 1 列 | app.css:412 |
| 1100px | `.rm-timeline` → 1 列 | app.css:1258 |
| 1100px | （另一处 UI 塌陷） | app.css:2172 |
| 980px | `.scan-layout` → 1 列 | app.css:1664 |
| 960px | `.rm-hero` → 1 列 | app.css:1194 |

**特殊栅格**：
- `.comp-grid` = `repeat(auto-fill, minmax(min(100%, 300px), 1fr))`（app.css:1037）
- `.scan-layout` = `minmax(260px, 380px) minmax(0, 1fr)`（app.css:1660）
- `.rm-hero` = `1.5fr 0.9fr`（app.css:1185）
- `.scan-log-row` = `64px 52px minmax(0, 1fr)`（时间/徽章/消息，app.css:1711）
- `.kv` = `100px 1fr` / `150px 1fr auto`（app.css:2372, 1466）
- `.scan-pipeline-track` = `repeat(6, 1fr)`（app.css:1909）

### 6.3 macOS 平台适配（已有实现）

```css
html.is-darwin {
  --titlebar-h: 52px;
  --traffic-safe-left: 78px;         /* 红绿灯安全区宽度 */
}
html.is-darwin .titlebar-drag {      /* 从红绿灯右侧起整条可拖 */
  position: fixed; top:0; left: var(--traffic-safe-left); right:0;
  height: var(--titlebar-h); z-index:40;
  -webkit-app-region: drag; background: transparent;
}
html.is-darwin .sidebar::before {    /* 侧栏顶部空白也可拖 */
  content:''; position:absolute; top:0; left:0; right:0; height: var(--titlebar-h);
  -webkit-app-region: drag;
  clip-path: inset(0 0 0 var(--traffic-safe-left));  /* 不抢红绿灯命中区 */
  pointer-events: none;
}
```
（app.css:87-119；平台探测在 index.html:11-16，UA 正则 `/Mac|Macintosh/` + `/Electron/i`）

**SwiftUI 原生窗口天然解决这一整块（`.windowStyle(.hiddenTitleBar)` + `NavigationSplitView`），可全部删除。**

### 6.4 暗色 / 亮色支持

**结论：纯暗色单主题。无亮色，无 `prefers-color-scheme` 媒体查询，无主题切换机制。**
全文件 2415 行 CSS 中 `@media` 仅出现 5 次，全部是 `max-width` 断点。3D 场景背景 `0x080a12`、雾 `0x0a0c16`、网格 `0x1e2638` 等（threat-viz.js:19-31）同样硬编码深色。

macOS 重写若要支持系统外观跟随（`ColorScheme` / `NSAppearance`），**需要新建整套亮色语义色 + SceneKit 场景的亮色配置**（背景、雾、网格、地板、灯光强度都要重新调），工作量不可低估。建议一期沿用 dark-only + `.preferredColorScheme(.dark)`，二期再补。

### 6.5 其它值得移植的视觉细节

| 组件 | 特征 | 位置 |
|---|---|---|
| Boot 骨架屏 | `.boot-bar > i` 40% 宽渐变条 `translateX(-100% → 350%)` 1.1s 无限循环 | app.css:63-73 |
| 页面骨架 | `skeletonHtml()` 4 张 stat 骨架卡 + 2 张 line 骨架卡 | app.js:1049-1058 |
| 按钮加载态 | `.btn.is-loading` + `.btn-label::after` 伪元素 | app.css:1811-1816 |
| Toast | 右下角栈，3.2s 后 opacity 渐隐 0.3s 再移除；左边框 3px 语义色 | app.js:925-936, app.css:2331-2352 |
| 通知 badge | `>9` 显示 `9+` | app.js:950 |
| 空状态 | `emptyState(icon, title, desc, actionLabel, actionId)` 统一组件 | app.js:1060-1068 |
| 长文截断 | `clampText(s, max)` 折叠空白 + 省略号，完整值放 `title` | app.js:1697-1702 |
| 扫描灯 | 每盏 3 层：`.scan-lamp-core` / `.scan-lamp-ring` / `.scan-lamp-glow`，配 `data-color` 6 色 | app.js:2342-2346 |

---

## 7. 行为契约（来自测试脚本）

### 7.1 `scripts/smoke-test.js` — 结构与契约静态校验

**① IPC 契约完整性**（smoke:56-78）—— 最强约束，重写时等价于「API 层与 UI 层不得漂移」：
- `preload.js` 中每个 `invoke('ch')` 的 channel，`main.js` 必须有对应 `ipcMain.handle('ch')`
- `app.js` 中每个 `api.xxx(` 调用，`preload.js` 必须导出 `xxx` 键
- 正则用负向后顾 `(?<![a-zA-Z0-9_/])api\.` 排除 URL 里的 `api.openai.com`，并排除 `api.on`

**② 页面与导航一一对应**（smoke:80-96）：7 个 page key（dashboard/competitors/scan/product/roadmap/loop/settings）必须同时存在于 `app.js` 的 `case 'xxx'` 和 `index.html` 的 `data-page="xxx"`。**新增/重命名页面必须两处同步。**

**③ 可视化符号必须存在**（smoke:98-111）：
- `threat-viz.js` 必含：`_drawTargets` / `_drawRoadmapPaths` / `setRoadmapScene` / `_coordsFromDims` / `layout`
- `app.js` 必含：`mountRoadmapViz` / `buildRoadmapVizModel` / `roadmapVizShell`

**④ 样式与加载方式**（smoke:322-329）：
- CSS 必须有 `.chip.red` 与 `viz-label-target`
- `index.html` 必须加载 `threat-viz.js` 且以 `type="module"` 形式

**⑤ 依赖与文件**（smoke:31-52）：main.js / preload.js / index.html / app.js / threat-viz.js / vendor three / electron 二进制 / three / node-cron / electron-store / uuid / .gitignore（且必须排除 `.data`）/ param-compare 服务

**⑥ 领域逻辑**（smoke:170-300）：
- 多产品：`Products.list().length === 2`，`setActive` 生效
- **多产品威胁：`scoreAgainstProducts` 返回 `threat_vs.length === 2`（每个我方产品一条）+ 非空 `primary_product_name`，且两者必须可持久化到竞品行**
- Roadmap：`phases.length === 3`、`meta.focusProductName` 非空、可存取、`getLatestRoadmap` 返回最新
- Readiness：种子数据下 `canScan === true`
- 导出：CSV 内容含竞品名
- LoopEngine：默认 `isScheduled === false`
- 校验：空产品名 / `ftp://` 协议 → 抛 `Codes.VALIDATION`
- 快照：`snapshot.roadmaps` 必须是数组（旧文件兼容）

### 7.2 `scripts/system-test.js` — 服务层深度契约

- **竞品 upsert 按名称大小写不敏感合并**（sys:138）；字段合并而非整体覆盖（sys:139）
- `listCompetitors` 支持 `status` / `minThreat` / `q` / `limit` 四种筛选（sys:149-152）
- `getCompetitor('nope') === null`，`findByName('nope') === null`，`getLatestRoadmap() === null`（sys:132-134）
- `restore(null)` 必须抛错（sys:158-162）
- **产品生命周期**：首个产品自动 active（sys:172）；删除 active 后 active 回落到剩余产品（sys:184）；全删后 `getActive() === null`（sys:186）；legacy 单产品结构自动迁移到 items 数组（sys:195）
- **BM25**：空串 tokenize 长度 0；中英混合「ANC降噪耳机」分词 >2 token；空索引搜索返回空；相关文档排第一（sys:199-209）
- **排名**：`rankAll` 结果降序（sys:354）；每条含 `threat_vs` × 产品数（sys:355）；威胁分写回库（sys:365）
- **扫描**：`found >= 1`、入库、`listScanHistory` 出现 `status === 'done'` 记录（sys:371-373）
- **验证**：`verifyCompetitor` 返回带 id 的行（sys:378）
- **Roadmap**：`phases.length === 3 && gaps.length >= 1`；`getRoadmap` / `deleteRoadmap` 正确（sys:388-392）
- **Readiness**：`canScan && percent >= 60`（sys:396）
- **Loop 并发保护：运行中再次 `runOnce` 必须抛错且 message 匹配 `/进行中/`**（sys:417-421）
- **cron 校验**：非法 cron 不创建 task；合法则创建；`stop()` 清除 task（sys:428-433）
- **导出**：CSV 行数 ≥2；JSON `count === list.length`；backup 含 `data.competitors`（sys:439-446）
- **LLM 缺配置** → `Codes.PRECONDITION`（sys:455）
- **反向契约：LoopEngine 源码不得包含 `return { ok: true`**（sys:480）—— Loop 层不再返回 IPC 包装
- **UI 层符号断言**（sys:461-465）：`app.js` 必须含 `buildRoadmapVizModel` / `mountRoadmapViz` / `setRoadmapScene`(或 `layout:'absolute'`) / `threat_vs` / `primary_product_name`
- **路线图 gaps 必须能提升 target 的 features 维度**（sys:477）—— 即 `buildRoadmapVizModel` 里那段中文正则映射逻辑**是被测试覆盖的**

### 7.3 `scripts/e2e-runtime.js` — 真实 Electron + CDP 端到端

- `window.api` 在 boot 后可用（e2e:187）
- `bootstrap()` 返回含 `readiness`（e2e:204-207）
- 多产品：保存 ≥2 个、`setActiveProduct` 成功（e2e:230-251）
- **`upsertCompetitor` 后 `threat_score` 是 number** —— 入库即自动评分（e2e:278）
- **七页导航逐个点击 `[data-page="xxx"]`，每页必须 `hasContent`**（e2e:337-348）
- 竞品库：`window.ThreatViz` 已加载（e2e:372）；`space` / `cards` / `table` 三个 `[data-view]` 按钮存在且可点（e2e:373）
- **切回 space 后必须存在实际尺寸 > 0 的 WebGL canvas**（e2e:390）
- 击败路径页：`#btn-gen-roadmap` + `#rm-focus` 存在，产品选项 ≥1（e2e:405-406）；生成后 `#rm-viz-canvas` 存在（e2e:473）
- 设置页含 MiniMax / Kimi 预设（e2e:496）
- **LLM 失败必须被捕获且不崩溃进程**（e2e:414, 430, 436, 450, 477）—— 反复断言的核心韧性契约
- 全程结束后 Electron 进程仍存活（e2e:499）
- Electron 存活 ≥8s 未秒退（sys:500）

### 7.4 五条产品级不变量（重写必须保留）

1. **入库即自动评分** —— `upsertCompetitor` 后 `threat_score` 必为数字
2. **多产品威胁：逐产品一条 `threat_vs`，`threat_score` 取最高，并记录 `primary_product_id/name`**
3. **Loop 并发保护** —— 运行中再次触发必须报错而非并行
4. **LLM 失败不崩溃** —— 所有 LLM 路径的异常都必须被捕获并以 UI 反馈呈现
5. **参数对比不写回威胁判定分** —— UI 里反复强调（app.js:1463, 1599, 1651, 2585, 2638），是产品语义的硬边界

---

## 8. 重写注意点：藏在 UI 层的业务逻辑

以下逻辑目前写在 `app.js`（前端），**都不属于视图层，SwiftUI 重写时应下沉到 Model / Service 层**。

### 8.1 `buildRoadmapVizModel()` — 最严重的一处（app.js:42-151）

整个「产品能力量化模型」写在前端，含大量魔法数字：
```js
// 从产品字段反推 8 维能力分（纯业务规则）
price:        p.price != null ? 0.55 : 0.32
features:     min(1, 0.28 + specsCount * 0.09)
channels:     min(1, 0.22 + channelCount * 0.13)
positioning:  p.description ? 0.48 : 0.28
category:     p.category ? 0.52 : 0.28
price_edge:   0.38  (常量)
channel_edge: min(1, 0.2 + channelCount * 0.14)
completeness: (有price + 有desc + 有specs + 有channels) / 4
```
更糟的是**用中文正则匹配 roadmap 的 gap 领域**（app.js:78-89）：
```js
/功能|规格/      → features
/价格/           → price
/渠道/           → channels
/品牌|体验|定位/ → positioning
/品类/           → category
boost = /P0|高/i ? 0.32 : /P1|中/i ? 0.2 : 0.12
```
以及后续对 `mustHave`（features +0.14/+0.07，completeness +0.08）、`differentiators`（positioning +0.1）、`priceStrategy.band`（price +0.16，price_edge +0.12）、`channelStrategy.priorityChannels`（channels +0.1×n，channel_edge +0.08×n）的加权（app.js:90-108）。

**问题**：
1. 属于业务模型，不该在 UI 层
2. **依赖中文文案正则** —— LLM 换英文输出即完全失效；i18n 切英文后 gap.area 若被 `trHtml` 改写也会失灵
3. 已被 `system-test.js:477` 测试覆盖（「路线图 gaps 提升目标 features」），迁移时必须保证等价

**→ 应移至后端 `roadmap-agent` 或新建 `CapabilityModel` 服务；gap 领域应由后端输出结构化 enum，而非中文自由文本。**

### 8.2 阶段状态机 `mapScanStageToStep()`（app.js:2325-2335）

后端推 8+ 种 stage 字符串（`start` / `discover` / `discover-done` / `enrich` / `enrich-warn` / `rag` / `scored` / `verify` / `agent-verify` / `done` / `error` / `product-match`），前端硬编码映射成 6 个 UI 步骤。
**→ 协议应由后端定义并直接下发 step id + 显示文案，前端不该知道 `enrich-warn`、`discover-done`、`agent-verify` 这些内部阶段名。**

### 8.3 日志级别推断（app.js:4186-4193）

前端从 stage 字符串猜 log level：
```js
error → err；done → ok；String(stage).includes('warn') → warn
scored|discover-done → item；enrich|rag|verify → work；其他 → info
```
**→ level 应随事件一起下发。**

### 8.4 筛选语义三处不统一（app.js:1907-1919, 1951-2005）

- 搜索/状态/威胁 → 服务端 `listCompetitors`
- `threat_method` → 客户端 `Array.filter`
- 参数对比表 → DOM `display:none`

且 `'diff'` 状态在前端被展开为 `['diff','ours_higher','theirs_higher']`（app.js:1915-1916）—— **这个状态分组规则是业务定义，应放数据层**。

### 8.5 表单解析与校验

| 问题 | 位置 |
|---|---|
| 规格 JSON 前端 `JSON.parse` **无独立 try/catch**，解析失败被外层 catch 变成语焉不详的 toast | app.js:2107-2109, 3004-3006 |
| 渠道/关键词的「逗号分隔字符串」原样传后端，拆分规则在后端（system-test 断言支持中英文逗号）—— 前后端契约模糊 | app.js:2117, 3012-3013 |
| `fieldsToForm()` 里 `spec.` 前缀剥离 + **中文正则 `/^规格\s*·\s*/` 剥离** | app.js:2927-2938 |
| `showManualAdd` 无任何前端校验，名称必填只靠后端 | app.js:2105-2128 |

### 8.6 阈值与常量散落前端

| 常量 | 位置 |
|---|---|
| 威胁分级 0.65 / 0.4 | `threatClass`/`threatLabel` app.js:895-906 |
| 3D 高威胁连线 ≥0.65、旋转环 ≥0.75 | threat-viz.js:888, 923 |
| 规格字段「高置信」≥0.7 | app.js:3128 |
| 置信度色标 ≥70% 绿 / ≥40% 橙 / 其余红 | `confLabel` app.js:2820-2825 |
| 心跳静默阈值 12s、心跳日志间隔 15s | app.js:2406, 2410 |
| 通知列表上限 50、扫描日志行上限 200 | app.js:940, 2456 |
| 搜索防抖 250ms | app.js:2040 |
| 进度条自动隐藏 2500ms / 2200ms / 2000ms | app.js:1324, 4173, 2302 |
| Toast 存活 3200ms + 渐隐 300ms | app.js:931-934 |
| 卡片渠道截断 18 字、price_range 截断 56 字、活动文案截断 72 字 | app.js:1723, 1707, 2480 |

### 8.7 **重复定义且已不一致的两处**（高优先级）

**① LLM Provider 预设表 —— 两份**
- 设置页 `presets`（app.js:3821-3850）：9 个（含 custom），每项带 `provider` 字段
- 引导页 `obPresets`（app.js:4025-4034）：8 个，**没有 `provider` 字段**

**② provider 从 baseUrl 反推 —— 两份，逻辑不同**
- 设置页 `saveLlm`（app.js:3866-3873）：只识别 `minimax` / `moonshot|kimi` / 其余 `custom`
- 引导页 `onboardingNext`（app.js:4068-4078）：识别 `minimax` / `moonshot|kimi` / `deepseek` / `dashscope|qwen` / `11434|ollama` / 其余 `openai`

**→ 必须收敛为单一数据源（`LLMProvider` enum + 预设表），放到 Model 层。**

### 8.8 其它需要修正的前端缺陷

| 问题 | 位置 | 影响 |
|---|---|---|
| `api.on` 在 `bindRoadmap`/`bindProduct` 注册但从不退订 | app.js:3031, 3507 | 监听器泄漏，回调重复执行 |
| `appendScanLog` 中 `const t = new Date()` 遮蔽翻译函数 `t()` | app.js:2447 vs 2453 | **运行时 bug**，日志消息不翻译 |
| `wireCompActions` 用全局 `$$('[data-open]')` 重新绑定 | app.js:2053-2086 | 模态内同名属性节点可能被重复绑定 |
| `window.confirm` 做删除/恢复确认 | app.js:2268, 2989, 3953 | 阻塞式原生弹窗；macOS 应用 `.alert()` / `.confirmationDialog()` |
| `state.compareMatrix` 缓存永不失效 | app.js:1443-1449 | 竞品增删后对比表仍显示旧数据 |
| 扫描日志只存 DOM 不存 state | app.js:2440-2458 | 切页即丢失长任务上下文 |
| `threatRunning` 一个锁管三种互斥操作 | app.js:1308, 1881, 1925, 2285 | 语义过载，应按任务类型拆分 |
| `renderPage()` 每次整页 `innerHTML` 替换 | app.js:1083-1132 | 滚动位置、输入焦点、未保存表单内容全部丢失 |
| Loop 启动是「saveSettings + startLoop」两步非原子 IPC | app.js:3637-3654 | 中途失败可能出现「已 enabled 但未调度」的不一致态 |
| 3D 标签无碰撞避让 | threat-viz.js:1003-1017 | 密集数据时标签重叠不可读 |

### 8.9 SwiftUI 重写的结构性建议

**① 信息架构直接映射**
- 7 页 → `NavigationSplitView`（sidebar + detail）
- 模态 → `.sheet` / `.inspector`（竞品详情更适合 inspector 或 detail 三栏）
- 通知抽屉 → `.inspector` 或 popover
- 引导 → 独立 `.fullScreenCover` 或独立 window
- Toast → 自定义 overlay 或 `.alert` 替代
- 就绪度清单 → 侧栏底部持久化组件（复用现有「完成后自动隐藏」逻辑）

**② 状态拆分**
把单一 `state` 拆成若干 `@Observable`：
```
AppState        page, lang, bootstrap, readiness
ScanState       running, stage, message, percent, startedAt, logs[], heartbeat
ThreatTaskState 按任务类型分离（rescoreAll / rescoreOne / compareMatrix）
CompetitorStore all[], filtered[], filters, view
ProductStore    products[], activeId, editingId, specParse
RoadmapStore    latest, history[], generating
LoopState       status, settings, liveLogs[]
NotificationStore items[] (cap 50)
```
IPC 事件流用 `AsyncStream` 或 Combine Publisher，**绑定视图生命周期自动退订**（修复 8.8 的泄漏）。

**③ 3D 可视化**
SceneKit（或 RealityKit）。§4 的几何 / 材质 / 动画参数可 1:1 移植：
- 相机控制参数可直接复用：phi 钳制 `[0.25, π-0.25]`、radius 钳制 `[1.6, 10]`、旋转灵敏度 0.0045、缩放系数 1.07/0.93、自动旋转 0.0012 rad/frame、拖拽判定阈值 2px
- 标签建议改用 SwiftUI overlay + `SCNSceneRenderer.projectPoint(_:)`（与现方案等价，且便于补碰撞避让），或 `SCNBillboardConstraint` + `SCNText`
- 拾取用 `hitTest(_:options:)`，只对「主球 / 我方菱形 / 目标核心」三类节点开放（对应现有 `_points` 数组）
- WebGL 降级路径 → SceneKit 无此问题，可删

**④ i18n**
String Catalog（`.xcstrings`），中英各自独立键。**绝不复制现有的「中文当 key + 子串替换」方案**——它会污染用户数据，且已产生实际 bug。

**⑤ 必须保留的行为契约**
§7 全部，尤其 §7.4 的五条产品级不变量。建议把 smoke-test 的「IPC 契约完整性」「页面↔导航一一对应」两条改写成 Swift 单元测试或编译期 enum 约束（`enum Page: String, CaseIterable`，天然消除漂移）。
