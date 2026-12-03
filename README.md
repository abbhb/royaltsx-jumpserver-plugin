# JumpServer for Royal TSX

把 JumpServer 上有权限访问的资产和账号，变成 Royal TSX 左侧导航栏里一棵可以点开
的树。点一下就直接 SSH 到目标机器，不用先登录堡垒机、再在 TUI 菜单里一层层翻。

> **English**: Turns the assets and accounts you can reach on JumpServer into a
> browsable tree in Royal TSX's sidebar — one click opens SSH straight to the
> target, skipping the bastion's interactive menu. It is a **Dynamic Folder**
> (script → RoyalJSON), not a native `.plugin`, because Royal TSX's plugin SDK
> is not public. All documentation below is in Chinese; the code and comments
> are in English.

```
JumpServer                    ← 动态文件夹
└── Default
    └── 生产环境
        └── k8s
            └── k8s-master01 (10.0.0.10)
                ├── root@10.0.0.10
                └── dev@10.0.0.10
```

同步目录时显示上面的层级，默认在 `JumpServer` 下直接列出各台资产。

## 为什么不是「真·插件」

Royal TSX 的插件是**闭源**的：安装目录下的 `.plugin` 包里只有一个混淆并签名的
`Plugin.rtsxbin`，Royal Apps 没有公开 SDK，也没有公开任何插件模板或签名工具。
自己写一个 `.plugin` 在当前版本上做不到。

但 Royal TSX 自带一个官方扩展点，能力刚好覆盖这个需求：**动态文件夹
（Dynamic Folder）**。它允许你配置一段脚本，脚本往 stdout 打印 RoyalJSON，
Royal TSX 就把这些对象渲染成导航栏里的连接，并且可以随时 Reload 刷新。这就是
本项目的做法——用官方支持的方式，拿到等价的效果。

## 原理：koko 的直连登录格式

真正让「点一下就连上」成立的是 JumpServer 服务端 koko 的一个特性。koko 的 SSH
服务除了交互式菜单，还认两种可以直接指定资产的登录名（见 koko 源码
`pkg/auth/ssh.go`）：

| 格式 | 说明 |
| --- | --- |
| `<平台用户名>@<账号用户名>@<资产IP或UUID>` | 用你的 JumpServer 密码认证，直接进资产 |
| `JMS-<token>` | 用户名是 `JMS-<token>`，密码就是 token 本身 |

分隔符 `@` 和 `#` 都行。资产那一段必须是**IP 或 UUID**，不能用资产名——koko 用
`GetUserPermAssetsByIP` / `GetUserPermAssetsByUserId` 去匹配，并且要求唯一命中。

本项目默认用第一种格式，于是每个连接就是一个普通的 SSH 连接：

- 主机 / 端口：koko 的地址和端口
- 用户名：`alice@root@10.0.0.10`
- 密码：你的 JumpServer 密码

也就是说，**不需要改 JumpServer，也不需要任何中间件**。

## 安装

```bash
./install.sh
```

它会把脚本装到 `~/.config/royaltsx-jumpserver/`，生成配置模板，并在 `dist/`
下生成 `JumpServer.rdfe`（Royal TSX 的一键导入文件）。

配置里的 `base_url`、`auth.username` 和 koko 端口安装时已经填好，通常不用动。

### 凭据怎么填（可视化，推荐）

密码**填在 Royal TSX 里**，不写任何配置文件：

1. 选中导入进来的 `JumpServer` 动态文件夹
2. 右边切到 **Credentials** 页
3. 选 **Specify username and password**，填上你的 JumpServer 用户名和密码

密码会加密保存在 `.rtsz` 文档里，和 Royal TSX 内置连接类型的凭据完全一样。
导入文件已经帮你把 Credential 模式设成 `Specify username and password`、用户名
预填好了，你只需要补密码。

新版导入文件使用 **Advanced → Dynamic Folder Script → Environment Variables**，
由 Royal TSX 把 `$EffectiveUsername$` 和 `$EffectivePassword$` 解析成环境变量。
之前导入的文件夹仍可以通过原来的 stdin 启动脚本传递凭据。

### SSH 用什么认证

和上面分开：上面那份凭据是**调 API 列资产**用的；连机器时用什么是另一回事，因为
很多人连堡垒机走的是密钥而不是密码。`connection_auth.mode` 三选一：

| 值 | 说明 |
| --- | --- |
| `password`（默认） | 把 JumpServer 密码写进每个连接，和直连格式配套 |
| `key` | 用 SSH 私钥；再配 `connection_auth.key_file`（支持 `~`），有口令就填 `key_passphrase` |
| `none` | 不在连接里放凭据，由你在 Royal TSX 里另外指定 |

例如走公钥：

```json
"connection_auth": { "mode": "key", "key_file": "~/.ssh/id_rsa" }
```

### 退出后想保留页签翻历史

两处配合：

1. **每个连接上**（导入文件已默认打开，配置里可关）：

   | 属性 | 作用 |
   | --- | --- |
   | `KeepTerminalContentOnDisconnect` | 远程断开后保留终端内容 |
   | `ShowHistoryAfterDisconnect` | 断开后把历史显示出来，能往上翻 |

2. **Royal TSX 全局设置**（这个动态文件夹改不了，要手动开一次）：设置窗口里搜
   **「Keep remotely disconnected tabs open」**（`DontCloseTabOnRemoteDisconnect`），
   勾上。不勾的话，`exit` 或掉线时标签页还是会被关掉，前面那两条就看不到了。

### 断开后保留上下文并重连

掉线或者 `exit` 之后，标签页不关、之前的内容留在屏幕上，重连回来接着用。这个**不需要
目标机上装任何东西**，全部是本地终端的行为。

| 在哪 | 设置 | 作用 |
| --- | --- | --- |
| 每个连接 | `KeepTerminalContentOnDisconnect` | 断开时保留终端内容 |
| 每个连接 | `ShowHistoryAfterDisconnect` | 断开后把历史显示出来 |
| 每个连接 | `HistoryMaxLength` | **能往回翻多少行**，见下 |
| 应用设置 | 「Keep remotely disconnected tabs open」 | 断开的标签页不自动关 |

前两条已经默认写进生成的连接里了。第四条是 Royal TSX 的**应用级设置**，这个动态文件夹
改不了，要在设置窗口里搜 **Keep remotely disconnected tabs open** 勾上——不勾的话断开时
标签页还是会被关掉，前两条就白设了。

> **⚠️ 真正的瓶颈是 `HistoryMaxLength`**
> Royal TSX 的滚动缓冲**默认只保留 1000 行**。留不留下内容是一回事，能往回翻多远是另一
> 回事——断了以后你想翻的往往是更早的输出。要加大就在配置里设：
> ```json
> "terminal": { "history_max_length": 50000 }
> ```
> 或者 `"history_unlimited": true`（不限制，噪音大的会话会吃内存）。
> 默认值是 `0`，表示不动 Royal TSX 自己的设置。

**重连**先在那台机器对应的**标签页上点右键**，里面有 **Reconnect Tab**（只重连这一个）。
另外还有一个 **Reconnect all Disconnected**，只重连已经断开的，不碰还连着的。

> **⌘R 不要当「重连当前标签页」用。**
> ⌘R 绑的是菜单栏里的 **Reconnect**，作用范围比标签页大：它会先断开所有活动连接再重连，
> 所以按下去会弹一个「Connections are still active. If you continue, all active
> connections will be disconnected.」的确认框。只有一个连接时点「Yes, continue」也能用，
> 但你同时开着别的机器时就会把它们一起踢掉。

不想记右键菜单的话，去设置里把「双击连接标签页」的行为改成 **Reconnect**
（`MouseDoubleClickModeConnectionTabs`），以后双击那个断开的标签页就重连。

> **（上面这条只针对 `connection_mode: "ssh"`。）为什么不能直接按一下 `R`？**
> 终端插件里没有这个功能——它基于 iTerm2，而 iTerm2 那个 "Session ended. Restart it?"
> 的提示 Royal TSX 没有接出来（插件的设置项和 release notes 里都没有相关项）。
>
> 至于 macOS 的「App 快捷键」（系统设置 → 键盘 → 键盘快捷键），它**只能绑菜单栏里的项**，
> 而 `Reconnect Tab` 是右键菜单项，够不着。能绑的只有那个范围更大的 `Reconnect`——绑了
> 之后按一下会弹上面那个确认框，还会在正常打字时把 `R` 吃掉。不建议。

### 断开后按 R 直接重连（默认）

上面那套能让你**看见**历史，但重连仍然是 Royal TSX 的动作：⌘R 会先断开所有活动连接，右键
菜单的 Reconnect Tab 则会新开一个标签页——历史就没了。

要让「断开后按一下 `R` 就回来，而且屏幕上原来那些一个不少」，得让终端会话**不属于 SSH
连接**。所以默认就是用**本地**命令去连堡垒机——每个连接变成 Custom Terminal，实际执行的是
`~/.config/royaltsx-jumpserver/jms_terminal.sh <登录名> <koko主机> <端口>`：

- 终端会话属于这个本地脚本，而**它自己不会死**——所以断开不产生 broken pipe、标签页不会
  被关、你已经打出来的东西全都在
- SSH 断开后脚本在屏幕上打一行 `━━━ 连接已断开 ━━━`，提示 **R 重连 / Q 关闭**
- 按 `R` 重新连上去，历史还在同一块屏幕上；`Q` 才关掉标签页

想要回原生 SSH 连接（有隧道、主机密钥、文件传输等 Royal TSX 集成），改成：

```json
"options": { "connection_mode": "ssh" }
```

代价是断开后是 broken pipe，重连会新开标签页、丢掉屏幕内容。

> 这个模式下 Royal TSX 不再自己发起连接，所以连接对象上不带主机名、用户名、密码——
> `ssh` 是在你本机跑的，需要密码时它直接在终端里问你，用密钥时走你 `~/.ssh` 里的配置
> （设置 `JMS_SERVER_ALIVE_INTERVAL` 可以调探活间隔，默认 30 秒）。

### 树里的名字

连接名是 **`账号@地址`**，比如 `root@10.0.0.10`。树里已经按资产分组了，但**标签页标题只
显示连接名**——不加地址的话，同一个共享账号开几台机器，标签就全叫 `root`，分不清。

想只要用户名就把配置改成：

```json
"options": { "connection_name": "account" }
```

不论哪种写法，显示的都是**账号用户名**，不是 JumpServer 给账号分配的 `alias`——从资产上
自动发现的账号，那个 alias 往往就是一串 UUID，没法看。万一同一个资产上真有两个同名账号，
才会把 alias 附在后面区分。

### 资产行上的信息

资产是真正的 Folder 对象（不是用 `Path` 简写拼出来的），所以它们自己能带属性：

- **Description** 列显示 `平台 · 组织`，例如 `Linux · Default`
- **Notes** 里有一张表：名称、地址、平台、类型、组织、备注、可用账号、资产 ID

> rJSON 的 `Path` 写法没法给文件夹本身设属性，只有把文件夹作为一等对象嵌套才行。
> 这也是为什么脚本生成的是嵌套结构而不是扁平列表。

如果你更想用别的方式，配置里的 `password_source` 决定**兜底**来源（GUI 凭据始终
优先）：

| 值 | 说明 |
| --- | --- |
| `royaltsx`（默认） | 只用 GUI 里填的凭据 |
| `auto` | GUI → 钥匙串 → 配置文件，依次尝试 |
| `keychain` | macOS 钥匙串 |
| `config` | 直接写在 `config.json` 的 `auth.password`（文件权限 600） |
| `env` | 读环境变量 `JMS_PASSWORD` |
| `none` | 不要密码（配合 `private_token` / `access_key` 认证时用） |

钥匙串的写法，如果你要用：

```bash
security add-generic-password -s royaltsx-jumpserver -a '<JumpServer用户名>' -w '<密码>' -U
```

### 认证方式

`auth.mode` 三选一：

- `password`（默认）：用用户名密码登录 API，拿一个临时 Bearer token
- `private_token`：永久 token，请求头 `Authorization: Token <private_token>`。
  需要在 JumpServer 服务器上 `python manage.py shell` 里执行
  `u.create_private_token()`，一般运维才有权限
- `access_key`：在 JumpServer 网页端「个人设置 → 访问密钥」自助创建，请求用
  HMAC-SHA256 签名。这个不需要服务器权限，也不用把密码交出来，是最干净的方案

## 使用

1. 把 `dist/JumpServer.rdfe` 拖进 Royal TSX（或菜单 `File → Import`）。
2. 选中 `JumpServer` 文件夹 → 右边 **Credentials** 页 → 填用户名密码。
3. 右键文件夹 → **Reload**。资产树就出来了，展开机器点账号即可连接。

> 动态文件夹的内容是只读的，每次 Reload 重新生成。想打开文档时自动刷新，在文件夹
> 属性 → Advanced 里勾上 *Reload contents automatically*。

### 选择是否同步堡垒机目录

打开 `JumpServer` 动态文件夹的 **Properties → Custom Properties**，调整
**Sync JumpServer Folders**，保存后右键文件夹选 **Reload**。

| 选项 | Royal TSX 里的层级 |
| --- | --- |
| **No**（默认） | `JumpServer → 资产 → 账号` |
| **Yes** | `JumpServer → 堡垒机目录 → … → 资产 → 账号` |

开启后，文件夹来自当前账号的「我的资产」。同一台资产可以出现在多个授权目录里，
没有匹配到目录的资产会直接列在动态文件夹下。

已导入旧版的用户先重新运行 `./install.sh` 更新脚本。现有动态文件夹可以直接改
`~/.config/royaltsx-jumpserver/config.json` 的 `options.group_by` 并 Reload。
`node` 开启目录同步，`asset` 恢复平铺。想使用界面开关时，导入新版生成的
`dist/JumpServer.rdfe`。导入时用配置文件初始化开关，之后以该动态文件夹里选择的值为准。

### 可选的终端自检

想在终端里确认 API 和 SSH 端口通不通：

```bash
python3 ~/.config/royaltsx-jumpserver/jms_royaltsx.py --check
```

输出大致是：

```
配置文件   : /Users/you/.config/royaltsx-jumpserver/config.json
JumpServer : https://jumpserver.example.com
koko SSH   : jumpserver.example.com:2222
认证方式   : password
凭据来源   : royaltsx
             注意：Royal TSX 只在跑脚本时把凭据传进来，在终端里跑看不到。

[ok] 认证成功
[ok] 当前用户: alice (...)
[ok] 有权限的资产: 37 个
[ok] 样例资产 k8s-master01 的账号: ['root', 'dev']
[ok] koko SSH jumpserver.example.com:2222 可连接 -- SSH-2.0-JumpServer
```

注意：如果密码只填在 Royal TSX 的 Credentials 页，**在终端里跑 `--check` 是认证不
了的**——那些环境变量只在 Royal TSX 执行脚本时才存在。想在终端验证，把
`password_source` 临时改成 `auto` 并往钥匙串里放一份密码。以 Royal TSX 里 Reload
的结果为准。

## 配置项

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `base_url` | — | JumpServer 地址，如 `https://jumpserver.example.com` |
| `koko.host` | 取 `base_url` 的域名 | koko 的 SSH 地址，可以和 Web 不是同一台 |
| `koko.port` | `2222` | koko 的 SSH 端口。JumpServer 默认 `2222`，不少部署会改到别的端口，填错时 `--check` 会帮你扫 |
| `auth.mode` | `password` | `password` / `private_token` / `access_key` |
| `password_source` | `royaltsx` | 兜底来源：`royaltsx` / `auto` / `keychain` / `config` / `env` / `none`。GUI 凭据始终优先 |
| `connection_auth.mode` | `password` | 连接用什么认证：`password` / `key` / `none` |
| `connection_auth.key_file` | 空 | `mode` 为 `key` 时的私钥路径，支持 `~` |
| `connection_auth.key_passphrase` | 空 | 私钥口令 |
| `terminal.keep_content_on_disconnect` | `true` | 连接断开后保留终端内容（对应 `KeepTerminalContentOnDisconnect`） |
| `terminal.show_history_after_disconnect` | `true` | 断开后显示历史，便于往上翻（对应 `ShowHistoryAfterDisconnect`） |
| `terminal.history_max_length` | `0` | 滚动缓冲行数，`0` 表示沿用 Royal TSX 的默认（`1000`） |
| `terminal.history_unlimited` | `false` | 不限滚动缓冲行数 |
| `org_id` | 空 | 多组织部署时填组织 UUID，会作为 `X-JMS-ORG` 头发送 |
| `verify_tls` | `true` | 自签证书的部署可以改成 `false` |
| `options.group_by` | `asset` | `asset` 平铺资产，`node` 同步 JumpServer 目录。有界面开关时以界面选择为准 |
| `options.include_accounts` | `true` | 关掉则每个资产只生成一个用你自己账号的连接 |
| `options.skip_manual_accounts` | `true` | 跳过「手动输入」这类伪账号（`@INPUT`），它没法用直连格式表达 |
| `options.separator` | `auto` | `auto` 会优先用 `@`，账号名里含 `@` 时自动改用 `#` |
| `options.use_uuid_as_target` | `false` | 资产的 `address` 不是 IP 时建议打开，改用资产 UUID |
| `options.connection_mode` | `local` | `local` 由本地包装脚本发起，断开后按 R 重连；`ssh` 生成普通 SSH 连接 |
| `options.embed_password_in_connections` | `true` | 关掉则连接里不带密码，改由 Royal TSX 凭据在连接时提供 |
| `options.workers` | `8` | 拉取每个资产账号列表的并发数 |
| `options.path_prefix` | 空 | 给所有连接加一层目录前缀 |

## 排错

**Reload 报「unsupported script interpreter」**
导入文件里脚本解释器写的是 `bash`。Royal TSX 认的解释器 ID 就是这几个小写名字：
`bash` / `perl` / `php` / `powershell` / `python` / `ruby` / `json` / `javascript`
（对应应用设置里的 `DynFolder<名字>Path` 一组选项）。如果哪天它不认了，打开文件夹
属性 → Script 页，在下拉里换一个即可——脚本本身就是一行 POSIX shell。

注意别和**应用设置**里的 `DynamicFolderShellName` 搞混，那个是「用哪个 shell 去
跑脚本」（system default / bash / zsh），是全局设置，不是解释器 ID。

**Reload 报错但看不到原因**
动态文件夹属性 → Advanced 里打开 *Debug Logging*，然后看
`~/Library/Application Support/Royal TSX/Logs/`。也可以在终端里直接跑
`python3 ~/.config/royaltsx-jumpserver/jms_royaltsx.py`，错误信息会打到 stderr。

**Reload 说「没有取到 JumpServer 密码」，但我在 Credentials 页填了**

在新版动态文件夹的 **Advanced → Dynamic Folder Script** 里确认 Token Handling
为 **Environment Variables**，Tokens 里包含 `$EffectiveUsername$` 和
`$EffectivePassword$`。如果还在使用旧版动态文件夹，确认 Script 正文里的两个凭据
token 都在。排查日志只显示变量名和读取状态。

**连上以后停在 `Opt>` 菜单**
说明 koko 没识别出直连格式，退回了交互菜单。检查 `--check` 里样例资产的用户名
拼出来是不是 `用户名@账号@IP` 三段。常见原因：账号用户名本身含 `@`（这时应该用
`#` 分隔，`separator` 设 `auto` 会自动处理），或者资产那段填的不是 IP。

**`Must be unique asset for ...`**
资产段匹配到了多个资产。打开 `options.use_uuid_as_target`，改用资产 UUID。

**SSH 端口连不上**
`--check` 会自动探测并给出建议——它扫一批常见端口，把应答了 SSH banner 的列出来。
koko 默认在 **2222**，但很多部署会改掉。`--check` 会扫一批常见端口，把应答了 SSH
banner 的列出来。

**想确认 API 返回了什么**
```bash
python3 ~/.config/royaltsx-jumpserver/jms_royaltsx.py --raw /api/v1/perms/users/self/assets/
```

## 用到的 JumpServer 接口

| 接口 | 用途 |
| --- | --- |
| `POST /api/v1/authentication/auth/` | 用户名密码换临时 token |
| `GET /api/v1/users/profile/` | 当前用户 |
| `GET /api/v1/perms/users/self/assets/` | 我有权限的资产（分页） |
| `GET /api/v1/perms/users/self/assets/<uuid>/` | 资产详情，含 `permed_accounts` 账号列表 |
| `GET /api/v1/perms/users/self/nodes/all-with-assets/tree/` | 「我的资产」的目录和资产归属（开启目录同步时使用） |

账号列表藏在资产**详情**里（`AssetPermedDetailSerializer.permed_accounts`），所以
每个资产要额外一次请求——`options.workers` 控制并发。

## 开发

```bash
python3 tests/test_royaljson.py     # 用真实响应结构做断言，不需要连堡垒机
```

`src/jms_royaltsx.py` 是纯标准库，没有第三方依赖，可以直接在终端里跑和调试。

## 已知限制

- 动态文件夹的内容是只读的，不能在 Royal TSX 里改完保存回 JumpServer。
- 「手动输入」（`@INPUT`）账号没法用直连格式表达，默认跳过。
- 用 RDP / 数据库 / K8s 之类的资产不在本项目的范围，只处理 SSH。不过
  `--raw` 拿到的数据里 `permed_protocols` 是有的，扩展起来不难。
- 如果 JumpServer 对 SSH 登录强制 MFA，连接时 koko 会弹键盘交互提示，需要在
  Royal TSX 的终端里手动输一次验证码。
