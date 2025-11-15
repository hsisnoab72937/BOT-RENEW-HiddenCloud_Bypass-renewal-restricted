# HidenCloud 自动续费 + 绕过续费限制机器人

![演示](pictures/output2.gif)

本项目包含一个基于 Playwright 的 Python 脚本，用于自动化 HidenCloud 服务的续费流程：打开管理面板、点击"续费"、创建账单，并在明确授权的情况下触发支付。

设计理念：自动化重复性操作，同时将最终决策（支付）保留在人工控制之下。

## 目录

- [环境要求](#环境要求)
- [安装指南](#安装指南)
- [配置说明](#配置说明)
- [命令行选项](#命令行选项)
- [使用示例](#使用示例)
- [日志和诊断](#日志和诊断)
- [安全性](#安全性)
- [CI/服务部署](#ci服务部署)
- [常见问题](#常见问题)

---

## 环境要求

- Python 3.10+
- Playwright Python 及其浏览器（Chromium）
- `requirements.txt` 中列出的依赖项

## 安装指南

### Linux (Ubuntu / Debian)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m playwright install --with-deps
```

在某些服务器镜像上，可能需要为 Chromium 安装系统包（例如：libnss3, libatk1.0-0, libxss1, libasound2）。

### Windows

如果尚未安装 Python，请从[这里](https://www.python.org/downloads/)安装。

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m playwright install
```

## 配置说明 (`config.json`)

最小配置示例：

```json
{
	"service_manage_url": "https://dash.hidencloud.com/service/XXXXX/manage",
	"base_url": "https://dash.hidencloud.com",
	"cookies": {
		"hidencloud_session": "粘贴你的会话Cookie"
	},
	"discord_webhook": "https://discordapp.com/api/webhooks/..."
}
```

### 配置项说明

- `service_manage_url`：服务管理页面URL（必需）。
- `base_url`：用于派生Cookie域名的基准URL。
- `cookies`：名称 → 值的映射（可选）— 用于重用手动验证的会话。
- `discord_webhook`：用于通知和截图的Discord Webhook（可选）。
- `selectors`：（可选）替换 `renew`、`create_invoice`、`pay` 的默认选择器。
- `paths`：工作目录、上次运行文件、日志文件的路径配置。
- `min_days_between_runs`：运行间隔的最小天数（默认：6）。
- `use_playwright`：是否使用Playwright（默认：true）。
- `http`：HTTP请求配置（超时、重试次数、用户代理等）。

## 命令行选项

- `--run-renew`：执行续费序列（点击操作）。不带此标志时，脚本仅加载页面并导出Cookie。
- `--confirm-pay`：如果检测到金额 > 0，授权最终的"支付"点击。
- `--headful`：以可见模式启动浏览器（便于手动干预）。
- `--bypass-restriction`：即使检测到"续费限制"也继续执行。
- `--timeout-ms <ms>`：导航超时时间（默认：60000毫秒）。
- `--screen`：在每个步骤截图并发送到Webhook（如果已配置）。
- `--debug`：在每个步骤前暂停交互（与 `--headful` 结合使用很有用）。

## 行为和安全特性

- `config.json` 中的Cookie会自动注入到浏览器中（默认行为）。
- 只有提供 `--run-renew` 时才会进行支付；如果检测到金额 > 0，还需要 `--confirm-pay`。
- `--bypass-restriction` 和 `--confirm-pay` 可能触发不可逆操作—仅在完全了解流程时使用。

## 技术细节

- **金额提取**：脚本首先尝试读取包含"小计/总计"的结构化区域（典型账单情况）。失败时应用全局启发式规则。
- **截图**：图片以整页模式拍摄（避免截断区域）。脚本过滤短时间内多次发送的重复图片。

## 使用示例

- **加载页面并导出Cookie**：

```bash
python3 renew_hidencloud_playwright.py
```

- **带手动干预和截图的续费序列**：

```bash
python3 renew_hidencloud_playwright.py --run-renew --headful --debug --screen
```

- **全自动续费并授权支付**：

```bash
python3 renew_hidencloud_playwright.py --run-renew --confirm-pay --bypass-restriction
```

## 日志和诊断

- 脚本会输出到标准输出，如果配置了 `paths.log_file` 也会写入该文件。
- 通常不会有 Cloudflare 或 Turnstile 挑战。如果被阻止，请检查 `config.json` 中的Cookie。

## CI/服务部署

- **GitHub Actions 示例**：从密钥 `CONFIG_JSON` 写入 `config.json`，设置 `DISCORD_WEBHOOK`，安装 Playwright 并执行脚本。

## 常见问题

**Q：脚本点击了错误的元素或找不到元素—怎么办？**
A：使用 `--headful` 模式，检查DOM，然后更新 `config.json` 中的 `selectors`。

**Q：发送到Discord的图片被截断或重复发送。**
A：截图现在是整页模式，脚本会过滤短时间窗口（30秒）内的重复发送。如果仍有重复，请检查运行器/cron中对 `--screen` 的多次调用。

**Q：如何获取有效的Cookie？**
A：1. 手动登录HidenCloud面板；2. 使用浏览器开发者工具复制相关Cookie；3. 粘贴到 `config.json` 中。

**Q：脚本运行失败怎么办？**
A：1. 检查网络连接；2. 验证 `service_manage_url` 是否正确；3. 使用 `--headful --debug` 模式观察执行过程。

## 功能扩展

如果您希望：
- 只发送最终截图
- 将截图上传到存储（S3/GCS）
- 通过Discord确认
- 其他想法

请提交Issue或说明所需修改，我可以添加。

---

感谢使用此脚本；请谨慎使用。

## 许可证

本项目采用开源许可证，详情请查看源代码。

## 贡献

欢迎提交Pull Request来改进此项目。在提交之前，请确保：
1. 代码符合项目风格
2. 添加适当的错误处理
3. 更新相关文档

## 免责声明

此脚本仅供学习和研究目的。使用者应遵守相关服务条款，并承担使用风险。开发者不对因使用此脚本造成的任何损失负责。
