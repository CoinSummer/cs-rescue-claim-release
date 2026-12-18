# SOC-COIN-v1 证明方工具（临时占位）

> **这是临时占位仓库，不是正式发布。** 验证方参数（`verifier-profile.json`）尚未公布，正式发布仓库的链接也还没定。在验证方官网公布正式链接之前，不要用这里的文件发起真实申领。

## 文件

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| `prover-guide.html` | 22526 | `e6365a0746519be157a090bcbfb00fc1417d169a106022637f8f80978f1080db` |
| `offline-claim.html` | 521871 | `99b1b049437c93ef8e8906d8fdefd93fdcec9bac212b6103dd761b98a63609c7` |
| `online-anchor.html` | 448501 | `5a51aab250c01f0198af05c50be2ae8b7c38e2e863c92b23bb81b55db9fb06fa` |
| `verifier-profile.json` | — | 待公布 |

## 来源

三个 html 原样取自 `coin-ownership-proof` 仓库提交 `7453191`（2026-12-18）的 `proposal-1-commit-reveal/web/` 目录，未做任何修改。

`offline-claim.html` 和 `online-anchor.html` 是通用版，没有内置验证方参数。正式发布时会换成内置验证方参数的版本，并补上 `verifier-profile.json`。

## 核对

下载后自己计算 SHA-256，与上表和验证方官网公布的值逐一对照，例如：

```
shasum -a 256 prover-guide.html offline-claim.html online-anchor.html
```
