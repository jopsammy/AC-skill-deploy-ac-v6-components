<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,13,14&height=200&text=deploy-ac-v6-components&fontSize=42&fontAlignY=35&desc=AC+Paradigm+V6+·+TRAE+One-Click+Deploy&descAlignY=55&fontColor=ffffff" width="100%" />

</div>

<p align="center">
  <img src="https://img.shields.io/badge/AC%20Paradigm-v6-2563eb?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TRAE-Specialized-7c3aed?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/MD5-Verified-10b981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" />
</p>

<p align="center">
  <b>一键部署 · 自包含 · 可移植<br/>One-Click Deploy · Self-Contained · Portable</b>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

<p align="center">
  在 TRAE 中输入一句话，AC 范式 V6 全套核心组件自动部署到位。<br/>
  Type one sentence in TRAE — the full AC Paradigm V6 stack deploys automatically.
</p>

---

## 🤖 What is this? / 这是什么？

**deploy-ac-v6-components** 是 AC 范式 V6 在 **TRAE IDE** 中的一键部署 Skill。它把 Rules、Skills、核文件、GN-004 和 Pipeline 整套组件自动化安装到你的项目里——你只需要说一句话。

**deploy-ac-v6-components** is the one-click deployment Skill for AC Paradigm V6 on **TRAE IDE**. It auto-installs the complete stack — Rules, Skills, Core Docs, GN-004, and Pipeline — into your project. You just say one sentence.

### 📦 部署内容 / What Gets Deployed

| 组件 Component | 数量 Count | 目标路径 Target | 说明 Note |
|:---|:---:|:---|:---|
| **Rules** | 8 files | `.trae/rules/` | AC 范式 8 条核心行为规则 / Core behavioral rules |
| **Skills** | 12 dirs | `.trae/skills/` | AC 范式 V6 完整 Skill 矩阵 / Full Skill matrix |
| **核文件** | 4 files | `.trae/documents/AC核文件/` | 思想 + 能力锁 + GN-004 / Core philosophy docs |
| **Pipeline** | 1 tree | `.trae/AC范式架构pipeline/` | 模块 0~X 完整流水线 / Full pipeline architecture |

> ⚠️ **Pipeline 需独立配置 API Key**；其余组件安装即用。
> ⚠️ **Pipeline requires separate API key config**; all other components work out of the box.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## 🚀 How to Use / 如何使用？

### Step 1: Install the Skill / 安装本 Skill

按照 TRAE 常规流程安装 Skill 到项目下。

Install the Skill to your project following the standard TRAE workflow.

### Step 2: Just Talk / 对 TRAE 说话

在 TRAE 对话框输入以下**任意一句**，模型自动识别并启动部署：

Type **any of the following** in the TRAE chat — the model auto-detects and triggers deployment:

| 中文 Chinese | English |
|:---|:---|
| 帮我安装 AC 范式 | Deploy AC infrastructure |
| 部署 AC 范式 | Setup AC v6 |
| 安装 AC 组件 | Install AC components |
| 搭建 AC 环境 | Initialize AC project |

### Step 3: Click Two Links (the only manual step) / 点击两个链接（唯一手动步骤）

> 🔴 **这是整个流程中唯一需要你操作的步骤。TRAE 平台限制，此步骤无法自动化。**
> 🔴 **This is the ONLY manual step. TRAE platform limitation — cannot be automated.**

Skill 启动后会输出两个 Agent 加载链接。**必须按以下顺序操作**：

The Skill outputs two Agent loading URLs. **You MUST follow this order**:

```
  ┌─────────────────────────────────────────────────┐
  │  ① 点击第一个链接 → 浏览器打开 → 接受 Agent      │
  │     Click 1st link → browser opens → accept      │
  │                         ↓                        │
  │  ② 关闭浏览器！/ Close the browser!              │
  │                         ↓                        │
  │  ③ 点击第二个链接 → 浏览器打开 → 接受 Agent      │
  │     Click 2nd link → browser opens → accept      │
  │                         ↓                        │
  │  ④ 关闭浏览器，回到 TRAE 说"已完成"              │
  │     Close browser, return to TRAE, say "Done"    │
  └─────────────────────────────────────────────────┘
```

> **为什么必须关浏览器？** 这是 TRAE 平台的已知限制——同一浏览器会话中连续加载两个 Agent 可能导致加载失败。
> **Why close the browser?** Known TRAE limitation — loading two Agents in the same browser session may fail.

两个智能体 / The two agents：

| Agent | 职能 Role |
|:---|:---|
| **GN-004** | AC 范式独立审查智能体 / Independent review agent |
| **parallel-sub-agent** | 并行子任务调度智能体 / Parallel sub-task dispatch agent |

### Step 4: Sit Back / 坐等完成

Agent 加载完成后，Skill **自动执行**后续全部步骤：连通性验证 → Python 脚本部署 → MD5 完整性校验。无需任何额外操作。

After Agents are loaded, the Skill **auto-executes** everything: connectivity check → Python script deploy → MD5 verification. Zero extra work.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## 🔄 Deployment Flow / 部署流程

```mermaid
graph TD
    A["💬 User says '帮我安装AC范式' / Deploy AC"] --> B["📋 Skill 输出 2 个 Agent 链接 / Outputs 2 Agent URLs"]
    B --> C["👆 用户点击加载 Agent（手动）/ Click & load Agents (manual)"]
    C --> D{"🔗 Agent 已连接？/ Agents connected?"}
    D -->|✅ Yes / 是| E["🐍 Python 自动部署 / Python deploy script"]
    D -->|❌ No / 否| F["📝 LLM 逐文件降级写入 / LLM file-by-file fallback"]
    E --> G["🔐 MD5 完整性校验 / MD5 integrity check"]
    F --> G
    G --> H["✅ 部署完成 / Deployment complete!"]

    style A fill:#2563eb,color:#fff
    style C fill:#f59e0b,color:#000
    style H fill:#10b981,color:#fff
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## ⚡ Highlights / 亮点

<table>
<tr>
<td width="50%" valign="top">

### 🗣️ Natural Language Trigger
说一句话就启动。中文、英文均可。无需记命令、无需记参数。

One sentence triggers it. Works in Chinese or English. No commands, no flags to memorize.

</td>
<td width="50%" valign="top">

### 🛡️ Multi-Layer Degradation
Python 不可用？LLM 逐文件写入。RunCommand 不可用？输出 CLI 手工跑。四条降级路径全覆盖。

No Python? LLM writes file-by-file. No RunCommand? Outputs CLI commands. Four fallback paths cover every scenario.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔐 MD5 Integrity Check
每部署一个文件即 MD5 比对，部署完成后全量校验。178 个文件一个不差。

Every file is MD5-verified against a precomputed manifest. 178 files, zero discrepancies.

</td>
<td width="50%" valign="top">

### 📦 Self-Contained
本 Skill 内含全部待部署源文件。不依赖外部网络、不依赖额外仓库。拷贝即用。

All source files are bundled inside this Skill. No external network, no extra repos. Copy and go.

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## 🛡️ Degradation Assurance / 降级保障

本 Skill 设计了**四层降级路径**，从快到慢、从自动到手动逐级兜底：

| Level | Condition / 条件 | Method / 方式 | Speed / 速度 |
|:---:|:---|:---|:---:|
| **L1** | Python 可用 | 自动脚本部署 Auto-script deploy | ⚡ 快 / Fast |
| **L2** | Python 不可用 / 脚本失败 | LLM 逐文件读取并写入 LLM file-by-file | 🐢 较慢 / Slower |
| **L3** | RunCommand 不可用 | 输出 CLI 命令供用户手工运行 Output CLI for manual | 🖐️ 手动 / Manual |
| **L4** | 全部路径耗尽 | 渐进式引导人类逐文件部署 Progressive manual guidance | 🖐️ 手动 / Manual |

> 💡 **强烈建议在已安装 Python 3.x 的环境中部署。**
> 💡 **Strongly recommend deploying with Python 3.x installed.**

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## ✅ Post-Deployment Verification / 部署后验证

部署完成后，请在 TRAE 中确认以下五项：

After deployment, verify these five items in TRAE:

| # | 验证项 Verification Item | Expected / 预期 |
|:---:|:---|:---|
| 1 | 输入 `/` 查看 Skill 列表 / Type `/` to list Skills | 12 个 AC 范式 Skill 可见 / 12 AC Skills visible |
| 2 | `.trae/rules/` 目录 / `.trae/rules/` directory | 8 个 rules 文件 / 8 rule files |
| 3 | `.trae/skills/` 目录 / `.trae/skills/` directory | 12 个 Skill 目录 / 12 Skill directories |
| 4 | `.trae/documents/AC核文件/` 目录 / Core docs directory | 4 个核文件 / 4 core documents |
| 5 | `.trae/AC范式架构pipeline/` 目录 / Pipeline directory | 完整目录树 / Full directory tree |

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## 🏗️ Architecture / 架构

```
📦 deploy-ac-v6-components
├── 📄 SKILL.md                    # Skill 定义 / Skill definition
├── 📂 scripts/
│   ├── 🐍 deploy.py               # Python 部署脚本 / Deployment script
│   ├── 🔐 verify_md5.py           # MD5 运行时校验 / Runtime checksum
│   └── 📋 gen_checksums.py        # 预计算MD5清单生成 / Manifest generator
├── 📂 assets/                     # 🔒 待部署源文件 / Source files to deploy
│   ├── 📋 checksums.json          # 预计算MD5清单 (178文件) / Checksum manifest
│   ├── 📂 rules/                  # 8 个规则文件 / 8 rule files
│   ├── 📂 skills/                 # 12 个 Skill 目录 / 12 skill directories
│   ├── 📂 核文件/                  # 4 个核心文档 / 4 core documents
│   └── 📂 pipeline/               # AC 流水线完整目录树 / Full pipeline tree
├── 📂 references/                 # 📖 参考文档 / Reference docs
└── 📂 templates/                  # 📝 模板 / Templates
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,13,14&height=1" width="100%" />

## 📊 Deployment Checklist / 部署清单速查

| 组件 / Component | 路径 / Path | 数量 / Count | 即装即用？ / Ready-to-Use? |
|:---|:---|:---:|:---:|
| 规则 / Rules | `.trae/rules/` | 8 | ✅ 即用 / Ready |
| 技能 / Skills | `.trae/skills/` | 12 | ✅ 即用 / Ready |
| 核文件 / Core Docs | `.trae/documents/AC核文件/` | 4 | ✅ 即用 / Ready |
| 流水线 / Pipeline | `.trae/AC范式架构pipeline/` | 1 tree | ⚠️ 需配 API Key / Needs API Key |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,13,14&height=100&section=footer" width="100%" />

**AC Paradigm V6 · One Click, Full Stack.**

MIT License

</div>
