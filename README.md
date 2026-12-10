# anti-bot-field-notes

反爬实战笔记与可复用零件。中文为主。

> 我们攻克了什么都放在里面分享。

这是一个**常驻的成果库**，不是一次性整理。以后每攻下一件事，当天就写进来。

## 收录标准

写进来之前先过这四条：

1. **只收有证据的**：实测结果、可复现命令、抓包或日志、数据文件。结论后面要能点开证据。
2. **没跑通的照实写**：写成「未验证 / 卡在哪一步 / 缺什么」，不包装成结论。
3. **每条记日期和当时的环境版本**：站点 build、SDK 版本、脚本版本都会漂移，今天能跑不代表下个月能跑。
4. **别人的东西标明来源和许可证**：引用公开项目、公开文档、第三方转交的材料，都写清出处和许可。

反面教材是那种「一堆结论、没有证据」的整理包——读者得逐条去核，等于没省事。这个仓不这么做。

## 这是什么

2026-12-09 到 12-10 两天攻坚留下的东西：情报整理、协议与真浏览器样本、harness、单点工具。覆盖 Kasada、DataDome、PerimeterX（HUMAN）、Akamai、Cloudflare 这几家。

这些文件原来混在 [xawarrior/swarm-playbook](https://github.com/xawarrior/swarm-playbook) 里。那个仓只讲怎么用 swarm，所以跟主题无关的部分搬到这里单独成仓；原仓历史没有重写。

## 不是什么

- 不是某个第三方整理包的搬运。第三方转交的材料原文没有入库，只在本地留档；这里是我们自己的笔记、消化和往来记录。
- 不是开箱可用的 solver。大半是半成品、单点验证和失败记录，每个都写清「到哪一步为止」。
- 不保证任何结论今天仍然成立。目标站随时改版。

## 目录

| 目录 | 文件数 | 内容 |
|------|-------|------|
| `intel/` | 24 | 情报整理：公开文档归档、公开 repo 摸底、目标站条款与 robots 判读、代理与出口 watchlist、论坛与 onion 侦察 |
| `notes/` | 3 | 攻坚笔记：Kasada 429 二段挑战流程、资产清单、真浏览器抓取规格 |
| `samples/` | 44 | 真浏览器与协议样本：Kasada / DataDome / PX 的请求记录、脚本、截图、时间线，按日期分目录 |
| `tools/` | 82 | 可复用零件：harness、解码器与生成器、指纹工具用法、出口池与 IP 信誉自查、通用小脚本 |
| `wre/` | 1 | Kasada 目标清单：端点、输入、留存要求 |
| `method/` | 1 | 站点条款与 robots 判读表（`08-robots-tos-gate.md`，原 swarm-playbook 的 `method/08`，讲开工前先过条款这道门） |

几个入口：

- `tools/px-v9-plan.md` — PX v9 的整体计划
- `tools/kasada-selection-playbook.md` — Kasada 路线选型
- `intel/repo-recon-2026-12-10.md` — 公开 repo 摸底
- `tools/px-v9-harness/` — 带样本的回归 harness
- `notes/kasada-429-flow.md` — 429 二段挑战的完整消息流

## 来源与许可

**自己写的（绝大多数）**：本仓的 `.md` / `.py` / `.js` / `.mjs` 笔记与脚本，除非文件头另注，都是我们在实战中产出，按本仓 [LICENSE](LICENSE)（MIT）发布。

**参考或依赖的公开项目**（除非注明，都没有 vendored 代码）：

| 上游 | 许可证 | 在这里怎么用 |
|------|--------|--------------|
| [sardanioss/unobpx](https://github.com/sardanioss/unobpx) | MIT | `tools/px-v9-decoder` 是它的 Python 移植，文件头保留了原 MIT 声明 |
| [reverseSHA256/kasada-full-reverse](https://github.com/reverseSHA256/kasada-full-reverse) | BSD-3-Clause | 只作为外部 solver 调用（`tools/kasada-go-chain.py` 走它的 solve-api），未复制代码；其版权声明随项目保留 |
| [proofofbots/web-re-toolkit](https://github.com/proofofbots/web-re-toolkit) | MIT | 目标清单与方案里引用，未复制代码 |
| [j4k0xb/webcrack](https://github.com/j4k0xb/webcrack) | MIT | `tools/webcrack` 只记录用法与验证结果 |
| [abrahamjuliot/creepjs](https://github.com/abrahamjuliot/creepjs) | MIT | 同上 |
| [daijro/camoufox](https://github.com/daijro/camoufox) | MPL-2.0 | 同上 |
| [rebrowser/rebrowser-playwright](https://github.com/rebrowser/rebrowser-playwright) | Apache-2.0 | 同上 |
| disasm.dev 公开文档 | 商业 solver 的公开文档 | `intel/kasada-disasm-doc.md` 是公开文档归档，只整理协议形状，不含其算法 |

如果哪个文件其实是上游代码而这里漏标了，开 issue 指出，我们改。

## 凭据

本仓不含任何令牌、密钥或账号密码。搬出时做过扫描，含凭据的文件一律没有搬进来。

背景事实：这批内容的原仓（swarm-playbook）历史里曾有 5 个含凭据的文件。它们已从该仓 HEAD 移除，但历史按约定保留、没有重写。谁在历史里翻到那批文件，按「凭据已泄露」处置：直接轮换，不要指望从历史里删掉。

## 免责

研究用途。笔记里的判读（允许 / 禁止、能不能做）是当时的读数，目标站随时会变，引用条款请回原文。不要拿这里的任何内容去绕过付费墙或做侵权抓取。
