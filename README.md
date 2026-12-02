# PushiWorks-releases

本仓库是 [PushiWorks](https://github.com/lianghanbiao/PushiWorks) 的**发布仓库**，只存放构建产物：

- `PushiWorks-<版本>-win-x64-setup.exe` — Windows 安装包
- `update.json` — 更新清单（版本、下载地址、SHA-256）
- `update.json.sig` — 清单的 ECDSA P-256 签名

源码不在这里。客户端检查更新时读本仓库的 releases 接口；清单与安装包均由客户端用内置公钥验签 + 校验 SHA-256，
所以即使本仓库被篡改，也不会装上被替换的包。

请勿在此仓库提交源码或 PR。
