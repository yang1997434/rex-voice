# rex-voice：用手机打电话遥控 Mac 上的 Claude

在 iPhone 上开 RexVoice app，像打电话一样跟语音助手说话。它能看这台 Mac 上 Rex 各个终端窗格和 Claude Code 会话在干什么，用一两句话汇报进展；你确认后，它还能替你往某个窗格里发一句指令。说「挂断吧」它就挂。

Mac 上跑的是后台服务 `rex-voiced`。手机和 Mac 之间经一台中继转发，中继只转加密数据，看不到内容。

## 要求

- macOS 14 或更新，Apple 芯片或 Intel 都行
- 装好 Rex，并且打开过一次（`rex-voiced` 要用它的 `rex` 命令）
- Claude Code（`claude`），在 Rex 的窗格里跑
- 一个实时语音模型的 API key，两家选一，按用量付费：
  - 通义千问：阿里云百炼国际站（新加坡）的 key（默认模型 `qwen-audio-3.1-realtime-plus`）；北京站的 key 连不上
  - Grok：xAI 的 key（模型 `grok-voice-3.0`）
- 一台 iPhone，装 RexVoice app（TestFlight 内测，找项目维护者要邀请）

## 安装（四步）

1. **装程序**：到 https://github.com/yang1997434/rex-voice/releases 下载最新的 `rex-voiced-<版本>-macos.tar.gz`，解压进目录运行

   ```sh
   tar xzf rex-voiced-*-macos.tar.gz
   cd rex-voiced-*-macos
   ./install.sh
   ```

   程序装到 `~/.local/bin/rex-voiced`。如果提示 `~/.local/bin` 不在 PATH 里，照提示把那行加进 `~/.zshrc`，重开终端。

2. **填 key 和称呼**：

   ```sh
   rex-voiced setup
   ```

   先粘贴千问的 key（输入时不显示，正常），再输入希望助手怎么称呼你（直接回车用系统里的名字）。key 存进 macOS 钥匙串，不写进任何文件。存 Grok 的 key 用 `rex-voiced setup -provider grok`。

   key 也可以直接回车不填：在手机 app 的设置里选供应商、填那家的 key，每次通话随「通话」一起发给 Mac，Mac 只放内存、用完即丢。Mac 钥匙串里的 key 只在手机没带 key 时兜底，钥匙串账户名就是供应商名（`qwen` / `grok`）。环境变量 `DASHSCOPE_API_KEY`（千问）/ `XAI_API_KEY`（Grok）有值时优先于钥匙串（后台服务读不到环境变量，只用钥匙串）。

   Mac 上存了千问的 key，问「某个 Claude 做到哪了」时助手会先用千问的小模型把 Claude 的回复压成两句再说；没存就直接截原文，照样能答。

3. **配对手机**：

   ```sh
   rex-voiced pair
   ```

   终端里会出现一个二维码，打开 RexVoice app 扫它。一台 Mac 只配一台手机。

   用别人分享的中继（比如默认的 `r.maruiao.top`）要邀请码，向分享人要，配对时带上：`rex-voiced pair -invite <邀请码>`。码存进 `config.json`，以后 `pair -force` 不用再带。

4. **装成后台服务**：

   ```sh
   rex-voiced install
   ```

   装好后它会在你每次登录时自动运行，崩了也会自己重启。现在打开 app 点「通话」就能说话了。

## 能说什么

- 「现在都有哪些窗格在跑？」
- 「geo 那边 Claude 做到哪了？」
- 「有没有卡住在等我的？」
- 「jobs 那个窗格屏幕上现在显示什么？」
- 「给 metis 那个 Claude 发：先跑一遍测试」——它会先把原文逐字念一遍，你说「对」「发」才真发
- 「先这样，挂断吧」

助手只能读窗格、读 Claude 会话、往窗格里发文字，别的事（开 app、改文件）做不了。

## 安全

- **中继看不到 key**：手机里填的 key 存在手机钥匙串，每次通话加密发给你的 Mac；Mac 兜底的 key 存在 Mac 钥匙串（服务名 `rex-voice`，账户 `qwen` / `grok`）。
- **端到端加密**：手机和 Mac 配对时交换密钥，之后所有声音和文字都在两端加解密，中继服务器只看到乱码。
- 你的声音和窗格里的内容会发给你选的那家（阿里云百炼或 xAI）做语音识别和回答。
- **禁发词**：发往窗格的文字里只要有「生产、部署、上线、发布、回滚、迁移、deploy、rm -rf、git push、sudo」，一律拒发，让你回 Mac 手打。想多加几个词，写进配置文件的 `forbid_extra`（见下）。
- 每次发出和被拒的指令都记在 `~/Library/Logs/rex-voice/audit.log`。

## 配置文件

`~/Library/Application Support/rex-voice/config.json`，没写的字段用默认值：

```json
{
  "name": "小王",
  "provider": "qwen",
  "model": "qwen-audio-3.1-realtime-plus",
  "voice": "longanqian",
  "relay": "wss://r.maruiao.top/_voice/ws",
  "project_aliases": { "shop": "网店后台，Next.js" },
  "forbid_extra": ["drop table"]
}
```

- `name`：助手怎么称呼你。
- `provider`：默认的实时语音供应商，`qwen`（默认）或 `grok`。手机在设置里选了别家时，以手机为准。
- `model` / `voice`：这家供应商的模型和音色，不写用该家默认（千问是 `qwen-audio-3.1-realtime-plus` / `longanqian`，Grok 是 `grok-voice-3.0` / `Ara`）；手机选了别家时这两项不用。
- `project_aliases`：给项目名加一句说明，助手听你说项目时更容易对上号。正在跑的 Claude 目录名和 Rex 会话名它每次通话会自己读，不用写。
- `forbid_extra`：在内置禁发词之外再禁的词，不分大小写。

改完运行 `launchctl kickstart -k gui/$(id -u)/com.maruiao.rex-voiced` 让服务重读。

## 自己架中继（可选）

默认二维码里写的中继是 `wss://r.maruiao.top/_voice/ws`，由项目维护者提供：它只转发密文，看不到内容，但走的是他的带宽。想自己架一个：

1. 任意一台有公网地址、装了 nginx 和 HTTPS 证书的 Linux。
2. 编译：`GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o rex-voice-relay ./cmd/rex-voice-relay`，放到 `/opt/rex-voice/`。
3. systemd 用 `scripts/rex-voice-relay.service`（只听 `127.0.0.1:8790`）；nginx 在你的 server 块里 `include` 一份 `scripts/nginx-voice.conf`。
   要邀请码才能连（分享给别人用时防蹭）：在 `/etc/rex-voice/relay.env` 写一行 `RELAY_INVITES=码1,码2`（每个码 8–64 位字母、数字、`_`、`-`），重启服务；不写就谁都能连。各人配对时用 `rex-voiced pair -invite <码>`。
4. 配对时指定它：`rex-voiced pair -relay wss://你的域名/_voice/ws`，地址会写进二维码和 `config.json`，手机和 Mac 都改走它。
5. 验证：`curl -A rex-voice-check https://你的域名/_voice/healthz` 返回 `ok`。

## 卸载

```sh
rex-voiced uninstall                                     # 停掉并删除后台服务
security delete-generic-password -s rex-voice -a qwen    # 删掉钥匙串里千问的 key（没存会报找不到，不要紧）
security delete-generic-password -s rex-voice -a grok    # 删掉钥匙串里 Grok 的 key
rm -rf ~/Library/Application\ Support/rex-voice ~/Library/Logs/rex-voice ~/.local/bin/rex-voiced
```

## 常见问题

**打不通 / app 一直显示连接中？** 看日志 `~/Library/Logs/rex-voice/rex-voiced.log`。正常启动会有 `connected relay` 一行；Mac 上存了兜底 key 时还有 `qwen key: keychain`（或 `grok key: …`）。查服务在不在跑：`launchctl print gui/$(id -u)/com.maruiao.rex-voiced | grep state`。

**日志里说 `no fallback key on this Mac`？** Mac 上没存这家的 key：手机设置里填了 key 就不用管；要 Mac 兜底就运行 `rex-voiced setup -provider qwen`（或 `grok`）。

**日志里说「还没配对」，或者换了手机？** 运行 `rex-voiced pair -force` 重新扫码（旧手机随即失效），再 `rex-voiced install`。

**换模型？** 改 `config.json` 里的 `model`，再按上面的办法重启服务。也可以临时前台试：先 `rex-voiced uninstall`，再 `rex-voiced serve -model <模型名>`。

**升级？** 照安装第 1 步装新版本，再运行一次 `rex-voiced install`。key、配置和配对都保留。

**花多少钱？** 通话中 app 横幅显示本次估算费用，设置页「费用」卡按天汇总；每轮回答的用量记在 `~/Library/Logs/rex-voice/usage.log`（含估算美元），每通电话一行记在 `calls.log`。

**不用手机先试试？** `rex-voiced chat` 是文字版，打字问它同样的问题（要 Mac 上存了 key；换家用 `-provider grok`）。

## 署名

App 图标用 gpt-image-2.5 基于「Claude大小姐」半身素材生成。素材：Claude大小姐的日记本（github.com/opsCar/claude-daxiaojie-assets）· 角色设定：ZipZipPipe（胖次狐）· 设定图：lmy414/ai-chan-sheets · CC BY-NC-SA 4.0。该协议是非商用的，本 app 仅内测自用；若要商用须换图标。
