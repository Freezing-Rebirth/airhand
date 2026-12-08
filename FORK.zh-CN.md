# Airhand + 准入密钥（API key）本地分支

这个仓库是 [sqlpxc/airhand](https://github.com/sqlpxc/airhand) 在 `v0.4.2`（f4720f7）上的本地分支，加了一样东西：
**中转服务器的准入密钥**。服务器配置了密钥之后，客户端必须在握手时带上同一把，否则在 Hello 之后直接被关掉——
原来任何人都能拿你的中转当中继（白嫖带宽、占 IP 信誉），现在只有握着密钥的客户端能用。

目标就是 issue [#135](https://github.com/sqlpxc/airhand/issues/135) 里最小的一层：准入，不做并发配额和带宽上限。

## 私人版：客户端不带任何服务器
## 私人版：客户端不带任何服务器

安装包里**不编译服务器地址和证书指纹**（`AIRHAND_SERVER` / `AIRHAND_SERVER_FP` 留空就是空字符串）：

- 客户端第一次打开时，服务器是空的，连接状态显示「还没有设置中转服务器」，设置 → 服务器里填地址、指纹（可选）、准入密钥（可选）三项，连接随即重连
- `config.toml` 的 `server` / `server_fp` / `access_key` 照旧，可以手改
- Android / iOS 一样：地址空着就不启动，界面上提示去设置里填
- 构建时想给某一批人预置默认值也行，设 `AIRHAND_SERVER` / `AIRHAND_SERVER_FP` 即可
- **更新源**默认就是 `Freezing-Rebirth/airhand`（`AIRHAND_UPDATE_REPO` 不设置时用它，桌面 / Android / iOS 三端一致），装的客户端以后从你自己的 Releases 升级，不会连到上游

服务端这边反过来要「自己说清楚」：启动日志会打一行客户端要填的三项——

```
INFO airhand_server: client settings — server: 203.0.113.10:4433 · fingerprint: AF:E1:…:4B:1C · access key: 4f0c…a51b
```

地址来自可选的 `AIRHAND_ADVERTISE=host:port`（服务器不知道自己对外是哪个地址），指纹和准入密钥是它自己生成/配置的那两个。三项复制到客户端就能用。

## 服务器端

| 变量 | 值 | 行为 |
|---|---|---|
| `AIRHAND_ACCESS_KEY` | 不设置 / 空 / `off` | 不校验，和上游一模一样，谁都能连 |
| | `generate`（或 `auto`） | 生成一把 32 字节的随机密钥，存到证书旁边的 `data/access-key.txt`（删了 `data/` 就换新的），启动日志里打印出来 |
| | 具体值 | 用它；不能含空白 |

```bash
docker run -d --name airhand-server --restart unless-stopped \
  -p 4433:4433/udp -v "$PWD/data:/data" \
  -e AIRHAND_ACCESS_KEY=generate \
  ghcr.io/你的仓库/airhand-server:0.4.2
```

日志里会出现：

```
INFO airhand_server: access key (generated, saved in /data/access-key.txt): 4f0c…
```

或者直接 `cat data/access-key.txt`（root 所有，要 sudo）。

## 客户端

设置 → 服务器 → 修改，新增**准入密钥**一栏（可选）：服务器要求就填同一把，服务器没配置就留空。
存在 `config.toml` 的 `access_key`；网页控制台用环境变量 `AIRHAND_ACCESS_KEY`。

密钥不对时，连接状态显示「服务器拒绝这台电脑：没有填准入密钥，或者填得不对」。

## 协议

没有新消息类型，改的是两处已有的握手报文，各加一个 `Option` 字段（`minicbor` 的兼容规则就是这么写的：旧版本跳过不认识的字段）：

- `ClientHello.access_key: Option<String>`（`#[n(4)]`）
- `ServerHello.access_key_ok: Option<bool>`（`#[n(2)]`，`Some(false)` 之后服务器立即关闭连接）

所以：

| 组合 | 结果 |
|---|---|
| 新服务器（不配密钥）+ 旧客户端 | 照旧 |
| 新服务器（配了密钥）+ 旧客户端 | 被拒（旧客户端不认识 `access_key_ok`，只知道连接断了） |
| 旧服务器 + 新客户端（没填密钥） | 照旧 |
| 旧服务器 + 新客户端（填了密钥） | 旧服务器跳过这个字段，**不校验**——所以别指望不升级服务器就生效 |

重放攻击不受影响：密钥在 QUIC/TLS 里传输，猜错的来源和猜控制码共用 20 次 / 10 分钟的额度。

## 没做的

- Android / iOS 客户端没有这一栏（Kotlin / Swift 侧要各自加，服务端协议已经就位）
- 网页控制台的 docker-compose 没加 `AIRHAND_ACCESS_KEY` 示例（传环境变量即可）
- 打包/发布：镜像和安装包都还是上游的，用这个分支得自己构建
