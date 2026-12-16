# SOC-COIN-v1 证明方工具（临时占位）

> **这是临时占位仓库，不是正式发布。** 验证方参数（`verifier-profile.json`）尚未公布，正式发布仓库的链接也还没定。在验证方官网公布正式链接之前，不要用这里的文件发起真实申领。

## 文件

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| `prover-guide.html` | 24532 | `4a9c331a60a1faa1a4520614447266515aea1b16812072aca5651b48a6822f19` |
| `offline-claim.html` | 462905 | `8b6c5f7007b0d60d0dd8a42838e1350460fe08dc16d86613cab01bd3e41004e8` |
| `online-anchor.html` | 460870 | `d5bca20d419ca42e41f4f2168638fa1af4132c5b2a39d588ac0b021666ce62c5` |
| `verifier-profile.json` | — | 待公布 |

## 来源

三个 html 原样取自 `coin-ownership-proof` 仓库提交 `8a9242e`（2026-12-16）的 `proposal-1-commit-reveal/web/` 目录，未做任何修改。

`offline-claim.html` 和 `online-anchor.html` 是通用版，没有内置验证方参数。正式发布时会换成内置验证方参数的版本，并补上 `verifier-profile.json`。

## 核对

下载后自己计算 SHA-256，与上表和验证方官网公布的值逐一对照，例如：

```
shasum -a 256 prover-guide.html offline-claim.html online-anchor.html
```
