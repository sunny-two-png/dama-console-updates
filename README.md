# dama-console-updates

号码反查 · 打码控制台 在线更新包。

## 这里放什么

- Release 资产：`dama_console_v*.exe`、完整包、一键替换包、`latest.json`
- `security/policy.json`：最低版本、检查间隔、离线宽限（Ed25519 签名）
- `security/revoked.json`：已撤销授权的哈希清单（Ed25519 签名）

## 这里不放什么

- 源代码、构建脚本
- 私钥、`license.key`、客户机器码
- 代理池、账号、运行数据

公开仓库的二进制可以被任何人下载和逆向；它只用于分发与撤销，不是源码仓库。
