# 插件开发规范 / Plugin Development Specification

规范版本：v1.0.0 / Specification Version:v1.0.0

适用版本：启动器 1.2.4+，描述符 `formatVersion 1`
Applies to: launcher 1.2.4+, descriptor `formatVersion 1`

---

## 1. 插件是什么 / What a Plugin Is

一个插件就是**一个自带描述符的 jar**。没有安装脚本，没有注册表项，没有全局配置——启动器把 jar
放进一个以插件 id 命名的目录，之后这个目录就是它的全部。

A plugin is **one jar with a descriptor inside it**. No install script, no registry keys, no global
config — the launcher puts the jar in a folder named after the plugin's id, and that folder is
everything it owns.

三条硬约束 / Three hard rules:

1. **jar 根目录必须有 `plugin.json`**。没有它，启动器把这个文件当成"不是插件"直接拒绝，
   一个字节都不会写进插件库。
2. **插件必须自包含**。当前版本不解析依赖：jar 里该有的一切（类、资源、原生库）都得在 jar 里。
   描述符中的 `depends` 是保留字段，会被读取但不会自动安装（见 §3.6）。
3. **插件只写自己的目录**。插件目录之外的任何写入都视为违约（见 §5）。

---

## 2. 架构与目录 / Architecture and Layout

### 2.1 从拖拽到 JVM / From a Drop to the JVM

```
①  用户拖入 foo.jar
        │  renderer: ui/drag-drop.js（状态机）→ importPlugin(path)
        ▼
②  主进程 plugins.inspectJar(path)          只读：是不是文件 / 是不是 jar / 大小 / 描述符能不能解析
        │   → 通过才弹确认框（名称、版本、客户端、大小、是否替换）
        ▼
③  主进程 plugins.importPlugin(path, onProgress)
        │   0.05 校验 → 0.10..0.90 流式复制 → 0.94 写描述符副本 → 1.00 完成
        ▼
④  %LOCALAPPDATA%\BridgeTap\plugin\<id>\
        │   foo.jar  plugin.json  state.json  logs\plugin.log  data\
        ▼
⑤  用户点「启动」
        │  plugins.activeAgentJar() 挑出第一个 enabled && runtime==='agent' && 未损坏的插件
        ▼
⑥  InjectService spawn 注入器，环境变量 BT_AGENT_JAR=<插件 jar 的绝对路径>
        │  注入器把它写进 bootstrap.ini 的 agent= 行
        ▼
⑦  payload 按该路径 AddToBootstrapClassLoaderSearch，然后 attach 到客户端 JVM
```

**为什么用环境变量而不是改注入器参数**：`bootstrap.ini` 的 `agent=` 通道本来就存在，
`BT_AGENT_JAR` 只是给它换了个来源。`payload.c` 一行没改，注入器的调试路径也没变。

**Why an environment variable**: the `agent=` line in `bootstrap.ini` already existed;
`BT_AGENT_JAR` only changes where the path comes from. `payload.c` was not touched.

### 2.2 磁盘布局 / On-disk Layout

```
%LOCALAPPDATA%\BridgeTap\plugin\
└─ bridgetap\                         ← 目录名 = safeId(descriptor.id)
   ├─ BridgeTap-2.6.0.jar             插件本体（一个目录只允许一个 jar）
   ├─ plugin.json                     描述符副本 + source 指纹（启动器写，不要手改）
   ├─ state.json                      enabled / importedAt / source
   ├─ version.txt                     内置插件播种用（第三方插件没有这个文件）
   ├─ logs\plugin.log                 启动器替插件记的流水
   └─ data\                           插件自己的文件，启动器不碰
```

`inject.exe` 不读别的，只读这个目录（`plugin.json` 的 `entry`、`state.json` 的 `enabled`、以及目录里那一个
`*.jar`）。每次注入都把 jar 拷成 `%LOCALAPPDATA%\BridgeTap\inject\bridgetap-agent-<时间戳>-<序号>.jar`，
因为 JVM 加载过的 jar 会被锁住，同名文件第二次注入写不进去。

`inject.exe` reads nothing but this directory. Each injection copies the jar to
`%LOCALAPPDATA%\BridgeTap\inject\bridgetap-agent-<stamp>-<index>.jar` — a jar the JVM has loaded stays
locked, so the same filename cannot be reused.

配置**不在**插件目录里。插件的设置属于游戏，放在客户端自己的
`config/bridgetap.properties`，由启动器编辑、由 agent 运行时读取。一个 schema、一个文件、
一个编辑入口——插件目录里再存一份，等于同一批数字有两个事实来源。

Settings are **not** here. They belong to the game, live in the client's own
`config/bridgetap.properties`, are edited by the launcher and read by the agent at run time.

### 2.3 代码边界 / Code Boundaries

| 层 | 文件 | 规则 |
|---|---|---|
| 仓库 / store | `src/main/plugins.js` | 只管文件：扫描、导入、开关、删除。不认识 DOM，不认识注入 |
| 注入 / inject | `src/main/inject/*` | 只接受一个 jar 路径，不关心它从哪来 |
| 界面 / ui | `src/renderer/scripts/ui/plugins-view.js`、`drag-drop.js` | 只画，不碰文件系统。拖拽状态机**不访问 DOM**，靠注入的依赖驱动 |
| 契约 / contract | `src/shared/contract.js` | 通道名的唯一来源，两端都不许硬编码字符串 |

新增一个插件相关能力时，改动顺序固定：契约 → 主进程 → preload → 界面。少哪一步都会出现
"界面点了没反应"或"通道名对不上"。

---

## 3. 描述符 / Descriptor

### 3.1 位置与编码 / Location and Encoding

- jar 内的 **根路径** `plugin.json`（不是 `META-INF/` 里，不是子目录）
- UTF-8，不带 BOM
- 不支持注释、不支持尾逗号（标准 JSON）

### 3.2 字段 / Fields

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | string | 否 | 缺省取 `name`。会被规范成安全目录名（去 `\/:*?"<>\|` 和控制字符）。**发布后不要改**，它是目录名，改了就是另一个插件 |
| `name` | string | **是** | 显示名。空字符串会被拒绝 |
| `version` | string | **是** | 建议语义化版本。用于显示与"将被替换"提示 |
| `clients` | string[] | 否 | 支持的客户端，取值 `blc` / `lc`。界面按 `blc` → `lc` 固定顺序画图标，**不按数组顺序** |
| `description` | string | 否 | 一句话说明。只在插件详情页出现 |
| `runtime` | string | 否 | 默认 `agent`。目前只有 `agent` 会真的被注入 |
| `entry` | string | 否 | 入口类全名，**注入器按它启动插件**（`inject.exe` 把它写进 `bootstrap.ini` 的 `entry=`，payload 在目标 JVM 里解析这个类）。启动器另有用途：`entry` 恰好是 `com.bridger.compat.agent.Bootstrap` 的插件才被当成内置 agent，才会拿到 BridgeTap 的专属配置项，见 §13 |
| `settings` | object[] | 否 | 插件自己的配置项声明。数组里每一项是一个控件，见 §13.2。空数组或省略表示"这个插件没有配置项" |
| `configSource` | string | 否 | 默认 `client`（这个插件有配置区）。显式写 `"none"` 才表示"不要配置区"，即使声明了 `settings` 也不显示 |
| `depends` | object | 否 | 保留字段，见 §3.6 |
| `source` | string | — | **启动器写入**的 jar 指纹（`size:mtime`）。插件作者不要写，写了也会被覆盖 |

### 3.3 最小可用示例 / Minimal Example

```json
{
  "id": "stamina",
  "name": "Stamina Bar",
  "version": "0.4.1",
  "clients": ["blc", "lc"],
  "description": "Draws a stamina ring next to the crosshair.",
  "runtime": "agent",
  "entry": "com.example.stamina.StaminaAgent",
  "configSource": "client"
}
```

### 3.4 校验规则 / Validation

`inspectJar()` 在写入任何东西之前按顺序检查，第一处不符就返回对应 `code`：

| code | 触发条件 | 用户看到的提示（中文包） |
|---|---|---|
| `not-a-file` | 路径为空、不是普通文件 | 选中的不是一个文件 |
| `unreadable` | `statSync` / 读文件失败 | 读不了这个文件：… |
| `not-jar` | 扩展名不是 `.jar` | 只能安装 .jar 插件文件 |
| `empty` | 文件 0 字节（常见于杀软隔离） | 这个文件是空的 · 常见于被杀毒软件隔离… |
| `too-large` | 超过 `MAX_PLUGIN_BYTES`（64 MB） | 插件文件超过 64 MB |
| `no-descriptor` | jar 里没有根路径的 `plugin.json` | 这个 jar 里没有 plugin.json · 它不是 BridgeTap 插件 |
| `bad-descriptor` | JSON 解析失败 / 没有 `name` / 没有 `version` | 插件描述符有误：… |
| `failed` | 复制或落盘失败 | 安装失败：… |

**错误文案由界面负责**：主进程返回的是英文 `error`（给日志看）和一个稳定的 `code`；界面把
`code` 翻成用户语言（`plugin.err.<code>`）。新增错误分支时，两样都要给。

Errors are split: a stable `code` for the UI to translate, an English `error` for the log. Both are
mandatory.

### 3.5 版本与替换 / Version and Replacement

导入按 `id` 幂等。同 id 再导入一次就是**更新**：替换 jar、重写描述符副本，
`state.json`（启用状态）、`data/`、`logs/` 原样保留。

Import is idempotent by id. Re-importing the same id is an update: the jar and the descriptor copy
are replaced; `state.json`, `data/` and `logs/` are kept as they are.

`version` 只用于展示和确认框里的"将替换 vX"。**不做版本比较，也不阻止降级**——回滚就是再拖一次旧
构建，这是有意的：插件作者调试时天天要来回切。

`version` is for display only. There is no comparison and no downgrade guard — rolling back is
dragging the older build again, which is what you want while iterating.

### 3.6 依赖 / Dependencies (reserved)

```json
"depends": { "core-hud": ">=1.2.0" }
```

当前版本**只读取、不执行**：不会自动安装依赖，也不会因为依赖缺失而拒绝加载。插件必须自包含。
未来若启用，规则会写在这里；在此之前，请不要在文档或对外说明里承诺依赖能力。

Read but not enforced today. A plugin must be self-contained. Do not advertise dependency
resolution until this section says otherwise.

---

## 4. 生命周期 / Lifecycle

### 4.1 状态与文件效果 / States and What They Touch

| 动作 | 入口 | 文件效果 | 能否撤销 |
|---|---|---|---|
| **安装** install | 拖拽 / 「导入插件」 | 建目录、写 jar、写 `plugin.json`、写 `state.json`、建 `data/` | 删除目录 |
| **加载** load | 点「启动」 | 不改磁盘。`activeAgentJar()` 选出启用的 agent 插件，把路径交给注入器 | — |
| **启用** enable | 开关 → 右 | `state.json.enabled = true` | 是 |
| **禁用** disable | 开关 → 左 | `state.json.enabled = false`。**禁用后绝不 spawn 注入器** | 是 |
| **卸载** uninstall | 详情页「删除插件」 | 删整个目录（含 `data/`、`logs/`） | **否** |
| **更新** update | 再拖一次同 id 的 jar | 换 jar、重写 `plugin.json`；`state.json`/`data/`/`logs/` 保留 | 拖回旧版 |

**禁用的语义是"不加载"，不是"加载后不管"**：`InjectService.start()` 先问 `activePlugin()`，
为空就直接失败并提示"没有启用的插件"，连注入器进程都不创建。否则它会去跑自己内嵌的那份 agent，
正好是"已禁用"的反面。

Disable means *not loaded*, not *loaded and ignored*: with no active plugin the injector is never
spawned at all.

### 4.2 入口点 / Entry Point

注入不走 attach 协议（Lunar 之类带 `-XX:+DisableAttachMechanism` 的客户端根本没有 attach 监听器），
而是 `inject.exe` 把 payload.dll 塞进目标进程，由 payload 在目标 JVM 里直接解析入口类。因此入口契约有两条：

注入不走 attach 协议…由 payload 在目标 JVM 里直接解析入口类。

| 契约 | 入口类需要提供 | 用在哪 |
|---|---|---|
| **BridgeTap 兼容** | `static void runNative()` + `static byte[] transformBytes(String, byte[])` | **需要自己装字节码钩子**的插件：overlay 型的 bridgetap（入口 `com.bridger.compat.agent.Bootstrap`）与聊天指令的 chat-commands（入口 `com.bridger.compat.chat.CommandRouter`） |
| **通用** | `static void agentmain(String)` | 只想在 JVM 里跑起来、不参与字节码变换的插件 |

**同一进程里可以有多份 BridgeTap 兼容契约**（最多 8 份），每份各自被调一次 `runNative()`，转换则按
`bootstrap.ini` 的顺序依次询问、第一个返回非 `null` 的生效。协调协议就是"不是我的类就返回 null"：
每个 jar 只补自己那几个方法，所以一个类不会被改写两次，两个 jar 以任意顺序加载都成立。

这条能力是 1.4.5 才有的，之前只有第一个提供契约的 jar 被接受（其余记一行 skipped）。当时只有一个
插件要装钩子，一个槽位够用；chat-commands 自带钩子之后，一个槽位会让先列出的那个 jar 静默饿死另一个。

解析顺序：先按 `plugin.json` 的 `entry`，那个类两种契约都没有时，再试同一 jar 里的
`com.bridger.compat.agent.Bootstrap`。**`agentmain(String, Instrumentation)` 不会被调用**——
这条路上没有 `Instrumentation` 对象可交（payload 存在的意义就是绕开 attach API），传 null 只会失败得更晚。

`Manifest.MF` 的 `Agent-Class` / `Premain-Class` 只对 `-javaagent` 与 attach 路线有意义，本地调试时用得上；
native 注入不看它。

A jar is started through one of two contracts: `runNative()` + `transformBytes(...)` for anything
that installs its own bytecode hook, or `agentmain(String)` for anything that only needs to run. The
declared `entry` is tried first, then `com.bridger.compat.agent.Bootstrap` from the same jar.
`agentmain(String, Instrumentation)` is never called — there is no `Instrumentation` object on this
path.

Several hook contracts may be installed at once (up to 8): each gets its own `runNative()`, and the
transform is offered to them in ini order until one returns non-null. The coordination protocol is
"null means not mine", so a class is never rewritten twice and the jars can load in either order.

### 4.3 启动器侧的播种 / Seeding the Bundled Plugin

内置 agent 由 `plugins.seedBuiltin(jar)` 在每次启动时核对：`version.txt` 里记着版本 + 源 jar 的
指纹，任一不同就重新播种（换 jar、重写描述符副本，保留 `state.json` / `data/` / `logs/`）。

**为什么按指纹而不是版本号**：agent jar 在三个构建里都叫 `2.6.0`，而描述符变了。只比版本号的
那次，缓存永远停在旧的，插件设置页因此整页空白。

---

## 5. API 与权限 / API and Permission Boundaries

### 5.1 插件能拿到什么 / What a Plugin Gets

| 资源 | 怎么拿 | 权限 |
|---|---|---|
| 自己的 jar 路径 | 注入时由启动器通过 `bootstrap.ini` 的 `agent=` 传入 | 只读 |
| 自己的目录 | jar 所在目录（`BT_AGENT_JAR` 的父目录） | 读写，建议只写 `data/` 与 `logs/` |
| 客户端配置文件 | 客户端自己的 `config/bridgetap.properties`（agent 通过 `Config` 读取） | 只读。写入由启动器的设置界面负责 |
| 客户端 JVM | attach 之后 | 由插件自己负责。启动器不提供沙箱 |

### 5.2 启动器提供的通道 / What the Launcher Offers

插件本身**不直接与启动器通信**——没有 socket，没有 IPC，没有插件注册的 RPC。启动器与插件之间
只有三条事实上的契约：

1. **jar 路径**（注入时单向传入）
2. **配置文件**（启动器写、插件读）
3. **日志文件**（插件写自己的 `logs/`，启动器读来展示）

界面上的开关、配置项、删除按钮，全部通过描述符与文件系统生效，不经过插件的代码。这是有意的：
插件崩了，界面照样能显示它的状态、能禁用、能删掉。

Plugins do not talk to the launcher. Three contracts only: the jar path, the config file, the log
file. The launcher reads the descriptor and the state file — never the plugin's code.

### 5.3 禁止事项 / Prohibited

- 写插件目录**之外**的任何位置（客户端 `config/` 除外，且必须走启动器）
- 修改 `plugin.json` 的 `source` 字段或 `state.json`（启动器的事实来源，改了会被下次扫描纠正，
  但会造成"开关自己跳回来"的假象）
- 在 jar 里放同名 `plugin.json` 之外的第二份描述符企图覆盖
- 依赖 `%LOCALAPPDATA%` 的固定路径推断自己的位置——用 `BT_AGENT_JAR` 或
  `StaminaAgent.class.getProtectionDomain().getCodeSource().getLocation()`

---

## 6. 错误处理与日志 / Errors and Logging

### 6.1 日志位置 / Where Logs Go

| 文件 | 谁写 | 内容 |
|---|---|---|
| `%APPDATA%\BridgeTap\launcher.log`（打包版） | 启动器 | 启动轨迹、插件播种/导入/开关/删除，一行一件事 |
| `<插件目录>\logs\plugin.log` | 启动器替插件写 | `2026-11-29T15:10:00.000Z imported Demo 1.0.0 from demo.jar` |
| `%LOCALAPPDATA%\BridgeTap\agent.log` | agent | 运行时日志，界面「运行日志」页显示的就是它 |

### 6.2 格式约定 / Format

```
<ISO-8601 时间> <动作> <对象> <结果>
2026-11-29T15:10:00.000Z imported Demo 1.0.0 from demo.jar
2026-11-29T15:10:42.000Z disabled
2026-11-29T15:11:03.000Z removed obsolete config.properties (settings moved to the client config)
```

- 一行一件事，不写多行堆栈到 `plugin.log`
- 失败必须带原因原文，不要只写 `failed`
- **写给用户的一句话必然丢掉诊断细节**，那些细节必须落进日志。文件被删时"哪个目录空了"就是
  全部答案，它塞不进 toast，但必须活在日志里

### 6.3 插件自己该怎么报错 / Errors Raised by the Plugin

1. 启动阶段失败 → 写 `agent.log`，带 `[插件id]` 前缀，例如
   `[stamina] FATAL: crosshair hook not found (MC 1.8.9 expected)`
2. 不要吞异常。attach 阶段抛出的异常会被 JVMTI 包装成一段难读的栈，启动器只能显示"注入失败"；
   自己捕获并记一行可读原因，比让调用方猜要好
3. 不要往 `System.out` 打日志：客户端把它重定向到自己的日志体系，你写的东西会混进别人的输出里

---

## 7. 调试 / Debugging

### 7.1 最小回路 / Fastest Loop

```bash
# 1) 隔离环境跑起来，别碰自己的真实配置
cd BridgeTap-Launcher
BT_USER_DATA="C:/tmp/bt-dev/appdata" \
LOCALAPPDATA="C:/tmp/bt-dev/local" \
APPDATA="C:/tmp/bt-dev/appdata" \
npx electron . --remote-debugging-port=9222

# 2) 插件目录在
#    C:/tmp/bt-dev/local/BridgeTap/plugin/<id>/
# 3) 把 jar 拖进窗口（或直接扔进上面的目录，重启后会扫描到）
```

**两个环境变量都要隔离**：`BT_USER_DATA` 只改 `app.getPath('userData')`，不改
`pathFromClient()` 探测的真实客户端目录。只隔离一个，测试写入就会落到你真实的
`%APPDATA%\.minecraft\config`。

### 7.2 不启动客户端也能验的部分 / What You Can Check Without the Game

```bash
# 描述符能不能被读出来（模拟启动器的检查）
unzip -p demo.jar plugin.json | node -e "
const fs=require('fs');
const d=JSON.parse(fs.readFileSync(0,'utf8'));
console.log({id:d.id,name:d.name,version:d.version,clients:d.clients});
"

# 入口类在不在（attach 失败最常见的原因）
unzip -l demo.jar | grep -i 'StaminaAgent.class'
unzip -p demo.jar META-INF/MANIFEST.MF
```

### 7.3 界面侧调试 / UI-side Debugging

```bash
# 读渲染层真实状态，比看截图可靠
curl -s http://127.0.0.1:9222/json/list
# 然后用 CDP Runtime.evaluate 读 DOM：
#   document.querySelectorAll('#pluginsGrid .pcard').length
```

自动化的拖拽测试见 `tests/test-drag.cjs`：状态机不访问 DOM，所以 13 个边界用例可以不靠鼠标跑完。

```bash
npm test          # tests/test-drag.cjs + tests/test-import.cjs
```

### 7.4 常见故障 / Symptom → Cause

| 症状 | 先看这里 |
|---|---|
| 拖进去没反应 | jar 扩展名？`inspectJar` 的 code 会说明。合成拖拽事件没有真实路径，`pathForDroppedFile` 返回空 |
| 安装后列表里没有 | `plugin.json` 在 jar 根目录吗？`unzip -l` 看看路径前缀 |
| 列表里有但设置页空 | 描述符 `configSource` 是不是 `"none"`；或者插件目录里的 `plugin.json` 副本过期（删掉副本重扫，或重启启动器） |
| 点启动提示"没有启用的插件" | 开关是关的，或 `runtime` 不是 `agent` |
| 注入失败 | `agent.log` 里的 `Agent-Class` 相关行；jar 路径是否含非 ASCII 字符 |
| 开关自己跳回去 | `state.json` 被插件写坏了 |

---

## 8. 发布 / Publishing

### 8.1 版本与命名 / Version and Naming

- `version` 写进描述符，文件名建议 `<name>-<version>.jar`
- **发布后不要改 `id`**：它是目录名，改了等于换了一个插件，用户原来的启用状态和 `data/` 都留在旧目录里
- 同 id 的新版本直接覆盖安装即可，不需要先卸载

### 8.2 自检清单 / Pre-release Checklist

```bash
# 1) 描述符能解析、必填字段齐全
# 2) MANIFEST 的 Agent-Class 指向 jar 里真实存在的类
# 3) 用隔离环境装一次，确认
#      · 列表里出现，名称/版本/客户端正确
#      · 设置页能打开，配置项能改并落盘
#      · 点启动能注入
# 4) 再装一次同版本，确认启用状态与 data/ 没被清掉
# 5) 禁用后点启动，确认提示"没有启用的插件"而不是仍然注入
```

### 8.3 内置 agent 的发布路径 / Shipping the Bundled Agent

内置插件走的是同一套机制，只是多了一步"打进注入器"：

```bash
cd BridgeTap-Compat
export JAVA_HOME="$(pwd)/../.tools/jdk-21.0.13+9"
bash native/pack.sh          # 编译 jar + payload → 链接 dist/inject.exe → 三件产物落到启动器 vendor/
cd ../BridgeTap-Launcher
npm run dist                 # 产出 dist/BridgeTap-Launcher-<version>.exe
```

`inject.exe` **不再内嵌 agent 与 hud**：它只带 payload.dll，agent 从插件目录读，hud.jar 与它并排
放在 `vendor/launcher/`。这样"没有启用的插件就没有可注入的东西"是结构上的事实，而不是靠代码记得去检查。

`pack.sh` 一次落地三件产物：`inject.exe`、`bridgetap-agent-<ver>.jar`（启动器播种用）、
`bridgetap-hud-<ver>.jar`（注入时拷进部署目录）。少了任何一件，`npm run dist` 打出来的包就是残缺的。

**改 agent 常量必须重打 `inject.exe` 并重新播种**：只 `./gradlew :agent:jar` 不跑 `pack.sh`，
vendor 里还是旧的 jar，启动器会把旧的那份播进插件目录。重打后字节数可能不变、md5 一定变，别用大小判断。

源码包用 `python pack-source.py`，版本取自 `package.json`，产物 `BridgeTap-Source-<version>.zip`。

---

## 9. 拖拽安装的边界行为 / Drag-and-drop Edge Cases

实现见 `src/renderer/scripts/ui/drag-drop.js`（状态机）与 `app.js`（接线）。
这一节写的是**确定的行为**，不是设想。

### 9.1 正常路径 / Happy Path

1. 在任意页面按住文件拖入窗口 → 立刻切到「插件」页，网格上出现虚线投放框
2. 在插件页松开 → 只读检查 → 确认框（名称/版本/客户端/大小/是否替换）→ 确认 → 进度条
   （校验 → 复制 → 写入 → 完成）→ 列表刷新 + 提示
3. 拖出窗口 → 回到拖拽开始前所在的页，投放框消失，什么都不发生

### 9.2 边界 / Edge Cases

| 情况 | 行为 | 为什么 |
|---|---|---|
| **一直未松开且拖出窗口** | 回拖拽开始前的页（`returnView`），状态清零 | 用户改主意了，界面要回到他离开的地方 |
| **拖拽中手动切到别的页** | `returnView` 改成用户选的页；此时松手**不导入**（不在插件页）；再拖出窗口回到那一页 | 尊重"我不打算在这里放"的选择 |
| **拖拽中又切回插件页** | 保持最初的 `returnView`，松手照常导入 | 切回来就是还要放，回退目标仍是起点 |
| **边缘抖动（enter/leave 不成对）** | `dragleave` 后等 90 ms 确认计数仍为 0 才回退 | 错闪一下页面比晚 90ms 更糟 |
| **一次拖入多个文件** | 只取第一个，提示"一次只能安装一个插件" | 避免两个导入抢同一个目录 |
| **一次安装未完成又拖入一个** | 提示"正在安装另一个插件"，不排队、不并发 | 两次导入会互删对方的 jar，谁赢由文件名决定 |
| **拖进来的不是 .jar** | 拒绝，提示"只能安装 .jar 插件文件" | 在复制之前拦住，不留半个目录 |
| **jar 里没有描述符** | 拒绝，提示"这个 jar 里没有 plugin.json" | 同上 |
| **文件被杀软隔离（0 字节）** | 拒绝，提示"这个文件是空的 · 常见于被杀毒软件隔离" | 这是最常见的"装不上"的真实原因 |
| **drop 时已经不在插件页** | 不导入，仅结束拖拽 | 用户把文件放到了别处 |
| **同一 id 再拖一次** | 正常导入 = 更新；确认框会写"已安装 vX，将被替换" | 更新不该需要先卸载 |
| **拖拽无声结束**（按 Esc、来源程序崩溃、窗口丢失拖拽） | 800 ms 内没有任何拖拽事件就复位，下一次拖入照常工作 | 不是每种结束都有事件；状态挂着会让"切页"永久失效，直到重启 |

### 9.3 为什么状态机不写在页面里 / Why the State Machine Is Separate

`drag-drop.js` 不访问 DOM，全部能力靠注入。代价是多一层依赖；收益是上表每一条都是一个
`npm test` 用例——真鼠标只能覆盖得到"拖进来、放下去"这一条。

It touches no DOM. The cost is one layer of indirection; the payoff is that every row above is a
test case rather than a claim.

---

## 10. 国际化 / Internationalisation

**这一节是硬性要求，不是建议。** 插件里任何一句玩家/用户能读到的文字，都必须来自语言包；
代码里出现这些文字的字面量，视为不通过验收。

This section is mandatory. Any string a player or user can read must come from a language pack. A
literal of that kind in code fails review.

### 10.1 三个位置，一条链路 / Three Places, One Chain

```
① jar 内置资源   lang/<code>.properties        ← 随插件发布，作者维护
② 外部覆盖       config/lang/<code>.properties ← 玩家/译者可改，覆盖 ①
③ 编译内置兜底   代码里的常量表（BUILTIN_*）    ← ①②都读不到时用，逐字等于 ①
```

三者是**同一条回退链上的三级**，不是三套文案：① 是事实来源，② 只覆盖它，③ 是 ① 的镜像。
改一句话必须同时改 ①③，并让 ② 的键集合保持不变——`tests/run.sh` 的 `[18-1]` 组会逐字比对
①③，漂一个字就红。

**为什么 ③ 必须存在**：agent 是挂在 bootstrap classloader 上的，真机上出现过
`getResourceAsStream` 返回 null（jar 在搜索路径里、类也加载成功）。没有 ③ 的话，那种情况下
HUD 会整屏显示 `entry.flat` 这种键名。有 ③ 之后最坏情况是英文。

Three tiers of one fallback chain, not three copies. ③ exists because a bootstrap-loaded agent has
been observed to fail `getResourceAsStream`; without it the HUD renders key names.

### 10.2 什么必须进语言包 / What Must Be Translated

| 位置 | 具体条目 | 现状实现 |
|---|---|---|
| 启动器 · 配置项名称 | 每个字段的 label | `mod.<字段>.label`，字段表存 `labelKey` |
| 启动器 · 配置项描述 | 每个字段下面那行灰字 | `mod.<字段>.hint`，字段表存 `hintKey` |
| 启动器 · 选项名 | 下拉/分段控件的每个可选项 | `mod.<字段>.opt.<值>`，选项存 `labelKey` |
| 启动器 · 输入框占位符 | 文本框里的灰字提示 | `mod.<字段>.placeholder`，字段表存 `placeholderKey` |
| 启动器 · 数值单位 | 输入框后面那个后缀 | `unit.<量>`，字段表存 `unitKey` |
| 启动器 · 动作按钮 | "点击打开调节摇杆"这类 | `mod.<字段>.action` |
| 启动器 · 交互错误 | 校验失败、写盘失败、路径没定位到 | `err.<原因>`（主进程 `i18n.t`） |
| 游戏内 · HUD 面板 | 状态词、首行模板、空闲/等待行、每一条记录的拼装片段 | `hud.*`、`entry.*` |
| 游戏内 · `/bt` 回复 | 开关、重置、轴、帮助、用法、结算行 | `chat.*` |
| 游戏内 · 单位与标点 | `» `、`: `、`(4t)` 里的 `t`、`+.n/a` | `hud.entry.*`、`entry.noDelta` |

**不算面向用户、不进语言包的**：

- **日志与异常原文**（`agent.log`、`plugin.log`、`launcher.log`）——诊断用，固定英文。
  它们是给排障的人看的，跟着界面语言变会让同一个 bug 在不同机器上长得不一样。
  但**日志不得混进面向用户的字符串**：把日志行直接塞进 toast，等于让用户读英文诊断。
- **品牌名**：`BridgeTap`、`/bt`、`/bridgetap` 命令名不翻译。
- **固定技术术语**：`4b` / `5b` / `6b` / `X` / `Y` / `Z` / `AUTO` / `Tick` 缩写、
  坐标小数位（`.437`）、`§` 颜色码。翻这些只会让人看不懂。
- **配置文件头注释**（`#BridgeTap Configuration`）——写进玩家磁盘的 properties 文件，
  不是界面文字，且必须与 agent 自己 `Properties.store()` 写出的形状保持一致。
- **描述符的 `name` / `version`**：标识，不是文案。

### 10.3 键命名规范 / Key Naming

```
<域>.<对象>[.<子项>]
hud.status.success
mod.plateTickOffset.hint
mod.displayMode.opt.COORDS_ONLY
plugin.err.no-descriptor
```

规则：

1. **全小写 ASCII**，点分层。段内可用 `-`（仅错误码，如 `plugin.err.not-a-file`），
   **禁止空格、禁止驼峰**。
   唯一例外是**取值段**：`opt.<值>` 与 `lang.<code>` 原样照抄存储值（`opt.ALL`、`lang.zh_CN`），
   因为它们是配置里的值，不是文案。
2. **域是封闭清单**，新域要先进这张表再加键：

   | 域 | 用途 |
   |---|---|
   | `hud.` | 游戏内面板：状态词、模板、拼装片段、就绪行 |
   | `entry.` | 单条跳/转向/压力板记录的标签 |
   | `chat.` | `/bt` 的全部回复与帮助 |
   | `mod.` | 启动器里的模组配置项（label / hint / opt / placeholder / action） |
   | `err.` | 启动器侧交互错误 |
   | `plugin.` | 插件页自身文案（按钮、状态、导入阶段） |
   | `color.` / `slot.` | 16 个颜色码名 / 颜色槽名 |
   | `lang.` | 语言下拉里的语言名 |
   | `unit.` | 数值单位后缀 |
   | `injector.` | 注入器自身设置项 |

3. **配置项固定四后缀**：`.label`（名称）、`.hint`（描述）、`.opt.<值>`（选项）、
   `.placeholder`（占位符）。一个字段要挂哪种，字段表里就只写哪种的键，**不写文案**：

   ```js
   { key: 'gainText', labelKey: 'mod.gainText.label',
     placeholderKey: 'mod.gainText.placeholder', type: 'text', maxLength: 24 }
   { key: 'tickOffset', labelKey: 'mod.tickOffset.label', hintKey: 'mod.tickOffset.hint',
     unitKey: 'unit.tick', type: 'number', min: -40, max: 40, step: 1, defaultValue: '0' }
   ```

   字段表里出现 `label: '中文'`、`placeholder: 'Gain'`、`unit: 't'` 都算违约——
   一次 `npm run dist` 之后，主进程下发中文、界面切了英文，就是这种写法造成的。

4. **一个键只说一件事**。不要把整句拆成词再拼（语序因语言而异），也不要把两个不相干的东西
   塞进一个键。HUD 行的拼装片段（`» `、`: `、`(4t)`）是例外且是刻意的：颜色码必须在片段之间
   由代码插入，整行做成一个键就没法给每一段上色了。

5. **占位符** `{0}` `{1}`…，从 0 连续编号，不得跳号。**不用** `%s` / `%d` / `String.format`
   做用户可见文案——`%.2f` 会按区域设置把小数点变成逗号。数值一律 `String.format(Locale.US, …)`
   之后作为 `{n}` 传进去。

6. **颜色码 `§x` 由代码拼**，不写进代码里的字面量。唯一例外是**属于品牌样式**的分隔符
   （`hud.idle` 的 `§8| §7X §f…`）——那是整行的视觉构成，随文案一起放语言包，翻译时只改标签字母、
   `§` 原样保留。

7. **键发布后不改名、不删除**。外部语言包（`config/lang/*.properties`）是按字符串匹配的，
   改名等于让所有译文静默失效。废弃时保留键、值留原文，注释里写 `# deprecated since x.y`，
   大版本才清。

### 10.4 默认语言与回退策略 / Default Language and Fallback

**基准语言是 `en`。** 所有键先有 `en`，再翻译；`en` 的值就是"这句话原本长什么样"的定义。
任何语言的键集合必须与 `en` **一一对应**——多一个少一个都算错。

运行时回退顺序（逐级向下，永不抛异常、永不显示空白）：

```
请求的语言（config 里的 language / 启动器的界面语言，可为 auto）
  └─ auto → 系统区域 → 精确匹配 → 主语言匹配（zh_TW → zh_CN）→ 默认语言
  └─ 该语言包（② 覆盖 ①）
       └─ 读不到 / 一条都没有 → 默认语言 en（① 再 ②）
            └─ ①② 都读不到 → ③ 编译内置表（同语言，没有就 en）
                 └─ 连键都没有 → 返回键名本身
```

最后一级"返回键名"是有意的：漏翻译一眼就能在界面上看出来，不会静默变成空白或者上一门语言的
残句。所以**键名不要写成给人看的样子**，它只该在开发期出现。

The baseline is `en`; key sets must match one-to-one. Fallback walks request → pack → default
language → compiled table → the key name itself. Returning the key is deliberate: a missing
translation must be visible, never a blank or a stale sentence.

### 10.5 提交前检查 / Pre-submit Checks

```bash
# ① agent 侧：键集合一致 / 无重复 / 无空值 / 内置表零漂移 / 键数断言
cd BridgeTap-Compat
export JAVA_HOME="$(pwd)/../.tools/jdk-21.0.13+9"
./gradlew :core:compileJava :core:processResources
bash tests/run.sh          # [18] [18-1] [18d] 三组必须全绿

# ② 启动器侧：两套包键集合一致 + 代码引用的键都存在
cd ../BridgeTap-Launcher
node scripts/check-i18n.js
npm test
```

新增一个键，**四处同时改**，少一处就有一处不绿：

1. `core/src/main/resources/lang/en.properties`
2. `core/src/main/resources/lang/zh_CN.properties`
3. `core/src/main/java/com/bridger/compat/Lang.java` 的 `BUILTIN_EN` + `BUILTIN_ZH`
4. `tests/BtSyncTest.java`：`[18-1]` 基线表 + 键数断言（`en` / `zh_CN` / `BUILTIN_*` 各一处）

启动器侧同理：`i18n/<locale>.json` 每门语言各一份，`check-i18n.js` 会挡住键集合不一致。

人工复查只剩一条：**改完在界面上把语言切一遍**。`check-i18n.js` 能证明"代码用的键都在包里"，
证明不了"这句话翻得对"，也抓不到"包里删了键、字段表还挂着 `hintKey`"（那种情况 hint 是空的，
界面看不出问题）。切一遍语言，两种语言各扫一眼设置页和游戏内面板。

---

## 11. Java 版本 / Java Version

**硬性要求：所有插件统一使用 Java 8 开发。** 源码语法、编译目标、运行环境三者都必须是 8——这是验收项，
不是建议。

All plugins are developed against **Java 8**: the syntax you may use, the bytecode you emit and the
runtime you target are all 8.

| 项 | 要求 | 怎么验 |
|---|---|---|
| 源码语法 | 只能用 Java 8 语法 | `javac --release 8` 编译通过（见 §11.2） |
| 编译目标 | 自己写的类 **major version = 52**；依赖可以更低（随包的 ASM 就是 49），不得更高 | `javap -v` / `od`（见 §11.6） |
| 运行环境 | 目标客户端 JVM 最低 Java 8 | 1.8.9 客户端普遍是 1.8.0_2xx 的 jre-legacy |
| 依赖 | 打进 jar 的第三方库同样是 major ≤ 52 | 同上，逐个 class 扫 |

### 11.1 为什么是 8 / Why 8

- jar 由 payload 通过 `AddToBootstrapClassLoaderSearch` 挂进**目标客户端自己的 JVM**，不是你构建时用的
  JDK。构建机是 21，客户端是 8，这是常态。
- Java 8 的 JVM 加载 major 53+ 的类会在**类加载期**抛 `UnsupportedClassVersionError`。payload 只看到
  `Class.forName` 失败，日志里是 `... not loadable from bootstrap`，界面上是"注入成功但什么都没发生"——
  最容易误判成"路径不对"或"依赖缺失"的一种失败。
- 同一个 jar 也可能落到 Java 17/21 的客户端上（新版 Badlion）。**向上兼容是免费的**：17 能加载 major 52；
  反过来不行。所以 8 是唯一的公共下限，不需要为不同客户端出两份包。
- 这不是纸面规矩：本项目 2.5.1 及更早的构建是 major 61（Java 17），2.6.0 起才降到 52。

The jar is loaded into the *client's* JVM, not the one you build with. Bytecode above major 52 fails
at class-load time on a Java 8 client, and the payload can only report "not loadable from bootstrap" —
the same shape as a missing path or a missing dependency.

### 11.2 编译参数：用 `--release 8`，不要用 `-source/-target` / How to Compile

```bash
javac --release 8 -encoding UTF-8 -d out $(find src -name '*.java')
```

```gradle
tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
    options.release = 8        // 唯一正确写法
}
```

```xml
<properties>
  <maven.compiler.release>8</maven.compiler.release>
</properties>
```

**为什么不能只写 `-source 8 -target 8`**：这两个参数只改字节码版本，不换符号表。在 JDK 17 上
`List.of(...)`、`String.isBlank()` 照样编译通过，产出一个 major 52 的 class，然后在 Java 8 客户端上
`NoSuchMethodError`——比 major 61 更难查，因为它在类加载期不报错，跑到那一行才炸。

`--release 8` 让 javac 用 JDK 8 的 API 快照编译：语法和 API 一起挡，两头都不漏。

`-source/-target` only change the bytecode version; the API surface still comes from the JDK you run.
`--release 8` compiles against the Java 8 API snapshot, so a post-8 call fails at build time instead of
at run time.

### 11.3 禁止的语法 / Forbidden Syntax

| 特性 | 引入版本 | Java 8 写法 |
|---|---|---|
| `var` 局部变量类型推断 | 10 | 写显式类型：`Map<String, Integer> m = new HashMap<>();` |
| `switch` 表达式 / `yield` | 14 | 传统 `switch` 语句 + 赋值 |
| 文本块 `"""` | 15 | 字符串拼接或 `StringBuilder` |
| `record` | 16 | 普通类：`private final` 字段 + 构造 + getter |
| `instanceof` 模式匹配 | 16 | `if (o instanceof Foo) { Foo f = (Foo) o; ... }` |
| `sealed` / `permits` | 17 | 普通继承，用 `final` 收口 |
| 匿名类的菱形推断 `new List<>() {...}` | 9 | 显式写出类型参数 |
| 接口私有方法 | 9 | 移到实现类，或写成 `static` 工具方法 |
| `@SafeVarargs` 以外的新注解 | 9+ | 不用 |

lambda、方法引用、Stream、`Optional`、`default` 方法都是 Java 8 的，**随便用**。

### 11.4 禁止的 API / Forbidden APIs

| API | 引入版本 | Java 8 替代 |
|---|---|---|
| `List.of` / `Set.of` / `Map.of` | 9 | `Arrays.asList(...)` / `new HashSet<>(Arrays.asList(...))` / `new HashMap<>()` 逐个 `put` |
| `List.copyOf` / `Set.copyOf` / `Map.copyOf` | 10 | `Collections.unmodifiableList(new ArrayList<>(src))` |
| `Collectors.toUnmodifiableList()` | 10 | `Collections.unmodifiableList(stream.collect(Collectors.toList()))` |
| `Stream.toList()` | 16 | `stream.collect(Collectors.toList())` |
| `Optional.isEmpty()` | 11 | `!opt.isPresent()` |
| `Optional.orElseThrow()`（无参） | 10 | `orElseThrow(() -> new IllegalStateException(...))` |
| `String.isBlank()` / `strip()` / `repeat(n)` | 11 | `trim().isEmpty()` / `trim()` / 循环拼接 |
| `Files.readString` / `Files.writeString` | 11 | `new String(Files.readAllBytes(p), StandardCharsets.UTF_8)` / `Files.write(p, bytes)` |
| `Path.of(...)` | 11 | `Paths.get(...)` |
| `InputStream.readAllBytes()` / `transferTo` | 9 | 手动 8 KB 缓冲循环 |
| `Objects.requireNonNullElse` | 9 | `x != null ? x : fallback` |
| `HttpClient` | 11 | `HttpURLConnection`（本项目不需要联网，别引入） |
| `ProcessHandle` | 9 | `Process` / `Runtime.getRuntime().exec` |
| `StackWalker` | 9 | `Thread.currentThread().getStackTrace()` |
| `VarHandle` | 9 | `AtomicInteger` / `AtomicReference` / `synchronized` / `volatile` |
| `Thread.onSpinWait()` | 9 | `Thread.yield()` |
| `CompletableFuture.orTimeout` / `completeOnTimeout` | 9 / 11 | `future.get(timeout, TimeUnit.MILLISECONDS)` |
| `Class.getModule()` / `ModuleLayer` | 9 | 不用——插件的类全在 bootstrap 或游戏 loader 上 |
| `java.util.concurrent.Flow` | 9 | 不用 |

### 11.5 依赖与 jar 内容 / Dependencies and Jar Contents

- 打进 jar 的第三方库也必须是 major ≤ 52。挑依赖时先看它的 `README`/`pom` 里的最低 JDK；一个要 11 的库
  会把整个插件拖下水，而症状出现在客户端而不是构建机。
- **jar 里不允许出现 `module-info.class`**（Java 9 才有）。有些构建工具在 `--release 8` 下仍会带出来，
  打包后扫一眼。
- 反射同样是 8 的边界：`Method.invoke` 到 Java 9+ 才有的方法，在 8 上一样 `NoSuchMethodException`。
  "编译期不报错"不等于"8 上能跑"。
- 需要新 API 的能力，优先找 Java 8 内置的等价物（`java.util.function`、Stream、`Optional`、NIO.2），
  其次自己写几十行；不要为了一个 `String.isBlank()` 把一个 Java 11 的库塞进来。

### 11.6 自查 / Self-check

```bash
# 1) 一条命令扫全包：任何 major > 52 的类都会被点出来
#    52 是**上限**不是等号：比它新的 JVM 加载不了，比它旧的（比如随包的 ASM 是 49）照样能加载
for c in $(unzip -Z1 demo.jar | grep '\.class$'); do
  v=$(unzip -p demo.jar "$c" | od -An -tu1 -j6 -N2 | tr -d ' \n')
  [ $((10#$v)) -le 52 ] || echo "TOO NEW: $c (major $v)"
done

# 2) 单个类看一眼（52 = Java 8，61 = Java 17）
#    javap 来自 JDK：项目里那份在 .tools/jdk-*/bin/javap，没进 PATH 时写全路径
"${JAVA_HOME:-.tools/jdk-21.0.13+9}/bin/javap" -v -cp demo.jar com.example.DemoAgent | grep 'major version'

# 3) 有没有 module-info
unzip -Z1 demo.jar | grep -c 'module-info.class'   # 必须是 0

# 4) 用 --release 8 重新编译一次，语法和 API 一起过一遍
javac --release 8 -encoding UTF-8 -d /tmp/check $(find src -name '*.java')
```

`od -An -tu1 -j6 -N2` 读的是 class 文件第 7–8 字节，也就是 major version；`052` 前面那个 0 是
`od` 的输出格式，不是八进制——所以比较时写 `10#$v`，别让 shell 把它当八进制读。`unzip` / `od`
在 Git Bash 里自带，不需要额外装东西。

四条全过才算合规：**1 条扫全包**挡住"混进了一个高版本类"，**4 条重新编译**挡住"这台机器上 JDK 8 能编、
换台机器就不行"（`--release 8` 与 JDK 版本无关，这就是它比 `-source/-target` 值得写进规范的原因）。

本项目的构建已经带着这道门禁：`native/pack.sh` 在打包前扫一遍 agent / hud 两个 jar，任何
major > 52 的类直接 `exit 67`；`com/bridger/**` 下的类还要求正好是 52。自己发插件时，把第 1 条
贴进 CI 就够了。

### 11.7 违规时的现场特征 / What It Looks Like When This Is Broken

| 现象 | 说明 |
|---|---|
| 客户端日志 `UnsupportedClassVersionError: ... has been compiled by a more recent version of the Java Runtime` | 最直接的一种：major > 52 |
| payload 日志 `agent[0] <类名> not loadable from bootstrap` | `Class.forName` 失败，可能就是这个原因 |
| 界面"已投递但 agent 未启动"，`agent.log` 没有新行 | 类没加载成功，agent 一行代码都没跑 |
| 客户端直接崩（`jvm.dll` 访问违例） | **不是**这条；那是 payload/agent 自身的 JNI 缺陷，按 §7.4 查 |

前三条是同一条链：类加载失败 → agent 不启动 → 启动器的 8 秒确认超时。看到"已投递但 agent 未启动"时，
先把 §11.6 的第 1 条命令跑一遍，再去看路径和依赖。

The first three rows are one chain: the class fails to load, the agent never starts, and the launcher's
eight-second confirmation times out. Check the bytecode version before blaming paths or dependencies.
A JVM crash is a different failure and belongs to §7.4.

---

## 12. 聊天框指令 / Chat Commands

**硬性要求：插件不得自己监听聊天框。** 需要游戏内指令的插件，一律向 chat-commands 插件注册。

Chat interception is owned by one plugin. A plugin that wants a slash command registers it there —
hooking `sendChatMessage` yourself is not allowed.

### 12.1 为什么必须收口 / Why One Listener

两个插件各自往 `EntityPlayerSP.sendChatMessage` 里注入前缀，等于两个人都决定"这条消息归我"：

- 先注入的那个把消息吞了，后面的插件永远收不到——顺序决定功能，且顺序不可控；
- 两个都不吞时，玩家的 `/xx` 被当成普通聊天发到服务器，公屏上多一句没人看得懂的命令；
- 最坏的情况是同一条消息被处理两次，回复重复、状态被改两遍。

现在只有 chat-commands 一个监听者：它决定"拦截还是放行"，插件只负责"我的指令干什么"。

**钩子本身也归它。** 这个插件自己提供 `runNative()` + `transformBytes(String,[B)[B`，payload 会给
每一个提供该契约的 jar 武装类文件钩子，所以 bridgetap 不启用时斜杠指令照样能用。这不是顺带的好处，
而是上面那条规则的前提：一个"唯一的监听者"如果依赖另一个插件才能收到消息，那它就不是唯一的，而是
寄生在别人身上的。

注入的分工按方法划：chat 只补玩家那条聊天发送，agent 只补帧、物品与跳跃。两边对不属于自己的类返回
`null`，因此同一个类只会被改写一次，两个 jar 以任意顺序加载都成立。

Two prefixes injected into the same method means two owners for one message: whoever is injected first
wins, the order is not controllable, and the message may reach the server as ordinary chat. One
listener decides intercept-vs-pass; plugins only implement their own command.

The hook belongs to that listener as well. This plugin ships its own `runNative()` +
`transformBytes(...)`, and the payload arms the class-file hook for every jar that offers the
contract — so slash commands work with the overlay agent disabled. That is a precondition for the
rule above, not a bonus: a "single listener" that needs another plugin in order to receive a message
is not single, it is a passenger. The split is by method, and both jars answer `null` for classes
that are not theirs, so no class is ever rewritten twice.

### 12.2 接入方式 / How to Plug In

实现 `ChatCommand`，在启动时交给路由器。`owner` 用插件的 id，冲突提示和注销都靠它。

```java
package com.example.stamina;

import com.bridger.compat.chat.ChatCommand;
import com.bridger.compat.chat.ChatReply;
import com.bridger.compat.chat.ChatRouter;
import com.bridger.compat.chat.Routers;

public final class StaminaCommand implements ChatCommand {
   @Override
   public String name() {
      return "stam";                 // /stam
   }

   @Override
   public String[] aliases() {
      return new String[] {"stamina"};   // /stamina 等价；没有就返回空数组
   }

   @Override
   public boolean handle(String raw, String[] args, ChatReply reply) {
      if (args.length == 0) {
         reply.line("\u00a7e/stam <on|off>");
         return true;                // 已处理：这条消息不会发到服务器
      }
      boolean on = "on".equalsIgnoreCase(args[0]);
      Stamina.setEnabled(on);
      reply.line("\u00a7aStamina " + (on ? "on" : "off"));
      return true;
   }

   /** 在 agentmain / runNative 里调一次。 */
   public static void install() {
      ChatRouter router = Routers.find();
      if (router == null) {
         return;                      // chat-commands 没启用：你的指令自动不可用，别自己兜底去钩聊天
      }
      if (!router.register("stamina", new StaminaCommand())) {
         // 名字被别人占了。路由器已经记了一条冲突；这里只决定自己要怎么退化。
      }
   }
}
```

- `ChatCommand` / `ChatReply` / `ChatRouter` 都在 **agent jar 的 core 包**里（`com.bridger.compat.chat`），
  编译时用 `compileOnly` 依赖 core 即可，**不要**把这三个类打进你自己的 jar。
- 运行时用 `Routers.find()` 取路由器，**不要** `new CommandRouter()`、也不要 `Class.forName` 到实现类：
  实现在 chat-commands 的 jar 里，插件被禁用时它根本不存在。
- 第一次需要时再注册也合法（`Routers.find()` 可以反复调），但推荐在启动入口注册一次，
  这样 `agent.log` 里能看到"谁注册了什么"。

The three interfaces live in the agent jar (`com.bridger.compat.chat`); depend on core as
`compileOnly` and never shade them. Reach the router through `Routers.find()` only.

### 12.3 匹配规则 / Matching

| 规则 | 说明 |
|---|---|
| 触发条件 | 消息以 `/` 开头，且第一个空白之前的部分（去掉 `/`）与某个名字相等 |
| 大小写 | 不敏感：`/STAM`、`/Stam`、`/stam` 一样 |
| 别名 | `aliases()` 里的每一项与主名等价，权重相同 |
| 参数 | `args` 是主名之后的 token，已按空白切好；`args[0]` 不是指令名 |
| 未命中 | 路由器返回 `false`，消息**原样**发往服务器——不吞、不改、不加前缀 |
| 返回值 | `handle` 返回 `true` = 已处理（消息不发出去）；`false` = 交给服务器（慎用） |

`raw` 是玩家输入的整行（含 `/`），需要自己再解析时用它；`args` 是为了省掉每个人都写一遍 `split`。

### 12.4 注册、注销与冲突 / Registration, Removal, Conflicts

| 操作 | 行为 |
|---|---|
| `register(owner, cmd)` 首次 | 占用主名与全部别名，成功返回 `true` |
| 同名再注册（不同 owner） | **先到先得**：后来者得到 `false`，路由器写一条 `WARN`，并把冲突记进 `conflicts()`；本次注册整体失败（不会出现"主名被占、别名抢到"的半吊子状态） |
| 同一 owner 再注册 | 视为**替换**：先撤掉该 owner 的全部旧名字再登记新的，幂等，重新注入不会堆重复 |
| `unregister(owner)` | 撤掉该 owner 的全部名字；没有可撤的返回 `false` |

冲突时**不要**自作主张去抢：把冲突写进自己的日志，让玩家看到谁的指令生效，比偷偷换个名字更好查。
命名建议：用插件 id 或它的短写（`stamina` → `/stam`），别用 `help`、`home`、`spawn` 这类通用词——
它们在别的插件、甚至服务器的指令系统里都极可能已经存在。

First registration wins; the loser gets `false`, a logged warning and an entry in `conflicts()`. The
whole registration is atomic — no half-claimed alias sets. Re-registering the same owner replaces.

### 12.5 禁止事项 / Prohibited

- 在 `EntityPlayerSP.sendChatMessage`（或任何客户端聊天方法）里注入自己的前缀
- 轮询聊天记录、读 `latest.log`、从 `ChatContainer` 里抠消息
- 自己拦截后不回复也不转发，让玩家以为指令生效了
- 在 `handle` 里抛异常指望上层兜住：路由器会吞掉异常并回一行错误，但你的指令等于失效了
- 把 `ChatCommand` / `ChatRouter` 打进自己的 jar（会和 agent 里的那份抢同一个类名）

### 12.6 调试 / Debugging

| 现象 | 先看这里 |
|---|---|
| 指令没反应，且消息照旧发到公屏 | 没注册上：`agent.log` 里没有 `chat: <owner> registered` 那行；或 chat-commands 插件被禁用 |
| 指令没反应，消息也没发出去 | 注册上了但 `handle` 返回了 `true` 却没回复；或另一条同名指令先占了名字 |
| `agent.log`: `chat: /x is already registered by y` | 命名冲突，换名字或让玩家禁用其中一个 |
| `agent.log`: `chat: /x threw: ...` | `handle` 抛了异常；路由器已吞掉并回了一行错误 |
| 所有指令都失效 | chat-commands 插件没加载：`Routers.find()` 返回 `null`。这是设计行为，不是 bug |
| 想知道哪些插件真的加载了 | 在游戏里打 `/plg`（见 §12.8）。它读运行时表而不是插件目录；少一个说明那个 jar 没挂上，去 `%LOCALAPPDATA%\BridgeTap\inject-native.log` 找对应的 `agent[i]` 行 |

**chat-commands 被禁用 = 所有聊天指令失效**（包括 `/bt`）。指令入口集中在一个可开关的插件里，
代价就是这个：想用指令，就得让它开着。

Disabling chat-commands disables every slash command, `/bt` included. That is the price of one
switchable owner for the chat box.

### 12.7 测试要求 / Tests

指令逻辑必须能脱离客户端测试：`ChatCommand` 里没有 Minecraft 类型，`ChatReply` 只是一个 `line(String)`。
提交前至少覆盖四类用例（本项目 `tests/run.sh` 的 `[21]` 组就是这么写的）：

1. 未命中不吞：`/unknown`、`hello`、空串都返回 `false`
2. 注册与别名：主名、别名、大小写、参数切分
3. 冲突：后来者被拒、先到者仍然生效、被拒的 `handle` 一次都没跑
4. 注销：注销后不再匹配，重复注销不报错

```java
CommandRouter router = CommandRouter.instance();          // 测试里可以直接拿单例
router.register("demo", new DemoCommand());
assertTrue(router.dispatch("/demo x", reply));
assertFalse(router.dispatch("/nope", reply));
router.unregister("demo");
```

### 12.8 `/plg`：当前真的加载了什么 / What Is Actually Loaded

`/plg` 是 chat-commands 自带的一条指令，不需要任何插件去注册。它打印的是**运行时表**，不是插件目录，
也不是启动快照：

```
/plg
[BridgeTap] 已加载插件：§e2
§71. §fBridgeTap §8v2.6.0
§72. §fChat Commands §8v2.6.0
```

这张表由 payload 在**每个 jar 挂上 bootstrap 搜索路径、入口类真的跑起来之后**填写
（`com.bridger.compat.PluginRegistry`）。所以：

| 事实 | 表里的表现 |
|---|---|
| 游戏起来后只注入了插件 A，之后又注入插件 B | 执行时刻两条都在。表是活的，不是开局那次注入的快照 |
| 某个插件被禁用 | 不在表里——没被部署，就没被挂载 |
| 插件目录里有 jar，但 `entry` 写错 / 类不是 Java 8 | **不在表里**。这条指令因此也是一个注入诊断：少一个，去 `inject-native.log` 里找对应的 `agent[i]` 行，那里写着为什么没挂上 |
| 同一个插件被重复注入（重开一局、重新点启动） | 仍然一行。部署出来的 jar 每次都是新文件名，表按描述符 `id` 去重，后写覆盖 |

插件作者不需要为此做任何事：表由注入器填，指令由 chat-commands 提供。**不要**为了"让 /plg 看见自己"
去写 `plugin.json` 之外的东西——`id` 与 `name` / `version` 都从描述符读，`id` 缺了就用 jar 文件名。

`/plg` 带参数时回一行用法，消息同样被吞掉（不会变成一条发到服务器的未知指令）。

`/plg` ships with chat-commands and needs no registration. It prints the **runtime** table filled by
the payload after each jar was appended to the bootstrap search path and its entry class actually ran —
not the plugin folder, not a start-up snapshot. A client injected twice lists both plugins at the
moment you type the command; a plugin whose `entry` is wrong or whose classes are not Java 8 is
**absent**, which makes this command a one-line injection diagnostic too. Reinjection keeps one row
per descriptor `id`.

## 13. 插件配置项 / Plugin Settings

一个插件要么没有配置，要么有一张**自己的**字段表。不存在"借别人的表"这回事。

A plugin either has no settings or its own field table. Borrowing another plugin's table is not a
thing this launcher does.

### 13.1 两张表，一条判定线 / Two Tables, One Rule

| 插件 | 设置区显示什么 | 配置存在哪 |
|---|---|---|
| `entry` **恰好**是 `com.bridger.compat.agent.Bootstrap` | BridgeTap 的内置表（HUD、配色、采样偏移…） | 游戏客户端的 `config/bridgetap.properties` |
| 其他插件，声明了 `settings` | 它自己声明的那些控件 | `<插件目录>/config.properties` |
| 其他插件，没声明 `settings` | 没有设置区 | — |

判定只看入口类，**不看 `id`**。`id` 用户可见、fork 可能改名，入口类才是真正在跑的那个。
这条规则的存在意义是：内置 agent 的那二十行控件绝不能出现在别人的插件页上。

The rule keys on the entry class, never on `id`. That is what keeps the built-in agent's twenty
controls from showing up on somebody else's plugin page.

### 13.2 声明格式 / Declaring Fields

`plugin.json` 里加一个 `settings` 数组。每一项是一个控件：

| 键 | 类型 | 说明 |
|---|---|---|
| `key` | string | **必填**，写进 properties 的键名。同一插件内不能重复 |
| `type` | string | **必填**，`switch` / `number` / `text` / `select` 之一。其他值整项丢弃 |
| `label` | string \| object | 控件名称。字符串是单一语言；对象是 `{ "zh-CN": "延迟", "en": "Delay" }` |
| `hint` | string \| object | 名称下面那行灰字，可省略 |
| `defaultValue` | string | 文件里还没有这个键时用的值。省略则按类型取（switch→`true`，number→`min`，select→第一项，text→空串） |
| `min` / `max` / `step` | number | 仅 `number`。缺失时按 `0` / `min` / `1`；写入时按 `min..max` 夹紧，按 `step` 取整 |
| `unit` | string | 仅 `number`，右侧灰字（`ms`、`%`） |
| `options` | object[] | 仅 `select`，`{ value, label }`。空数组会让整项被丢弃——空下拉框比没有这一行更糟 |
| `maxLength` | number | 仅 `text`，默认 64，上限 200 |
| `placeholder` | string \| object | 仅 `text`，输入框空着时的灰字 |

完整示例（一个真实够用的插件描述符）：

```json
{
  "id": "autoswitch",
  "name": "AutoSwitch",
  "version": "1.0.1",
  "clients": ["blc", "lc"],
  "entry": "com.example.autoswitch.Agent",
  "settings": [
    { "key": "enabled", "type": "switch", "label": { "zh-CN": "自动切换", "en": "Auto switch" },
      "defaultValue": "true" },
    { "key": "delay", "type": "number", "label": { "zh-CN": "延迟", "en": "Delay" },
      "min": 0, "max": 1000, "step": 10, "unit": "ms", "defaultValue": "200",
      "hint": { "zh-CN": "关掉界面后多久生效", "en": "How long after the screen closes" } },
    { "key": "mode", "type": "select", "label": { "zh-CN": "模式", "en": "Mode" },
      "options": [
        { "value": "fast", "label": { "zh-CN": "快速", "en": "Fast" } },
        { "value": "safe", "label": { "zh-CN": "安全", "en": "Safe" } }
      ],
      "defaultValue": "fast" }
  ]
}
```

**多语言由插件自己带**：插件没法往启动器的语言包加键，所以 `label` / `hint` / `options[].label`
接受对象形式，渲染时按当前语言取——完全匹配 → 主语言子标签（`zh-CN` ↔ `zh`）→ 语言包默认语言
→ 第一项。只写字符串也可以，那就是所有语言都显示这一句。

Third-party plugins carry their own copy. A locale map is resolved at paint time: exact tag, then the
primary subtag, then the pack's default, then the first entry.

### 13.3 文件在哪 / Where the File Lives

```
%LOCALAPPDATA%\BridgeTap\plugin\<id>\config.properties
```

就在插件自己的目录里，不在游戏客户端的 `config/` 下。理由：一个不是内置 agent 的插件没有理由往
Minecraft 安装目录写东西，而且它很可能压根没在跑客户端。这个目录是启动器唯一保证归它的地方。

插件在游戏里要读自己的配置，路径是确定的：

```java
// id 就是 plugin.json 里的那个 id（会被规范化成安全目录名）
Path file = Paths.get(System.getenv("LOCALAPPDATA"),
    "BridgeTap", "plugin", "<id>", "config.properties");
Properties props = new Properties();
try (Reader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
    props.load(reader);
}
boolean on = !"false".equals(props.getProperty("enabled", "true"));
```

文件由启动器在**第一次改动时**写出来，写的时候先把所有声明的 `defaultValue` 铺满，所以文件一旦
存在就是完整的，不会出现"改了一半"的中间态。插件读不到文件时用自己代码里的默认值，别把"没有文件"
当错误。

The launcher writes the file on the first change, complete with every declared default. A plugin that
finds no file should fall back to its own defaults, not treat it as an error.

### 13.4 校验与降级 / Validation and Degradation

写坏的字段**整项丢弃**，不修成某个意外的样子：

| 写错的地方 | 结果 |
|---|---|
| `type` 不在四种之内 | 丢 |
| 同一个 `key` 出现两次 | 保留第一个 |
| `select` 的 `options` 为空 | 丢（空下拉框没法用） |
| `number` 的 `max` 小于 `min` | 对调，仍保留 |
| `label` 缺失 | 用 `key` 当名称 |
| `settings` 不是数组 | 当成"没有配置项" |

丢弃不会让整个插件失效——其余字段照常渲染。这样一次手误的代价是一个控件看不见，而不是整个设置页
打不开。

A bad entry is dropped whole, never repaired into something surprising. One typo costs one control,
not the whole page.

### 13.5 测试 / Tests

`ChatCommand` 之外，配置项也要能脱离界面测。本项目 `tests/test-plugin-config.cjs` 覆盖这些点，
新插件提交前至少自查同样几条：

1. `normaliseDescriptor()` 之后 `settings` 还在，且非法项被丢掉
2. 读出来的是自己的键，不是别的插件的
3. 声明了 `defaultValue` 的字段，首次读取就用它
4. 写入后 `config.properties` 出现在插件目录里，且读回来一致
5. 未知键被忽略、数值被夹紧
6. 没声明字段的插件拒绝写入

```js
const d = plugins.normaliseDescriptor({ name: 'X', version: '1.0.0', settings: [...] });
const read = settings.readPluginSettings({ id: 'x', dir, bridgeTap: false, settings: d.value.settings });
assert.deepEqual(read.fields.map((f) => f.key), ['enabled', 'delay']);
```

---

## 14. 常见问题与避坑指南 / Pitfalls and Lessons

这一章是一次真实开发的复盘，不是 API 参考。每一条都是**已经踩过、能复现**的坑，按
「现象 → 根因 → 处理」写，末尾注明它属于哪一节的开发环节。新接手的开发者建议先通读本章再动手：
它覆盖的正是那些"代码看起来完全正确、跑起来毫无反应"的情形。

> 本章条目来自一个第三方 agent 插件（`autoswitch`）在启动器 1.4.x + 内置 agent 2.6.0 上的
> 完整开发过程。提到具体文件名的地方，都能在那个仓库的源码与 `docs/` 里找到对照实现。

### 14.1 描述符、打包与语言包

#### 14.1.1 `-source 8 -target 8` 编出来的不是 Java 8

- **现象**：本机跑得好好的，换到 1.8.9 客户端启动就 `NoSuchMethodError` / `NoClassDefFoundError`，
  堆栈指向一个你压根没调用过的 JDK 新 API。
- **根因**：`-source/-target` 只改字节码版本号，**不改可用的 API 快照**。用 JDK 17 编，符号表还是 17 的，
  `List.of`、`String.isBlank` 之类照样编得过，产物是"major 52 + 17 的 API"，比 major 61 更难查。
- **处理**：只用 `javac --release 8`，它把 bootclasspath 钉到 8 的签名上，用了新 API 当场报错。
  构建脚本再加一道产物扫描（所有 class major ≤ 52），见 §11.6。
- **关联**：§11.2 / §11.6

#### 14.1.2 compileOnly 依赖被打进 jar

- **现象**：装上插件后启动即 `LinkageError` / `ClassCastException`，或者某个 `instanceof` 永远为 false。
- **根因**：`com.bridger.compat.*` 已经在 agent jar 的 bootstrap 路径上，你把自己的副本也打进去，
  同一个类名在两个加载器里是两个**不同的类型**，接口转型必然失败。
- **处理**：这类依赖只上编译期 classpath，构建脚本显式检查产物里没有 `com/bridger/` 条目：

  ```python
  shaded = [n for n in zipfile.ZipFile(jar).namelist() if n.startswith("com/bridger/")]
  assert not shaded, shaded
  ```

- **关联**：§11.5 / §12.2

#### 14.1.3 语言包与内置表漂移

- **现象**：游戏里显示的是 `chat.help.status` 这种键名，不是文案。
- **根因**：`lang/*.properties` 改了，`Lang.BUILTIN_*` 的镜像没跟着改；或两套包键集合不一致，
  回退到内置表时命中一个不存在的键。
- **处理**：把"键集合一致 + 值逐字一致"做成发布前断言（§10.5 第一条），不要靠肉眼。
  改文案时三处一起改：`en.properties`、`zh_CN.properties`、`BUILTIN_EN/ZH`。
- **关联**：§10.1 / §10.5

#### 14.1.4 测试跑的是上一版 jar

- **现象**：改了代码、重新构建、跑验证脚本，行为一点没变。
- **根因**：`dist/` 里同时躺着 `Foo-1.1.1.jar` 与 `Foo-1.1.2.jar`，脚本用 `ls Foo-*.jar | head -1`
  取到字典序更小的旧包。
- **处理**：打包前清掉同前缀旧产物；验证脚本按 `plugin.json` 的 `version` 拼文件名，不要用通配符取第一个。
- **关联**：§8.1 / §11.6

### 14.2 入口、类加载与"我在哪"

#### 14.2.1 bootstrap 加载的类没有 ProtectionDomain

- **现象**：插件读不到配置、也写不进文件，日志里 `config=(none)`，功能全部跑在默认值上。
- **根因**：payload 用 `AddToBootstrapClassLoaderSearch` 挂 jar，你的类由 bootstrap 加载。
  bootstrap 类**没有** `ProtectionDomain`，`getProtectionDomain().getCodeSource()` 恒为 null。
  任何"从 jar 位置推自己目录"的写法在这条通道上必死。
- **处理**：不要问"我在哪"，直接按 §13.3 的契约取路径（`%LOCALAPPDATA%\BridgeTap\plugin\<id>`）。
  需要调试就在最前面加一个环境变量覆盖，但不要用它当正式身份来源。
- **关联**：§5.1 / §13.3

#### 14.2.2 `BT_AGENT_JAR` 只活在注入器进程里

- **现象**：本地能取到，正式通道取不到；或者取到的目录里根本没有配置文件。
- **根因**：这个变量是启动器 spawn 注入器时设的，用来告诉注入器"这次装的是哪个 jar"，
  **不会**被 payload 塞进目标 JVM 的环境变量。而 payload 每次还会把 jar 拷成
  `inject\bridgetap-agent-<stamp>-<i>.jar` 再挂——就算拿到了，也指不到插件目录。
- **处理**：把 `BT_AGENT_JAR` 当调试手段，不当身份来源。身份来源只有描述符 `id`。
- **关联**：§2.1 / §5.1

#### 14.2.3 插件目录 ≠ 部署副本目录

- **现象**：`%LOCALAPPDATA%\BridgeTap\inject\config.properties` 出现了，但启动器里的开关毫无作用。
- **根因**：`inject\` 是"这次启动冻结下来的副本"，每次换名字；插件目录才是启动器唯一保证归你的地方。
  配置写进 `inject\`，等于两个进程各写各的，永远对不上。
- **处理**：配置、`data/`、stop 文件全部以插件目录为根。验收判据：日志里 `config=` 必须指向
  `...\plugin\<id>\config.properties`。
- **关联**：§5.1 / §13.3

#### 14.2.4 不要实现 `agentmain(String, Instrumentation)`

- **现象**：方法写了、断点也打上了，永远不进来。
- **根因**：这条通道没有 `Instrumentation` 可交（绕开 attach API 正是它存在的理由），
  传 null 只会在更晚的地方炸。payload 只找 `agentmain(String)` 或 `runNative()`。
- **处理**：入口留一个 `static void agentmain(String)`。需要 IDE 调试就另写 `premain`，
  但别指望 native 通道会调它。
- **关联**：§4.2

### 14.3 配置读写与热重载

#### 14.3.1 只比 mtime 的轮询会永久错过改动

- **现象**：启动器里改了值，游戏里一直是旧值；重启客户端又正常。
- **根因**：mtime 只到毫秒。启动器整文件重写，同一毫秒内的两次写、或保留时间戳的写，时间戳一模一样，
  `if (m == stamp) return false;` 之后**再也不会**重读。
- **处理**：比**文件内容**，不比时间戳。文件几百字节，每轮读一遍的代价可以忽略：

  ```java
  byte[] data = readBytes(file);
  if (Arrays.equals(lastBytes, data)) return false;
  lastBytes = data;
  apply(data);
  ```

  同一场景 A/B：只比时间的实现 `reloaded=false`，比内容的实现能拿到新值。
- **关联**：§13.3 / §5.2

#### 14.3.2 查询路径不能只依赖后台轮询

- **现象**：刚改完立刻查状态，看到的还是旧值，等半秒再查才对。
- **根因**：状态来自内存镜像，镜像靠后台线程更新；线程卡住、还没跑到、或刚被重载打断，查询就读到旧的。
- **处理**：查询前强制对齐一次磁盘（`refresh()`），后台轮询只负责"让引擎及时改变行为"。
  两条路都要有，缺一条就会出现"界面显示的和实际跑的不一样"。
- **关联**：§13.3 / §12.3

#### 14.3.3 自己写回的内容被自己当成外部改动

- **现象**：日志每 50ms 刷一条 `config reloaded`，引擎反复 reset。
- **根因**：写完文件后没更新"我已经看到的内容"缓存，下一轮轮询发现"文件变了"，再 reload，来回刷。
- **处理**：写入成功后把写出去的字节记进缓存（`lastBytes = bytes`），内容真的不同才 reload。
- **关联**：§13.3

#### 14.3.4 启动器不会删你删掉的键

- **现象**：设置页早就没有"冻结后自动恢复"这一项了，`config.properties` 里 `stallResetTicks=0` 一直躺着。
- **根因**：启动器只重写它认识的字段，未知键原样保留——这为了保护别的插件，但也意味着
  **退休的键要插件自己清**。
- **处理**：保存时显式移除本插件已删除的键，或在升级说明里让用户删一次文件。
- **关联**：§13.2 / §13.4

#### 14.3.5 properties 值里不要出现 `=`、`:` 和换行

- **现象**：改完某项，读回来是半截。
- **根因**：启动器按行读、按第一个 `=` 或 `:` 切。值里带分隔符，键值就错位。
- **处理**：写入前把值里的 `=` `:` `\r` `\n` 换成空格；结构化数据用逗号分隔的标量列表。
- **关联**：§13.2

### 14.4 反射对接客户端

#### 14.4.1 同名同参数个数的重载：按"名字 + 个数"取方法必炸

- **现象**：注入成功、指令能用、配置能改，**唯独核心功能一次都不触发**，日志里一个红字都没有。
- **根因**：`Minecraft` 有两个 `addScheduledTask`——`(Callable)` 与 `(Runnable)`，名字和参数个数完全一样。
  按"名字 + 参数个数"遍历 `getDeclaredMethods()`，先命中哪个看 JVM 心情；选中 `Callable` 再传
  `Runnable`，`invoke` 抛 `IllegalArgumentException`。异常落在循环的 `catch (Throwable)` 里被吞掉，
  任务永远进不了主线程队列。
- **处理**：三重保险 ——
  ① 按**参数类型**取方法，不按个数；
  ② 投递前检查参数类型，拿到 `Callable` 版就包一层 `Executors.callable(task)`；
  ③ 兜底 catch 必须写日志（见 14.4.2）。
- **关联**：§5.1 / §6.2

#### 14.4.2 静默 catch 会把"没生效"伪装成"没触发"

- **现象**：功能不动，日志干净，重启无效，看起来像"触发条件写错了"。
- **根因**：`catch (Throwable ignored) {}` 吃掉了调度/反射异常。上一条坑就是这么被藏了整整一个版本。
- **处理**：所有 catch 至少记一行（前 N 次即可，别刷屏）。判断"是不是被吞了"的技巧：
  看输出线程名——本该在主线程执行的动作却出现在 IO 线程上，就说明调度失败了。
- **关联**：§6.2 / §6.3

#### 14.4.3 别照映射文件名猜成员名

- **现象**：反射全部落空，`bound:` 行里一堆成员缺失。
- **根因**：按 SRG（`field_71439_g`）猜，实际运行时是 MCP 名（`thePlayer`）；客户端的类名已脱混淆。
  映射文件里两套都在，光看文件名分不出运行时用哪套。
- **处理**：`javap -p` 直接读那个版本实际加载的 class；或者读日志里 agent 打印的成员表。
  候选顺序留成 MCP → SRG → obf，别只留一个。
- **关联**：§5.1

#### 14.4.4 private 方法不能直接调

- **现象**：编译不过，或运行期 `IllegalAccessException`。
- **根因**：同一个逻辑成员在不同包里可见性不同（例：`PlayerControllerMP.syncCurrentPlayItem()`
  在 1.8.9 里是 private，而 MCP 名字看着像 public）。
- **处理**：反射 `setAccessible(true)`；同时准备一条不依赖该方法的退路（例：直接发等价封包），
  并在测试里把两条路各跑一遍。
- **关联**：§5.1

### 14.5 聊天指令

#### 14.5.1 自己钩聊天 = 跟别人抢同一条消息

- **现象**：两个插件同时装，指令时灵时不灵；或同一条消息被处理两次。
- **根因**：谁先注入谁先拿到消息，顺序不可控（§12.1 讲的就是这件事）。
- **处理**：只向 chat-commands 注册 `ChatCommand`，不碰 `sendChatMessage`、不碰 netty 出站管线。
- **关联**：§12.1 / §12.2

#### 14.5.2 core 类缺席时，链接失败会连累主功能

- **现象**：只启用自己一个插件时，整个插件起不来——连不依赖聊天的那部分功能也一起没了。
- **根因**：`import com.bridger.compat.chat.ChatRouter` 会让类在**验证期**就去解析那个类型。
  用户没开 chat-commands、core 又不在，`NoClassDefFoundError` 直接把入口类干掉。
- **处理**：把所有对 `com.bridger.compat.*` 的引用收进一个桥接类，入口只调它并 `catch (Throwable)`。
  实测：没有 core 时日志一行 `chat: interface unavailable`，主功能照常跑。
- **关联**：§12.2 / §12.6

#### 14.5.3 指令回调在客户端聊天线程

- **现象**：偶发 `ConcurrentModificationException`、渲染错乱，或"改完的状态过一会儿又被改回去"。
- **根因**：`dispatch` 在客户端聊天线程上被调用，而你可能在后台线程同时读写同一份状态。
- **处理**：`handle` 里只做轻量同步操作（改内存值、写文件、交给 `reply`）；重活丢回主线程。
- **关联**：§12.4

#### 14.5.4 `ChatCommand` 里不要出现 Minecraft 类型

- **现象**：指令逻辑没法单测，只能开客户端手点。
- **根因**：接口本身不认识客户端，你却把 `Minecraft` 塞进了实现。
- **处理**：定义一个不依赖游戏的宿主接口（开关、状态串、重载），实现放在入口类里。
  整条指令逻辑就能用一个假 `ChatReply` 收行，脱离客户端跑断言。
- **关联**：§12.7

### 14.6 Java 语言陷阱

#### 14.6.1 匿名类里的同名方法调用 = 无限递归

- **现象**：一执行某个指令就 `StackOverflowError`，而且**前一行已经正常输出**。
- **根因**：匿名内部类实现了 `statusDetail()`，方法体里又写 `statusDetail()` 想调外部类的静态方法。
  无参同名调用优先解析到**最内层那个类**，也就是它自己。
- **处理**：改名（`statusDetailText()`），或一律写全限定名 `Outer.statusDetail()`。
  凡是在匿名类/内部类里调外部同名方法，都按这个规矩来。
- **关联**：§12.4 / §12.7

### 14.7 测试与验证

#### 14.7.1 只在"平铺目录"里测，路径类 bug 永远测不出来

- **现象**：本地全绿，一上线就"配置不生效"。
- **根因**：测试把 jar 和 `config.properties` 放在同一个临时目录里，恰好等价于那条（错的）
  "从 jar 位置推目录"路径；真实布局是插件目录与 `inject\` 副本分开。
- **处理**：集成测试按真实布局铺——插件目录 `<LOCALAPPDATA>\BridgeTap\plugin\<id>\`，
  jar 副本另放一处，启动前断言日志里的 `config=` 指向插件目录。
- **关联**：§8.2 / §9.1

#### 14.7.2 日志是唯一判据，别靠猜

- **现象**：功能"看起来没生效"，于是改了半天代码。
- **根因**：没有先确认"插件加载了哪份配置、绑定了哪些成员、有没有异常"。
- **处理**：先看三行再动手 ——
  ① `agent start; ... config=<路径>` → 路径对不对；
  ② `bound: ...` → 反射成员是否全部命中（缺哪个就是哪个名字错了）；
  ③ `chat: registered ...` → 指令有没有挂上，没有就去看 `chat: no router`。
  这三行齐了，绝大部分问题不用读代码。
- **关联**：§6.2 / §6.3

#### 14.7.3 改代码必须重启客户端；jar 在运行期被锁

- **现象**：换了 jar 还是旧行为；或重新构建时报"文件被占用"。
- **根因**：类一旦被加载就不会被替换（重新注入只是再走一遍入口，静态量还是旧的）；
  JVM 加载过的 jar 在 Windows 上被锁住。
- **处理**：验证一律"关客户端 → 换 jar → 重开"；构建失败先检查是不是客户端还开着。
  想快速迭代就把配置热重载做扎实（14.3），别指望热替换代码。
- **关联**：§4.2 / §8.1

### 14.8 诊断速查

| 症状 | 先看哪里 | 多半是什么 |
|---|---|---|
| 功能完全不动，日志干净 | 有没有 `loop error` / `main-thread scheduling failed` | 反射调度被吞（14.4.1） |
| 配置改了不生效 | `agent start` 行的 `config=` | 路径错（14.2.1 / 14.2.3） |
| 配置生效但很慢 | 轮询是不是只比 mtime | 换内容比对（14.3.1） |
| 指令没反应、消息上了公屏 | 有没有 `chat: registered` | 没注册上（14.5.1 / 14.5.2） |
| 指令报 `StackOverflowError` | 指令实现里有没有同名自调用 | 14.6.1 |
| 客户端启动即 `LinkageError` | jar 里有没有 `com/bridger/` | 14.1.2 |
| 文案显示成键名 | 两套语言包 + BUILTIN 是否漂移 | 14.1.3 |
| `/plg` 少一项但功能正常 | `inject-native.log` 的 `agent[i]` / `registry:` 行 | 见下 |

关于 `/plg` 少一项：payload 把插件上报给 `PluginRegistry` 是**在 attach 当时做一次、不重试**的，
而 `PluginRegistry` 本身住在承载 core 的 jar 里，只有它已经在 bootstrap 搜索路径上时才可达。
所以当某个插件排在"承载 core 的 jar"之前时，那一次上报可能被丢弃，而插件本身已经正常运行
（功能、指令都在）。这解释了"功能正常但列表里没有"的现象。排查顺序：
① 看 `inject-native.log` 里有没有 `registry: PluginRegistry unreachable`；
② 再注入一次，若列表补齐，就说明是那一轮的时机问题。
（这一条的触发顺序尚未在本地复现成定论，写在这里是为了让下一个人少走一遍。）
