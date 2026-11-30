# ChatGPT Work / Codex 桌面端代理故障排查

当网页版 Work 能正常发送，但 Windows 或 macOS 客户端的 Work / Codex 发送按钮持续灰色、点击后无响应，或对话反复重连，可以用这份指南逐项检查。相同症状也可能由服务故障、客户端状态或本地执行器连接异常引起。

## 先做三项对照

1. 查看 [OpenAI 服务状态](https://status.openai.com/)，确认是否有正在处理的故障。
2. 使用同一账号，在网页版和桌面端分别新开 Work 会话，输入一条纯文本。若使用的客户端提供独立 Codex 入口，也单独测试。记下失败发生在发送前、发送后还是回复流式传输中。
3. 如果你已使用本地代理，打开代理工具，确认实际的 **HTTP 或 Mixed Port**，并在测试期间保持代理运行。下面的端口只是示例，按本机设置替换。公司网络由 IT 管理时，请让 IT 检查代理和防火墙规则。

## Windows｜配置 Codex 的代理

在 Windows 上，使用 Clash / Clash Verge 的 Mixed Port `7897` 配置以下变量并完整重启 ChatGPT 后，Work 恢复发送。此步骤可以用资源管理器和记事本完成。

1. 在资源管理器地址栏输入 `%USERPROFILE%\.codex`。如果目录不存在，在 `%USERPROFILE%` 下创建 `.codex` 文件夹。若你明确设置过 `CODEX_HOME`，请检查对应目录。
2. 找到 `.env` 文件，先保存一份副本，然后用记事本打开。保留其他设置，更新已有的同名代理变量，避免重复。若要新建，在记事本选择“另存为”，文件类型选“所有文件”，文件名填 `.env`，编码用 UTF-8。打开资源管理器的“文件扩展名”确认文件名为 `.env`。
3. 写入下面的配置。示例代理接受 HTTP 连接，因此 `HTTPS_PROXY` 的值同样以 `http://` 开头。本地地址保留直连，已有的 `NO_PROXY` 条目可合并。

```dotenv
HTTP_PROXY=http://127.0.0.1:7897
HTTPS_PROXY=http://127.0.0.1:7897
ALL_PROXY=http://127.0.0.1:7897
NO_PROXY=localhost,127.0.0.1,::1
```

4. 完全退出 ChatGPT。若任务栏托盘仍有图标，使用其中的“退出”。重新打开客户端，新建 Work 会话并发送一条纯文本，确认能收到完整回复。

## macOS｜检查系统代理，再测试 Codex 配置

1. 打开“系统设置 → 网络 → 当前网络 → 详细信息 → 代理”。若代理工具负责同步系统代理，先在工具内核对开关和端口。若你自行配置 HTTP 代理，使用“网页代理（HTTP）”和“安全网页代理（HTTPS）”，按工具提供的地址及端口填写。参见 [Apple 的 macOS 代理设置说明](https://support.apple.com/zh-cn/guide/mac-help/mchlp2591/mac)。
2. 如果系统代理已配置，但 Work / Codex 仍失败，可以测试 `~/.codex/.env`。若明确设置了 `CODEX_HOME`，检查对应目录。默认路径可以在终端用以下命令打开编辑器，已有文件先备份。
打开 Mac 终端，执行：

```sh
mkdir -p ~/.codex
nano ~/.codex/.env
```

3. 保留其他设置，按实际 HTTP 或 Mixed Port 更新变量。以下以 `7890` 为例。在 nano 中按 `Control+O`、回车保存，再按 `Control+X` 退出。

```dotenv
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
NO_PROXY=localhost,127.0.0.1,::1
```

4. 按 `⌘Q` 完全退出 ChatGPT 或 Codex，保持代理运行，从 Dock 或 Finder 重开并发送一条纯文本。Codex 开源实现包含读取该文件的逻辑，桌面客户端的代理行为随版本和网络而异。已有用户报告在配置 `.env` 后仍需保持 macOS 系统代理开启。仅写入 `~/.zshrc` 的变量也可能无法传给从 Dock 或 Finder 启动的应用。参见 [Codex 源代码](https://github.com/openai/codex/blob/main/codex-rs/arg0/src/lib.rs)、[系统代理复现报告](https://github.com/openai/codex/issues/47616)和 [Finder 启动复现报告](https://github.com/openai/codex/issues/30695)。

## 验证、回退和进一步定位

- **先验证能完整回复。** 在桌面端新会话中发送纯文本，收到回复后继续发第二条。若代理软件提供连接日志，可以对照发送时间查看请求。普通网页能加载，只说明对应页面可达。Codex 的流式请求还可能依赖 TCP 443 上的 WebSocket，IT 可参照 [OpenAI 的网络要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) 检查升级握手和连接超时。
- **回退本次改动。** 恢复备份或删除本次添加的代理行，再完整退出并重开客户端。若手动改了 macOS 系统代理，也恢复原值。
- **仍失败时收集线索。** 记录系统、客户端版本、失败时间和时区，以及网页版 Work、客户端 Work、Codex 的各自结果。关注 `WebSocket was closed`、`timed_out` 和 `Local Work executor rendezvous unavailable` 等日志，同一次失败可能包含网络或本地执行器的线索。Windows 安装方式不同，日志目录会变化，可先在资源管理器检查 `%LOCALAPPDATA%\Codex\Logs`。对外反馈前请删去令牌、Cookie、代理凭证、账号信息和私有路径。参见 [OpenAI 常见错误排查](https://help.openai.com/en/articles/7996703-troubleshooting-chatgpt-error-messages)。

## 许可

本文按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可发布。
