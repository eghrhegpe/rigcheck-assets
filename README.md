# rigcheck-assets

AI 生成 3D 角色资产的**资源区**：生成侧不变量 + G0–G4 生成侧日记（旧记 S0–S3.5）。仓根即资产根，clone 下来就能直接被本地/云端 AI 读到。

> 2026-12-04 日记拆书后本仓**不再持有状态台账**：权威 `asset.json` 与绑定成品在成品区 [`rigcheck-dist`](https://github.com/eghrhegpe/rigcheck-dist)（`docs/740`）。

## 收什么

只收「原生生成物 + 参考图」——重跑绑定也拿不到、丢了就得重新付费生成的东西：

| �位 | 内容 |
| --- | --- |
| `参考图/` | `原始立绘/` + `views/`（三视图、正侧背） |
| `生成源（tripo3d-*）/` `生成源（混元3d-*）/` | obj/fbx/glb、贴图 png/jpg、`智能网格/v1..vN`、`智能UV/` |
| `说明.md` | G0–G4 生成侧日记（旧别名 S0–S3.5）：底模、入库、G1 出口体检、选版、UV/贴图权威源登记 |

## 不收什么

**绑定成品、`asset.json` 状态、S4–S6 交付日记**（都归成品区 `rigcheck-dist`），以及 `.work/`、`*.blend1`、重渲截图。判据不是扩展名，是目录：`生成源*/` 进，绑定产物不进。

## 两本日记怎么接手

每本 `说明.md` 头部带一行指针：本仓日记末尾指向成品区（绑定/交付见 `rigcheck-dist/<资产>/说明.md`），成品区日记指回来（生成侧见本仓）。接手者从任一侧一跳到达另一侧，不会读错阶段。

未登记台账的资产（蕾娜/所长/百可花/静羽等还在生成侧推进的）仍以本仓 `asset.json`+`说明.md` 为准——登记进台账那一刻起，权威指针自动切到成品区。

## 用法

```bash
git clone https://github.com/eghrhegpe/rigcheck-assets
cd rigcheck-assets
# 工具仓按「本仓根 = 资产根」工作，_rigcheck 是嵌套的独立 clone
git clone https://github.com/eghrhegpe/rigcheck-tools _rigcheck
python _rigcheck/run.py status
```

## 口径

- 体积：12 个资产 / 563 文件 / 1478.9 MB（2026-12-03 实测），最大单文件 49.5 MB，无 >50 MB 文件。
- 不变量一次性入库后基本不再增长；绑定件膨胀留在成品区与本地。
- 路径用中文（面向中文用户防呆），对外标识（release 名、tag、脚本 id）用 ASCII。
