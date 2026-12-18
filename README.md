# SOC-COIN-v1 证明方工具（临时发布仓库）

本仓库供核对完整发布流程。两份工具已绑定仓库内的 `verifier-profile.json`，网络为以太坊主网。预览时不要输入真实密钥、连接钱包或发送交易。实际开放时间以验证方公告为准。

## 文件

| 文件 | 大小（字节） | SHA-256 |
|---|---:|---|
| `offline-claim.html` | 521899 | `d1e97b447c2f4b8707774884938973249eb1a1898b0b2da4a090652dfdf7220f` |
| `online-anchor.html` | 449420 | `4c574777fb17f7d21562f946c626810b1eeb043728da20ae4b1f5f0834693565` |
| `verifier-profile.json` | 761 | `cd789d411a7ba18facd801e19ccc34e22cb1b1944d8335f6006f252a838d2e98` |

## 来源与核对

两份 HTML 使用 `coin-ownership-proof` 提交 `74531913e6f755ec70e540c203835e4c07866109` 的 `proposal-1-commit-reveal/web-src/build.mjs` 和本仓库的验证方参数构建。操作说明见官网。下载同一提交中的三个文件，在本地核对大小和 SHA-256，并与官网公布的值逐项比对。

```
wc -c offline-claim.html online-anchor.html verifier-profile.json
shasum -a 256 offline-claim.html online-anchor.html verifier-profile.json
```
