# SOC-COIN-v1 证明方工具（临时占位）

> **这是临时占位仓库，不是正式发布。** 验证方参数（`verifier-profile.json`）尚未公布，正式发布仓库的链接也还没定。在验证方官网公布正式链接之前，不要用这里的文件发起真实申领。

## 文件

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| `prover-guide.html` | 22945 | `772fbeaa7e64dfa6dd35b42ea46f802bfa699efc6debb5d9901da18817c9ca12` |
| `offline-claim.html` | 522322 | `16aec16b9e536fb332081368d4f7cfd6a2c2bca7c3d083022e52f7b726551cc0` |
| `online-anchor.html` | 444249 | `4858509f6c8d6da5feb8327201a6302b7d57dd1f19fcb9c9b0c582248188a467` |
| `verifier-profile.json` | — | 待公布 |

## 来源

三个 html 原样取自 `coin-ownership-proof` 仓库提交 `2141490`（2026-12-17）的 `proposal-1-commit-reveal/web/` 目录，未做任何修改。

`offline-claim.html` 和 `online-anchor.html` 是通用版，没有内置验证方参数。正式发布时会换成内置验证方参数的版本，并补上 `verifier-profile.json`。

## 核对

下载后自己计算 SHA-256，与上表和验证方官网公布的值逐一对照，例如：

```
shasum -a 256 prover-guide.html offline-claim.html online-anchor.html
```
