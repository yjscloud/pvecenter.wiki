# PVE Token 与权限

面板通过 **API Token** 与 Proxmox 通信。这一步是新手最容易卡住的地方 ——
不是面板坏了，而是 **Proxmox 默认新建的 Token 没有任何权限**。

## 1. 建一个专用用户与 Token

```bash
# 不要直接用 root@pam
pveum user add panel@pve --comment "ProxCenter panel"

# --privsep 0 表示该 token 继承用户的全部权限
pveum user token add panel@pve panel --privsep 0
```

命令会打印两串，填进面板的「设置 → Proxmox 连接配置」：

| 面板字段 | 填什么 |
|---|---|
| 主机地址 | PVE 的 IP 或域名（**不带协议**） |
| 端口 | `8006` |
| Token ID | `full-tokenid`，形如 `panel@pve!panel` |
| Token Secret | `value`，形如 `1a2b3c4d-5e6f-7890-abcd-ef1234567890` |

## 2. 授权

```bash
pveum acl modify / --user panel@pve --roles PVEVMAdmin,PVEDatastoreUser,PVESDNUser,PVEAuditor,PVEVMUser
```

按最小权限拆开更安全，按需挑：

| 能力 | 角色 |
|---|---|
| 只读浏览、看监控 | `PVEAuditor` |
| 开关机、用控制台 | `PVEVMUser` |
| 创建 / 删除 / 改配置 / 快照 | `PVEVMAdmin` |
| 备份、ISO 与模板存储 | `PVEDatastoreUser`（要写用 `PVEDatastoreAdmin`） |
| 网桥 / VLAN 管理 | `PVESDNUser` |

## 3. 特权分离（privsep）这个坑

在 PVE 的 Web 界面创建 Token 时**默认勾选「特权分离」**。开了 privsep 的 Token
一开始没有任何权限，后果很隐蔽：

- 需要特权的读取返回 `403`；
- `/storage` 这类接口干脆返回 `200` + 空数组 —— **不报错**；
- 于是面板只能如实渲染成空列表，看起来就像面板坏了。

判断与修复：

```bash
pveum token list                       # privsep = 1 说明开了特权分离
pvev auth test                         # 或直接看面板「设置 → 环境自检」
pveum acl modify / --tokens 'panel@pve!panel' --roles PVEVMAdmin   # 给 Token 直接授权
```

面板的「设置 → 环境自检」会直接问 Proxmox 要该凭据的有效权限
（`/access/permissions`），把缺什么、该执行哪条命令列出来。

## 4. 控制台要另填一个 PVE 账号

**Proxmox 不允许用 API Token 打开 VNC 控制台** —— 这类接口只接受「用用户密码换取的
ticket」。所以要在浏览器里用控制台，得在面板设置里另外填一个 PVE 账号：

```bash
PVE_CONSOLE_USER=root@pam
PVE_CONSOLE_PASSWORD=<该账号的密码>
```

不填则控制台功能不可用，**其余功能不受影响**（这是 PVE 的限制，不是面板的）。

## 5. 多台 PVE

面板支持保存**多条连接**并在顶栏切换，切换对所有页面即时生效。
给每台主机各建一个 Token 即可；列表页每台机器会带上它所在连接的名字。

## 6. 权限隔离（普通用户）

- 面板里的角色与权限是面板自己的一套（与 PVE 角色无关）；
- 虚拟机 / 容器有「归属」概念：普通用户默认只能看到被指派给自己的机器，
  管理员可以在列表行操作里「指派给用户」；
- 批量操作会**逐台**校验权限与归属 —— 「批量」不是绕过隔离的后门。

## 报错对照

| 现象 | 原因 |
|---|---|
| 保存连接时报 `401` | Token ID / Secret 抄错 |
| 报 `595` | 证书校验失败（自签证书把「验证 SSL 证书」关掉，或填自签 CA） |
| 连接超时 | 防火墙没放通 8006 |
| 能连上但列表全空 | **特权分离**：见第 3 节 |
| 控制台打不开 | 没填 `PVE_CONSOLE_USER` / `PVE_CONSOLE_PASSWORD`，或 Nginx 少了 `Upgrade` / `Connection` 头 |
