# Xelun 插件开发规范 v2.1

本文件为简体中文全文。英文全文在本文件后半部分，两者内容等价，互不交叉。

This document contains the full text in Simplified Chinese. The full text in English is provided in the latter part of the document; the two versions are equivalent in content and do not overlap.

适用版本：启动器 1.2.4+，描述符 `formatVersion 1`

\---

## 本版说明

v2.0 是一次重写，不是增补。相对 v1.1 的变化有三类：

**结构重排。** 依赖与版本要求原来是第 15 章，与描述符（第 3 章）隔了十一章。它本质上是描述符的一部分，v2.0 把它提到第 4 章，紧跟描述符；生命周期、入口、错误、调试顺势后移；发布与拖拽安装相邻；避坑指南保持压轴。

**中英分篇。** v1.0 与 v1.1 是逐段中文后接英文摘要的混排，读起来要在两种语言之间来回跳。v2.0 拆成两篇完整全文：中文在前，英文在后，各自从标题读到附录。

**内容补齐。** v1.1 引入的三项声明（`javaVersion` / `launcherVersion` / `requires`）在 v2.0 里合并为一章讲完——声明、展示、门禁、级联、测试，不再分散在三处。同时补了 v1.1 遗漏的两条避坑（声明写高、只测顺利路径）。

v1.0 与 v1.1 的全部技术内容在 v2.0 中一条未删。删掉的只有重复段落与过时的版本说明。

\---

## 目录

**第一部分 · 基础**

1. [概述](#1-概述)
2. [架构与目录](#2-架构与目录)
3. [描述符](#3-描述符)
4. [依赖与版本要求](#4-依赖与版本要求)

**第二部分 · 运行时**

5. [生命周期](#5-生命周期)
6. [入口点与 API 边界](#6-入口点与-api-边界)
7. [错误处理与日志](#7-错误处理与日志)
8. [调试](#8-调试)

**第三部分 · 开发细则**

9. [Java 版本](#9-java-版本)
10. [国际化](#10-国际化)
11. [聊天框指令](#11-聊天框指令)
12. [插件配置项](#12-插件配置项)

**第四部分 · 分发**

13. [发布](#13-发布)
14. [拖拽安装的边界行为](#14-拖拽安装的边界行为)

**第五部分 · 经验**

15. [避坑指南](#15-避坑指南)

\---

# 第一部分 · 基础

## 1\. 概述

### 1.1 一个插件是什么

一个插件就是**一个自带描述符的 jar**。没有安装脚本，没有注册表项，没有全局配置——启动器把 jar 放进一个以插件 id 命名的目录，之后这个目录就是它的全部。

### 1.2 三条硬约束

1. **jar 根目录必须有 `plugin.json`**。没有它，启动器把这个文件当成"不是插件"直接拒绝，一个字节都不会写进插件库。
2. **插件必须自包含**。jar 里该有的一切（类、资源、原生库）都得在 jar 里。描述符中的 `depends` 是保留字段、`requires` 是声明字段，两者都不会替你把别人的 jar 装进来（见 §4）。
3. **插件只写自己的目录**。插件目录之外的任何写入都视为违约（见 §6.5）。

### 1.3 适用范围

本规范描述的是**第三方插件**与**内置 agent**共用的那一套机制。内置 agent 只在两处特殊：它由启动器播种而不是用户拖入（§5.3），并且只有它能拿到 BridgeTap 的专属配置项（§12.1）。其余全部相同。

规范里写"必须"的地方是验收项；写"推荐"的地方是经验。两者在措辞上是分开的，不要混读。

\---

## 2\. 架构与目录

### 2.1 从拖拽到 JVM

```
①  用户拖入 foo.jar
        │  renderer: ui/drag-drop.js（状态机）→ importPlugin(path)
        ▼
②  主进程 plugins.inspectJar(path)          只读：是不是文件 / 是不是 jar / 大小 / 描述符能不能解析
        │   → 通过才弹确认框（名称、版本、客户端、大小、是否替换、前置是否齐全）
        ▼
③  主进程 plugins.importPlugin(path, onProgress)
        │   0.05 校验 → 0.10..0.90 流式复制 → 0.94 写描述符副本 → 1.00 完成
        ▼
④  %LOCALAPPDATA%\Xelun\plugin\<id>\
        │   foo.jar  plugin.json  state.json  logs\plugin.log  data\
        ▼
⑤  用户打开开关
        │  plugins.setEnabled(id, true) → 过 §4.7 的三道门禁
        ▼
⑥  用户点「启动」
        │  plugins.activeAgentJar() 挑出第一个 enabled && runtime==='agent' && 未损坏的插件
        ▼
⑦  启动器 spawn 注入器：inject.exe --pid <pid>
        │  注入器按每个插件的 state.json 自己挑启用的，把 jar 复制进 inject\，
        │  并写 bootstrap.ini 的 agent= / entry= / id= 三行
        ▼
⑧  payload 按该路径 AddToBootstrapClassLoaderSearch，然后 attach 到客户端 JVM
```

第 ⑤ 步是 v1.1 起新增的一环，也是它与 v1.0 流程的唯一结构差别：**启用不再是一次无条件的写盘**，它要过前置与版本判定（§4.7）。

**为什么由注入器自己去挑，而不是启动器把 jar 路径递给它**：`bootstrap.ini` 的 `agent=` 通道本来就存在，注入器按 `state.json` 决定带哪几个 jar 也就顺手。启动器只负责 `--pid`，两边不会对"谁启用了"各有一套说法。

### 2.2 磁盘布局

```
%LOCALAPPDATA%\Xelun\plugin\
└─ bridgetap\                         ← 目录名 = safeId(descriptor.id)
   ├─ BridgeTap-2.6.0.jar             插件本体（一个目录只允许一个 jar）
   ├─ plugin.json                     描述符副本 + source 指纹（启动器写，不要手改）
   ├─ state.json                      enabled / importedAt / source
   ├─ version.txt                     内置插件播种用（第三方插件没有这个文件）
   ├─ logs\plugin.log                 启动器替插件记的流水
   └─ data\                           插件自己的文件，启动器不碰
```

`inject.exe` 不读别的，只读这个目录（`plugin.json` 的 `entry`、`state.json` 的 `enabled`、以及目录里那一个 `\*.jar`）。每次注入都把 jar 拷成 `%LOCALAPPDATA%\Xelun\inject\bridgetap-agent-<时间戳>-<序号>.jar`，因为 JVM 加载过的 jar 会被锁住，同名文件第二次注入写不进去。

**配置不在插件目录里。** 插件的设置属于游戏，放在客户端自己的 `config/bridgetap.properties`，由启动器编辑、由 agent 运行时读取。一个 schema、一个文件、一个编辑入口——插件目录里再存一份，等于同一批数字有两个事实来源。

例外是第三方插件：它没有理由往 Minecraft 安装目录写东西，而且它很可能压根没在跑客户端。所以第三方插件的配置放在**它自己的目录**里，见 §12.3。

### 2.3 代码边界

|层|文件|规则|
|-|-|-|
|仓库 / store|`src/main/plugins.js`|只管文件：扫描、导入、开关、删除。不认识 DOM，不认识注入|
|注入 / inject|`src/main/inject/\*`|只接受一个 jar 路径，不关心它从哪来|
|界面 / ui|`src/renderer/scripts/ui/plugins-view.js`、`drag-drop.js`|只画，不碰文件系统。拖拽状态机**不访问 DOM**，靠注入的依赖驱动|
|契约 / contract|`src/shared/contract.js`|通道名的唯一来源，两端都不许硬编码字符串|

新增一个插件相关能力时，改动顺序固定：契约 → 主进程 → preload → 界面。少哪一步都会出现"界面点了没反应"或"通道名对不上"。

\---

## 3\. 描述符

### 3.1 位置与编码

* jar 内的**根路径** `plugin.json`（不是 `META-INF/` 里，不是子目录）
* UTF-8，不带 BOM
* 不支持注释、不支持尾逗号（标准 JSON）

### 3.2 字段

|字段|类型|必填|说明|
|-|-|-|-|
|`id`|string|否|缺省取 `name`。会被规范成安全目录名（去 `\/:\*?"<>\|` 和控制字符）。**发布后不要改**，它是目录名，改了就是另一个插件|
|`name`|string|**是**|显示名。空字符串会被拒绝|
|`version`|string|**是**|建议语义化版本。用于显示与"将被替换"提示|
|`clients`|string\[]|否|支持的客户端，取值 `blc` / `lc`。界面按 `blc` → `lc` 固定顺序画图标，**不按数组顺序**|
|`description`|string|否|一句话说明。只在插件详情页出现|
|`runtime`|string|否|默认 `agent`。目前只有 `agent` 会真的被注入|
|`entry`|string|否|入口类全名，**注入器按它启动插件**（`inject.exe` 把它写进 `bootstrap.ini` 的 `entry=`，payload 在目标 JVM 里解析这个类）。启动器另有用途：`entry` 恰好是 `com.bridger.compat.agent.Bootstrap` 的插件才被当成内置 agent，才会拿到 BridgeTap 的专属配置项，见 §12.1|
|`settings`|object\[]|否|插件自己的配置项声明。数组里每一项是一个控件，见 §12.2。空数组或省略表示"这个插件没有配置项"|
|`configSource`|string|否|默认 `client`（这个插件有配置区）。显式写 `"none"` 才表示"不要配置区"，即使声明了 `settings` 也不显示|
|`javaVersion`|number|**是**|本插件编译所用的**最高** JDK 版本。开发基准仍是 8，但必须把实际用的版本写出来，见 §9.9|
|`launcherVersion`|string|否|所需的最低启动器版本，形如 `">=2.0.1"`。不满足时插件无法启用，见 §4.7|
|`requires`|object|否|前置插件声明，分 `required` / `recommended` 两级，见 §4.2|
|`depends`|object|否|**保留字段**，只读不执行。新插件请用 `requires`，见 §4.4|
|`source`|string|—|**启动器写入**的 jar 指纹（`size:mtime`）。插件作者不要写，写了也会被覆盖|

### 3.3 最小示例

```json
{
  "id": "stamina",
  "name": "Stamina Bar",
  "version": "0.4.1",
  "clients": \["blc", "lc"],
  "description": "Draws a stamina ring next to the crosshair.",
  "runtime": "agent",
  "entry": "com.example.stamina.StaminaAgent",
  "configSource": "client",
  "javaVersion": 8,
  "launcherVersion": ">=1.2.4"
}
```

带前置与高版本 JDK 的完整示例见 §4.5。

### 3.4 校验与降级

`inspectJar()` 在写入任何东西之前按顺序检查，第一处不符就返回对应 `code`：

|code|触发条件|用户看到的提示（中文包）|
|-|-|-|
|`not-a-file`|路径为空、不是普通文件|选中的不是一个文件|
|`unreadable`|`statSync` / 读文件失败|读不了这个文件：…|
|`not-jar`|扩展名不是 `.jar`|只能安装 .jar 插件文件|
|`empty`|文件 0 字节（常见于杀软隔离）|这个文件是空的 · 常见于被杀毒软件隔离…|
|`too-large`|超过 `MAX\_PLUGIN\_BYTES`（64 MB）|插件文件超过 64 MB|
|`no-descriptor`|jar 里没有根路径的 `plugin.json`|这个 jar 里没有 plugin.json · 它不是 BridgeTap 插件|
|`bad-descriptor`|JSON 解析失败 / 没有 `name` / 没有 `version`|插件描述符有误：…|
|`failed`|复制或落盘失败|安装失败：…|

**描述符解析阶段的降级规则**（不拒绝导入，只在界面上少显示一行）：

|情况|处理|
|-|-|
|`javaVersion` 缺失|按 `8` 处理，卡片不显示 JDK 徽标。导入不失败——v1.0 时期的插件没有这一项|
|`javaVersion` 不是正整数|同上，按 `8` 处理|
|`requires` 结构不对（不是对象、某个 id 不是字符串）|丢掉整个 `requires`，插件照常安装，按"没有前置"处理|
|`launcherVersion` 写法无法解析|当作没有声明，不阻断启用|

**错误文案由界面负责**：主进程返回的是英文 `error`（给日志看）和一个稳定的 `code`；界面把 `code` 翻成用户语言（`plugin.err.<code>`）。新增错误分支时，两样都要给。

### 3.5 版本与替换

导入按 `id` 幂等。同 id 再导入一次就是**更新**：替换 jar、重写描述符副本，`state.json`（启用状态）、`data/`、`logs/` 原样保留。

`version` 只用于展示和确认框里的"将替换 vX"。**不做版本比较，也不阻止降级**——回滚就是再拖一次旧构建，这是有意的：插件作者调试时天天要来回切。

\---

## 4\. 依赖与版本要求

这一章讲三件事：插件怎么声明（§4.1–§4.5）、界面怎么展示（§4.6）、开关处怎么拦（§4.7–§4.9）。三者合起来才是完整机制。

三条原则先列出来，后面每条规则都是它们的展开：

1. **安装与启用是两件事。** 缺前置不阻止导入——用户需要先把它装上，才能看到那条提示、才知道该去装什么。把"装不上"和"用不了"分开，用户至少有一半的信息。
2. **必要前置只拦启用，不改别人的状态。** 关掉一个前置不会连带关掉依赖它的插件，只会把那些卡片标出来。自动级联关闭会让"我只是想临时关一下"变成"关了一排，还得一个个点回来"。
3. **提示要指名道姓。** toast 里必须有缺失前置的**显示名**，不能只说"缺少前置"——用户接下来要做的动作是去装那个东西，不给名字等于让他自己猜。

### 4.1 三项声明

|字段|声明什么|不满足时|
|-|-|-|
|`javaVersion`|本插件需要的最低 JVM 版本|**不拦截**，只在卡片上提示（§4.6）|
|`launcherVersion`|本插件需要的最低启动器版本|拦截启用，开关弹回（§4.7 ①）|
|`requires`|前置插件（必要 / 推荐两级）|必要缺失拦截启用；推荐缺失只提示（§4.7 ②③）|

三项里只有 `javaVersion` 不拦截。原因是启动器在 attach 之前拿不到客户端 JVM 的版本，attach 之后又已经来不及拒绝——具体论证见 §9.9.3。另外两项都能在启用那一刻判断完，所以它们是真的门禁。

### 4.2 前置的两级

```json
"requires": {
  "required": { "chat-commands": ">=1.0.0" },
  "recommended": { "bridgetap": ">=2.6.0" }
}
```

* `required`（必要前置）：缺了它，本插件**不能启用**。启用动作会被拒绝，开关弹回关闭。
* `recommended`（推荐前置）：缺了它，本插件照常启用，只是弹一条提示告诉用户"装上它体验更好"。
* 两级的值都是 `{ "<插件 id>": "<版本约束>" }`，与 `depends` 的写法一致。版本约束目前**只用于展示**，不做比较（理由同 §3.5：插件生态里天天回滚，卡版本只会挡住作者自己）。
* 键是**插件的 `id`**，不是显示名，也不是目录名——`id` 会被规范成目录名，用目录名当键在有人改了 `id` 之后就对不上了。
* 两级都可以省略，`requires` 整个也可以省略。

**为什么不用一个字段装两级。** `depends` 是一个扁平映射，只能表达"我需要谁"；而实际要区分"没有它我这插件就是个废件"和"有它更好，没有也能跑"。这两种情况在启动器里的处理完全不同——一个是弹回开关，一个是弹条提示——用同一个字段装不下。

### 4.3 三条语义约束

1. **不自举**：`required` / `recommended` 里出现自己的 `id`，这一项被忽略。自称前置的插件在启用时会等自己，那是一个死锁。
2. **不传递保证**：A 必要 B、B 必要 C，A 的 `required` 里只写 B 就够了。启动器会在启用 A 时把 B 的 `required` 一并展开（§4.8），但**作者不要依赖这一点去省掉声明**——用户也可能先把 B 单独关掉。
3. **不自动安装**：声明前置不会让启动器去下载或复制别人的 jar。它只影响"能不能启用"和"提示什么"。这与 §1.2 的第二条硬约束是同一件事：插件生态里没有仓库解析器，也没有依赖图求解器。

### 4.4 `depends` 的去留

* 仍然被读取，仍然不执行任何动作，仍然不阻止加载——与 v1.0 完全一致。
* 新插件请写 `requires`。同时写了 `depends` 和 `requires` 时，**只看 `requires`**，`depends` 被忽略（不合并、不取并集），这样"我删了一个前置"不会因为旧字段还在而废掉。
* `depends` 会在下一个描述符大版本里移除。移除前，它一直是"能读、不生效"。

### 4.5 完整示例

```json
{
  "id": "autogg",
  "name": "AutoGG",
  "version": "1.0.1",
  "clients": \["blc", "lc"],
  "entry": "com.example.autogg.Agent",
  "javaVersion": 17,
  "launcherVersion": ">=2.0.1",
  "requires": {
    "required": { "chat-commands": ">=2.6.0" },
    "recommended": { "bridgetap": ">=2.6.0" }
  },
  "settings": \[
    { "key": "enabled", "type": "switch",
      "label": { "zh-CN": "自动GG", "en": "AutoGG" },
      "defaultValue": "true" }
  ]
}
```

这个插件：编译用了 JDK 17（卡片会显示「Java 版本需 ≥17」）；要求启动器 ≥2.0.1；没有 chat-commands 就不能启用；没有 bridgetap 也能启用，但会提示一句。

### 4.6 展示

#### 4.6.1 插件卡片上的 JDK 徽标

描述符声明了 `javaVersion` 且**大于 8** 时，插件卡片显示一行提示：

```
Java 版本需 ≥17
```

Java 8 不显示徽标：它是基准，绝大多数插件都是 8，给每个卡片挂一行"需要 ≥8"只是噪音。所以规则是**只在高于基准时显示**，与实际门槛无关——门槛永远是声明的那个数字。

|声明|卡片|toast|
|-|-|-|
|缺失 / 非法|无徽标|无|
|`8`|无徽标|无|
|`17`|`Java 版本需 ≥17`|无|
|`21`|`Java 版本需 ≥21`|无|

徽标的位置与样式跟随现有卡片元信息行（与版本号同一行右侧，等宽字体，`--ink-3`），不新开一行。它是**提示，不是门禁**——卡片上显示它，开关照样能拨（原因见 §9.9.3）。

#### 4.6.2 插件详情页的前置区

显示两行，只在对应列表非空时出现：

```
必要前置   chat-commands
推荐前置   bridgetap
```

* 每一行只列**显示名**，不列版本约束（约束目前不参与判定，列出来只会让人以为它有用）。
* 已安装的前置用正常色；未安装的用 `--ink-3` 并在名字后加 `· 未安装`。
* 这一区不提供"一键安装"按钮：启动器没有下载能力，按钮点了也只能弹一个"请自行获取"，比没有按钮更糟。

### 4.7 启用门禁

用户在插件卡片上把开关拨到"开"，或在导入完成后点"启用"，都会走同一段判定。顺序固定，**第一处不满足就停在那里**：

```
① 启动器版本  launcherVersion      → 不满足：提示 + 弹回，结束
② 必要前置    requires.required    → 有缺失：提示 + 弹回，结束
③ 推荐前置    requires.recommended → 有缺失：提示，继续
④ 通过                             → 启用（并按 §4.8 级联启用必要前置）
```

#### ① 启动器版本不满足

```
toast：该插件需要启动器 v2.1.0 或更高版本，当前为 v2.0.1
开关：弹回关闭
```

这条排在最前，因为它会让插件**根本跑不起来**（缺的可能是一个桥接方法），比缺前置更硬。它也不提供"仍然启用"的选项——启用了也只会在运行时崩。

#### ② 必要前置缺失

```
toast：该插件需要前置 chat-commands，安装后方可启用
开关：弹回关闭
```

* 多个缺失时全部列出，用「、」分隔：`该插件需要前置 chat-commands、hud-core，安装后方可启用`。超过 3 个只列前 3 个，后面接 `等 4 个`——toast 一行放不下，而"有 4 个"这个信息比列全更重要。
* **"已安装"的判定**：插件目录存在、`state.json` 可读、目录里有且只有一个 jar。这与列表里"能显示出来"用的是同一个判据，不另起一套——两套判据迟早会出现"列表里有但提示说没装"。
* **"已启用"的判定**：`state.json.enabled === true`。导入后默认是**启用**的，所以正常情况下"装了"就等于"启用了"；用户手动关掉的才会落到 §4.8 的级联分支。
* 插件自身的 `state.json` 保持 `enabled: false`，不做乐观写入。开关的视觉状态在判定失败后由界面复位（不是"先置 true 再回滚"），这样即使进程在判定中途被杀，磁盘上也不会留下一个假的"已启用"。

#### ③ 推荐前置缺失

```
toast：该插件推荐安装前置 bridgetap
开关：保持开启，启用照常完成
```

* 只有提示，没有其它效果。文案里用"推荐安装"而不是"需要"，因为用户唯一的判断依据就是这两个词的区别。
* 多个缺失时同样用「、」连接、同样截断到 3 个。
* **不重复打扰**：同一次会话里同一个插件只提示一次。用户已经决定不管它了，每次拨开关都弹一遍只会让他学会无视所有 toast。

#### 安装完成后不自动启用

导入一个新插件时若它声明了必要前置而前置缺失，确认框里会写一行 `需要前置 chat-commands（未安装）`，导入照常完成，`state.json` 落到 `enabled: false`。用户看到卡片上的开关是关的，说明他需要先去解决前置——这比"装完自动打开、结果启动时才发现跑不起来"更早暴露问题。

### 4.8 级联启用

**必要前置已安装但没启用**时，用户启用本插件的那一刻，前置被一并打开：

```
用户启用 A
  → A.required = { B }
  → B 已安装、未启用
  → 启用 B（B 自己的门禁同样要过：B 的 launcherVersion、B 的 required）
      → 若 B 也依赖 C，继续向下
  → B 全部通过后，启用 A
```

四条规则：

1. **顺序是依赖序，不是字母序。** B 先于 A 启用；若 B 又依赖 C，则 C → B → A。实现上是一次深度优先展开，与文件系统顺序无关。
2. **任一层失败，整次启用失败。** C 缺前置导致 B 起不来，那么 A 也不启用，开关全部弹回，toast 说明**最外层**的原因：`该插件需要前置 B，而 B 无法启用（缺少 C）`。不做"起得来几个算几个"——半启用的插件图比一个都没起来更难排查。
3. **已经启用的不重复启用**，不触发它们的门禁。级联只处理"已安装 + 未启用"的那些。
4. **循环依赖直接拒绝**，toast 提示 `前置关系存在循环，无法启用`，不尝试打破。循环在 §4.3 的自举规则之外还有一层保护：A 必要 B、B 必要 A 时，深度优先会回到已访问节点，此时整次操作失败。写坏描述符的代价是这两个插件都启不了，而不是启动器死循环。

级联启用的每一步都写 `launcher.log`，一行一个：

```
2026-12-09T18:20:11.000Z enable autogg: cascading (required: chat-commands)
2026-12-09T18:20:11.000Z enable chat-commands: ok
2026-12-09T18:20:11.000Z enable autogg: ok
```

### 4.9 前置被关掉之后

关掉一个插件，依赖它的那些**不被连带关闭**（理由见 §4 的原则 2），但界面必须让人看出来：

|状态|卡片表现|
|-|-|
|必要前置全部已启用|正常|
|有已安装但未启用的必要前置|卡片右上角一个 `!` 标记，详情页那一行前置用 `--ink-3` 加 `· 未启用`；开关**保持开启**|
|有未安装的必要前置|同上，标记换成 `· 未安装`。这种情况只会在"装好后又被卸载"时出现|

这个标记不阻止注入。注入时若前置没启用，插件会自己失败（取决于它怎么用前置），失败原因在 `agent.log` 里；启动器不替它判断——它不知道插件到底依赖前置的哪个部分。

标记存在的意义是：让"我昨天把它关了"和"它自己坏了"在界面上能区分开。

### 4.10 文案与键

全部走语言包（§10），不写死在代码里：

|键|中文|
|-|-|
|`plugin.java.requires`|`Java 版本需 ≥{0}`|
|`plugin.dep.missingRequired`|`该插件需要前置 {0}，安装后方可启用`|
|`plugin.dep.missingRequiredMore`|`该插件需要前置 {0} 等 {1} 个，安装后方可启用`|
|`plugin.dep.missingRecommended`|`该插件推荐安装前置 {0}`|
|`plugin.dep.notInstalled`|`未安装`|
|`plugin.dep.disabled`|`未启用`|
|`plugin.dep.cascadeFailed`|`该插件需要前置 {0}，而 {0} 无法启用（{1}）`|
|`plugin.dep.cycle`|`前置关系存在循环，无法启用`|
|`plugin.launcher.tooOld`|`该插件需要启动器 v{0} 或更高版本，当前为 v{1}`|
|`plugin.dep.section.required`|`必要前置`|
|`plugin.dep.section.recommended`|`推荐前置`|

`{0}` 传的是**显示名**拼好的字符串（多个用「、」连接），翻译时整句交给译者，不要让代码拼句子——语序因语言而异，这是 §10.3 第 4 条的原话。

### 4.11 测试要求

这一节的每条分支都必须能脱离客户端跑——判定只读描述符与 `state.json`，不碰游戏。`tests/test-plugin-deps.cjs` 覆盖下列用例，新插件（含内置插件）提交前至少自查同样几条：

1. **只有推荐缺失**：启用成功，弹一条提示，`state.json.enabled === true`
2. **必要缺失**：启用被拒，`state.json.enabled` 仍为 `false`，提示里含前置显示名
3. **必要已装未启用**：启用后两个插件的 `enabled` 都是 `true`，且前置先于本插件写入
4. **级联中某一层缺前置**：整次失败，三个插件全部为 `false`，提示指向最外层原因
5. **循环依赖**：两个都拒绝，不写任何 `enabled: true`，不死循环
6. **启动器版本不足**：优先于前置判定触发，提示带两个版本号

```js
const result = await plugins.setEnabled('autogg', true, { launcherVersion: '2.0.1' });
assert.equal(result.ok, false);
assert.equal(result.code, 'missing-required');
assert.deepEqual(result.missing, \['chat-commands']);
assert.equal(readState('autogg').enabled, false);
```

第 4、5 条最容易只写不跑：手工测的时候很难构造出"三个插件、中间那个坏了"的场面。用假目录铺 `plugin/<id>/` 与 `state.json` 直接构造，比开三次启动器快得多。

\---

# 第二部分 · 运行时

## 5\. 生命周期

### 5.1 状态与文件效果

|动作|入口|文件效果|能否撤销|
|-|-|-|-|
|**安装** install|拖拽 / 「导入插件」|建目录、写 jar、写 `plugin.json`、写 `state.json`、建 `data/`|删除目录|
|**加载** load|点「启动」|不改磁盘。`activeAgentJar()` 选出启用的 agent 插件，注入器按它自己那份清单带 jar|—|
|**启用** enable|开关 → 右|`state.json.enabled = true`。**启用前须过 §4.7 的门禁**|是|
|**禁用** disable|开关 → 左|`state.json.enabled = false`。**禁用后绝不 spawn 注入器**|是|
|**卸载** uninstall|详情页「删除插件」|删整个目录（含 `data/`、`logs/`）|**否**|
|**更新** update|再拖一次同 id 的 jar|换 jar、重写 `plugin.json`；`state.json`/`data/`/`logs/` 保留|拖回旧版|

### 5.2 启用与禁用的语义

**禁用的语义是"不加载"，不是"加载后不管"**：`inject()` 先问一次有没有启用的插件，为空就直接失败并提示"没有启用的插件"，连注入器进程都不创建。否则它会去跑自己内嵌的那份 agent，正好是"已禁用"的反面。

**启用是有条件的**：必要前置缺失时启用被拒绝、开关弹回（§4.7）。前置本身的启用状态变化不会回头去动依赖它的插件——关掉一个前置，依赖它的插件留在"已启用但跑不起来"的状态，界面上会把它的卡片标出来（§4.9）。理由是自动级联关闭会在用户只是想临时关一下前置时，把一整排插件全关掉，那比留着不管更难恢复。

### 5.3 内置插件的播种

内置 agent 由 `plugins.seedBuiltin(jar)` 在每次启动时核对：`version.txt` 里记着版本 + 源 jar 的指纹，任一不同就重新播种（换 jar、重写描述符副本，保留 `state.json` / `data/` / `logs/`）。

**为什么按指纹而不是版本号**：agent jar 在三个构建里都叫 `2.6.0`，而描述符变了。只比版本号的那次，缓存永远停在旧的，插件设置页因此整页空白。

播种的 `version.txt` 是内置插件独有的文件——第三方插件没有它，所以永远不会被"重新播种"覆盖。

\---

## 6\. 入口点与 API 边界

### 6.1 两条入口契约

注入不走 attach 协议（Lunar 之类带 `-XX:+DisableAttachMechanism` 的客户端根本没有 attach 监听器），而是 `inject.exe` 把 payload.dll 塞进目标进程，由 payload 在目标 JVM 里直接解析入口类。因此入口契约有两条：

|契约|入口类需要提供|用在哪|
|-|-|-|
|**BridgeTap 兼容**|`static void runNative()` + `static byte\[] transformBytes(String, byte\[])`|**需要自己装字节码钩子**的插件：overlay 型的 bridgetap（入口 `com.bridger.compat.agent.Bootstrap`）与聊天指令的 chat-commands（入口 `com.bridger.compat.chat.CommandRouter`）|
|**通用**|`static void agentmain(String)`|只想在 JVM 里跑起来、不参与字节码变换的插件|

解析顺序：先按 `plugin.json` 的 `entry`，那个类两种契约都没有时，再试同一 jar 里的 `com.bridger.compat.agent.Bootstrap`。

**`agentmain(String, Instrumentation)` 不会被调用**——这条路上没有 `Instrumentation` 对象可交（payload 存在的意义就是绕开 attach API），传 null 只会失败得更晚。

`Manifest.MF` 的 `Agent-Class` / `Premain-Class` 只对 `-javaagent` 与 attach 路线有意义，本地调试时用得上；native 注入不看它。

### 6.2 多份钩子契约

**同一进程里可以有多份 BridgeTap 兼容契约**（最多 8 份），每份各自被调一次 `runNative()`，转换则按 `bootstrap.ini` 的顺序依次询问、第一个返回非 `null` 的生效。

协调协议就是"不是我的类就返回 null"：每个 jar 只补自己那几个方法，所以一个类不会被改写两次，两个 jar 以任意顺序加载都成立。

这条能力是 1.4.5 才有的，之前只有第一个提供契约的 jar 被接受（其余记一行 skipped）。当时只有一个插件要装钩子，一个槽位够用；chat-commands 自带钩子之后，一个槽位会让先列出的那个 jar 静默饿死另一个。

### 6.3 插件能拿到什么

|资源|怎么拿|权限|
|-|-|-|
|自己的 jar 路径|注入时由启动器通过 `bootstrap.ini` 的 `agent=` 传入|只读|
|自己的目录|`%LOCALAPPDATA%\Xelun\plugin\<id>`——按 id 拼，不要用 jar 所在目录（那是部署副本，见 §15.2.2）|读写，建议只写 `data/` 与 `logs/`|
|客户端配置文件|客户端自己的 `config/bridgetap.properties`（agent 通过 `Config` 读取）|只读。写入由启动器的设置界面负责|
|插件自己的配置|第三方插件：`<插件目录>/config.properties`；内置 agent：客户端配置|只读。写入由启动器负责（§12.3）|
|客户端 JVM|attach 之后|由插件自己负责。启动器不提供沙箱|

### 6.4 启动器提供的通道

插件本身**不直接与启动器通信**——没有 socket，没有 IPC，没有插件注册的 RPC。启动器与插件之间只有三条事实上的契约：

1. **jar 路径**（注入时单向传入）
2. **配置文件**（启动器写、插件读）
3. **日志文件**（插件写自己的 `logs/`，启动器读来展示）

界面上的开关、配置项、删除按钮，全部通过描述符与文件系统生效，不经过插件的代码。这是有意的：插件崩了，界面照样能显示它的状态、能禁用、能删掉。

前置关系也走同一条路：它写在描述符里，由启动器读，插件运行时不需要知道谁依赖了自己，也无法在运行时影响别人的启用状态。

### 6.5 禁止事项

* 写插件目录**之外**的任何位置（客户端 `config/` 除外，且必须走启动器）
* 修改 `plugin.json` 的 `source` 字段或 `state.json`（启动器的事实来源，改了会被下次扫描纠正，但会造成"开关自己跳回来"的假象）
* 在 jar 里放同名 `plugin.json` 之外的第二份描述符企图覆盖
* 依赖 `%LOCALAPPDATA%` 的固定路径推断自己的位置——见 §15.2
* 在运行时探测或干预其他插件的启用状态（前置关系由描述符声明，见 §4.2）

\---

## 7\. 错误处理与日志

### 7.1 日志位置

|文件|谁写|内容|
|-|-|-|
|`%APPDATA%\Xelun\launcher.log`（打包版）|启动器|启动轨迹、插件播种/导入/启用/禁用/删除，一行一件事|
|`<插件目录>\logs\plugin.log`|启动器替插件写|`2026-11-29T15:10:00.000Z imported Demo 1.0.0 from demo.jar`|
|`%LOCALAPPDATA%\Xelun\agent.log`|agent|运行时日志，界面「运行日志」页显示的就是它|
|`%LOCALAPPDATA%\Xelun\inject-native.log`|payload|注入时每个 jar 的挂载结果（`agent\[i]` 行）|

### 7.2 格式约定

```
<ISO-8601 时间> <动作> <对象> <结果>
2026-11-29T15:10:00.000Z imported Demo 1.0.0 from demo.jar
2026-11-29T15:10:42.000Z disabled
2026-12-09T18:20:11.000Z enable autogg: cascading (required: chat-commands)
2026-11-29T15:11:03.000Z removed obsolete config.properties (settings moved to the client config)
```

* 一行一件事，不写多行堆栈到 `plugin.log`
* 失败必须带原因原文，不要只写 `failed`
* **写给用户的一句话必然丢掉诊断细节**，那些细节必须落进日志。文件被删时"哪个目录空了"就是全部答案，它塞不进 toast，但必须活在日志里

### 7.3 插件自己该怎么报错

1. 启动阶段失败 → 写 `agent.log`，带 `\[插件id]` 前缀，例如 `\[stamina] FATAL: crosshair hook not found (MC 1.8.9 expected)`
2. 不要吞异常。attach 阶段抛出的异常会被 JVMTI 包装成一段难读的栈，启动器只能显示"注入失败"；自己捕获并记一行可读原因，比让调用方猜要好
3. 不要往 `System.out` 打日志：客户端把它重定向到自己的日志体系，你写的东西会混进别人的输出里

\---

## 8\. 调试

### 8.1 最小回路

```bash
# 1) 隔离环境跑起来，别碰自己的真实配置
cd Xelun-Launcher
BT\_USER\_DATA="C:/tmp/bt-dev/appdata" \
LOCALAPPDATA="C:/tmp/bt-dev/local" \
APPDATA="C:/tmp/bt-dev/appdata" \
npx electron . --remote-debugging-port=9222

# 2) 插件目录在
#    C:/tmp/bt-dev/local/Xelun/plugin/<id>/
# 3) 把 jar 拖进窗口（或直接扔进上面的目录，重启后会扫描到）
```

**两个环境变量都要隔离**：`BT\_USER\_DATA` 只改 `app.getPath('userData')`，不改 `pathFromClient()` 探测的真实客户端目录。只隔离一个，测试写入就会落到你真实的 `%APPDATA%\.minecraft\config`。

### 8.2 不启动客户端也能验的部分

```bash
# 描述符能不能被读出来（模拟启动器的检查）
unzip -p demo.jar plugin.json | node -e "
const fs=require('fs');
const d=JSON.parse(fs.readFileSync(0,'utf8'));
console.log({id:d.id,name:d.name,version:d.version,clients:d.clients,
             javaVersion:d.javaVersion,launcherVersion:d.launcherVersion,requires:d.requires});
"

# 入口类在不在（attach 失败最常见的原因）
unzip -l demo.jar | grep -i 'StaminaAgent.class'
unzip -p demo.jar META-INF/MANIFEST.MF
```

依赖判定也能脱离界面跑（§4.11）：铺一套假目录与 `state.json`，直接调 `setEnabled`。

### 8.3 界面侧调试

```bash
# 读渲染层真实状态，比看截图可靠
curl -s http://127.0.0.1:9222/json/list
# 然后用 CDP Runtime.evaluate 读 DOM：
#   document.querySelectorAll('#pluginsGrid .pcard').length
#   document.querySelector('.pcard \[data-badge="java"]')?.textContent
```

自动化的拖拽测试见 `tests/test-drag.cjs`：状态机不访问 DOM，所以 13 个边界用例可以不靠鼠标跑完。

```bash
npm test          # tests/test-drag.cjs + tests/test-import.cjs + tests/test-plugin-deps.cjs
```

### 8.4 症状 → 原因

|症状|先看这里|
|-|-|
|拖进去没反应|jar 扩展名？`inspectJar` 的 code 会说明。合成拖拽事件没有真实路径，`pathForDroppedFile` 返回空|
|安装后列表里没有|`plugin.json` 在 jar 根目录吗？`unzip -l` 看看路径前缀|
|列表里有但设置页空|描述符 `configSource` 是不是 `"none"`；或者插件目录里的 `plugin.json` 副本过期（删掉副本重扫，或重启启动器）|
|点启动提示"没有启用的插件"|开关是关的，或 `runtime` 不是 `agent`|
|注入失败|`agent.log` 里的 `Agent-Class` 相关行；jar 路径是否含非 ASCII 字符|
|开关自己跳回去|`state.json` 被插件写坏了|
|开关点了弹回、提示缺前置|§4.7；`launcher.log` 里有一行 `enable <id> refused (missing required: …)`|
|开关点了弹回、提示启动器版本低|§4.7 ①；`launcher.log` 里有 `refused (launcher too old: need 2.1.0, have 2.0.1)`|
|卡片上显示「Java 版本需 ≥17」但游戏里注入失败|那是声明，不是拦截。检查客户端 JVM 版本，见 §9.8|

\---

# 第三部分 · 开发细则

## 9\. Java 版本

### 9.1 推荐 8，但不再强制

**开发基准是 Java 8，推荐但仍不是强制。** 插件可以针对更高的 JDK 编译——代价是它只能在同等或更高版本的客户端 JVM 上加载。因此每个插件**必须**在描述符里用 `javaVersion` 声明自己编译所用的最高 JDK 版本（§3.2、§9.9），启动器据此在卡片上提示用户。

用 8 开发时，源码语法、编译目标、运行环境三者都应当是 8——下面 §9.3 至 §9.8 的全部细则针对的就是这种情况。声明了更高版本时，这些细则不再适用，取而代之的是作者自己承担"目标客户端跑得起来"的责任。

### 9.2 为什么仍然推荐 8

* jar 由 payload 通过 `AddToBootstrapClassLoaderSearch` 挂进**目标客户端自己的 JVM**，不是你构建时用的 JDK。构建机是 21，客户端是 8，这是常态。
* Java 8 的 JVM 加载 major 53+ 的类会在**类加载期**抛 `UnsupportedClassVersionError`。payload 只看到 `Class.forName` 失败，日志里是 `... not loadable from bootstrap`，界面上是"注入成功但什么都没发生"——最容易误判成"路径不对"或"依赖缺失"的一种失败。
* 同一个 jar 也可能落到 Java 17/21 的客户端上（新版 Badlion）。**向上兼容是免费的**：17 能加载 major 52；反过来不行。所以 8 是唯一的公共下限，不需要为不同客户端出两份包。
* 这不是纸面规矩：本项目 2.5.1 及更早的构建是 major 61（Java 17），2.6.0 起才降到 52。

### 9.3 编译参数：用 `--release 8`

```bash
javac --release 8 -encoding UTF-8 -d out $(find src -name '\*.java')
```

```gradle
tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
    options.release = 8        // 面向 8 时唯一正确写法
}
```

```xml
<properties>
  <maven.compiler.release>8</maven.compiler.release>
</properties>
```

**为什么不能只写 `-source 8 -target 8`**：这两个参数只改字节码版本，不换符号表。在 JDK 17 上 `List.of(...)`、`String.isBlank()` 照样编译通过，产出一个 major 52 的 class，然后在 Java 8 客户端上 `NoSuchMethodError`——比 major 61 更难查，因为它在类加载期不报错，跑到那一行才炸。

`--release 8` 让 javac 用 JDK 8 的 API 快照编译：语法和 API 一起挡，两头都不漏。

### 9.4 面向 8 时禁止的语法

|特性|引入版本|Java 8 写法|
|-|-|-|
|`var` 局部变量类型推断|10|写显式类型：`Map<String, Integer> m = new HashMap<>();`|
|`switch` 表达式 / `yield`|14|传统 `switch` 语句 + 赋值|
|文本块 `"""`|15|字符串拼接或 `StringBuilder`|
|`record`|16|普通类：`private final` 字段 + 构造 + getter|
|`instanceof` 模式匹配|16|`if (o instanceof Foo) { Foo f = (Foo) o; ... }`|
|`sealed` / `permits`|17|普通继承，用 `final` 收口|
|匿名类的菱形推断 `new List<>() {...}`|9|显式写出类型参数|
|接口私有方法|9|移到实现类，或写成 `static` 工具方法|
|`@SafeVarargs` 以外的新注解|9+|不用|

lambda、方法引用、Stream、`Optional`、`default` 方法都是 Java 8 的，**随便用**。

### 9.5 面向 8 时禁止的 API

|API|引入版本|Java 8 替代|
|-|-|-|
|`List.of` / `Set.of` / `Map.of`|9|`Arrays.asList(...)` / `new HashSet<>(Arrays.asList(...))` / `new HashMap<>()` 逐个 `put`|
|`List.copyOf` / `Set.copyOf` / `Map.copyOf`|10|`Collections.unmodifiableList(new ArrayList<>(src))`|
|`Collectors.toUnmodifiableList()`|10|`Collections.unmodifiableList(stream.collect(Collectors.toList()))`|
|`Stream.toList()`|16|`stream.collect(Collectors.toList())`|
|`Optional.isEmpty()`|11|`!opt.isPresent()`|
|`Optional.orElseThrow()`（无参）|10|`orElseThrow(() -> new IllegalStateException(...))`|
|`String.isBlank()` / `strip()` / `repeat(n)`|11|`trim().isEmpty()` / `trim()` / 循环拼接|
|`Files.readString` / `Files.writeString`|11|`new String(Files.readAllBytes(p), StandardCharsets.UTF\_8)` / `Files.write(p, bytes)`|
|`Path.of(...)`|11|`Paths.get(...)`|
|`InputStream.readAllBytes()` / `transferTo`|9|手动 8 KB 缓冲循环|
|`Objects.requireNonNullElse`|9|`x != null ? x : fallback`|
|`HttpClient`|11|`HttpURLConnection`（本项目不需要联网，别引入）|
|`ProcessHandle`|9|`Process` / `Runtime.getRuntime().exec`|
|`StackWalker`|9|`Thread.currentThread().getStackTrace()`|
|`VarHandle`|9|`AtomicInteger` / `AtomicReference` / `synchronized` / `volatile`|
|`Thread.onSpinWait()`|9|`Thread.yield()`|
|`CompletableFuture.orTimeout` / `completeOnTimeout`|9 / 11|`future.get(timeout, TimeUnit.MILLISECONDS)`|
|`Class.getModule()` / `ModuleLayer`|9|不用——插件的类全在 bootstrap 或游戏 loader 上|
|`java.util.concurrent.Flow`|9|不用|

### 9.6 依赖与 jar 内容

* 面向 8 时，打进 jar 的第三方库也必须是 major ≤ 52。挑依赖时先看它的 `README`/`pom` 里的最低 JDK；一个要 11 的库会把整个插件拖下水，而症状出现在客户端而不是构建机。
* **jar 里不允许出现 `module-info.class`**（Java 9 才有）。有些构建工具在 `--release 8` 下仍会带出来，打包后扫一眼。
* 反射同样是版本边界：`Method.invoke` 到目标 JVM 上不存在的方法，一样 `NoSuchMethodException`。"编译期不报错"不等于"目标版本上能跑"。
* 需要新 API 的能力，优先找 Java 8 内置的等价物（`java.util.function`、Stream、`Optional`、NIO.2），其次自己写几十行；不要为了一个 `String.isBlank()` 把一个 Java 11 的库塞进来。

### 9.7 自查

```bash
# 1) 一条命令扫全包：任何 major > 声明的版本都会被点出来
#    以声明 javaVersion=8 为例：52 是\*\*上限\*\*不是等号，比它旧的（比如随包的 ASM 是 49）照样能加载
for c in $(unzip -Z1 demo.jar | grep '\.class$'); do
  v=$(unzip -p demo.jar "$c" | od -An -tu1 -j6 -N2 | tr -d ' \n')
  \[ $((10#$v)) -le 52 ] || echo "TOO NEW: $c (major $v)"
done

# 2) 单个类看一眼（52 = Java 8，61 = Java 17）
"${JAVA\_HOME:-.tools/jdk-21.0.13+9}/bin/javap" -v -cp demo.jar com.example.DemoAgent | grep 'major version'

# 3) 有没有 module-info
unzip -Z1 demo.jar | grep -c 'module-info.class'   # 面向 8 时必须是 0

# 4) 用 --release 8 重新编译一次，语法和 API 一起过一遍
javac --release 8 -encoding UTF-8 -d /tmp/check $(find src -name '\*.java')
```

`od -An -tu1 -j6 -N2` 读的是 class 文件第 7–8 字节，也就是 major version；`052` 前面那个 0 是 `od` 的输出格式，不是八进制——所以比较时写 `10#$v`，别让 shell 把它当八进制读。`unzip` / `od` 在 Git Bash 里自带，不需要额外装东西。

四条全过才算合规：**1 条扫全包**挡住"混进了一个高版本类"，**4 条重新编译**挡住"这台机器上 JDK 8 能编、换台机器就不行"（`--release 8` 与 JDK 版本无关，这就是它比 `-source/-target` 值得写进规范的原因）。

本项目的构建已经带着这道门禁：`native/pack.sh` 在打包前扫一遍 agent / hud 两个 jar，任何 major > 52 的类直接 `exit 67`；`com/bridger/\*\*` 下的类还要求正好是 52。自己发插件时，把第 1 条贴进 CI 就够了。

### 9.8 违规时的现场特征

|现象|说明|
|-|-|
|客户端日志 `UnsupportedClassVersionError: ... has been compiled by a more recent version of the Java Runtime`|最直接的一种：声明或产物的 major 高于客户端 JVM|
|payload 日志 `agent\[0] <类名> not loadable from bootstrap`|`Class.forName` 失败，可能就是这个原因|
|界面"已投递但 agent 未启动"，`agent.log` 没有新行|类没加载成功，agent 一行代码都没跑|
|客户端直接崩（`jvm.dll` 访问违例）|**不是**这条；那是 payload/agent 自身的 JNI 缺陷，按 §8.4 查|

前三条是同一条链：类加载失败 → agent 不启动 → 启动器的 8 秒确认超时。看到"已投递但 agent 未启动"时，先把 §9.7 的第 1 条命令跑一遍，再去看路径和依赖。

### 9.9 声明 JDK 版本

`javaVersion` 是描述符的必填项：它是"这个插件最快能在多老的 JVM 上跑"的唯一来源。启动器不知道目标进程的 JVM 版本（要 attach 之后才知道），所以这个数字只能由作者提供。

#### 9.9.1 取值规则

|写法|含义|
|-|-|
|`"javaVersion": 8`|面向 8 编译，`--release 8`，产物 major ≤ 52。绝大多数插件应该是这个|
|`"javaVersion": 17`|用了 17 才有的语法或 API，只能在 Java 17+ 的客户端上加载|
|`"javaVersion": 21`|同上，门槛更高|

* 写的是**最高**版本，不是最低：你在 17 上编译但只用了 8 的语法、产物 major 仍是 52，就该写 `8`。写了 17 会让卡片多挂一个"需要 ≥17"的徽标，把本可以装的用户挡在心理门槛外。
* 只在确实需要时才抬高。`--release 17` 的作用是**把 17 的 API 也挡掉**，与 §9.3 是同一个道理：想留在 8 就写 `--release 8`，不要用 `-source/-target` 骗自己。
* 缺失时按 `8` 处理且不显示徽标（§3.4），这是给 v1.0 时期的旧插件留的兼容路径。

#### 9.9.2 与 class 文件的关系

`javaVersion` 是**声明**，class major version 是**事实**。两者对不上时以事实为准：

|声明|jar 里最高的 major|结果|
|-|-|-|
|8|52|一致|
|17|61|一致|
|8|61|声明撒谎。客户端是 Java 8 时照样会在类加载期失败，卡片上却没有任何提示|
|17|52|声明保守。能装的地方比实际少，不会因此崩，只是白丢了兼容性|

打包前用 §9.7 第 1 条扫一遍，把 major 的最大值写进 `javaVersion` 就对了。

#### 9.9.3 这个数字不做什么

`javaVersion` 只影响**展示**，不阻断启用、不阻断注入。原因很直接：启动器在 attach 之前拿不到目标进程的 JVM 版本，而 attach 之后已经来不及拒绝了。

所以卡片上那行「Java 版本需 ≥17」是提示，不是门禁。用户看到它仍然可以启用插件——如果客户端是 Java 8，注入会失败，失败原因在 `agent.log` 里（§9.8），这与"路径写错"在界面上长得一样。

这也是它和另外两项声明（`launcherVersion`、`requires`）的根本区别：那两项在启用那一刻就能判断完，所以它们是真的门禁。

\---

## 10\. 国际化

**这一节是硬性要求，不是建议。** 插件里任何一句玩家/用户能读到的文字，都必须来自语言包；代码里出现这些文字的字面量，视为不通过验收。

### 10.1 三个位置，一条链路

```
① jar 内置资源   lang/<code>.properties        ← 随插件发布，作者维护
② 外部覆盖       config/lang/<code>.properties ← 玩家/译者可改，覆盖 ①
③ 编译内置兜底   代码里的常量表（BUILTIN\_\*）    ← ①②都读不到时用，逐字等于 ①
```

三者是**同一条回退链上的三级**，不是三套文案：① 是事实来源，② 只覆盖它，③ 是 ① 的镜像。改一句话必须同时改 ①③，并让 ② 的键集合保持不变——`tests/run.sh` 的 `\[18-1]` 组会逐字比对 ①③，漂一个字就红。

**为什么 ③ 必须存在**：agent 是挂在 bootstrap classloader 上的，真机上出现过 `getResourceAsStream` 返回 null（jar 在搜索路径里、类也加载成功）。没有 ③ 的话，那种情况下 HUD 会整屏显示 `entry.flat` 这种键名。有 ③ 之后最坏情况是英文。

### 10.2 什么必须进语言包

|位置|具体条目|现状实现|
|-|-|-|
|启动器 · 配置项名称|每个字段的 label|`mod.<字段>.label`，字段表存 `labelKey`|
|启动器 · 配置项描述|每个字段下面那行灰字|`mod.<字段>.hint`，字段表存 `hintKey`|
|启动器 · 选项名|下拉/分段控件的每个可选项|`mod.<字段>.opt.<值>`，选项存 `labelKey`|
|启动器 · 输入框占位符|文本框里的灰字提示|`mod.<字段>.placeholder`，字段表存 `placeholderKey`|
|启动器 · 数值单位|输入框后面那个后缀|`unit.<量>`，字段表存 `unitKey`|
|启动器 · 动作按钮|"点击打开调节摇杆"这类|`mod.<字段>.action`|
|启动器 · 交互错误|校验失败、写盘失败、路径没定位到|`err.<原因>`（主进程 `i18n.t`）|
|启动器 · 依赖提示|前置缺失的 toast、卡片上的 JDK 徽标|`plugin.dep.\*`、`plugin.java.\*`，见 §4.10|
|游戏内 · HUD 面板|状态词、首行模板、空闲/等待行、每一条记录的拼装片段|`hud.\*`、`entry.\*`|
|游戏内 · `/bt` 回复|开关、重置、轴、帮助、用法、结算行|`chat.\*`|
|游戏内 · 单位与标点|`» `、`: `、`(4t)` 里的 `t`、`+.n/a`|`hud.entry.\*`、`entry.noDelta`|

**不算面向用户、不进语言包的**：

* **日志与异常原文**（`agent.log`、`plugin.log`、`launcher.log`）——诊断用，固定英文。它们是给排障的人看的，跟着界面语言变会让同一个 bug 在不同机器上长得不一样。但**日志不得混进面向用户的字符串**：把日志行直接塞进 toast，等于让用户读英文诊断。
* **品牌名**：`BridgeTap`、`/bt`、`/bridgetap` 命令名不翻译。
* **固定技术术语**：`4b` / `5b` / `6b` / `X` / `Y` / `Z` / `AUTO` / `Tick` 缩写、坐标小数位（`.437`）、`§` 颜色码。翻这些只会让人看不懂。
* **配置文件头注释**（`#BridgeTap Configuration`）——写进玩家磁盘的 properties 文件，不是界面文字，且必须与 agent 自己 `Properties.store()` 写出的形状保持一致。
* **描述符的 `name` / `version`**：标识，不是文案。
* **插件 id 与前置 id**：出现在提示里的 `xxx` 是标识符，不翻译。

### 10.3 键命名规范

```
<域>.<对象>\[.<子项>]
hud.status.success
mod.plateTickOffset.hint
mod.displayMode.opt.COORDS\_ONLY
plugin.err.no-descriptor
plugin.dep.missingRequired
```

规则：

1. **全小写 ASCII**，点分层。段内可用 `-`（仅错误码，如 `plugin.err.not-a-file`），**禁止空格、禁止驼峰**。唯一例外是**取值段**：`opt.<值>` 与 `lang.<code>` 原样照抄存储值（`opt.ALL`、`lang.zh\_CN`），因为它们是配置里的值，不是文案。
2. **域是封闭清单**，新域要先进这张表再加键：

|域|用途|
|-|-|
|`hud.`|游戏内面板：状态词、模板、拼装片段、就绪行|
|`entry.`|单条跳/转向/压力板记录的标签|
|`chat.`|`/bt` 的全部回复与帮助|
|`mod.`|启动器里的模组配置项（label / hint / opt / placeholder / action）|
|`err.`|启动器侧交互错误|
|`plugin.`|插件页自身文案（按钮、状态、导入阶段、依赖提示、JDK 徽标）|
|`color.` / `slot.`|16 个颜色码名 / 颜色槽名|
|`lang.`|语言下拉里的语言名|
|`unit.`|数值单位后缀|
|`injector.`|注入器自身设置项|

3. **配置项固定四后缀**：`.label`（名称）、`.hint`（描述）、`.opt.<值>`（选项）、`.placeholder`（占位符）。一个字段要挂哪种，字段表里就只写哪种的键，**不写文案**：

```js
   { key: 'gainText', labelKey: 'mod.gainText.label',
     placeholderKey: 'mod.gainText.placeholder', type: 'text', maxLength: 24 }
   { key: 'tickOffset', labelKey: 'mod.tickOffset.label', hintKey: 'mod.tickOffset.hint',
     unitKey: 'unit.tick', type: 'number', min: -40, max: 40, step: 1, defaultValue: '0' }
   ```

字段表里出现 `label: '中文'`、`placeholder: 'Gain'`、`unit: 't'` 都算违约——一次 `npm run dist` 之后，主进程下发中文、界面切了英文，就是这种写法造成的。

4. **一个键只说一件事**。不要把整句拆成词再拼（语序因语言而异），也不要把两个不相干的东西塞进一个键。HUD 行的拼装片段（`» `、`: `、`(4t)`）是例外且是刻意的：颜色码必须在片段之间由代码插入，整行做成一个键就没法给每一段上色了。
5. **占位符** `{0}` `{1}`…，从 0 连续编号，不得跳号。**不用** `%s` / `%d` / `String.format` 做用户可见文案——`%.2f` 会按区域设置把小数点变成逗号。数值一律 `String.format(Locale.US, …)` 之后作为 `{n}` 传进去。
6. **颜色码 `§x` 由代码拼**，不写进代码里的字面量。唯一例外是**属于品牌样式**的分隔符（`hud.idle` 的 `§8| §7X §f…`）——那是整行的视觉构成，随文案一起放语言包，翻译时只改标签字母、`§` 原样保留。
7. **键发布后不改名、不删除**。外部语言包（`config/lang/\*.properties`）是按字符串匹配的，改名等于让所有译文静默失效。废弃时保留键、值留原文，注释里写 `# deprecated since x.y`，大版本才清。

### 10.4 默认语言与回退策略

**基准语言是 `en`。** 所有键先有 `en`，再翻译；`en` 的值就是"这句话原本长什么样"的定义。任何语言的键集合必须与 `en` **一一对应**——多一个少一个都算错。

运行时回退顺序（逐级向下，永不抛异常、永不显示空白）：

```
请求的语言（config 里的 language / 启动器的界面语言，可为 auto）
  └─ auto → 系统区域 → 精确匹配 → 主语言匹配（zh\_TW → zh\_CN）→ 默认语言
  └─ 该语言包（② 覆盖 ①）
       └─ 读不到 / 一条都没有 → 默认语言 en（① 再 ②）
            └─ ①② 都读不到 → ③ 编译内置表（同语言，没有就 en）
                 └─ 连键都没有 → 返回键名本身
```

最后一级"返回键名"是有意的：漏翻译一眼就能在界面上看出来，不会静默变成空白或者上一门语言的残句。所以**键名不要写成给人看的样子**，它只该在开发期出现。

### 10.5 提交前检查

```bash
# ① agent 侧：键集合一致 / 无重复 / 无空值 / 内置表零漂移 / 键数断言
cd BridgeTap-Compat
export JAVA\_HOME="$(pwd)/../.tools/jdk-21.0.13+9"
./gradlew :core:compileJava :core:processResources
bash tests/run.sh          # \[18] \[18-1] \[18d] 三组必须全绿

# ② 启动器侧：两套包键集合一致 + 代码引用的键都存在
cd ../Xelun-Launcher
node scripts/check-i18n.js
npm test
```

新增一个键，**四处同时改**，少一处就有一处不绿：

1. `core/src/main/resources/lang/en.properties`
2. `core/src/main/resources/lang/zh\_CN.properties`
3. `core/src/main/java/com/bridger/compat/Lang.java` 的 `BUILTIN\_EN` + `BUILTIN\_ZH`
4. `tests/BtSyncTest.java`：`\[18-1]` 基线表 + 键数断言（`en` / `zh\_CN` / `BUILTIN\_\*` 各一处）

启动器侧同理：`i18n/<locale>.json` 每门语言各一份，`check-i18n.js` 会挡住键集合不一致。

人工复查只剩一条：**改完在界面上把语言切一遍**。`check-i18n.js` 能证明"代码用的键都在包里"，证明不了"这句话翻得对"，也抓不到"包里删了键、字段表还挂着 `hintKey`"（那种情况 hint 是空的，界面看不出问题）。切一遍语言，两种语言各扫一眼设置页和游戏内面板。

\---

## 11\. 聊天框指令

**硬性要求：插件不得自己监听聊天框。** 需要游戏内指令的插件，一律向 chat-commands 插件注册。

### 11.1 为什么必须收口

两个插件各自往 `EntityPlayerSP.sendChatMessage` 里注入前缀，等于两个人都决定"这条消息归我"：

* 先注入的那个把消息吞了，后面的插件永远收不到——顺序决定功能，且顺序不可控；
* 两个都不吞时，玩家的 `/xx` 被当成普通聊天发到服务器，公屏上多一句没人看得懂的命令；
* 最坏的情况是同一条消息被处理两次，回复重复、状态被改两遍。

现在只有 chat-commands 一个监听者：它决定"拦截还是放行"，插件只负责"我的指令干什么"。

**钩子本身也归它。** 这个插件自己提供 `runNative()` + `transformBytes(String,\[B)\[B`，payload 会给每一个提供该契约的 jar 武装类文件钩子，所以 bridgetap 不启用时斜杠指令照样能用。这不是顺带的好处，而是上面那条规则的前提：一个"唯一的监听者"如果依赖另一个插件才能收到消息，那它就不是唯一的，而是寄生在别人身上的。

注入的分工按方法划：chat 只补玩家那条聊天发送，agent 只补帧、物品与跳跃。两边对不属于自己的类返回 `null`，因此同一个类只会被改写一次，两个 jar 以任意顺序加载都成立。

### 11.2 接入方式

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
   public String\[] aliases() {
      return new String\[] {"stamina"};   // /stamina 等价；没有就返回空数组
   }

   @Override
   public boolean handle(String raw, String\[] args, ChatReply reply) {
      if (args.length == 0) {
         reply.line("\u00a7e/stam <on|off>");
         return true;                // 已处理：这条消息不会发到服务器
      }
      boolean on = "on".equalsIgnoreCase(args\[0]);
      Stamina.setEnabled(on);
      reply.line("\u00a7aStamina " + (on ? "on" : "off"));
      return true;
   }

   /\*\* 在 agentmain / runNative 里调一次。 \*/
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

* `ChatCommand` / `ChatReply` / `ChatRouter` 都在 **agent jar 的 core 包**里（`com.bridger.compat.chat`），编译时用 `compileOnly` 依赖 core 即可，**不要**把这三个类打进你自己的 jar。
* 运行时用 `Routers.find()` 取路由器，**不要** `new CommandRouter()`、也不要 `Class.forName` 到实现类：实现在 chat-commands 的 jar 里，插件被禁用时它根本不存在。
* 第一次需要时再注册也合法（`Routers.find()` 可以反复调），但推荐在启动入口注册一次，这样 `agent.log` 里能看到"谁注册了什么"。

### 11.3 匹配规则

|规则|说明|
|-|-|
|触发条件|消息以 `/` 开头，且第一个空白之前的部分（去掉 `/`）与某个名字相等|
|大小写|不敏感：`/STAM`、`/Stam`、`/stam` 一样|
|别名|`aliases()` 里的每一项与主名等价，权重相同|
|参数|`args` 是主名之后的 token，已按空白切好；`args\[0]` 不是指令名|
|未命中|路由器返回 `false`，消息**原样**发往服务器——不吞、不改、不加前缀|
|返回值|`handle` 返回 `true` = 已处理（消息不发出去）；`false` = 交给服务器（慎用）|

`raw` 是玩家输入的整行（含 `/`），需要自己再解析时用它；`args` 是为了省掉每个人都写一遍 `split`。

### 11.4 注册、注销与冲突

|操作|行为|
|-|-|
|`register(owner, cmd)` 首次|占用主名与全部别名，成功返回 `true`|
|同名再注册（不同 owner）|**先到先得**：后来者得到 `false`，路由器写一条 `WARN`，并把冲突记进 `conflicts()`；本次注册整体失败（不会出现"主名被占、别名抢到"的半吊子状态）|
|同一 owner 再注册|视为**替换**：先撤掉该 owner 的全部旧名字再登记新的，幂等，重新注入不会堆重复|
|`unregister(owner)`|撤掉该 owner 的全部名字；没有可撤的返回 `false`|

冲突时**不要**自作主张去抢：把冲突写进自己的日志，让玩家看到谁的指令生效，比偷偷换个名字更好查。命名建议：用插件 id 或它的短写（`stamina` → `/stam`），别用 `help`、`home`、`spawn` 这类通用词——它们在别的插件、甚至服务器的指令系统里都极可能已经存在。

### 11.5 禁止事项

* 在 `EntityPlayerSP.sendChatMessage`（或任何客户端聊天方法）里注入自己的前缀
* 轮询聊天记录、读 `latest.log`、从 `ChatContainer` 里抠消息
* 自己拦截后不回复也不转发，让玩家以为指令生效了
* 在 `handle` 里抛异常指望上层兜住：路由器会吞掉异常并回一行错误，但你的指令等于失效了
* 把 `ChatCommand` / `ChatRouter` 打进自己的 jar（会和 agent 里的那份抢同一个类名）

### 11.6 调试

|现象|先看这里|
|-|-|
|指令没反应，且消息照旧发到公屏|没注册上：`agent.log` 里没有 `chat: <owner> registered` 那行；或 chat-commands 插件被禁用|
|指令没反应，消息也没发出去|注册上了但 `handle` 返回了 `true` 却没回复；或另一条同名指令先占了名字|
|`agent.log`: `chat: /x is already registered by y`|命名冲突，换名字或让玩家禁用其中一个|
|`agent.log`: `chat: /x threw: ...`|`handle` 抛了异常；路由器已吞掉并回了一行错误|
|所有指令都失效|chat-commands 插件没加载：`Routers.find()` 返回 `null`。这是设计行为，不是 bug|
|想知道哪些插件真的加载了|在游戏里打 `/plg`（§11.8）。它读运行时表而不是插件目录；少一个说明那个 jar 没挂上，去 `%LOCALAPPDATA%\Xelun\inject-native.log` 找对应的 `agent\[i]` 行|

**chat-commands 被禁用 = 所有聊天指令失效**（包括 `/bt`）。指令入口集中在一个可开关的插件里，代价就是这个：想用指令，就得让它开着。

### 11.7 测试要求

指令逻辑必须能脱离客户端测试：`ChatCommand` 里没有 Minecraft 类型，`ChatReply` 只是一个 `line(String)`。提交前至少覆盖四类用例（本项目 `tests/run.sh` 的 `\[21]` 组就是这么写的）：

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

### 11.8 `/plg`：当前真的加载了什么

`/plg` 是 chat-commands 自带的一条指令，不需要任何插件去注册。它打印的是**运行时表**，不是插件目录，也不是启动快照：

```
/plg
\[BridgeTap] 已加载插件：§e2
§71. §fBridgeTap §8v2.6.0
§72. §fChat Commands §8v2.6.0
```

这张表由 payload 在**每个 jar 挂上 bootstrap 搜索路径、入口类真的跑起来之后**填写（`com.bridger.compat.PluginRegistry`）。所以：

|事实|表里的表现|
|-|-|
|游戏起来后只注入了插件 A，之后又注入插件 B|执行时刻两条都在。表是活的，不是开局那次注入的快照|
|某个插件被禁用|不在表里——没被部署，就没被挂载|
|插件目录里有 jar，但 `entry` 写错 / 类不是声明的 Java 版本|**不在表里**。这条指令因此也是一个注入诊断：少一个，去 `inject-native.log` 里找对应的 `agent\[i]` 行，那里写着为什么没挂上|
|同一个插件被重复注入（重开一局、重新点启动）|仍然一行。部署出来的 jar 每次都是新文件名，表按描述符 `id` 去重，后写覆盖|

插件作者不需要为此做任何事：表由注入器填，指令由 chat-commands 提供。**不要**为了"让 `/plg` 看见自己"去写 `plugin.json` 之外的东西——`id` 与 `name` / `version` 都从描述符读，`id` 缺了就用 jar 文件名。

`/plg` 带参数时回一行用法，消息同样被吞掉（不会变成一条发到服务器的未知指令）。

\---

## 12\. 插件配置项

一个插件要么没有配置，要么有一张**自己的**字段表。不存在"借别人的表"这回事。

### 12.1 两张表，一条判定线

|插件|设置区显示什么|配置存在哪|
|-|-|-|
|`entry` **恰好**是 `com.bridger.compat.agent.Bootstrap`|BridgeTap 的内置表（HUD、配色、采样偏移…）|游戏客户端的 `config/bridgetap.properties`|
|其他插件，声明了 `settings`|它自己声明的那些控件|`<插件目录>/config.properties`|
|其他插件，没声明 `settings`|没有设置区|—|

判定只看入口类，**不看 `id`**。`id` 用户可见、fork 可能改名，入口类才是真正在跑的那个。这条规则的存在意义是：内置 agent 的那二十行控件绝不能出现在别人的插件页上。

### 12.2 声明格式

`plugin.json` 里加一个 `settings` 数组。每一项是一个控件：

|键|类型|说明|
|-|-|-|
|`key`|string|**必填**，写进 properties 的键名。同一插件内不能重复|
|`type`|string|**必填**，`switch` / `number` / `text` / `select` 之一。其他值整项丢弃|
|`label`|string \| object|控件名称。字符串是单一语言；对象是 `{ "zh-CN": "延迟", "en": "Delay" }`|
|`hint`|string \| object|名称下面那行灰字，可省略|
|`defaultValue`|string|文件里还没有这个键时用的值。省略则按类型取（switch→`true`，number→`min`，select→第一项，text→空串）|
|`min` / `max` / `step`|number|仅 `number`。缺失时按 `0` / `min` / `1`；写入时按 `min..max` 夹紧，按 `step` 取整|
|`unit`|string|仅 `number`，右侧灰字（`ms`、`%`）|
|`options`|object\[]|仅 `select`，`{ value, label }`。空数组会让整项被丢弃——空下拉框比没有这一行更糟|
|`maxLength`|number|仅 `text`，默认 64，上限 200|
|`placeholder`|string \| object|仅 `text`，输入框空着时的灰字|

完整示例：

```json
{
  "id": "autogg",
  "name": "AutoGG",
  "version": "1.0.1",
  "clients": \["blc", "lc"],
  "entry": "com.example.autogg.Agent",
  "javaVersion": 8,
  "settings": \[
    { "key": "enabled", "type": "switch", "label": { "zh-CN": "自动GG", "en": "AutoGG" },
      "defaultValue": "true" },
    { "key": "delay", "type": "number", "label": { "zh-CN": "延迟", "en": "Delay" },
      "min": 0, "max": 1000, "step": 10, "unit": "ms", "defaultValue": "200",
      "hint": { "zh-CN": "关掉界面后多久生效", "en": "How long after the screen closes" } },
    { "key": "mode", "type": "select", "label": { "zh-CN": "模式", "en": "Mode" },
      "options": \[
        { "value": "fast", "label": { "zh-CN": "快速", "en": "Fast" } },
        { "value": "safe", "label": { "zh-CN": "安全", "en": "Safe" } }
      ],
      "defaultValue": "fast" }
  ]
}
```

**多语言由插件自己带**：插件没法往启动器的语言包加键，所以 `label` / `hint` / `options\[].label` 接受对象形式，渲染时按当前语言取——完全匹配 → 主语言子标签（`zh-CN` ↔ `zh`）→ 语言包默认语言 → 第一项。只写字符串也可以，那就是所有语言都显示这一句。

### 12.3 文件在哪

```
%LOCALAPPDATA%\Xelun\plugin\<id>\config.properties
```

就在插件自己的目录里，不在游戏客户端的 `config/` 下。理由：一个不是内置 agent 的插件没有理由往 Minecraft 安装目录写东西，而且它很可能压根没在跑客户端。这个目录是启动器唯一保证归它的地方。

插件在游戏里要读自己的配置，路径是确定的：

```java
// id 就是 plugin.json 里的那个 id（会被规范化成安全目录名）
Path file = Paths.get(System.getenv("LOCALAPPDATA"),
    "Xelun", "plugin", "<id>", "config.properties");
Properties props = new Properties();
try (Reader reader = Files.newBufferedReader(file, StandardCharsets.UTF\_8)) {
    props.load(reader);
}
boolean on = !"false".equals(props.getProperty("enabled", "true"));
```

文件由启动器在**第一次改动时**写出来，写的时候先把所有声明的 `defaultValue` 铺满，所以文件一旦存在就是完整的，不会出现"改了一半"的中间态。插件读不到文件时用自己代码里的默认值，别把"没有文件"当错误。

### 12.4 校验与降级

写坏的字段**整项丢弃**，不修成某个意外的样子：

|写错的地方|结果|
|-|-|
|`type` 不在四种之内|丢|
|同一个 `key` 出现两次|保留第一个|
|`select` 的 `options` 为空|丢（空下拉框没法用）|
|`number` 的 `max` 小于 `min`|对调，仍保留|
|`label` 缺失|用 `key` 当名称|
|`settings` 不是数组|当成"没有配置项"|

丢弃不会让整个插件失效——其余字段照常渲染。这样一次手误的代价是一个控件看不见，而不是整个设置页打不开。

### 12.5 测试

配置项也要能脱离界面测。本项目 `tests/test-plugin-config.cjs` 覆盖这些点，新插件提交前至少自查同样几条：

1. `normaliseDescriptor()` 之后 `settings` 还在，且非法项被丢掉
2. 读出来的是自己的键，不是别的插件的
3. 声明了 `defaultValue` 的字段，首次读取就用它
4. 写入后 `config.properties` 出现在插件目录里，且读回来一致
5. 未知键被忽略、数值被夹紧
6. 没声明字段的插件拒绝写入

```js
const d = plugins.normaliseDescriptor({ name: 'X', version: '1.0.0', settings: \[...] });
const read = settings.readPluginSettings({ id: 'x', dir, bridgeTap: false, settings: d.value.settings });
assert.deepEqual(read.fields.map((f) => f.key), \['enabled', 'delay']);
```

\---

# 第四部分 · 分发

## 13\. 发布

### 13.1 版本与命名

* `version` 写进描述符，文件名建议 `<name>-<version>.jar`
* **发布后不要改 `id`**：它是目录名，改了等于换了一个插件，用户原来的启用状态和 `data/` 都留在旧目录里
* 同 id 的新版本直接覆盖安装即可，不需要先卸载
* 描述符里的 `javaVersion` 必须与 jar 里真实的 class major version 对得上，见 §9.9.2

### 13.2 自检清单

```bash
# 1) 描述符能解析、必填字段齐全（含 javaVersion）
# 2) MANIFEST 的 Agent-Class 指向 jar 里真实存在的类
# 3) 用隔离环境装一次，确认
#      · 列表里出现，名称/版本/客户端正确
#      · 声明了 javaVersion > 8 的，卡片上出现「Java 版本需 ≥N」
#      · 设置页能打开，配置项能改并落盘
#      · 点启动能注入
# 4) 再装一次同版本，确认启用状态与 data/ 没被清掉
# 5) 禁用后点启动，确认提示"没有启用的插件"而不是仍然注入
# 6) 声明的必要前置没装时，开关能弹回并给出提示
# 7) 必要前置已装但未启用时，启用本插件会把前置一并打开
```

第 6、7 条必须在**干净环境**里跑（隔离的 `LOCALAPPDATA`，见 §8.1），否则前置恰好装着，永远测不到缺失的样子。

### 13.3 内置 agent 的发布路径

内置插件走的是同一套机制，只是多了一步"打进注入器"：

```bash
cd BridgeTap-Compat
export JAVA\_HOME="$(pwd)/../.tools/jdk-21.0.13+9"
bash native/pack.sh          # 编译 jar + payload → 链接 dist/inject.exe → 三件产物落到启动器 vendor/
cd ../Xelun-Launcher
npm run dist                 # 产出 dist/Xelun-Launcher-<version>.exe
```

`inject.exe` **不再内嵌 agent 与 hud**：它只带 payload.dll，agent 从插件目录读，hud.jar 与它并排放在 `vendor/launcher/`。这样"没有启用的插件就没有可注入的东西"是结构上的事实，而不是靠代码记得去检查。

`pack.sh` 一次落地三件产物：`inject.exe`、`bridgetap-agent-<ver>.jar`（启动器播种用）、`bridgetap-hud-<ver>.jar`（注入时拷进部署目录）。少了任何一件，`npm run dist` 打出来的包就是残缺的。

**改 agent 常量必须重打 `inject.exe` 并重新播种**：只 `./gradlew :agent:jar` 不跑 `pack.sh`，vendor 里还是旧的 jar，启动器会把旧的那份播进插件目录。重打后字节数可能不变、md5 一定变，别用大小判断。

源码包用 `python pack-source.py`，版本取自 `package.json`，产物 `Xelun-Source-<version>.zip`。

\---

## 14\. 拖拽安装的边界行为

实现见 `src/renderer/scripts/ui/drag-drop.js`（状态机）与 `app.js`（接线）。这一节写的是**确定的行为**，不是设想。

### 14.1 正常路径

1. 在任意页面按住文件拖入窗口 → 立刻切到「插件」页，网格上出现虚线投放框
2. 在插件页松开 → 只读检查 → 确认框（名称/版本/客户端/大小/是否替换/前置是否齐全）→ 确认 → 进度条（校验 → 复制 → 写入 → 完成）→ 列表刷新 + 提示
若描述符声明了必要前置而前置缺失，此处只提示、不阻断安装——安装与启用是两件事（§4 原则 1）
3. 拖出窗口 → 回到拖拽开始前所在的页，投放框消失，什么都不发生

### 14.2 边界

|情况|行为|为什么|
|-|-|-|
|**一直未松开且拖出窗口**|回拖拽开始前的页（`returnView`），状态清零|用户改主意了，界面要回到他离开的地方|
|**拖拽中手动切到别的页**|`returnView` 改成用户选的页；此时松手**不导入**（不在插件页）；再拖出窗口回到那一页|尊重"我不打算在这里放"的选择|
|**拖拽中又切回插件页**|保持最初的 `returnView`，松手照常导入|切回来就是还要放，回退目标仍是起点|
|**边缘抖动（enter/leave 不成对）**|`dragleave` 后等 90 ms 确认计数仍为 0 才回退|错闪一下页面比晚 90ms 更糟|
|**一次拖入多个文件**|只取第一个，提示"一次只能安装一个插件"|避免两个导入抢同一个目录|
|**一次安装未完成又拖入一个**|提示"正在安装另一个插件"，不排队、不并发|两次导入会互删对方的 jar，谁赢由文件名决定|
|**拖进来的不是 .jar**|拒绝，提示"只能安装 .jar 插件文件"|在复制之前拦住，不留半个目录|
|**jar 里没有描述符**|拒绝，提示"这个 jar 里没有 plugin.json"|同上|
|**文件被杀软隔离（0 字节）**|拒绝，提示"这个文件是空的 · 常见于被杀毒软件隔离"|这是最常见的"装不上"的真实原因|
|**drop 时已经不在插件页**|不导入，仅结束拖拽|用户把文件放到了别处|
|**同一 id 再拖一次**|正常导入 = 更新；确认框会写"已安装 vX，将被替换"|更新不该需要先卸载|
|**必要前置缺失**|确认框里注明"需要前置 X（未安装）"，导入照常完成，`enabled: false`|装不上与用不了是两件事（§4 原则 1）|
|**拖拽无声结束**（按 Esc、来源程序崩溃、窗口丢失拖拽）|800 ms 内没有任何拖拽事件就复位，下一次拖入照常工作|不是每种结束都有事件；状态挂着会让"切页"永久失效，直到重启|

### 14.3 为什么状态机独立

`drag-drop.js` 不访问 DOM，全部能力靠注入。代价是多一层依赖；收益是上表每一条都是一个 `npm test` 用例——真鼠标只能覆盖得到"拖进来、放下去"这一条。

\---

# 第五部分 · 经验

## 15\. 避坑指南

这一章是一次真实开发的复盘，不是 API 参考。每一条都是**已经踩过、能复现**的坑，按「现象 → 根因 → 处理」写，末尾注明它属于哪一节的开发环节。新接手的开发者建议先通读本章再动手：它覆盖的正是那些"代码看起来完全正确、跑起来毫无反应"的情形。

### 15.1 描述符与打包

#### 15.1.1 `-source 8 -target 8` 编出来的不是 Java 8

* **现象**：本机跑得好好的，换到 1.8.9 客户端启动就 `NoSuchMethodError` / `NoClassDefFoundError`，堆栈指向一个你压根没调用过的 JDK 新 API。
* **根因**：`-source/-target` 只改字节码版本号，**不改可用的 API 快照**。用 JDK 17 编，符号表还是 17 的，`List.of`、`String.isBlank` 之类照样编得过，产物是"major 52 + 17 的 API"，比 major 61 更难查。
* **处理**：只用 `javac --release 8`，它把 bootclasspath 钉到 8 的签名上，用了新 API 当场报错。构建脚本再加一道产物扫描（所有 class major ≤ 52），见 §9.7。
* **关联**：§9.3 / §9.7

#### 15.1.2 compileOnly 依赖被打进 jar

* **现象**：装上插件后启动即 `LinkageError` / `ClassCastException`，或者某个 `instanceof` 永远为 false。
* **根因**：`com.bridger.compat.\*` 已经在 agent jar 的 bootstrap 路径上，你把自己的副本也打进去，同一个类名在两个加载器里是两个**不同的类型**，接口转型必然失败。
* **处理**：这类依赖只上编译期 classpath，构建脚本显式检查产物里没有 `com/bridger/` 条目：

```python
  shaded = \[n for n in zipfile.ZipFile(jar).namelist() if n.startswith("com/bridger/")]
  assert not shaded, shaded
  ```

* **关联**：§9.6 / §11.2

#### 15.1.3 语言包与内置表漂移

* **现象**：游戏里显示的是 `chat.help.status` 这种键名，不是文案。
* **根因**：`lang/\*.properties` 改了，`Lang.BUILTIN\_\*` 的镜像没跟着改；或两套包键集合不一致，回退到内置表时命中一个不存在的键。
* **处理**：把"键集合一致 + 值逐字一致"做成发布前断言（§10.5 第一条），不要靠肉眼。改文案时三处一起改：`en.properties`、`zh\_CN.properties`、`BUILTIN\_EN/ZH`。
* **关联**：§10.1 / §10.5

#### 15.1.4 测试跑的是上一版 jar

* **现象**：改了代码、重新构建、跑验证脚本，行为一点没变。
* **根因**：`dist/` 里同时躺着 `Foo-1.1.1.jar` 与 `Foo-1.1.2.jar`，脚本用 `ls Foo-\*.jar | head -1` 取到字典序更小的旧包。
* **处理**：打包前清掉同前缀旧产物；验证脚本按 `plugin.json` 的 `version` 拼文件名，不要用通配符取第一个。
* **关联**：§13.1 / §9.7

#### 15.1.5 `javaVersion` 写了 17，却只用了 Java 8 的语法

* **现象**：功能完全正常，但卡片上多了一行「Java 版本需 ≥17」，一部分用户以为装不了而放弃。
* **根因**：把"构建机是 17"当成了"需要 17"。`javac --release 17` 是显式选择，`javaVersion` 该跟着产物的 major version 走，不跟着构建机的 JDK 走。
* **处理**：打包后跑 §9.7 第 1 条，把扫出来的最大 major 反推版本号（52→8，61→17，65→21）。只有真的用了 17 的语法或 API，才写 17。
* **关联**：§9.9.1 / §9.9.2

### 15.2 入口、类加载与"我在哪"

#### 15.2.1 bootstrap 加载的类没有 ProtectionDomain

* **现象**：插件读不到配置、也写不进文件，日志里 `config=(none)`，功能全部跑在默认值上。
* **根因**：payload 用 `AddToBootstrapClassLoaderSearch` 挂 jar，你的类由 bootstrap 加载。bootstrap 类**没有** `ProtectionDomain`，`getProtectionDomain().getCodeSource()` 恒为 null。任何"从 jar 位置推自己目录"的写法在这条通道上必死。
* **处理**：不要问"我在哪"，直接按 §12.3 的契约取路径（`%LOCALAPPDATA%\Xelun\plugin\<id>`）。需要调试就在最前面加一个环境变量覆盖，但不要用它当正式身份来源。
* **关联**：§6.3 / §12.3

#### 15.2.2 jar 所在的目录不是插件的目录

* **现象**：按 `getProtectionDomain().getCodeSource()` 或 `java.class.path` 找到的目录里没有 `data/`，写进去的东西重启就没了。
* **根因**：注入器每次注入都把 jar 复制成 `inject\bridgetap-agent-<stamp>-<i>.jar` 再挂进 bootstrap，所以"jar 在哪"永远指向那个临时副本。bootstrap.ini 里的 `id=` 才是身份。
* **处理**：身份来源只有描述符 `id`，目录按 `%LOCALAPPDATA%\Xelun\plugin\<id>` 自己拼，不要去问那个 jar。
* **关联**：§2.1 / §6.3

#### 15.2.3 插件目录 ≠ 部署副本目录

* **现象**：`%LOCALAPPDATA%\Xelun\inject\config.properties` 出现了，但启动器里的开关毫无作用。
* **根因**：`inject\` 是"这次启动冻结下来的副本"，每次换名字；插件目录才是启动器唯一保证归你的地方。配置写进 `inject\`，等于两个进程各写各的，永远对不上。
* **处理**：配置、`data/`、stop 文件全部以插件目录为根。验收判据：日志里 `config=` 必须指向 `...\plugin\<id>\config.properties`。
* **关联**：§6.3 / §12.3

#### 15.2.4 不要实现 `agentmain(String, Instrumentation)`

* **现象**：方法写了、断点也打上了，永远不进来。
* **根因**：这条通道没有 `Instrumentation` 可交（绕开 attach API 正是它存在的理由），传 null 只会在更晚的地方炸。payload 只找 `agentmain(String)` 或 `runNative()`。
* **处理**：入口留一个 `static void agentmain(String)`。需要 IDE 调试就另写 `premain`，但别指望 native 通道会调它。
* **关联**：§6.1

### 15.3 配置读写与热重载

#### 15.3.1 只比 mtime 的轮询会永久错过改动

* **现象**：启动器里改了值，游戏里一直是旧值；重启客户端又正常。
* **根因**：mtime 只到毫秒。启动器整文件重写，同一毫秒内的两次写、或保留时间戳的写，时间戳一模一样，`if (m == stamp) return false;` 之后**再也不会**重读。
* **处理**：比**文件内容**，不比时间戳。文件几百字节，每轮读一遍的代价可以忽略：

```java
  byte\[] data = readBytes(file);
  if (Arrays.equals(lastBytes, data)) return false;
  lastBytes = data;
  apply(data);
  ```

* **关联**：§12.3 / §6.4

#### 15.3.2 查询路径不能只依赖后台轮询

* **现象**：刚改完立刻查状态，看到的还是旧值，等半秒再查才对。
* **根因**：状态来自内存镜像，镜像靠后台线程更新；线程卡住、还没跑到、或刚被重载打断，查询就读到旧的。
* **处理**：查询前强制对齐一次磁盘（`refresh()`），后台轮询只负责"让引擎及时改变行为"。两条路都要有，缺一条就会出现"界面显示的和实际跑的不一样"。
* **关联**：§12.3

#### 15.3.3 自己写回的内容被自己当成外部改动

* **现象**：日志每 50ms 刷一条 `config reloaded`，引擎反复 reset。
* **根因**：写完文件后没更新"我已经看到的内容"缓存，下一轮轮询发现"文件变了"，再 reload，来回刷。
* **处理**：写入成功后把写出去的字节记进缓存（`lastBytes = bytes`），内容真的不同才 reload。
* **关联**：§12.3

#### 15.3.4 启动器不会删你删掉的键

* **现象**：设置页早就没有"冻结后自动恢复"这一项了，`config.properties` 里 `stallResetTicks=0` 一直躺着。
* **根因**：启动器只重写它认识的字段，未知键原样保留——这为了保护别的插件，但也意味着**退休的键要插件自己清**。
* **处理**：保存时显式移除本插件已删除的键，或在升级说明里让用户删一次文件。
* **关联**：§12.2 / §12.4

#### 15.3.5 properties 值里不要出现 `=`、`:` 和换行

* **现象**：改完某项，读回来是半截。
* **根因**：启动器按行读、按第一个 `=` 或 `:` 切。值里带分隔符，键值就错位。
* **处理**：写入前把值里的 `=` `:` `\r` `\n` 换成空格；结构化数据用逗号分隔的标量列表。
* **关联**：§12.2

### 15.4 反射对接客户端

#### 15.4.1 同名同参数个数的重载：按"名字 + 个数"取方法必炸

* **现象**：注入成功、指令能用、配置能改，**唯独核心功能一次都不触发**，日志里一个红字都没有。
* **根因**：`Minecraft` 有两个 `addScheduledTask`——`(Callable)` 与 `(Runnable)`，名字和参数个数完全一样。按"名字 + 参数个数"遍历 `getDeclaredMethods()`，先命中哪个看 JVM 心情；选中 `Callable` 再传 `Runnable`，`invoke` 抛 `IllegalArgumentException`。异常落在循环的 `catch (Throwable)` 里被吞掉，任务永远进不了主线程队列。
* **处理**：三重保险 —— ① 按**参数类型**取方法，不按个数；② 投递前检查参数类型，拿到 `Callable` 版就包一层 `Executors.callable(task)`；③ 兜底 catch 必须写日志（见 15.4.2）。
* **关联**：§6.3 / §7.2

#### 15.4.2 静默 catch 会把"没生效"伪装成"没触发"

* **现象**：功能不动，日志干净，重启无效，看起来像"触发条件写错了"。
* **根因**：`catch (Throwable ignored) {}` 吃掉了调度/反射异常。上一条坑就是这么被藏了整整一个版本。
* **处理**：所有 catch 至少记一行（前 N 次即可，别刷屏）。判断"是不是被吞了"的技巧：看输出线程名——本该在主线程执行的动作却出现在 IO 线程上，就说明调度失败了。
* **关联**：§7.2 / §7.3

#### 15.4.3 别照映射文件名猜成员名

* **现象**：反射全部落空，`bound:` 行里一堆成员缺失。
* **根因**：按 SRG（`field\_71439\_g`）猜，实际运行时是 MCP 名（`thePlayer`）；客户端的类名已脱混淆。映射文件里两套都在，光看文件名分不出运行时用哪套。
* **处理**：`javap -p` 直接读那个版本实际加载的 class；或者读日志里 agent 打印的成员表。候选顺序留成 MCP → SRG → obf，别只留一个。
* **关联**：§6.3

#### 15.4.4 private 方法不能直接调

* **现象**：编译不过，或运行期 `IllegalAccessException`。
* **根因**：同一个逻辑成员在不同包里可见性不同（例：`PlayerControllerMP.syncCurrentPlayItem()` 在 1.8.9 里是 private，而 MCP 名字看着像 public）。
* **处理**：反射 `setAccessible(true)`；同时准备一条不依赖该方法的退路（例：直接发等价封包），并在测试里把两条路各跑一遍。
* **关联**：§6.3

### 15.5 聊天指令

#### 15.5.1 自己钩聊天 = 跟别人抢同一条消息

* **现象**：两个插件同时装，指令时灵时不灵；或同一条消息被处理两次。
* **根因**：谁先注入谁先拿到消息，顺序不可控（§11.1 讲的就是这件事）。
* **处理**：只向 chat-commands 注册 `ChatCommand`，不碰 `sendChatMessage`、不碰 netty 出站管线。
* **关联**：§11.1 / §11.2

#### 15.5.2 core 类缺席时，链接失败会连累主功能

* **现象**：只启用自己一个插件时，整个插件起不来——连不依赖聊天的那部分功能也一起没了。
* **根因**：`import com.bridger.compat.chat.ChatRouter` 会让类在**验证期**就去解析那个类型。用户没开 chat-commands、core 又不在，`NoClassDefFoundError` 直接把入口类干掉。
* **处理**：把所有对 `com.bridger.compat.\*` 的引用收进一个桥接类，入口只调它并 `catch (Throwable)`。实测：没有 core 时日志一行 `chat: interface unavailable`，主功能照常跑。
* **关联**：§11.2 / §11.6

#### 15.5.3 指令回调在客户端聊天线程

* **现象**：偶发 `ConcurrentModificationException`、渲染错乱，或"改完的状态过一会儿又被改回去"。
* **根因**：`dispatch` 在客户端聊天线程上被调用，而你可能在后台线程同时读写同一份状态。
* **处理**：`handle` 里只做轻量同步操作（改内存值、写文件、交给 `reply`）；重活丢回主线程。
* **关联**：§11.4

#### 15.5.4 `ChatCommand` 里不要出现 Minecraft 类型

* **现象**：指令逻辑没法单测，只能开客户端手点。
* **根因**：接口本身不认识客户端，你却把 `Minecraft` 塞进了实现。
* **处理**：定义一个不依赖游戏的宿主接口（开关、状态串、重载），实现放在入口类里。整条指令逻辑就能用一个假 `ChatReply` 收行，脱离客户端跑断言。
* **关联**：§11.7

### 15.6 Java 语言陷阱

#### 15.6.1 匿名类里的同名方法调用 = 无限递归

* **现象**：一执行某个指令就 `StackOverflowError`，而且**前一行已经正常输出**。
* **根因**：匿名内部类实现了 `statusDetail()`，方法体里又写 `statusDetail()` 想调外部类的静态方法。无参同名调用优先解析到**最内层那个类**，也就是它自己。
* **处理**：改名（`statusDetailText()`），或一律写全限定名 `Outer.statusDetail()`。凡是在匿名类/内部类里调外部同名方法，都按这个规矩来。
* **关联**：§11.4 / §11.7

### 15.7 依赖与门禁

#### 15.7.1 只测"装好了"，没测"该拒的拒了"

* **现象**：插件在别人机器上一装就提示缺前置，自己机器上从来没复现——因为测试环境里前置恰好装着。
* **根因**：只走了顺利路径。前置缺失、前置损坏、开关弹回、级联失败这几条分支一条都没跑过。
* **处理**：按 §4.11 的六条用例各跑一遍，其中至少两条要在一个**干净环境**里跑（隔离的 `LOCALAPPDATA`，见 §8.1），否则你永远测不到"没装前置"的样子。
* **关联**：§4.7 / §4.11

#### 15.7.2 声明了前置，却指望启动器替你装

* **现象**：`requires` 写好了，用户装上你的插件，前置还是没来。
* **根因**：把 `requires` 当成了包管理器。启动器没有仓库解析器，也没有依赖图求解器（§4.3 第三条）。
* **处理**：发布说明里明确写"需要先安装 X"，并在插件详情页给出前置的显示名。启动器能做的只有"拦住你并告诉你去装什么"。
* **关联**：§4.3 / §13.2

### 15.8 测试与验证

#### 15.8.1 只在"平铺目录"里测，路径类 bug 永远测不出来

* **现象**：本地全绿，一上线就"配置不生效"。
* **根因**：测试把 jar 和 `config.properties` 放在同一个临时目录里，恰好等价于那条（错的）"从 jar 位置推目录"路径；真实布局是插件目录与 `inject\` 副本分开。
* **处理**：集成测试按真实布局铺——插件目录 `<LOCALAPPDATA>\Xelun\plugin\<id>\`，jar 副本另放一处，启动前断言日志里的 `config=` 指向插件目录。
* **关联**：§13.2 / §14.1

#### 15.8.2 日志是唯一判据，别靠猜

* **现象**：功能"看起来没生效"，于是改了半天代码。
* **根因**：没有先确认"插件加载了哪份配置、绑定了哪些成员、有没有异常"。
* **处理**：先看四行再动手 —— ① `agent start; ... config=<路径>` → 路径对不对；② `bound: ...` → 反射成员是否全部命中（缺哪个就是哪个名字错了）；③ `chat: registered ...` → 指令有没有挂上，没有就去看 `chat: no router`；④ `launcher.log` 里的 `enable <id>: …` → 门禁过没过。这四行齐了，绝大部分问题不用读代码。
* **关联**：§7.2 / §7.3

#### 15.8.3 改代码必须重启客户端；jar 在运行期被锁

* **现象**：换了 jar 还是旧行为；或重新构建时报"文件被占用"。
* **根因**：类一旦被加载就不会被替换（重新注入只是再走一遍入口，静态量还是旧的）；JVM 加载过的 jar 在 Windows 上被锁住。
* **处理**：验证一律"关客户端 → 换 jar → 重开"；构建失败先检查是不是客户端还开着。想快速迭代就把配置热重载做扎实（§15.3），别指望热替换代码。
* **关联**：§6.1 / §13.1

### 15.9 诊断速查

|症状|先看哪里|多半是什么|
|-|-|-|
|功能完全不动，日志干净|有没有 `loop error` / `main-thread scheduling failed`|反射调度被吞（15.4.1）|
|配置改了不生效|`agent start` 行的 `config=`|路径错（15.2.1 / 15.2.3）|
|配置生效但很慢|轮询是不是只比 mtime|换内容比对（15.3.1）|
|指令没反应、消息上了公屏|有没有 `chat: registered`|没注册上（15.5.1 / 15.5.2）|
|指令报 `StackOverflowError`|指令实现里有没有同名自调用|15.6.1|
|客户端启动即 `LinkageError`|jar 里有没有 `com/bridger/`|15.1.2|
|文案显示成键名|两套语言包 + BUILTIN 是否漂移|15.1.3|
|开关点了弹回、提示缺前置|`launcher.log` 的 `enable <id> refused`|缺必要前置（§4.7 ②）|
|开关弹回后前置却是开着的|级联是不是只走了一层|见 §4.8；检查前置自己的门禁|
|卡片多了「Java 版本需 ≥N」但功能正常|`javaVersion` 是否写高了|15.1.5|
|`/plg` 少一项但功能正常|`inject-native.log` 的 `agent\[i]` / `registry:` 行|见下|

关于 `/plg` 少一项：payload 把插件上报给 `PluginRegistry` 是**在 attach 当时做一次、不重试**的，而 `PluginRegistry` 本身住在承载 core 的 jar 里，只有它已经在 bootstrap 搜索路径上时才可达。所以当某个插件排在"承载 core 的 jar"之前时，那一次上报可能被丢弃，而插件本身已经正常运行（功能、指令都在）。这解释了"功能正常但列表里没有"的现象。排查顺序：① 看 `inject-native.log` 里有没有 `registry: PluginRegistry unreachable`；② 再注入一次，若列表补齐，就说明是那一轮的时机问题。

（这一条的触发顺序尚未在本地复现成定论，写在这里是为了让下一个人少走一遍。）

\---

## 附：文档维护

* 本规范随启动器版本走。改任何一个字段的含义、任何一条门禁的顺序，都要在开头「本版说明」里加一行，否则下一个读文档的人会以为代码写错了。
* 新增描述符字段时，三处同时改：§3.2 字段表、§3.4 降级规则表、对应的实现章节。
* 新增一条门禁时，先写进 §4.7 的顺序表，再改代码。顺序表是这段逻辑的唯一说明。
* 中文篇与英文篇是两份独立全文，改一处必须两处都改。两份的章节号必须完全一致——交叉引用（§4.7）在两篇里指同一件事。

\---

\---

# Xelun Plugin Development Specification v2.1

This is the complete English text. The Simplified Chinese text is in the first half of this file. The two are equivalent and do not interleave.

Applies to: launcher 1.2.4+, descriptor `formatVersion 1`

\---

## About This Version

v2.0 is a rewrite, not an increment. Three kinds of change relative to v1.1:

**Structure.** Dependencies and version requirements used to be chapter 15, eleven chapters away from the descriptor (chapter 3). They are a part of the descriptor, so v2.0 moves them to chapter 4, immediately after it. Lifecycle, entry points, errors and debugging shift down accordingly; publishing sits next to drag-and-drop; the pitfalls chapter stays last.

**Two separate texts.** v1.0 and v1.1 interleaved a Chinese paragraph with an English summary, which forced the reader to jump between languages line by line. v2.0 is two complete texts: Chinese first, English second, each read from title to appendix.

**Content.** The three declarations introduced in v1.1 (`javaVersion` / `launcherVersion` / `requires`) are covered in one chapter here — declaration, display, gating, cascade, tests — instead of being spread across three. Two pitfalls missed in v1.1 were added (over-declaring the JDK, testing only the happy path).

Every technical statement from v1.0 and v1.1 survives in v2.0. What was removed is duplicated paragraphs and stale version notes.

\---

## Contents

**Part I · Foundations**

1. [Overview](#1-overview)
2. [Architecture and Layout](#2-architecture-and-layout)
3. [Descriptor](#3-descriptor)
4. [Dependencies and Version Requirements](#4-dependencies-and-version-requirements)

**Part II · Runtime**

5. [Lifecycle](#5-lifecycle)
6. [Entry Points and API Boundaries](#6-entry-points-and-api-boundaries)
7. [Errors and Logging](#7-errors-and-logging)
8. [Debugging](#8-debugging)

**Part III · Development Rules**

9. [Java Version](#9-java-version)
10. [Internationalisation](#10-internationalisation)
11. [Chat Commands](#11-chat-commands)
12. [Plugin Settings](#12-plugin-settings)

**Part IV · Distribution**

13. [Publishing](#13-publishing)
14. [Drag-and-drop Edge Cases](#14-drag-and-drop-edge-cases)

**Part V · Experience**

15. [Pitfalls and Lessons](#15-pitfalls-and-lessons)

\---

# Part I · Foundations

## 1\. Overview

### 1.1 What a Plugin Is

A plugin is **one jar with a descriptor inside it**. No install script, no registry keys, no global config — the launcher puts the jar in a folder named after the plugin's id, and that folder is everything it owns.

### 1.2 Three Hard Rules

1. **The jar root must contain `plugin.json`.** Without it the launcher treats the file as "not a plugin" and refuses it; not a single byte reaches the plugin store.
2. **A plugin must be self-contained.** Everything it needs — classes, resources, native libraries — lives inside the jar. `depends` is a reserved field and `requires` is a declaration field; neither will fetch somebody else's jar for you (§4).
3. **A plugin writes only inside its own folder.** Any write outside it is a violation (§6.5).

### 1.3 Scope

This specification describes the machinery shared by **third-party plugins** and the **bundled agent**. The bundled agent differs in exactly two places: the launcher seeds it instead of the user dragging it in (§5.3), and it is the only plugin that gets Xelun's own settings table (§12.1). Everything else is identical.

Where this document says "must", it is an acceptance criterion. Where it says "recommended", it is experience. The wording keeps the two apart; do not read them as the same strength.

\---

## 2\. Architecture and Layout

### 2.1 From a Drop to the JVM

```
①  the user drops foo.jar
        │  renderer: ui/drag-drop.js (state machine) → importPlugin(path)
        ▼
②  main process plugins.inspectJar(path)      read-only: is it a file / a jar / its size / does the descriptor parse
        │   → only then a confirmation dialog (name, version, clients, size, replace?, prerequisites present?)
        ▼
③  main process plugins.importPlugin(path, onProgress)
        │   0.05 validate → 0.10..0.90 stream copy → 0.94 write descriptor copy → 1.00 done
        ▼
④  %LOCALAPPDATA%\Xelun\plugin\<id>\
        │   foo.jar  plugin.json  state.json  logs\plugin.log  data\
        ▼
⑤  the user flips the switch
        │  plugins.setEnabled(id, true) → the three gates of §4.7
        ▼
⑥  the user clicks "Launch"
        │  plugins.activeAgentJar() picks the first enabled && runtime==='agent' && intact plugin
        ▼
⑦  the launcher spawns the injector: inject.exe --pid <pid>
        │  the injector picks the enabled plugins from their state.json, copies their
        │  jars into inject\, and writes the agent= / entry= / id= lines of bootstrap.ini
        ▼
⑧  the payload AddToBootstrapClassLoaderSearch that path, then attaches to the client JVM
```

Step ⑤ is the one added in v1.1, and the only structural difference from the v1.0 flow: **enabling is no longer an unconditional write to disk**. It passes through the prerequisite and version checks of §4.7.

**Why the injector picks the jars instead of the launcher handing over a path**: the `agent=` line in `bootstrap.ini` already existed, and the injector reads `state.json` anyway. The launcher only supplies `--pid`, so the two sides cannot disagree about which plugin is enabled.

### 2.2 On-disk Layout

```
%LOCALAPPDATA%\Xelun\plugin\
└─ bridgetap\                         ← folder name = safeId(descriptor.id)
   ├─ BridgeTap-2.6.0.jar             the plugin itself (one jar per folder, no exceptions)
   ├─ plugin.json                     descriptor copy + source fingerprint (launcher writes it; do not edit)
   ├─ state.json                      enabled / importedAt / source
   ├─ version.txt                     used when seeding the bundled plugin (third-party plugins have no such file)
   ├─ logs\plugin.log                 the trail the launcher keeps on the plugin's behalf
   └─ data\                           the plugin's own files; the launcher never touches them
```

`inject.exe` reads nothing else: `entry` from `plugin.json`, `enabled` from `state.json`, and the single `\*.jar` in the folder. Each injection copies the jar to `%LOCALAPPDATA%\Xelun\inject\bridgetap-agent-<stamp>-<index>.jar`, because a jar the JVM has loaded stays locked and the same filename cannot be written a second time.

**Settings are not in the plugin folder** for the bundled agent. They belong to the game, live in the client's own `config/bridgetap.properties`, are edited by the launcher and read by the agent at run time. One schema, one file, one editing surface — a second copy in the plugin folder would mean two sources of truth for the same numbers.

Third-party plugins are the exception: such a plugin has no reason to write into the Minecraft install directory, and it very likely is not running a client at all. Its settings live in **its own folder** instead; see §12.3.

### 2.3 Code Boundaries

|Layer|File|Rule|
|-|-|-|
|store|`src/main/plugins.js`|Files only: scan, import, enable, delete. Knows no DOM, knows no injection|
|inject|`src/main/inject/\*`|Takes one jar path and does not care where it came from|
|ui|`src/renderer/scripts/ui/plugins-view.js`, `drag-drop.js`|Paints only, never touches the filesystem. The drag state machine **does not access the DOM**; it is driven through injected dependencies|
|contract|`src/shared/contract.js`|The only source of channel names; neither side may hard-code a string|

When adding a plugin-related capability, the order is fixed: contract → main process → preload → UI. Skipping a step produces either "clicking does nothing" or "the channel name does not match".

\---

## 3\. Descriptor

### 3.1 Location and Encoding

* `plugin.json` at the jar's **root** (not inside `META-INF/`, not in a subfolder)
* UTF-8, no BOM
* No comments, no trailing commas (plain JSON)

### 3.2 Fields

|Field|Type|Required|Notes|
|-|-|-|-|
|`id`|string|no|Defaults to `name`. Normalised into a safe folder name (strips `\/:\*?"<>\|` and control characters). **Never change it after release** — it is the folder name, so changing it makes a different plugin|
|`name`|string|**yes**|Display name. An empty string is refused|
|`version`|string|**yes**|Semantic versioning recommended. Used for display and for the "will be replaced" prompt|
|`clients`|string\[]|no|Supported clients, values `blc` / `lc`. The UI paints icons in the fixed order `blc` → `lc`, **not** in array order|
|`description`|string|no|One sentence. Appears on the plugin detail page only|
|`runtime`|string|no|Defaults to `agent`. Currently only `agent` is actually injected|
|`entry`|string|no|Fully-qualified entry class. **The injector starts the plugin through it** (`inject.exe` writes it into the `entry=` line of `bootstrap.ini`; the payload resolves that class inside the target JVM). The launcher uses it too: only a plugin whose `entry` is exactly `com.bridger.compat.agent.Bootstrap` is treated as the bundled agent and gets Xelun's own settings table (§12.1)|
|`settings`|object\[]|no|The plugin's own settings declaration; each item is one control (§12.2). An empty array or an absent field means "this plugin has no settings"|
|`configSource`|string|no|Defaults to `client` (this plugin has a settings area). Only an explicit `"none"` means "no settings area", even when `settings` is declared|
|`javaVersion`|number|**yes**|The **highest** JDK this plugin was compiled with. Java 8 remains the development baseline, but the version actually used must be stated (§9.9)|
|`launcherVersion`|string|no|Minimum launcher version, shaped like `">=2.0.1"`. When unmet the plugin cannot be enabled (§4.7)|
|`requires`|object|no|Prerequisite declaration with `required` / `recommended` levels (§4.2)|
|`depends`|object|no|**Reserved**, read but not acted on. New plugins should use `requires` (§4.4)|
|`source`|string|—|Jar fingerprint (`size:mtime`) **written by the launcher**. Authors should not write it; it would be overwritten anyway|

### 3.3 Minimal Example

```json
{
  "id": "stamina",
  "name": "Stamina Bar",
  "version": "0.4.1",
  "clients": \["blc", "lc"],
  "description": "Draws a stamina ring next to the crosshair.",
  "runtime": "agent",
  "entry": "com.example.stamina.StaminaAgent",
  "configSource": "client",
  "javaVersion": 8,
  "launcherVersion": ">=1.2.4"
}
```

A full example with prerequisites and a higher JDK is in §4.5.

### 3.4 Validation and Degradation

`inspectJar()` checks in order before writing anything, and returns the matching `code` at the first failure:

|code|Triggered when|What the user sees (Chinese pack)|
|-|-|-|
|`not-a-file`|empty path, not a regular file|选中的不是一个文件|
|`unreadable`|`statSync` / read failed|读不了这个文件：…|
|`not-jar`|extension is not `.jar`|只能安装 .jar 插件文件|
|`empty`|zero bytes (usually antivirus quarantine)|这个文件是空的 · 常见于被杀毒软件隔离…|
|`too-large`|above `MAX\_PLUGIN\_BYTES` (64 MB)|插件文件超过 64 MB|
|`no-descriptor`|no root-level `plugin.json` in the jar|这个 jar 里没有 plugin.json · 它不是 BridgeTap 插件|
|`bad-descriptor`|JSON parse failure / no `name` / no `version`|插件描述符有误：…|
|`failed`|copy or write failed|安装失败：…|

**Descriptor-level degradation** (never refuses the import; at most one line is missing from the UI):

|Case|Handling|
|-|-|
|`javaVersion` absent|Treated as `8`; no JDK badge on the card. The import still succeeds — plugins from the v1.0 era do not have this field|
|`javaVersion` not a positive integer|Same as above, treated as `8`|
|`requires` malformed (not an object, an id is not a string)|The whole `requires` is dropped; the plugin installs normally and is treated as having no prerequisites|
|`launcherVersion` unparseable|Treated as undeclared; does not block enabling|

**The UI owns the copy**: the main process returns an English `error` (for the log) and a stable `code`; the UI translates the `code` (`plugin.err.<code>`). A new error branch must supply both.

### 3.5 Version and Replacement

Import is idempotent by `id`. Re-importing the same id is an **update**: the jar and the descriptor copy are replaced, while `state.json` (enabled state), `data/` and `logs/` survive untouched.

`version` is for display and for the "will replace vX" line in the confirmation dialog. **There is no comparison and no downgrade guard** — rolling back is dragging the older build again. That is deliberate: plugin authors switch back and forth all day while debugging.

\---

## 4\. Dependencies and Version Requirements

This chapter covers three things: how a plugin declares (§4.1–§4.5), how the UI shows it (§4.6), and how the switch gates it (§4.7–§4.9). Together they are the mechanism.

Three principles come first; every rule below is one of them, spelled out:

1. **Installing and enabling are two different things.** A missing prerequisite does not block the import — the user has to get the plugin onto disk first before they can even see the message telling them what to install. Separating "cannot install" from "cannot use" leaves the user with at least half the information.
2. **A required prerequisite gates enabling; it does not change anyone else's state.** Switching off a prerequisite does not switch off its dependents — it marks their cards. Automatic cascading shutdown would turn "I just want to turn this off for a minute" into "a whole row went off and I have to click them all back on".
3. **Name names.** The toast must carry the missing prerequisite's **display name**. The user's next action is to go install that thing; withholding the name makes them guess.

### 4.1 The Three Declarations

|Field|What it declares|When unmet|
|-|-|-|
|`javaVersion`|Minimum JVM the plugin needs|**Does not gate**, only badges the card (§4.6)|
|`launcherVersion`|Minimum launcher version|Gates enabling; the switch springs back (§4.7 ①)|
|`requires`|Prerequisite plugins (required / recommended)|Required missing gates enabling; recommended missing only notifies (§4.7 ②③)|

Only `javaVersion` does not gate. The launcher cannot read the client JVM's version before attaching, and after attaching it is too late to refuse — the full argument is in §9.9.3. The other two are decidable at the moment of enabling, so they are real gates.

### 4.2 Two Levels of Prerequisite

```json
"requires": {
  "required": { "chat-commands": ">=1.0.0" },
  "recommended": { "bridgetap": ">=2.6.0" }
}
```

* `required` (hard prerequisite): without it the plugin **cannot be enabled**. The toggle is refused and springs back to off.
* `recommended` (soft prerequisite): without it the plugin enables normally, with one toast saying it works better with that plugin installed.
* Both levels map `{ "<plugin id>": "<version constraint>" }`, the same shape as `depends`. The constraint is **display only** for now; it is not compared (same reason as §3.5: this ecosystem rolls back constantly, and pinning versions only blocks the author).
* The key is the **plugin `id`**, not the display name and not the folder name. Since `id` is normalised into the folder name, using the folder name as a key breaks the moment somebody changes `id`.
* Either level may be omitted, and so may `requires` as a whole.

**Why not one field for both levels.** `depends` is a flat map: it can say *who* you need, not *how badly*. The launcher treats the two cases completely differently — one springs the switch back, the other shows a toast — and a single field cannot carry that distinction.

### 4.3 Three Semantic Rules

1. **No self-reference**: if the plugin's own `id` appears under `required` or `recommended`, that entry is ignored. A plugin that is its own prerequisite would wait for itself, which is a deadlock.
2. **No transitive guarantee**: if A requires B and B requires C, A only needs to declare B. The launcher expands B's `required` when enabling A (§4.8), but **authors must not rely on that to skip declarations** — the user may also disable B on its own.
3. **No automatic installation**: declaring a prerequisite never makes the launcher download or copy somebody else's jar. It only affects whether enabling is allowed and what is shown. This is the same statement as the second hard rule in §1.2: there is no repository resolver and no dependency-graph solver here.

### 4.4 What Happens to `depends`

* Still read, still performs no action, still never blocks loading — exactly as in v1.0.
* New plugins should write `requires`. When both are present, **only `requires` counts**; `depends` is ignored (not merged, not unioned), so that removing a prerequisite is not undone by a leftover old field.
* `depends` will be removed in the next major descriptor version. Until then it stays "readable, inert".

### 4.5 Full Example

```json
{
  "id": "autogg",
  "name": "AutoGG",
  "version": "1.0.1",
  "clients": \["blc", "lc"],
  "entry": "com.example.autogg.Agent",
  "javaVersion": 17,
  "launcherVersion": ">=2.0.1",
  "requires": {
    "required": { "chat-commands": ">=2.6.0" },
    "recommended": { "bridgetap": ">=2.6.0" }
  },
  "settings": \[
    { "key": "enabled", "type": "switch",
      "label": { "zh-CN": "自动GG", "en": "AutoGG" },
      "defaultValue": "true" }
  ]
}
```

This plugin was compiled with JDK 17 (the card will show "Requires Java ≥17"), demands launcher ≥2.0.1, cannot be enabled without chat-commands, and enables fine without bridgetap but says so.

### 4.6 Display

#### 4.6.1 The JDK Badge on the Card

When `javaVersion` is declared and **greater than 8**, the plugin card shows one line:

```
Requires Java ≥17
```

Java 8 gets no badge: it is the baseline, nearly every plugin is 8, and a "needs ≥8" line on every card is noise. So the rule is **show it only above the baseline** — the threshold itself is always the declared number.

|Declared|Card|Toast|
|-|-|-|
|absent / invalid|no badge|none|
|`8`|no badge|none|
|`17`|`Requires Java ≥17`|none|
|`21`|`Requires Java ≥21`|none|

The badge sits in the existing card meta row (right of the version, monospace, `--ink-3`) and does not open a new line. It is **a notice, not a gate** — the switch still flips (see §9.9.3).

#### 4.6.2 The Prerequisite Section on the Detail Page

Two rows, each present only when its list is non-empty:

```
Required      chat-commands
Recommended   bridgetap
```

* Each row lists **display names only**, no version constraints (constraints do not participate in any decision; printing them only suggests they do).
* Installed prerequisites use normal ink; missing ones use `--ink-3` plus `· not installed`.
* This section offers no "install for me" button: the launcher cannot download anything, and a button that can only say "go get it yourself" is worse than no button.

### 4.7 The Gate

Flipping the switch on a card, or clicking "Enable" after an import, runs the same decision. The order is fixed and **stops at the first unmet condition**:

```
① launcherVersion      → unmet: toast + spring back, stop
② requires.required    → missing: toast + spring back, stop
③ requires.recommended → missing: toast, continue
④ pass                 → enable (and cascade required prerequisites per §4.8)
```

#### ① Launcher too old

```
toast: Needs launcher v2.1.0 or newer (running v2.0.1)
switch: springs back to off
```

This one comes first because it makes the plugin **unable to run at all** (a bridge method may be missing), which is harder than a missing prerequisite. It offers no "enable anyway" — enabling would only crash later.

#### ② Required prerequisite missing

```
toast: Requires chat-commands before it can be enabled
switch: springs back to off
```

* Every missing one is listed, separated by commas: `Requires chat-commands, hud-core before it can be enabled`. Above three, list the first three followed by `and N more` — a toast is one line, and "there are four" is more useful than a complete list that does not fit.
* **"Installed" means**: the folder exists, `state.json` is readable, and it contains exactly one jar. This is the same predicate the list uses to decide whether to show the plugin at all — a second predicate would eventually produce "the list shows it but the toast says it is not installed".
* **"Enabled" means**: `state.json.enabled === true`. Import leaves a plugin enabled by default, so normally "installed" implies "enabled"; only a plugin the user switched off falls into the cascade branch of §4.8.
* The plugin's own `state.json` stays at `enabled: false`. No optimistic write: after a failed decision the switch resets visually (rather than being set true and rolled back), so a process killed mid-decision cannot leave a bogus "enabled" on disk.

#### ③ Recommended prerequisite missing

```
toast: Works better with bridgetap
switch: stays on, enabling completes
```

* Notice only. The copy says "works better with", not "requires", because the only thing the user has to go on is that difference in wording.
* Multiple missing entries are joined the same way and truncated at three.
* **No repeats**: one toast per plugin per session. The user has already decided to ignore it; showing it on every flip only teaches them to ignore all toasts.

#### Installing does not enable

When a newly imported plugin declares a required prerequisite that is missing, the confirmation dialog carries a line `requires chat-commands (not installed)`, the import completes, and `state.json` lands at `enabled: false`. The user sees the switch off and knows they must deal with the prerequisite first — which surfaces the problem earlier than "imports, auto-enables, fails at launch".

### 4.8 Cascading Enable

When a **required prerequisite is installed but not enabled**, enabling the plugin turns it on too:

```
user enables A
  → A.required = { B }
  → B installed, not enabled
  → enable B (B's own gates apply: B's launcherVersion, B's required)
      → if B also requires C, keep going down
  → once B passes, enable A
```

Four rules:

1. **The order is dependency order, not alphabetical.** B is enabled before A; if B requires C, then C → B → A. The implementation is a depth-first expansion and has nothing to do with filesystem order.
2. **Any failure fails the whole operation.** If C is missing and B cannot start, then A is not enabled either, every switch springs back, and the toast reports the **outermost** reason: `Requires B, which cannot be enabled (missing C)`. There is no "enable what you can" — a half-enabled graph is harder to diagnose than nothing enabled.
3. **Already-enabled prerequisites are left alone** and their gates are not re-run. The cascade only touches "installed + disabled" entries.
4. **A cycle is refused outright**, with the toast `Circular dependency; cannot enable`, and no attempt to break it. Cycles get a second layer of protection beyond the self-reference rule in §4.3: with A requiring B and B requiring A, the depth-first walk returns to a visited node and the whole operation fails. A broken descriptor costs you those two plugins, not a launcher spinning forever.

Every step of a cascade is logged to `launcher.log`, one line each:

```
2026-12-09T18:20:11.000Z enable autogg: cascading (required: chat-commands)
2026-12-09T18:20:11.000Z enable chat-commands: ok
2026-12-09T18:20:11.000Z enable autogg: ok
```

### 4.9 After a Prerequisite Is Switched Off

Switching a plugin off does **not** switch off its dependents (see principle 2 in §4), but the UI has to make that visible:

|State|Card|
|-|-|
|All required prerequisites enabled|normal|
|A required prerequisite is installed but disabled|a `!` marker at the card's top-right; on the detail page that row uses `--ink-3` plus `· disabled`; the switch **stays on**|
|A required prerequisite is not installed|same, with `· not installed`. This only happens when something was uninstalled after the fact|

The marker does not block injection. If the prerequisite is off at injection time, the plugin fails on its own terms (depending on how it uses that prerequisite) and the reason lands in `agent.log`; the launcher does not second-guess it, because it does not know which part of the prerequisite the plugin depends on.

The marker exists to tell "I turned that off yesterday" apart from "it broke by itself".

### 4.10 Copy and Keys

All of it goes through the language pack (§10), never hard-coded:

|Key|Chinese|English|
|-|-|-|
|`plugin.java.requires`|`Java 版本需 ≥{0}`|`Requires Java ≥{0}`|
|`plugin.dep.missingRequired`|`该插件需要前置 {0}，安装后方可启用`|`Requires {0} before it can be enabled`|
|`plugin.dep.missingRequiredMore`|`该插件需要前置 {0} 等 {1} 个，安装后方可启用`|`Requires {0} and {1} more before it can be enabled`|
|`plugin.dep.missingRecommended`|`该插件推荐安装前置 {0}`|`Works better with {0}`|
|`plugin.dep.notInstalled`|`未安装`|`not installed`|
|`plugin.dep.disabled`|`未启用`|`disabled`|
|`plugin.dep.cascadeFailed`|`该插件需要前置 {0}，而 {0} 无法启用（{1}）`|`Requires {0}, which cannot be enabled ({1})`|
|`plugin.dep.cycle`|`前置关系存在循环，无法启用`|`Circular dependency; cannot enable`|
|`plugin.launcher.tooOld`|`该插件需要启动器 v{0} 或更高版本，当前为 v{1}`|`Needs launcher v{0} or newer (running v{1})`|
|`plugin.dep.section.required`|`必要前置`|`Required`|
|`plugin.dep.section.recommended`|`推荐前置`|`Recommended`|

`{0}` receives an already-joined string of **display names** (comma-separated). Whole sentences go to translators; code never assembles a sentence from fragments — word order differs between languages, which is rule 4 in §10.3.

### 4.11 Tests

Every branch in this chapter must run without a client: the decision reads only the descriptor and `state.json`, never the game. `tests/test-plugin-deps.cjs` covers the cases below, and a new plugin (bundled ones included) should self-check the same list before submitting:

1. **Only a recommended prerequisite missing**: enabling succeeds, one toast, `state.json.enabled === true`
2. **Required missing**: enabling refused, `state.json.enabled` still `false`, the toast contains the display name
3. **Required installed but disabled**: after enabling, both plugins have `enabled === true`, and the prerequisite is written before the dependent
4. **A cascade layer fails**: the whole operation fails, all three plugins are `false`, the toast points at the outermost reason
5. **Cycle**: both refused, no `enabled: true` is written, no infinite loop
6. **Launcher too old**: fires before the prerequisite checks, and the toast carries both version numbers

```js
const result = await plugins.setEnabled('autogg', true, { launcherVersion: '2.0.1' });
assert.equal(result.ok, false);
assert.equal(result.code, 'missing-required');
assert.deepEqual(result.missing, \['chat-commands']);
assert.equal(readState('autogg').enabled, false);
```

Cases 4 and 5 are the easiest to write and never run: "three plugins, the middle one broken" is hard to set up by hand. Building `plugin/<id>/` and `state.json` as fake folders directly is much faster than launching the app three times.

\---

# Part II · Runtime

## 5\. Lifecycle

### 5.1 States and What They Touch

|Action|Entry|File effect|Reversible|
|-|-|-|-|
|**install**|drag / "Import plugin"|create folder, write jar, write `plugin.json`, write `state.json`, create `data/`|delete the folder|
|**load**|"Launch"|no disk change. `activeAgentJar()` picks the enabled agent plugin; the injector takes its own list|—|
|**enable**|switch → right|`state.json.enabled = true`. **Must pass the gates of §4.7**|yes|
|**disable**|switch → left|`state.json.enabled = false`. **Never spawns the injector afterwards**|yes|
|**uninstall**|detail page, "Delete plugin"|deletes the whole folder, `data/` and `logs/` included|**no**|
|**update**|drag the same id again|replace jar, rewrite `plugin.json`; `state.json`, `data/`, `logs/` survive|drag the old build back|

### 5.2 What Enable and Disable Mean

**Disable means "not loaded", not "loaded and ignored"**: `inject()` asks once whether any plugin is enabled and, when it is empty, fails with "no enabled plugin" without even creating the injector process. Otherwise it would run the agent embedded in itself, which is the exact opposite of disabled.

**Enable has conditions**: a missing required prerequisite refuses the toggle and springs it back (§4.7). A change in a prerequisite's own state does not reach back into its dependents — switching a prerequisite off leaves them enabled but non-functional, and the UI marks their cards (§4.9). The reason is that automatic cascading shutdown would switch off a whole row when the user only wanted to pause one thing, which is harder to recover from than leaving them be.

### 5.3 Seeding the Bundled Plugin

The bundled agent is reconciled on every launch by `plugins.seedBuiltin(jar)`: `version.txt` records the version plus the source jar's fingerprint, and any difference triggers a reseed (swap the jar, rewrite the descriptor copy, keep `state.json` / `data/` / `logs/`).

**Why a fingerprint instead of a version number**: the agent jar is called `2.6.0` in all three builds while its descriptor changed. In the release that compared version numbers only, the cache stayed on the old jar forever and the plugin settings page rendered blank.

`version.txt` is unique to the bundled plugin — third-party plugins have no such file and therefore can never be overwritten by a reseed.

\---

## 6\. Entry Points and API Boundaries

### 6.1 Two Entry Contracts

Injection does not go through the attach protocol (clients like Lunar ship `-XX:+DisableAttachMechanism` and have no attach listener at all). Instead `inject.exe` pushes payload.dll into the target process, and the payload resolves the entry class directly inside the target JVM. Hence two contracts:

|Contract|What the entry class provides|Used by|
|-|-|-|
|**BridgeTap-compatible**|`static void runNative()` + `static byte\[] transformBytes(String, byte\[])`|Plugins that **install their own bytecode hook**: the overlay agent (entry `com.bridger.compat.agent.Bootstrap`) and chat-commands (entry `com.bridger.compat.chat.CommandRouter`)|
|**Generic**|`static void agentmain(String)`|Plugins that only need to run inside the JVM and take no part in transformation|

Resolution order: the `entry` from `plugin.json`; if that class offers neither contract, `com.bridger.compat.agent.Bootstrap` from the same jar.

**`agentmain(String, Instrumentation)` is never called** — there is no `Instrumentation` object on this path (bypassing the attach API is the entire point of the payload), and passing null only fails later.

`Agent-Class` / `Premain-Class` in `Manifest.MF` matter only to `-javaagent` and attach routes; they are useful for local debugging and invisible to native injection.

### 6.2 Multiple Hook Contracts

**Several BridgeTap-compatible contracts may live in one process** (up to 8). Each gets its own `runNative()`, and the transform is offered to them in `bootstrap.ini` order until one returns non-`null`.

The coordination protocol is "not my class, return null": each jar patches only its own handful of methods, so no class is ever rewritten twice and the jars load in either order.

This landed in 1.4.5. Before that only the first jar offering the contract was accepted (the rest logged a skipped line). With one plugin installing hooks, one slot was enough; once chat-commands brought its own hook, one slot would have silently starved whichever jar was listed second.

### 6.3 What a Plugin Gets

|Resource|How|Access|
|-|-|-|
|Its own jar path|Passed by the launcher through the `agent=` line of `bootstrap.ini`|read-only|
|Its own folder|`%LOCALAPPDATA%\Xelun\plugin\<id>` — built from the id, never from the jar (that is the deployed copy, see §15.2.2)|read/write; prefer `data/` and `logs/`|
|The client config file|The client's own `config/bridgetap.properties` (the agent reads it through `Config`)|read-only; writes belong to the launcher's settings UI|
|The plugin's own settings|Third-party plugins: `<plugin folder>/config.properties`; bundled agent: the client config|read-only; the launcher writes them (§12.3)|
|The client JVM|after attaching|the plugin's own responsibility. The launcher provides no sandbox|

### 6.4 What the Launcher Offers

A plugin **does not talk to the launcher** — no socket, no IPC, no plugin-registered RPC. Exactly three contracts exist:

1. **the jar path** (passed in one direction at injection time)
2. **the config file** (the launcher writes, the plugin reads)
3. **the log file** (the plugin writes into its own `logs/`, the launcher reads it for display)

The switch, the settings and the delete button all work through the descriptor and the filesystem, never through the plugin's code. That is deliberate: a crashed plugin still shows its state, can still be disabled and can still be deleted.

Prerequisites travel the same road: they live in the descriptor, the launcher reads them, and a plugin neither needs to know who depends on it nor can change anyone's enabled state at run time.

### 6.5 Prohibited

* Writing anywhere **outside** the plugin folder (except the client's `config/`, and only through the launcher)
* Modifying `source` in `plugin.json` or anything in `state.json` (the launcher's source of truth; a change is corrected on the next scan, but it produces the illusion of "the switch flipped itself back")
* Shipping a second descriptor trying to shadow the root `plugin.json`
* Inferring your location from a fixed `%LOCALAPPDATA%` path — see §15.2
* Probing or interfering with other plugins' enabled state at run time (prerequisites are declared in the descriptor, §4.2)

\---

## 7\. Errors and Logging

### 7.1 Where Logs Go

|File|Written by|Contents|
|-|-|-|
|`%APPDATA%\Xelun\launcher.log` (packaged build)|launcher|boot trace, plugin seeding/import/enable/disable/delete, one line per event|
|`<plugin folder>\logs\plugin.log`|launcher, on the plugin's behalf|`2026-11-29T15:10:00.000Z imported Demo 1.0.0 from demo.jar`|
|`%LOCALAPPDATA%\Xelun\agent.log`|agent|runtime log; this is what the "Runtime log" page shows|
|`%LOCALAPPDATA%\Xelun\inject-native.log`|payload|per-jar mount results at injection time (the `agent\[i]` lines)|

### 7.2 Format

```
<ISO-8601 time> <action> <object> <result>
2026-11-29T15:10:00.000Z imported Demo 1.0.0 from demo.jar
2026-11-29T15:10:42.000Z disabled
2026-12-09T18:20:11.000Z enable autogg: cascading (required: chat-commands)
2026-11-29T15:11:03.000Z removed obsolete config.properties (settings moved to the client config)
```

* One line per event; no multi-line stack traces in `plugin.log`
* A failure carries the original reason, never a bare `failed`
* **The one sentence shown to the user necessarily loses the diagnostic detail.** That detail must land in the log. "Which folder was it that went empty" is the whole answer when a file disappears; it does not fit in a toast, but it has to live in the log

### 7.3 How a Plugin Should Report Errors

1. Failure during start-up → write to `agent.log` with a `\[plugin-id]` prefix, e.g. `\[stamina] FATAL: crosshair hook not found (MC 1.8.9 expected)`
2. Do not swallow exceptions. An exception thrown during attach gets wrapped by JVMTI into a stack nobody can read, and the launcher can only say "injection failed"; catching it yourself and logging one readable line beats making the caller guess
3. Do not log to `System.out`: the client redirects it into its own logging, and your lines end up mixed into somebody else's output

\---

## 8\. Debugging

### 8.1 Fastest Loop

```bash
# 1) run in an isolated environment; never touch your real config
cd Xelun-Launcher
BT\_USER\_DATA="C:/tmp/bt-dev/appdata" \
LOCALAPPDATA="C:/tmp/bt-dev/local" \
APPDATA="C:/tmp/bt-dev/appdata" \
npx electron . --remote-debugging-port=9222

# 2) the plugin folder is
#    C:/tmp/bt-dev/local/Xelun/plugin/<id>/
# 3) drag the jar into the window (or drop it into that folder; it is picked up on restart)
```

**Both environment variables must be isolated**: `BT\_USER\_DATA` only changes `app.getPath('userData')`, not the real client directory that `pathFromClient()` probes. Isolate one and your test writes land in your real `%APPDATA%\.minecraft\config`.

### 8.2 What You Can Check Without the Game

```bash
# does the descriptor parse (simulating the launcher's check)
unzip -p demo.jar plugin.json | node -e "
const fs=require('fs');
const d=JSON.parse(fs.readFileSync(0,'utf8'));
console.log({id:d.id,name:d.name,version:d.version,clients:d.clients,
             javaVersion:d.javaVersion,launcherVersion:d.launcherVersion,requires:d.requires});
"

# is the entry class there (the most common cause of attach failure)
unzip -l demo.jar | grep -i 'StaminaAgent.class'
unzip -p demo.jar META-INF/MANIFEST.MF
```

The dependency decision also runs headless (§4.11): lay out fake folders and `state.json`, then call `setEnabled` directly.

### 8.3 UI-side Debugging

```bash
# read the renderer's real state; more reliable than a screenshot
curl -s http://127.0.0.1:9222/json/list
# then read the DOM through CDP Runtime.evaluate:
#   document.querySelectorAll('#pluginsGrid .pcard').length
#   document.querySelector('.pcard \[data-badge="java"]')?.textContent
```

Automated drag tests live in `tests/test-drag.cjs`: the state machine never touches the DOM, so all 13 edge cases run without a mouse.

```bash
npm test          # tests/test-drag.cjs + tests/test-import.cjs + tests/test-plugin-deps.cjs
```

### 8.4 Symptom → Cause

|Symptom|Look here first|
|-|-|
|Dropping does nothing|jar extension? `inspectJar`'s code says which. Synthetic drag events carry no real path and `pathForDroppedFile` returns empty|
|Installed but not in the list|Is `plugin.json` at the jar root? Check the path prefixes with `unzip -l`|
|In the list but the settings page is empty|Is `configSource` set to `"none"`? Or is the `plugin.json` copy in the folder stale (delete it and rescan, or restart)|
|"No enabled plugin" on Launch|The switch is off, or `runtime` is not `agent`|
|Injection failed|The `Agent-Class` lines in `agent.log`; whether the jar path contains non-ASCII characters|
|The switch flips itself back|`state.json` was corrupted by the plugin|
|The switch springs back, toast about a prerequisite|§4.7; `launcher.log` has `enable <id> refused (missing required: …)`|
|The switch springs back, toast about the launcher version|§4.7 ①; `launcher.log` has `refused (launcher too old: need 2.1.0, have 2.0.1)`|
|The card says "Requires Java ≥17" but injection fails|That is a notice, not a gate. Check the client JVM version, §9.8|

\---

# Part III · Development Rules

## 9\. Java Version

### 9.1 Java 8 Recommended, No Longer Required

**The development baseline is Java 8 — recommended, but no longer mandatory.** A plugin may target a higher JDK; the cost is that it only loads on a client JVM at least that new. Every plugin therefore **must** declare its highest JDK in `javaVersion` (§3.2, §9.9), and the launcher uses that number to badge the card.

When developing for 8, source syntax, compile target and runtime environment should all be 8 — §9.3 through §9.8 are the rules for exactly that case. Once you declare a higher version those rules no longer apply, and the author takes on the responsibility of "it runs on the target client" themselves.

### 9.2 Why 8 Is Still the Recommendation

* The jar is loaded into the **client's own JVM** by the payload through `AddToBootstrapClassLoaderSearch`, not into the JDK you built with. Building on 21 while the client runs 8 is the normal case.
* A Java 8 JVM loading a major 53+ class throws `UnsupportedClassVersionError` **at class-load time**. The payload only sees `Class.forName` fail, the log says `... not loadable from bootstrap`, and the UI says "injected but nothing happened" — the failure most easily mistaken for a wrong path or a missing dependency.
* The same jar may also land on a Java 17/21 client (newer Badlion builds). **Upward compatibility is free**: 17 loads major 52; the reverse does not hold. That makes 8 the only common floor, and there is no need to ship two packages per client.
* This is not a paper rule: builds up to 2.5.1 of this project were major 61 (Java 17); 2.6.0 was the first at 52.

### 9.3 Compiler Flags: Use `--release 8`

```bash
javac --release 8 -encoding UTF-8 -d out $(find src -name '\*.java')
```

```gradle
tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
    options.release = 8        // the only correct flag when targeting 8
}
```

```xml
<properties>
  <maven.compiler.release>8</maven.compiler.release>
</properties>
```

**Why `-source 8 -target 8` is not enough**: those flags change the bytecode version only, never the symbol table. On JDK 17, `List.of(...)` and `String.isBlank()` still compile, producing a major 52 class that then throws `NoSuchMethodError` on a Java 8 client. That is harder to trace than major 61, because nothing fails at class-load time — it blows up on the line that calls it.

`--release 8` compiles against the JDK 8 API snapshot, so syntax and API are blocked together.

### 9.4 Forbidden Syntax When Targeting 8

|Feature|Introduced|Java 8 equivalent|
|-|-|-|
|`var` local type inference|10|write the type: `Map<String, Integer> m = new HashMap<>();`|
|`switch` expressions / `yield`|14|classic `switch` statement plus assignment|
|text blocks `"""`|15|string concatenation or `StringBuilder`|
|`record`|16|a plain class: `private final` fields + constructor + getters|
|`instanceof` pattern matching|16|`if (o instanceof Foo) { Foo f = (Foo) o; ... }`|
|`sealed` / `permits`|17|ordinary inheritance, closed with `final`|
|diamond inference in anonymous classes `new List<>() {...}`|9|spell out the type arguments|
|private interface methods|9|move them to the implementing class, or make them `static` helpers|
|annotations newer than `@SafeVarargs`|9+|do not use|

Lambdas, method references, Streams, `Optional` and `default` methods are all Java 8 — **use them freely**.

### 9.5 Forbidden APIs When Targeting 8

|API|Introduced|Java 8 replacement|
|-|-|-|
|`List.of` / `Set.of` / `Map.of`|9|`Arrays.asList(...)` / `new HashSet<>(Arrays.asList(...))` / a `new HashMap<>()` with individual `put`s|
|`List.copyOf` / `Set.copyOf` / `Map.copyOf`|10|`Collections.unmodifiableList(new ArrayList<>(src))`|
|`Collectors.toUnmodifiableList()`|10|`Collections.unmodifiableList(stream.collect(Collectors.toList()))`|
|`Stream.toList()`|16|`stream.collect(Collectors.toList())`|
|`Optional.isEmpty()`|11|`!opt.isPresent()`|
|`Optional.orElseThrow()` (no argument)|10|`orElseThrow(() -> new IllegalStateException(...))`|
|`String.isBlank()` / `strip()` / `repeat(n)`|11|`trim().isEmpty()` / `trim()` / a loop|
|`Files.readString` / `Files.writeString`|11|`new String(Files.readAllBytes(p), StandardCharsets.UTF\_8)` / `Files.write(p, bytes)`|
|`Path.of(...)`|11|`Paths.get(...)`|
|`InputStream.readAllBytes()` / `transferTo`|9|a manual 8 KB buffer loop|
|`Objects.requireNonNullElse`|9|`x != null ? x : fallback`|
|`HttpClient`|11|`HttpURLConnection` (this project needs no network; do not add one)|
|`ProcessHandle`|9|`Process` / `Runtime.getRuntime().exec`|
|`StackWalker`|9|`Thread.currentThread().getStackTrace()`|
|`VarHandle`|9|`AtomicInteger` / `AtomicReference` / `synchronized` / `volatile`|
|`Thread.onSpinWait()`|9|`Thread.yield()`|
|`CompletableFuture.orTimeout` / `completeOnTimeout`|9 / 11|`future.get(timeout, TimeUnit.MILLISECONDS)`|
|`Class.getModule()` / `ModuleLayer`|9|not needed — plugin classes sit on bootstrap or the game loader|
|`java.util.concurrent.Flow`|9|not needed|

### 9.6 Dependencies and Jar Contents

* When targeting 8, third-party libraries inside the jar must also be major ≤ 52. Check a dependency's minimum JDK in its README or pom first; one library that needs 11 drags the whole plugin down, and the symptom shows up on the client, not on the build machine.
* **No `module-info.class` in the jar** (Java 9 and later). Some build tools emit one even under `--release 8`; glance at the package after building.
* Reflection is a version boundary too: `Method.invoke` on a method the target JVM does not have throws `NoSuchMethodException` just the same. "It compiles" does not mean "it runs there".
* When you need a newer API, look for a Java 8 equivalent first (`java.util.function`, Streams, `Optional`, NIO.2), then write the few dozen lines yourself; never pull in a Java 11 library for one `String.isBlank()`.

### 9.7 Self-check

```bash
# 1) one command scans the whole package: anything above the declared version shows up
#    with javaVersion=8: 52 is the CEILING, not an equality — older classes (a bundled ASM at 49) still load
for c in $(unzip -Z1 demo.jar | grep '\.class$'); do
  v=$(unzip -p demo.jar "$c" | od -An -tu1 -j6 -N2 | tr -d ' \n')
  \[ $((10#$v)) -le 52 ] || echo "TOO NEW: $c (major $v)"
done

# 2) look at one class (52 = Java 8, 61 = Java 17)
"${JAVA\_HOME:-.tools/jdk-21.0.13+9}/bin/javap" -v -cp demo.jar com.example.DemoAgent | grep 'major version'

# 3) any module-info?
unzip -Z1 demo.jar | grep -c 'module-info.class'   # must be 0 when targeting 8

# 4) compile once more with --release 8, syntax and API together
javac --release 8 -encoding UTF-8 -d /tmp/check $(find src -name '\*.java')
```

`od -An -tu1 -j6 -N2` reads bytes 7–8 of the class file, the major version. The leading 0 in `052` is `od`'s padding, not octal — hence `10#$v` when comparing, or the shell will read it as octal. `unzip` and `od` ship with Git Bash; nothing extra to install.

All four must pass. **Step 1** catches "a newer class slipped in"; **step 4** catches "it compiles on this machine's JDK 8 but not on another" (`--release 8` does not depend on the JDK version, which is exactly why it belongs in the spec rather than in a habit).

This project's build already carries the gate: `native/pack.sh` scans both the agent and hud jars before packaging and `exit 67`s on any class above major 52; classes under `com/bridger/\*\*` must be exactly 52. For your own plugin, step 1 in CI is enough.

### 9.8 What It Looks Like When This Is Broken

|Symptom|Meaning|
|-|-|
|Client log `UnsupportedClassVersionError: ... has been compiled by a more recent version of the Java Runtime`|The direct case: declared or actual major above the client JVM|
|Payload log `agent\[0] <class> not loadable from bootstrap`|`Class.forName` failed, possibly for this reason|
|UI "delivered but agent did not start", no new lines in `agent.log`|The class never loaded; not one line of agent code ran|
|The client crashes outright (`jvm.dll` access violation)|**Not this.** That is a JNI defect in the payload or the agent; see §8.4|

The first three are one chain: class load fails → the agent never starts → the launcher's eight-second confirmation times out. When you see "delivered but agent did not start", run step 1 of §9.7 before blaming paths or dependencies.

### 9.9 Declaring the JDK Version

`javaVersion` is a required descriptor field: it is the only source for "how old a JVM can run this plugin". The launcher does not know the target process's JVM version (only after attaching), so the number can only come from the author.

#### 9.9.1 What Number to Write

|Value|Meaning|
|-|-|
|`"javaVersion": 8`|Built for 8, `--release 8`, artifact major ≤ 52. Almost every plugin should be this|
|`"javaVersion": 17`|Uses syntax or APIs only 17 has; loads only on Java 17+ clients|
|`"javaVersion": 21`|Same, higher floor|

* It is the **highest** version, not the lowest: if you build on 17 but use only Java 8 syntax and the artifact is still major 52, write `8`. Writing 17 adds a "needs ≥17" badge and scares off users who could have installed it.
* Raise it only when genuinely needed. `--release 17` exists to **block 17's APIs too**, the same argument as §9.3: to stay on 8, write `--release 8`; do not fool yourself with `-source/-target`.
* Absent means `8` with no badge (§3.4), which is the compatibility path for pre-v1.0 plugins.

#### 9.9.2 Relation to the Bytecode

`javaVersion` is the **declaration**; the class major version is the **fact**. Where they disagree, the fact wins:

|Declared|Highest major in the jar|Outcome|
|-|-|-|
|8|52|consistent|
|17|61|consistent|
|8|61|the declaration lies. On a Java 8 client it still fails at class-load time, while the card said nothing|
|17|52|the declaration is conservative. It installs in fewer places than it could; nothing crashes, compatibility is simply wasted|

Run step 1 of §9.7 before packaging and write the maximum major you find into `javaVersion`.

#### 9.9.3 What This Number Does Not Do

`javaVersion` affects **display only**. It blocks neither enabling nor injection. The reason is plain: the launcher cannot read the target process's JVM version before attaching, and after attaching it is too late to refuse.

So the "Requires Java ≥17" line on the card is a notice, not a gate. The user can still enable the plugin; if the client is Java 8, injection fails and `agent.log` says why (§9.8) — which looks exactly like a wrong path in the UI.

That is also the fundamental difference from the other two declarations (`launcherVersion`, `requires`): those are decided at the moment of enabling, so they are real gates.

\---

## 10\. Internationalisation

**This section is mandatory, not advisory.** Any string a player or user can read must come from a language pack; a literal of that kind in code fails review.

### 10.1 Three Places, One Chain

```
① resources in the jar   lang/<code>.properties        ← ships with the plugin, maintained by the author
② external override      config/lang/<code>.properties ← players/translators may edit; overrides ①
③ compiled fallback      constant tables (BUILTIN\_\*)   ← used when ①② are unreadable; byte-identical to ①
```

They are **three tiers of one fallback chain**, not three copies: ① is the source of truth, ② only overrides it, ③ mirrors it. Changing a sentence means changing ① and ③ together while keeping ②'s key set unchanged — group `\[18-1]` of `tests/run.sh` compares ① and ③ byte for byte and goes red on a single character of drift.

**Why ③ must exist**: the agent hangs off the bootstrap classloader, and on real machines `getResourceAsStream` has been seen returning null (jar on the search path, class loaded fine). Without ③ the HUD would render a full screen of key names like `entry.flat`. With ③ the worst case is English.

### 10.2 What Must Be Translated

|Place|Items|Current implementation|
|-|-|-|
|Launcher · setting labels|each field's label|`mod.<field>.label`, the field table holds `labelKey`|
|Launcher · setting hints|the grey line under each field|`mod.<field>.hint`, the field table holds `hintKey`|
|Launcher · option labels|every choice in a select or segmented control|`mod.<field>.opt.<value>`, the option holds `labelKey`|
|Launcher · placeholders|the grey hint inside a text box|`mod.<field>.placeholder`, the field table holds `placeholderKey`|
|Launcher · units|the suffix after a number box|`unit.<quantity>`, the field table holds `unitKey`|
|Launcher · action buttons|"click to open the position stick" and friends|`mod.<field>.action`|
|Launcher · interaction errors|validation failure, write failure, path not located|`err.<reason>` (main process `i18n.t`)|
|Launcher · dependency copy|prerequisite toasts, the JDK badge|`plugin.dep.\*`, `plugin.java.\*`; see §4.10|
|In-game · HUD panel|status words, first-line template, idle/waiting lines, per-record fragments|`hud.\*`, `entry.\*`|
|In-game · `/bt` replies|toggles, reset, axes, help, usage, summary lines|`chat.\*`|
|In-game · units and punctuation|`» `, `: `, the `t` in `(4t)`, `+.n/a`|`hud.entry.\*`, `entry.noDelta`|

**Not user-facing, stays out of the packs**:

* **Log lines and exception text** (`agent.log`, `plugin.log`, `launcher.log`) — diagnostics, fixed English. They are read by whoever debugs; following the UI language would make the same bug look different on every machine. But **a log line must never be shown to the user**: pasting one into a toast makes the user read English diagnostics.
* **Brand names**: `Xelun`, `/bt`, `/bridgetap` are not translated.
* **Fixed technical terms**: `4b` / `5b` / `6b` / `X` / `Y` / `Z` / `AUTO` / `Tick`, coordinate decimals (`.437`), `§` colour codes. Translating these only makes them unreadable.
* **The config file header comment** (`#BridgeTap Configuration`) — it is written into a properties file on the player's disk, not into the UI, and must keep the exact shape `Properties.store()` produces.
* **Descriptor `name` / `version`**: identifiers, not copy.
* **Plugin ids and prerequisite ids**: the `xxx` in a toast is an identifier and is not translated.

### 10.3 Key Naming

```
<domain>.<object>\[.<sub>]
hud.status.success
mod.plateTickOffset.hint
mod.displayMode.opt.COORDS\_ONLY
plugin.err.no-descriptor
plugin.dep.missingRequired
```

Rules:

1. **Lowercase ASCII**, dot-separated. A hyphen is allowed inside an error code only (`plugin.err.not-a-file`); **no spaces, no camelCase**. The single exception is a **value segment**: `opt.<value>` and `lang.<code>` copy the stored value verbatim (`opt.ALL`, `lang.zh\_CN`), because those are config values, not copy.
2. **Domains are a closed list.** A new domain enters this table before any key uses it:

|Domain|Purpose|
|-|-|
|`hud.`|in-game panel: status words, templates, fragments, ready line|
|`entry.`|labels for individual jump/turn/plate records|
|`chat.`|every `/bt` reply and the help text|
|`mod.`|mod settings inside the launcher (label / hint / opt / placeholder / action)|
|`err.`|launcher-side interaction errors|
|`plugin.`|the plugins page's own copy (buttons, states, import phases, dependency toasts, JDK badge)|
|`color.` / `slot.`|the 16 colour-code names / colour slot names|
|`lang.`|language names in the picker|
|`unit.`|numeric unit suffixes|
|`injector.`|the injector's own settings|

3. **Four fixed suffixes for settings**: `.label`, `.hint`, `.opt.<value>`, `.placeholder`. A field declares only the keys it needs, and **never the copy itself**:

```js
   { key: 'gainText', labelKey: 'mod.gainText.label',
     placeholderKey: 'mod.gainText.placeholder', type: 'text', maxLength: 24 }
   { key: 'tickOffset', labelKey: 'mod.tickOffset.label', hintKey: 'mod.tickOffset.hint',
     unitKey: 'unit.tick', type: 'number', min: -40, max: 40, step: 1, defaultValue: '0' }
   ```

A field table containing `label: '延迟'`, `placeholder: 'Gain'` or `unit: 't'` is a violation — that is exactly what produces a Chinese label on an English UI after one `npm run dist`.

4. **One key, one statement.** Do not split a sentence into words and reassemble (word order differs by language), and do not stuff two unrelated things into one key. The HUD fragments (`» `, `: `, `(4t)`) are a deliberate exception: colour codes have to be inserted between fragments by code, and a whole line as one key leaves no way to colour its parts.
5. **Placeholders** are `{0}`, `{1}`, … numbered from zero without gaps. **Never** use `%s` / `%d` / `String.format` for user-visible copy — `%.2f` turns the decimal point into a comma under some locales. Format numbers with `String.format(Locale.US, …)` and pass the result as `{n}`.
6. **Colour codes `§x` are assembled by code**, never written as literals. The one exception is a **brand separator** (`hud.idle`'s `§8| §7X §f…`), which is part of the line's visual construction and ships in the pack; translators change only the label letters and keep the `§` runs intact.
7. **Keys are never renamed or deleted after release.** External packs (`config/lang/\*.properties`) match on strings, so a rename silently kills every translation. Deprecate by keeping the key with its original value and a `# deprecated since x.y` comment; clean up only in a major version.

### 10.4 Default Language and Fallback

**The baseline is `en`.** Every key exists in `en` first, then gets translated; the `en` value defines what the sentence originally is. Any language's key set must match `en` **one for one** — one extra or one missing is an error.

Runtime fallback (walking down, never throwing, never rendering blank):

```
requested language (config `language` / the launcher's UI language, may be auto)
  └─ auto → system locale → exact match → primary-subtag match (zh\_TW → zh\_CN) → default language
  └─ that pack (② over ①)
       └─ unreadable / completely empty → default language en (① then ②)
            └─ ①② unreadable → ③ compiled table (same language, else en)
                 └─ key missing there too → return the key name itself
```

Returning the key name is deliberate: a missing translation is visible at a glance instead of silently becoming blank or a fragment of the previous language. Which means **a key must never read like human copy** — it should only ever appear during development.

### 10.5 Pre-submit Checks

```bash
# ① agent side: identical key sets / no duplicates / no empty values / zero drift in the built-in table / key-count assertions
cd BridgeTap-Compat
export JAVA\_HOME="$(pwd)/../.tools/jdk-21.0.13+9"
./gradlew :core:compileJava :core:processResources
bash tests/run.sh          # groups \[18] \[18-1] \[18d] must all be green

# ② launcher side: both packs have identical key sets + every key used by code exists
cd ../Xelun-Launcher
node scripts/check-i18n.js
npm test
```

Adding one key means **changing four places**, and skipping one leaves one red:

1. `core/src/main/resources/lang/en.properties`
2. `core/src/main/resources/lang/zh\_CN.properties`
3. `BUILTIN\_EN` + `BUILTIN\_ZH` in `core/src/main/java/com/bridger/compat/Lang.java`
4. `tests/BtSyncTest.java`: the `\[18-1]` baseline table plus key-count assertions (`en`, `zh\_CN` and `BUILTIN\_\*` — one each)

The launcher side is the same shape: one `i18n/<locale>.json` per language, with `check-i18n.js` blocking mismatched key sets.

Only one manual check remains: **switch the language once in the UI after your change**. `check-i18n.js` proves the keys code uses exist in the packs; it cannot prove a translation is correct, and it cannot catch "the key was deleted from the pack while the field table still points `hintKey` at it" (the hint is empty and the UI looks fine). Switch the language, and glance at the settings page and the in-game panel in both.

\---

## 11\. Chat Commands

**Hard requirement: a plugin must not listen to the chat box itself.** Any plugin needing in-game commands registers with the chat-commands plugin.

### 11.1 Why One Listener

Two plugins each injecting a prefix into `EntityPlayerSP.sendChatMessage` means two parties deciding "this message is mine":

* whichever was injected first swallows the message, and the other never sees it — order decides functionality, and order is not controllable;
* when neither swallows it, the player's `/xx` goes to the server as ordinary chat, and the public channel gets a line nobody can read;
* the worst case is the same message handled twice: duplicate replies, state changed twice.

Now there is exactly one listener, chat-commands: it decides intercept-or-pass, and plugins only implement what their own command does.

**The hook belongs to that listener as well.** This plugin ships its own `runNative()` + `transformBytes(String,\[B)\[B`, and the payload arms the class-file hook for every jar offering the contract — so slash commands work with the overlay agent disabled. That is a precondition for the rule above, not a bonus: a "single listener" that needs another plugin in order to receive a message is not single, it is a passenger.

The split is by method: chat patches only the player's chat send, the agent patches only frames, items and jumps. Both return `null` for classes that are not theirs, so no class is ever rewritten twice and the jars load in either order.

### 11.2 How to Plug In

Implement `ChatCommand` and hand it to the router at start-up. Use the plugin id as `owner`; conflict reporting and unregistration both key on it.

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
   public String\[] aliases() {
      return new String\[] {"stamina"};   // /stamina is equivalent; return an empty array if none
   }

   @Override
   public boolean handle(String raw, String\[] args, ChatReply reply) {
      if (args.length == 0) {
         reply.line("\u00a7e/stam <on|off>");
         return true;                // handled: this message never reaches the server
      }
      boolean on = "on".equalsIgnoreCase(args\[0]);
      Stamina.setEnabled(on);
      reply.line("\u00a7aStamina " + (on ? "on" : "off"));
      return true;
   }

   /\*\* Call once from agentmain / runNative. \*/
   public static void install() {
      ChatRouter router = Routers.find();
      if (router == null) {
         return;                      // chat-commands is off: your command is simply unavailable; do not fall back to hooking chat
      }
      if (!router.register("stamina", new StaminaCommand())) {
         // The name is taken. The router has already logged the conflict; decide here how to degrade.
      }
   }
}
```

* `ChatCommand` / `ChatReply` / `ChatRouter` live in the **agent jar's core package** (`com.bridger.compat.chat`). Depend on core as `compileOnly` and **never** shade these three classes into your own jar.
* Reach the router through `Routers.find()`, **never** `new CommandRouter()` and never `Class.forName` on the implementation: it lives in chat-commands' jar and does not exist at all when that plugin is disabled.
* Registering later is legal (`Routers.find()` may be called repeatedly), but registering once at the entry point is preferred so `agent.log` records who registered what.

### 11.3 Matching

|Rule|Detail|
|-|-|
|Trigger|the message starts with `/`, and the part before the first space (minus the `/`) equals a name|
|Case|insensitive: `/STAM`, `/Stam`, `/stam` are the same|
|Aliases|every entry in `aliases()` is equivalent to the primary name, same weight|
|Arguments|`args` are the tokens after the name, already split on whitespace; `args\[0]` is not the command name|
|No match|the router returns `false` and the message goes to the server **unchanged** — not swallowed, not rewritten, not prefixed|
|Return value|`handle` returning `true` means handled (the message is not sent); `false` hands it to the server (use sparingly)|

`raw` is the whole line the player typed (including `/`), for cases where you want to re-parse it; `args` exists so that nobody has to write `split` again.

### 11.4 Register, Unregister, Conflicts

|Operation|Behaviour|
|-|-|
|first `register(owner, cmd)`|claims the primary name and all aliases; returns `true`|
|re-register with the same name (different owner)|**first come, first served**: the newcomer gets `false`, the router writes a `WARN` and records the conflict in `conflicts()`; the whole registration fails (never a half-claimed state where the name is taken but an alias slipped through)|
|re-register from the same owner|treated as a **replacement**: that owner's old names are dropped before the new ones are added. Idempotent, so re-injection does not pile up duplicates|
|`unregister(owner)`|drops all of that owner's names; returns `false` when there was nothing to drop|

On a conflict, **do not** grab a name anyway: log the conflict and let the player see whose command won — that is easier to diagnose than quietly renaming. Naming advice: use the plugin id or a short form of it (`stamina` → `/stam`), not generic words like `help`, `home` or `spawn`, which are very likely already taken by other plugins or by the server's own command system.

### 11.5 Prohibited

* Injecting your own prefix into `EntityPlayerSP.sendChatMessage` (or any client chat method)
* Polling chat history, reading `latest.log`, scraping messages out of `ChatContainer`
* Intercepting and then neither replying nor forwarding, leaving the player believing the command worked
* Throwing from `handle` and hoping something upstream catches it: the router swallows the exception and replies with an error line, but your command is effectively dead
* Shading `ChatCommand` / `ChatRouter` into your jar (it collides with the copy in the agent)

### 11.6 Debugging

|Symptom|Look here first|
|-|-|
|No reaction, and the message still reaches public chat|not registered: no `chat: <owner> registered` line in `agent.log`; or chat-commands is disabled|
|No reaction, and the message did not go out either|registered, but `handle` returned `true` without replying; or another command with the same name got there first|
|`agent.log`: `chat: /x is already registered by y`|naming conflict; rename or have the player disable one of them|
|`agent.log`: `chat: /x threw: ...`|`handle` threw; the router caught it and replied with an error line|
|Every command is dead|chat-commands is not loaded: `Routers.find()` returns `null`. That is by design, not a bug|
|You want to know what is actually loaded|type `/plg` in game (§11.8). It reads the runtime table, not the plugin folder; a missing entry means that jar never mounted — find the matching `agent\[i]` line in `%LOCALAPPDATA%\Xelun\inject-native.log`|

**Disabling chat-commands disables every chat command** (`/bt` included). Concentrating the entry point in one switchable plugin has this cost: to use commands, it has to be on.

### 11.7 Tests

Command logic must be testable without a client: `ChatCommand` contains no Minecraft types, and `ChatReply` is just a `line(String)`. Cover at least four groups before submitting (group `\[21]` of `tests/run.sh` is written this way):

1. No match, no swallow: `/unknown`, `hello` and the empty string all return `false`
2. Registration and aliases: primary name, aliases, case, argument splitting
3. Conflicts: the newcomer is refused, the incumbent still works, and the refused `handle` never ran
4. Unregistration: no longer matches afterwards, and unregistering twice does not throw

```java
CommandRouter router = CommandRouter.instance();          // tests may take the singleton directly
router.register("demo", new DemoCommand());
assertTrue(router.dispatch("/demo x", reply));
assertFalse(router.dispatch("/nope", reply));
router.unregister("demo");
```

### 11.8 `/plg`: What Is Actually Loaded

`/plg` ships with chat-commands and needs no registration from anyone. It prints the **runtime table**, not the plugin folder and not a start-up snapshot:

```
/plg
\[BridgeTap] 已加载插件：§e2
§71. §fBridgeTap §8v2.6.0
§72. §fChat Commands §8v2.6.0
```

The table is filled by the payload **after each jar has been appended to the bootstrap search path and its entry class has actually run** (`com.bridger.compat.PluginRegistry`). Consequently:

|Fact|What the table shows|
|-|-|
|Plugin A was injected at launch, plugin B injected later|both are there at the moment you type it. The table is live, not a snapshot of the first injection|
|A plugin is disabled|not in the table — never deployed, never mounted|
|The jar is in the folder but `entry` is wrong / its classes are not the declared Java version|**not in the table**. This makes the command a one-line injection diagnostic: when an entry is missing, find the `agent\[i]` line in `inject-native.log`, which says why it did not mount|
|The same plugin is injected again (new match, second Launch click)|still one row. The deployed jar gets a new filename each time; the table de-duplicates on the descriptor `id` and the later write wins|

Plugin authors need to do nothing for this: the injector fills the table and chat-commands provides the command. **Do not** write anything outside `plugin.json` to "make `/plg` see you" — `id`, `name` and `version` all come from the descriptor, and a missing `id` falls back to the jar filename.

With arguments, `/plg` replies with a usage line and the message is still swallowed (it never becomes an unknown command sent to the server).

\---

## 12\. Plugin Settings

A plugin either has no settings or has its **own** field table. Borrowing somebody else's table is not a thing this launcher does.

### 12.1 Two Tables, One Rule

|Plugin|What the settings area shows|Where settings live|
|-|-|-|
|`entry` is **exactly** `com.bridger.compat.agent.Bootstrap`|Xelun's built-in table (HUD, colours, sampling offsets…)|the client's `config/bridgetap.properties`|
|Other plugin with `settings` declared|exactly the controls it declared|`<plugin folder>/config.properties`|
|Other plugin without `settings`|no settings area|—|

The decision keys on the entry class, **never on `id`**. `id` is user-visible and a fork may rename it; the entry class is what actually runs. The rule exists for one reason: the bundled agent's twenty-odd controls must never appear on somebody else's plugin page.

### 12.2 Declaring Fields

Add a `settings` array to `plugin.json`. Each item is one control:

|Key|Type|Notes|
|-|-|-|
|`key`|string|**required**, the property key written to the file. Unique within a plugin|
|`type`|string|**required**, one of `switch` / `number` / `text` / `select`. Anything else drops the whole item|
|`label`|string \| object|control name. A string is one language; an object is `{ "zh-CN": "延迟", "en": "Delay" }`|
|`hint`|string \| object|the grey line under the name; optional|
|`defaultValue`|string|used when the file has no such key. Omitted, it follows the type (switch→`true`, number→`min`, select→first option, text→empty)|
|`min` / `max` / `step`|number|`number` only. Default to `0` / `min` / `1`; writes are clamped to `min..max` and snapped to `step`|
|`unit`|string|`number` only, grey text on the right (`ms`, `%`)|
|`options`|object\[]|`select` only, `{ value, label }`. An empty array drops the item — an empty dropdown is worse than no row|
|`maxLength`|number|`text` only, default 64, ceiling 200|
|`placeholder`|string \| object|`text` only, the grey text when the box is empty|

Full example:

```json
{
  "id": "autogg",
  "name": "AutoGG",
  "version": "1.0.1",
  "clients": \["blc", "lc"],
  "entry": "com.example.autogg.Agent",
  "javaVersion": 8,
  "settings": \[
    { "key": "enabled", "type": "switch", "label": { "zh-CN": "自动GG", "en": "AutoGG" },
      "defaultValue": "true" },
    { "key": "delay", "type": "number", "label": { "zh-CN": "延迟", "en": "Delay" },
      "min": 0, "max": 1000, "step": 10, "unit": "ms", "defaultValue": "200",
      "hint": { "zh-CN": "关掉界面后多久生效", "en": "How long after the screen closes" } },
    { "key": "mode", "type": "select", "label": { "zh-CN": "模式", "en": "Mode" },
      "options": \[
        { "value": "fast", "label": { "zh-CN": "快速", "en": "Fast" } },
        { "value": "safe", "label": { "zh-CN": "安全", "en": "Safe" } }
      ],
      "defaultValue": "fast" }
  ]
}
```

**Translations are carried by the plugin.** A plugin cannot add keys to the launcher's packs, so `label` / `hint` / `options\[].label` accept a locale map, resolved at paint time: exact tag → primary subtag (`zh-CN` ↔ `zh`) → the pack's default → the first entry. A plain string also works and then shows in every language.

### 12.3 Where the File Lives

```
%LOCALAPPDATA%\Xelun\plugin\<id>\config.properties
```

Inside the plugin's own folder, not under the game client's `config/`. The reason: a plugin that is not the bundled agent has no business writing into the Minecraft install directory, and it very likely is not running a client at all. This folder is the only place the launcher guarantees belongs to it.

Reading it in game is a fixed path:

```java
// id is the one from plugin.json (normalised into a safe folder name)
Path file = Paths.get(System.getenv("LOCALAPPDATA"),
    "Xelun", "plugin", "<id>", "config.properties");
Properties props = new Properties();
try (Reader reader = Files.newBufferedReader(file, StandardCharsets.UTF\_8)) {
    props.load(reader);
}
boolean on = !"false".equals(props.getProperty("enabled", "true"));
```

The launcher writes the file on the **first change**, filling in every declared `defaultValue` at that moment, so a file that exists is complete and there is no half-written intermediate state. A plugin that finds no file should use its own defaults — absence is not an error.

### 12.4 Validation and Degradation

A malformed entry is **dropped whole**, never repaired into something surprising:

|Mistake|Result|
|-|-|
|`type` is none of the four|dropped|
|the same `key` twice|the first is kept|
|`select` with empty `options`|dropped (an empty dropdown is unusable)|
|`number` with `max` below `min`|swapped, kept|
|`label` missing|`key` becomes the name|
|`settings` is not an array|treated as "no settings"|

Dropping never breaks the plugin — the remaining fields render as usual. One typo costs one invisible control instead of a settings page that will not open.

### 12.5 Tests

Settings must be testable without the UI. `tests/test-plugin-config.cjs` covers these, and a new plugin should self-check the same list:

1. after `normaliseDescriptor()`, `settings` survives and illegal items are dropped
2. what is read back are its own keys, not another plugin's
3. a field with `defaultValue` uses it on the very first read
4. after a write, `config.properties` appears in the plugin folder and reads back identical
5. unknown keys are ignored and numbers are clamped
6. a plugin that declared no fields refuses to write

```js
const d = plugins.normaliseDescriptor({ name: 'X', version: '1.0.0', settings: \[...] });
const read = settings.readPluginSettings({ id: 'x', dir, bridgeTap: false, settings: d.value.settings });
assert.deepEqual(read.fields.map((f) => f.key), \['enabled', 'delay']);
```

\---

# Part IV · Distribution

## 13\. Publishing

### 13.1 Version and Naming

* `version` goes into the descriptor; the filename should be `<name>-<version>.jar`
* **Never change `id` after release**: it is the folder name, so changing it makes a different plugin and leaves the user's enabled state and `data/` behind in the old folder
* A new version of the same id just overwrites; no uninstall first
* `javaVersion` must match the jar's real maximum class major version, §9.9.2

### 13.2 Pre-release Checklist

```bash
# 1) the descriptor parses and every required field is present (javaVersion included)
# 2) the MANIFEST Agent-Class points at a class that really exists in the jar
# 3) install once in an isolated environment and confirm
#      · it appears in the list, with the right name/version/clients
#      · a declared javaVersion > 8 produces the "Requires Java ≥N" badge
#      · the settings page opens, a control can be changed and persisted
#      · Launch injects
# 4) install the same version again: enabled state and data/ survive
# 5) disable it, then Launch: "no enabled plugin" instead of an injection
# 6) with a declared required prerequisite missing, the switch springs back with a toast
# 7) with that prerequisite installed but disabled, enabling the plugin turns it on too
```

Cases 6 and 7 must run in a **clean environment** (isolated `LOCALAPPDATA`, §8.1); otherwise the prerequisite happens to be installed and you never see the missing case.

### 13.3 Shipping the Bundled Agent

The bundled plugin uses the same machinery with one extra step, "bake it into the injector":

```bash
cd BridgeTap-Compat
export JAVA\_HOME="$(pwd)/../.tools/jdk-21.0.13+9"
bash native/pack.sh          # build the jar + payload → link dist/inject.exe → three artifacts into the launcher's vendor/
cd ../Xelun-Launcher
npm run dist                 # produces dist/Xelun-Launcher-<version>.exe
```

`inject.exe` **no longer embeds the agent or the hud**: it carries only payload.dll, the agent is read from the plugin folder, and hud.jar sits beside it in `vendor/launcher/`. That makes "no enabled plugin means nothing to inject" a structural fact instead of something the code has to remember to check.

`pack.sh` lands three artifacts in one go: `inject.exe`, `bridgetap-agent-<ver>.jar` (for seeding) and `bridgetap-hud-<ver>.jar` (copied into the deploy folder at injection time). Miss any one and `npm run dist` produces an incomplete package.

**Changing an agent constant requires rebuilding `inject.exe` and reseeding**: running `./gradlew :agent:jar` without `pack.sh` leaves the old jar in vendor, and the launcher seeds that old copy into the plugin folder. After a rebuild the byte count may be identical while the md5 is not — never judge by size.

The source package is `python pack-source.py`; the version comes from `package.json` and the artifact is `Xelun-Source-<version>.zip`.

\---

## 14\. Drag-and-drop Edge Cases

Implementation: `src/renderer/scripts/ui/drag-drop.js` (state machine) and `app.js` (wiring). This section describes **behaviour as it is**, not as it might be.

### 14.1 Happy Path

1. Hold a file and drag it into the window from any page → switch to the Plugins page immediately, with a dashed drop frame over the grid
2. Release on the Plugins page → read-only checks → confirmation dialog (name / version / clients / size / replace? / prerequisites present?) → confirm → progress (validate → copy → write → done) → list refresh + toast
If a declared required prerequisite is missing, this only notifies and does not block the install — installing and enabling are two different things (principle 1 in §4)
3. Drag back out of the window → return to the page you started from, the frame disappears, nothing happens

### 14.2 Edge Cases

|Situation|Behaviour|Why|
|-|-|-|
|**Released outside the window**|return to `returnView`, state cleared|the user changed their mind; the UI goes back where they left it|
|**Switched pages manually mid-drag**|`returnView` becomes the page the user picked; releasing there **does not import** (not on the Plugins page); dragging out returns to that page|respect "I am not dropping here"|
|**Switched back to Plugins mid-drag**|the original `returnView` is kept, and releasing imports as usual|coming back means they still want to drop, so the fallback target is still the start|
|**Edge jitter (unpaired enter/leave)**|after `dragleave`, wait 90 ms and only fall back if the counter is still 0|flickering the page wrongly is worse than 90 ms of latency|
|**Several files at once**|take the first, toast "one plugin at a time"|two imports would fight over the same folder|
|**A second drop while an install is running**|toast "another plugin is installing", no queueing, no concurrency|two imports delete each other's jar; the winner would be decided by filename|
|**Not a .jar**|refuse, "only .jar plugin files can be installed"|stop before copying, leaving no half-created folder|
|**No descriptor in the jar**|refuse, "this jar has no plugin.json"|same|
|**Quarantined by antivirus (0 bytes)**|refuse, "this file is empty · usually means antivirus quarantine"|the most common real reason for "it will not install"|
|**Drop after leaving the Plugins page**|no import, drag just ends|the user put the file somewhere else|
|**Same id again**|a normal import = update; the dialog says "vX is installed and will be replaced"|updating should not require uninstalling|
|**Required prerequisite missing**|the dialog notes "requires X (not installed)", the import completes with `enabled: false`|cannot install and cannot use are two different things (principle 1 in §4)|
|**Silent drag end** (Esc, source app crash, drag lost)|any 800 ms without drag events resets the state, and the next drag works normally|not every ending fires an event; a stuck state would permanently break page switching until restart|

### 14.3 Why the State Machine Is Separate

`drag-drop.js` never touches the DOM; all of its capability comes through injection. The cost is one layer of indirection. The payoff is that every row above is an `npm test` case — a real mouse can only ever cover "drag in, drop".

\---

# Part V · Experience

## 15\. Pitfalls and Lessons

This chapter is a retrospective from a real development cycle, not an API reference. Every entry is a trap that was **already hit and is reproducible**, written as symptom → cause → fix, ending with a pointer to the section it belongs to. New developers are advised to read it through before writing code: it covers exactly the cases where "the code looks completely correct and nothing happens".

### 15.1 Descriptor and Packaging

#### 15.1.1 `-source 8 -target 8` does not produce Java 8

* **Symptom**: works on your machine; on a 1.8.9 client it dies with `NoSuchMethodError` / `NoClassDefFoundError`, and the stack points at a newer JDK API you never called.
* **Cause**: those flags change the bytecode version **without changing the available API surface**. Compiled on JDK 17, the symbol table is still 17's, so `List.of` and `String.isBlank` compile happily and the artifact is "major 52 with 17's APIs" — harder to trace than major 61.
* **Fix**: use `javac --release 8` only; it pins the bootclasspath to the 8 signatures and fails immediately on a newer API. Add an artifact scan to the build as a second gate (every class major ≤ 52), §9.7.
* **See**: §9.3 / §9.7

#### 15.1.2 A compileOnly dependency ends up inside the jar

* **Symptom**: `LinkageError` / `ClassCastException` right at start-up, or an `instanceof` that is always false.
* **Cause**: `com.bridger.compat.\*` already sits on the agent jar's bootstrap path. Shade your own copy and the same class name becomes two **different types** in two loaders, so every interface cast fails.
* **Fix**: keep such dependencies on the compile classpath only, and assert the artifact contains no `com/bridger/` entries:

```python
  shaded = \[n for n in zipfile.ZipFile(jar).namelist() if n.startswith("com/bridger/")]
  assert not shaded, shaded
  ```

* **See**: §9.6 / §11.2

#### 15.1.3 Language pack drifts from the built-in table

* **Symptom**: the game shows `chat.help.status` instead of copy.
* **Cause**: `lang/\*.properties` changed while the `Lang.BUILTIN\_\*` mirror did not, or the two packs have mismatched key sets so the fallback lands on a key that does not exist.
* **Fix**: make "identical key sets and byte-identical values" a pre-release assertion (first item of §10.5), not an eyeball check. Change copy in three places at once: `en.properties`, `zh\_CN.properties`, `BUILTIN\_EN/ZH`.
* **See**: §10.1 / §10.5

#### 15.1.4 The test ran the previous jar

* **Symptom**: you changed the code, rebuilt, ran the verification script, and behaviour is unchanged.
* **Cause**: `dist/` holds both `Foo-1.1.1.jar` and `Foo-1.1.2.jar`, and the script's `ls Foo-\*.jar | head -1` picks the lexicographically smaller, older one.
* **Fix**: clear same-prefix artifacts before packaging; have the script build the filename from `plugin.json`'s `version` instead of taking the first wildcard match.
* **See**: §13.1 / §9.7

#### 15.1.5 `javaVersion: 17` while using only Java 8 syntax

* **Symptom**: everything works, but the card gained a "Requires Java ≥17" line and some users gave up thinking they could not install it.
* **Cause**: reading "the build machine is 17" as "it needs 17". `javac --release 17` is an explicit choice; `javaVersion` follows the artifact's major version, not the build machine's JDK.
* **Fix**: after packaging, run step 1 of §9.7 and derive the number from the maximum major (52→8, 61→17, 65→21). Write 17 only when you truly used 17's syntax or APIs.
* **See**: §9.9.1 / §9.9.2

### 15.2 Entry Points, Class Loading, and "Where Am I"

#### 15.2.1 A bootstrap-loaded class has no ProtectionDomain

* **Symptom**: the plugin cannot read its config or write a file, the log says `config=(none)`, and everything runs on defaults.
* **Cause**: the payload mounts the jar with `AddToBootstrapClassLoaderSearch`, so your class is loaded by bootstrap. Bootstrap classes have **no** `ProtectionDomain` and `getProtectionDomain().getCodeSource()` is always null. Any "derive my folder from the jar location" code is dead on this path.
* **Fix**: do not ask where you are; take the path from the contract in §12.3 (`%LOCALAPPDATA%\Xelun\plugin\<id>`). For debugging, an environment-variable override up front is fine, but never as the production identity.
* **See**: §6.3 / §12.3

#### 15.2.2 The jar's folder is not the plugin's folder

* **Symptom**: the folder found through `getProtectionDomain().getCodeSource()` or `java.class.path` has no `data/` in it, and whatever you write there is gone after a restart.
* **Cause**: every injection copies the jar to `inject\bridgetap-agent-<stamp>-<i>.jar` before mounting it, so "where the jar is" always points at that throw-away copy. Identity lives in the `id=` line of bootstrap.ini.
* **Fix**: identity is the descriptor `id` alone. Build the folder as `%LOCALAPPDATA%\Xelun\plugin\<id>` and never ask the jar where it is.
* **See**: §2.1 / §6.3

#### 15.2.3 The plugin folder is not the deployed copy

* **Symptom**: `%LOCALAPPDATA%\Xelun\inject\config.properties` appears, but the launcher's switch does nothing.
* **Cause**: `inject\` is the copy frozen for this run and gets a new name each time; the plugin folder is the only place the launcher guarantees belongs to you. Writing config into `inject\` means two processes writing separately, forever out of step.
* **Fix**: root config, `data/` and stop files in the plugin folder. Acceptance test: the `config=` in the log points at `...\plugin\<id>\config.properties`.
* **See**: §6.3 / §12.3

#### 15.2.4 Do not implement `agentmain(String, Instrumentation)`

* **Symptom**: the method exists, the breakpoint is set, and it is never entered.
* **Cause**: this path has no `Instrumentation` to hand over (bypassing the attach API is why it exists), and null only blows up later. The payload looks for `agentmain(String)` or `runNative()`.
* **Fix**: keep a `static void agentmain(String)` entry. Write a separate `premain` for IDE debugging, but do not expect the native path to call it.
* **See**: §6.1

### 15.3 Config Reads, Writes and Hot Reload

#### 15.3.1 Polling mtime only will miss a change forever

* **Symptom**: a value changed in the launcher never reaches the game; restarting the client fixes it.
* **Cause**: mtime has millisecond resolution. The launcher rewrites the whole file, and two writes within the same millisecond, or a write that preserves the timestamp, look identical — after `if (m == stamp) return false;` it **never** re-reads.
* **Fix**: compare **file contents**, not timestamps. The file is a few hundred bytes; reading it every round is free:

```java
  byte\[] data = readBytes(file);
  if (Arrays.equals(lastBytes, data)) return false;
  lastBytes = data;
  apply(data);
  ```

* **See**: §12.3 / §6.4

#### 15.3.2 A query path cannot rely on the background poll alone

* **Symptom**: query immediately after a change and you get the old value; wait half a second and it is right.
* **Cause**: state comes from an in-memory mirror updated by a background thread. If that thread is stuck, has not run yet, or was just interrupted by a reload, the query reads stale data.
* **Fix**: force one disk sync before querying (`refresh()`); the background poll only exists to make the engine react promptly. You need both, or the UI and the actual behaviour diverge.
* **See**: §12.3

#### 15.3.3 Your own write is treated as an external change

* **Symptom**: `config reloaded` every 50 ms and the engine resets over and over.
* **Cause**: after writing the file you did not update the "what I have already seen" cache, so the next poll sees "the file changed" and reloads, forever.
* **Fix**: on a successful write, store the bytes you wrote (`lastBytes = bytes`) and only reload when the content truly differs.
* **See**: §12.3

#### 15.3.4 The launcher will not delete keys you removed

* **Symptom**: the settings page dropped "restore after freeze" ages ago, yet `stallResetTicks=0` still sits in `config.properties`.
* **Cause**: the launcher rewrites only the fields it knows and leaves unknown keys alone — that protects other plugins, but it also means **retired keys are yours to clean up**.
* **Fix**: remove your own deleted keys on save, or tell the user in the upgrade notes to delete the file once.
* **See**: §12.2 / §12.4

#### 15.3.5 No `=`, `:` or newlines inside a properties value

* **Symptom**: change an entry, read it back truncated.
* **Cause**: the launcher reads line by line and splits on the first `=` or `:`. A separator inside a value shifts the key/value boundary.
* **Fix**: replace `=`, `:`, `\r`, `\n` with spaces before writing; represent structured data as a comma-separated list of scalars.
* **See**: §12.2

### 15.4 Reflection Against the Client

#### 15.4.1 Same name, same argument count: picking a method by "name + count" will blow up

* **Symptom**: injection succeeds, commands work, settings save, and **the core feature never fires once**, with not one red line in the log.
* **Cause**: `Minecraft` has two `addScheduledTask` methods — `(Callable)` and `(Runnable)` — identical in name and argument count. Walking `getDeclaredMethods()` by "name + count" picks whichever the JVM feels like; pick `Callable` and pass a `Runnable` and `invoke` throws `IllegalArgumentException`. The exception lands in the loop's `catch (Throwable)` and disappears, so the task never reaches the main-thread queue.
* **Fix**: three safeguards — ① select by **argument type**, not count; ② inspect the parameter type before dispatching and wrap with `Executors.callable(task)` when you got the `Callable` overload; ③ the fallback catch must log (see 15.4.2).
* **See**: §6.3 / §7.2

#### 15.4.2 A silent catch disguises "did not work" as "did not fire"

* **Symptom**: the feature does nothing, the log is clean, restarts change nothing, and it looks like a wrong trigger condition.
* **Cause**: `catch (Throwable ignored) {}` ate a scheduling or reflection exception. That is how the previous entry stayed hidden for an entire release.
* **Fix**: every catch logs at least one line (first N times is enough; do not spam). A good test for "was it swallowed": look at the thread name — an action that belongs on the main thread showing up on an IO thread means scheduling failed.
* **See**: §7.2 / §7.3

#### 15.4.3 Do not guess member names from the mapping filename

* **Symptom**: reflection finds nothing and the `bound:` line is full of missing members.
* **Cause**: guessing from SRG (`field\_71439\_g`) when the runtime uses MCP names (`thePlayer`); the client's class names are already deobfuscated. Mapping files carry both sets, and the filename does not tell you which one the runtime uses.
* **Fix**: read the class that version actually loads with `javap -p`, or read the member table the agent prints. Keep the candidate order MCP → SRG → obf; never just one.
* **See**: §6.3

#### 15.4.4 Private methods cannot be called directly

* **Symptom**: does not compile, or `IllegalAccessException` at runtime.
* **Cause**: the same logical member has different visibility in different packages (e.g. `PlayerControllerMP.syncCurrentPlayItem()` is private in 1.8.9 while the MCP name looks public).
* **Fix**: `setAccessible(true)` via reflection, and prepare a fallback that does not need the method (e.g. send the equivalent packet), then exercise both paths in tests.
* **See**: §6.3

### 15.5 Chat Commands

#### 15.5.1 Hooking chat yourself means fighting over one message

* **Symptom**: with two plugins installed, commands work intermittently, or one message is handled twice.
* **Cause**: whoever was injected first gets the message, and that order is uncontrollable (§11.1 is about exactly this).
* **Fix**: register a `ChatCommand` with chat-commands. Do not touch `sendChatMessage`, do not touch the netty outbound pipeline.
* **See**: §11.1 / §11.2

#### 15.5.2 A missing core class takes the main feature down with it

* **Symptom**: with only your own plugin enabled, the whole plugin fails to start — including the parts that have nothing to do with chat.
* **Cause**: `import com.bridger.compat.chat.ChatRouter` makes the class resolve that type during **verification**. With chat-commands off and core absent, `NoClassDefFoundError` kills the entry class outright.
* **Fix**: put every reference to `com.bridger.compat.\*` behind one bridge class, have the entry call only that, and `catch (Throwable)`. Measured result: with no core, one log line `chat: interface unavailable` and the main feature runs normally.
* **See**: §11.2 / §11.6

#### 15.5.3 The command callback runs on the client chat thread

* **Symptom**: occasional `ConcurrentModificationException`, broken rendering, or "the state I set gets reverted a moment later".
* **Cause**: `dispatch` is called on the client's chat thread, while you may be reading and writing the same state on a background thread.
* **Fix**: `handle` does lightweight synchronous work only (change a field, write a file, hand lines to `reply`); push the heavy work back to the main thread.
* **See**: §11.4

#### 15.5.4 No Minecraft types inside `ChatCommand`

* **Symptom**: command logic cannot be unit-tested; the only way to check it is to open the client and click.
* **Cause**: the interface knows nothing about the client, and you put `Minecraft` into the implementation.
* **Fix**: define a game-agnostic host interface (toggle, status string, reload) and implement it in the entry class. The whole command then runs against a fake `ChatReply` and asserts headlessly.
* **See**: §11.7

### 15.6 Java Language Traps

#### 15.6.1 A same-name call inside an anonymous class is infinite recursion

* **Symptom**: the command throws `StackOverflowError`, and **the previous line printed fine**.
* **Cause**: an anonymous class implements `statusDetail()`, and its body calls `statusDetail()` intending the outer class's static method. A no-arg call resolves to the **innermost** class first — itself.
* **Fix**: rename (`statusDetailText()`), or always write the qualified `Outer.statusDetail()`. Apply this rule whenever an anonymous or inner class calls an outer method of the same name.
* **See**: §11.4 / §11.7

### 15.7 Dependencies and Gating

#### 15.7.1 Testing only "it installs", never "it refuses"

* **Symptom**: on someone else's machine the plugin immediately complains about a missing prerequisite, and you can never reproduce it — because your test environment happens to have it installed.
* **Cause**: only the happy path was walked. The missing prerequisite, the broken prerequisite, the switch springing back and the cascade failure were never executed.
* **Fix**: run all six cases in §4.11, at least two of them in a **clean environment** (isolated `LOCALAPPDATA`, §8.1); otherwise you will never see what "not installed" looks like.
* **See**: §4.7 / §4.11

#### 15.7.2 Declaring a prerequisite and expecting the launcher to install it

* **Symptom**: `requires` is written, the user installs your plugin, and the prerequisite still is not there.
* **Cause**: treating `requires` as a package manager. The launcher has no repository resolver and no dependency-graph solver (rule 3 in §4.3).
* **Fix**: say "install X first" in the release notes and show the prerequisite's display name on the detail page. All the launcher can do is block you and tell you what to go get.
* **See**: §4.3 / §13.2

### 15.8 Testing and Verification

#### 15.8.1 Testing in a flat folder means path bugs never show up

* **Symptom**: all green locally, "the config does not apply" in production.
* **Cause**: the test put the jar and `config.properties` in the same temporary folder, which happens to match the (wrong) "derive the folder from the jar location" path. The real layout separates the plugin folder from the `inject\` copy.
* **Fix**: lay out integration tests like the real thing — plugin folder at `<LOCALAPPDATA>\Xelun\plugin\<id>\`, jar copy elsewhere — and assert before launch that the log's `config=` points at the plugin folder.
* **See**: §13.2 / §14.1

#### 15.8.2 The log is the only evidence; stop guessing

* **Symptom**: the feature "seems not to work", so you change code for half an hour.
* **Cause**: nobody first confirmed which config was loaded, which members were bound, and whether anything threw.
* **Fix**: read four lines before touching code — ① `agent start; ... config=<path>` (is the path right); ② `bound: ...` (did every reflected member bind — a missing one names the wrong identifier); ③ `chat: registered ...` (did the command attach; if not, look for `chat: no router`); ④ `enable <id>: …` in `launcher.log` (did the gate pass). With those four, most problems need no source reading.
* **See**: §7.2 / §7.3

#### 15.8.3 Code changes need a client restart; a loaded jar is locked

* **Symptom**: a new jar behaves like the old one; or a rebuild fails with "file in use".
* **Cause**: a loaded class is never replaced (re-injection only re-runs the entry, statics stay old), and a jar the JVM has loaded stays locked on Windows.
* **Fix**: always "close the client → swap the jar → reopen". When a build fails, first check whether the client is still running. For fast iteration, make config hot reload solid (§15.3); do not count on hot-swapping code.
* **See**: §6.1 / §13.1

### 15.9 Diagnostic Cheat Sheet

|Symptom|Look here first|Usually|
|-|-|-|
|Nothing works, clean log|any `loop error` / `main-thread scheduling failed`|reflection dispatch was swallowed (15.4.1)|
|Config changes do not apply|`config=` on the `agent start` line|wrong path (15.2.1 / 15.2.3)|
|Config applies but slowly|does the poll compare mtime only|compare content (15.3.1)|
|Command does nothing and the message went public|any `chat: registered`|never registered (15.5.1 / 15.5.2)|
|Command throws `StackOverflowError`|a same-name self-call in the implementation|15.6.1|
|`LinkageError` at client start-up|any `com/bridger/` in the jar|15.1.2|
|Copy renders as key names|do the two packs and BUILTIN drift|15.1.3|
|Switch springs back, toast about a prerequisite|`enable <id> refused` in `launcher.log`|required prerequisite missing (§4.7 ②)|
|Switch sprang back but the prerequisite is on|did the cascade go only one level|§4.8; check that prerequisite's own gate|
|Card says "Requires Java ≥N" yet everything works|is `javaVersion` too high|15.1.5|
|`/plg` misses an entry but the feature works|`agent\[i]` / `registry:` lines in `inject-native.log`|see below|

About a missing `/plg` entry: the payload reports each plugin to `PluginRegistry` **once, at attach time, with no retry**, and `PluginRegistry` itself lives in the jar that carries core, so it is only reachable once that jar is already on the bootstrap search path. When a plugin comes before the core-bearing jar, that report can be dropped while the plugin itself runs fine (features and commands working). This explains "works but not listed". Order of investigation: ① look for `registry: PluginRegistry unreachable` in `inject-native.log`; ② inject once more — if the list fills in, it was that round's timing.

(This one's trigger order has not been reproduced conclusively on this machine. It is written down so the next person spends less time on it.)

\---

## Appendix: Maintaining This Document

* This specification follows the launcher version. Changing the meaning of a field or the order of a gate requires a line in "About This Version" at the top; otherwise the next reader will assume the code is wrong.
* Adding a descriptor field means changing three places: the §3.2 field table, the §3.4 degradation table, and the implementation section.
* Adding a gate means writing it into the §4.7 order list before changing code. That list is the only description of the logic.
* The Chinese and English halves are two complete texts; a change must be made in both. Section numbers must stay identical between them — a cross-reference such as §4.7 means the same thing on both sides.

