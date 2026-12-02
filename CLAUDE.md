# rex-voice — 手机实时语音遥控 Mac

iPhone app 跟实时语音模型（千问 / Grok；OpenAI、Gemini、MOSS 2026-11-03 用户撤下，包留在 `internal/voice/` 没注册）打电话，它自己读 LA Mac mini（`rex -S mac-mini-la`）上 Rex 各窗格和 Claude 的进展、往会话里发指令、听到「挂断吧」就挂。2026-11-01 立项，用户拍板：原生 iOS app + TestFlight、扫码配对、先只管 Rex、以后扩到整台 Mac。方案全文见 `docs/plan-2026-11-01.md`，协议见 `docs/protocol.md`，续做见本仓 Claude 记忆 rex-voice-followups。立项前的一次性实验在 `~/data/archive/voice-probe-20261118/`（Node，不进仓，2026-11-18 从 `~/data/claude/voice-probe/` 归档），`tools.mjs` 是工具行为的移植依据。

## 三个部件

| 部件 | 路径 | 跑在哪 | 常驻方式 |
|---|---|---|---|
| `rex-voiced` Mac 服务 | `cmd/rex-voiced` + `internal/*` | LA Mac mini（`rex -S mac-mini-la`） | launchd（`rex-voiced install` 写 LaunchAgent `com.maruiao.rex-voiced`） |
| `rex-voice-relay` 中继 | `cmd/rex-voice-relay` | ccs-maruiao（`r.maruiao.top` 那台），nginx `r.maruiao.top/_voice/` 后面 | systemd |
| iOS app | `ios/RexVoice` | iPhone，TestFlight 分发 | — |

音频走 Mac：手机 ⇄ 中继 ⇄ Mac ⇄ 语音供应商。key 平时由手机随 `call.start` 发来；Mac 兜底 key 在 LA Mac mini 的钥匙串（`rex-voiced setup -provider qwen|grok` 写入，服务 `rex-voice` 账户是供应商名），env `DASHSCOPE_API_KEY` / `XAI_API_KEY` 优先，开发时用 `keybox run QWEN_ALT_API_KEY -- sh -c 'DASHSCOPE_API_KEY="$QWEN_ALT_API_KEY" exec rex-voiced …'`（keybox 按键名注入环境变量；国际站的 key，`QWEN_API_KEY` 是北京的）。手机和 Mac 之间端到端加密，中继只转发。

## 规矩

- 在哪做：Go 部分（中继、`rex-voiced` 的代码和门禁）在本机 OVH 上能做；iOS 构建和 TestFlight、`rex-voiced install`、`release-mac.sh` 签名公证只能去 LA Mac mini（`rex -S mac-mini-la`）做。
- Go 1.27，模块 `github.com/yang1997434/rex-voice`。只用标准库 + `golang.org/x/*`，唯一例外 `rsc.io/qr`（终端二维码，纯 Go 无依赖）；WebSocket 用 `golang.org/x/net/websocket`（只转发二进制帧、不需要 ping 控制）。两条都是 2026-11-01 定。门禁：`gofmt -l . && go vet ./... && go test ./...`。
- Swift 6 / SwiftUI，iOS 26 起（`project.yml` 的 deploymentTarget），只用系统框架（AVAudioEngine、CryptoKit、VisionKit 扫码、Network）。不引第三方包，不用 WebRTC。构建用 `xcodebuild`，没有 Xcode GUI。
- `~/data/archive/claude-terminal-20261029` 里的旧 iOS 项目是无许可的私有 fork：**代码一行不抄**，只参考发版做法（见 `docs/plan-2026-11-01.md`「Context」）。
- 工具层（`internal/tools`）是注册表，加新能力（AppleScript、computer-use）只加一组、不改调用方。
- 语音发指令的闸（2026-11-02 用户定）：发往 **shell 窗格**的文字含「生产 / 部署 / 上线 / 发布 / 回滚 / 迁移 / rm -rf / git push / sudo」直接拒；发往 **Claude 窗格**的一律放行，靠提示词「逐字复述 → 用户确认」（往 shell 窗格发普通命令不复述、直接发，2026-11-02 用户定），部署照常由那个 Claude 按全局「授权」一节判断和确认（语音说「部署 geo 生产」等于用户在那个会话里打了这句）。关窗格 / 关会话也要先复述确认，在跑的窗格不带 force 不关。
- 每次 TestFlight 上传写进 `docs/releases.md`：版本、build 号、commit、改了什么。
- 供应商只有千问和 Grok（0.3.7 起，2026-11-03 用户定）：`internal/voice/{openai,gemini,moss}` 留着（`internal/call` 的测试用 openai 假服务器），`serve.go` 不注册、iOS 枚举里没有；要加回来就补一行 blank import 和一个 case。MOSS 的坑（半个工具回路、没文字输入）记在协议 4.5。

## 部署

- **中继（ccs-maruiao）**：改生产，按全局「授权」一节判断和确认。中继部署按正常批次：本地全量门禁 → `scripts/deploy-relay.sh`；只改 `relay.env` 算配置档；本仓没有 CI（工作区总纲写了例外）。`scripts/deploy-relay.sh`（在 Claude Code 里要套 rex-job，不套脚本退出 2）：交叉编译 → `scp` 到 `/opt/rex-voice/` → `systemctl restart rex-voice-relay` → `curl -A rex-voice-check https://r.maruiao.top/_voice/healthz`（不带 UA 会被该站的反爬 403）；unit 只在机上没有时才拷，改了 unit 要手动拷再 daemon-reload。中继以 systemd `DynamicUser` 跑、只听 `127.0.0.1:8790`。nginx 片段在 `scripts/nginx-voice.conf`，脚本不碰 nginx，改前先备份原文件。APNs（2026-11-02 上线）：`/etc/rex-voice/relay.env`（APNS_KEY_PATH=/run/credentials/rex-voice-relay.service/apns.p8、APNS_KEY_ID、APNS_TEAM_ID）+ `/etc/rex-voice/AuthKey.p8`（root 0600，key 见 keybox `APNS_KEY_PATH`）+ drop-in `rex-voice-relay.service.d/apns.conf` 写 `LoadCredential=apns.p8:/etc/rex-voice/AuthKey.p8`；unit 备份在 `/etc/rex-voice/backups/`。重启后 journal 要有 `apns push enabled`，推一条要看到 `push ok`。
- **Mac 服务**：`rex-voiced setup` → `pair` → `install`（`uninstall` 卸），在 LA Mac mini 上装、可随时回退，不算生产。对外分发包用 `scripts/release-mac.sh <版本>`（签名 + 公证），装法见 `README.md`。
- **iOS**：在 LA Mac mini 上跑 `scripts/build-ios.sh <版本>`，用 ASC Admin key（见 keybox `ASC_ADMIN_KEY_ID` / `ASC_ISSUER_ID` / `ASC_ADMIN_KEY_PATH`），team `KAA6GJ59XS`，bundle id `com.maruiao.rexvoice`。发前先 `security unlock-keychain`，否则 archive 会卡死在签名。

## E2E 入口

还没有自动化的。真机验证靠 TestFlight 装到用户手机上，由用户按 `docs/plan-2026-11-01.md`「验收」和 `docs/acceptance.md` 的清单逐条试；Mac 侧有文字模式 CLI（`rex-voiced chat`）可不用手机验证工具闭环，`rex-voiced serve -echo` 可不花语音供应商的钱验证手机音频来回。

真机验收清单（编号 1–34，缺 21、25、27、32）在 `docs/acceptance.md`。

## 哪些文档不能信

- `docs/plan-2026-11-01.md` 是立项方案快照，做的过程中以代码和本文件为准；里面标「待 coder 核实」的都是没验证的。
