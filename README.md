# Sec3713
A Python security scanning plugin that detects vulnerabilities locally and provides repair suggestions
# Python Security Scan

A VS Code extension for **local Python security scanning** powered by OpenSCA and SecGPT-Mini. Your code never leaves your machine—scanning and AI inference run entirely locally.

---

## Trust & Privacy

- **100% Local**: All vulnerability scanning and AI interpretation run on your machine. No code, dependencies, or scan results are ever sent to any server.
- **Open Source & Auditable**: Built on OpenSCA (Apache 2.0) and SecGPT-Mini. The source code is open for verification.

---

## Features

### Core Capabilities

| Feature | Description |
|---------|-------------|
| **Local Dependency Scan** | Uses OpenSCA to scan `requirements.txt`, `pyproject.toml`, and `Pipfile` for known vulnerabilities |
| **AI Vulnerability Interpretation** | SecGPT-Mini runs locally to provide harm analysis, impact scope, and remediation advice |
| **Flask/FastAPI Fix Code** | *(Pro tier)* Detects framework version automatically and generates fix code with one-click copy or insert |
| **Report Export** | Export scan results in JSON or CSV, including framework info, vulnerability details, and AI interpretation |
| **Vulnerability Filtering** | Quick filters by severity: Critical, High, Medium, Low, or Critical+High |
| **Whitelist Management** | Mark false positives/negatives; all feedback stored locally |
| **Rules Auto-Update** | Optional automatic update of OpenSCA vulnerability rules from GitHub releases |

### License Tiers

| Tier | Price | AI Interpretation | Fix Code | Monthly Quota |
|------|-------|-------------------|----------|---------------|
| **Free** | — | Template-based only | — | — |
| **Basic** | 99 CNY/year | Full AI (SecGPT-Mini) | — | 80/month |
| **Pro** | 199 CNY/year | Full AI | Flask/FastAPI | 200/month |

- **Activation**: Device-bound activation codes, validated locally—no network requests.
- **Usage tracking**: Stored in `~/.python-sec-scan/usage.json` and persists across reinstalls.

### Sidebar Views

- **Scan Results**: View vulnerabilities, filter by severity, run AI interpretation, export reports
- **Scan Scope**: Configure which projects or directories to scan
- **License Management**: Enter activation code, view usage, verify activation status
- **Whitelist Management**: Manage false positive/negative entries and restore from backup
- **Pending Drafts**: Review, confirm, or reject whitelist drafts
- **About**: Verify local run, check for rules updates, view release notes

---

## Installation

### Option 1: VS Code Marketplace

1. Open VS Code
2. Go to **Extensions** (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for **Python Security Scan**
4. Click **Install**

### Option 2: Install from .vsix

1. Download the `.vsix` file from [Releases](https://github.com/python-sec-scan/python-sec-scan/releases)
2. In VS Code: **Extensions** → **⋯** (More Actions) → **Install from VSIX...**
3. Select the downloaded `.vsix` file

### Prerequisites

| Requirement | Purpose |
|-------------|---------|
| **OpenSCA CLI** | Required for scanning. Download from [OpenSCA Releases](https://github.com/XmirrorSecurity/OpenSCA-cli/releases), extract, and place the executable in `resources/opensca/` of the extension directory. |
| **Python 3.8+** | Required for AI inference. Without it, template-based interpretation is used. |
| **SecGPT-Mini model** *(optional)* | For full AI interpretation. Place in `resources/secgpt/model/`. Download from [Hugging Face](https://huggingface.co/clouditera/secgpt-mini). |

#### OpenSCA Setup

- **Windows**: Place `opensca-cli.exe` in `resources/opensca/`
- **Linux/macOS**: Place `opensca-cli` in `resources/opensca/`

Extension directory path example:
- Windows: `%USERPROFILE%\.vscode\extensions\python-sec-scan.python-sec-scan-1.0.0\`
- macOS/Linux: `~/.vscode/extensions/python-sec-scan.python-sec-scan-1.0.0/`

---

## Usage

### Basic Workflow

1. Open a folder containing a Python project
2. Click the **Python Security Scan** icon in the left sidebar
3. Right-click `requirements.txt`, `pyproject.toml`, or the project root → **Python Security Scan - Local Dependency Detection**
4. View results in the **Scan Results** panel
5. Click a vulnerability to jump to the dependency file
6. Right-click a vulnerability → **AI Interpretation** (Basic/Pro tier)
7. *(Pro)* Click **Generate Fix Code** for Flask/FastAPI projects; copy or insert into your code

### Verify Local Run

- Click **Verify Local Run** in the Scan Results toolbar to check your setup
- Or use Wireshark/Charles to capture traffic while running a scan or AI interpretation—you should see no HTTP/HTTPS requests to external servers

---

## Configuration

| Setting | Description |
|---------|-------------|
| `python-sec-scan.license` | User tier: `free`, `basic`, or `pro` (overridden by activation) |
| `python-sec-scan.activationCode` | Activation code (BASE-xxxx or Pro-xxxx) |
| `python-sec-scan.enableCodeLlama` | Use local Ollama + CodeLlama for fix code (requires CodeLlama 7B+, 16GB+ RAM) |
| `python-sec-scan.rulesAutoUpdate.enabled` | Enable automatic rules update |
| `python-sec-scan.rulesAutoUpdate.strategy` | `auto`, `prompt`, or `manual` |
| `python-sec-scan.rulesAutoUpdate.selfHealing` | Auto-switch mirror on failure, retry, rollback |
| `python-sec-scan.rulesAutoUpdate.calibration` | Sync false positive patterns for filtering |

---

## Supported Project Types

- **Dependency files**: `requirements.txt`, `pyproject.toml`, `Pipfile`
- **Fix code generation**: Flask and FastAPI projects only (Pro tier)

---

## FAQ

**Q: "OpenSCA CLI not found"**  
A: Place `opensca-cli` (or `opensca-cli.exe` on Windows) in `resources/opensca/` of the extension directory.

**Q: AI interpretation not responding?**  
A: Ensure Python 3.8+ is installed. Without the SecGPT-Mini model, template-based interpretation is used. For full AI, place the model in `resources/secgpt/model/`.

**Q: Will usage stats be lost after reinstall?**  
A: No. Usage is stored in `~/.python-sec-scan/usage.json` and persists.

**Q: Which Python projects are supported?**  
A: `requirements.txt`, `pyproject.toml`, and `Pipfile`. Fix code generation supports Flask and FastAPI only.

---

## Open Source Components

- [OpenSCA](https://github.com/XmirrorSecurity/OpenSCA-cli) — Apache 2.0
- [SecGPT-Mini](https://github.com/clouditera/secgpt) — Official repository

---

## Privacy & Disclaimer

All feedback data is stored locally and never uploaded. This extension does not collect or transmit any user code or scan results. AI-generated fix code is for reference only; test before deploying to production.

---

## Development & Packaging

```bash
npm install
npm run compile
npm run checklist   # Minimal checklist verification
vsce package       # Generate .vsix
```

---

## License

MIT

---

# Appendix — 中文说明

# Python安全扫描

基于 OpenSCA + SecGPT-Mini 的 Python 本地安全扫描 VS Code 插件，**零代码上传**，全程本地运行。

## 信任背书

- **本地推理/本地扫描，零代码上传至任何服务器，所有数据均存储在本地**
- **基于 OpenSCA（Apache 2.0）、SecGPT-Mini 开源组件打造，代码开源可验**

## 功能亮点

- **本地依赖漏洞扫描**：集成 OpenSCA，支持 requirements.txt / pyproject.toml / Pipfile
- **AI 漏洞解读**：SecGPT-Mini 本地推理，输出危害、影响范围、修复建议
- **Flask/FastAPI 修复代码生成**：专业版专属，自动识别框架版本，一键复制/插入
- **用量统计**：按自然月，基础版 80 次/月、专业版 200 次/月
- **激活码授权**：本地验证，设备绑定，无外网请求
- **报告导出**：JSON/CSV 格式，含框架信息、漏洞详情、AI 解读
- **漏洞筛选**：按 Critical/High/Medium/Low 快速过滤

## 快速开始

### 安装

1. 在 VS Code 扩展市场搜索「Python安全扫描」安装
2. 或从 [Releases](https://github.com/python-sec-scan/python-sec-scan/releases) 下载 `.vsix` 后本地安装

### 前置条件

- **OpenSCA CLI**：从 [OpenSCA Release](https://github.com/XmirrorSecurity/OpenSCA-cli/releases) 下载，放入插件 `resources/opensca/` 目录
- **Python 3.8+**：用于 AI 推理（可选，无模型时使用模板解读）
- **SecGPT-Mini 模型**（可选）：置于 `resources/secgpt/model/` 以启用完整 AI 解读

### 使用流程

1. 打开包含 Python 项目的文件夹
2. 点击左侧「Python安全扫描」图标
3. 右键 `requirements.txt` / `pyproject.toml` / 项目根目录 →「Python安全扫描-本地依赖检测」
4. 查看扫描结果，点击漏洞可定位到依赖文件
5. 右键漏洞 →「AI解读」获取本地 AI 分析（需基础版/专业版）
6. 专业版可点击「生成修复代码」，支持一键复制/插入

## 本地运行验证

- **插件内验证**：点击「验证本地运行」按钮，查看配置检查结果
- **Wireshark/Charles**：抓包过滤目标进程，执行扫描/AI解读，确认无 HTTP/HTTPS 外网请求
- 详见侧边栏「关于」页面

## 常见问题

**Q: 扫描提示「OpenSCA CLI 未找到」？**  
A: 请将 `opensca-cli`（Windows 为 `opensca-cli.exe`）放入 `resources/opensca/` 目录。

**Q: AI 解读无响应？**  
A: 请确认已安装 Python 3.8+，且无模型时会使用模板解读。若需完整 AI 能力，请将 SecGPT-Mini 模型置于 `resources/secgpt/model/`。

**Q: 用量统计会丢失吗？**  
A: 用量存于 `~/.python-sec-scan/usage.json`，插件重装后仍保留。

**Q: 支持哪些 Python 项目？**  
A: 支持 requirements.txt、pyproject.toml、Pipfile。修复代码生成仅支持 Flask/FastAPI 项目。

## 开源组件

- [OpenSCA](https://github.com/XmirrorSecurity/OpenSCA-cli) - Apache 2.0
- [SecGPT-Mini](https://github.com/clouditera/secgpt) - 官方仓库

## 隐私与免责

所有反馈数据仅本地存储，不上传任何服务器。本插件不收集、不上传任何用户代码或扫描结果。AI 生成的修复代码仅供参考，建议测试后部署至生产环境。

## 开发与打包

```bash
npm install
npm run compile
npm run checklist   # 最小检查清单验证
vsce package       # 生成 .vsix
```

## License

MIT
