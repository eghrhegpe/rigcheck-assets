# rigcheck-assets

AI 生成 3D 角色资产的**不变量层**。仓根即资产根，clone 下来就能直接被本地/云端 AI 读到，不需要 Release、网盘或 CDN 中转。

## 收什么

只收「原生生成物 + 参考图」，也就是重跑绑定也拿不到、丢了就得重新付费生成的东西：

| 槽位 | 内容 |
| --- | --- |
| `参考图/` | `原始立绘/` + `views/`（三视图、正侧背） |
| `生成源（tripo3d-*）/` `生成源（混元3d-*）/` | obj/fbx/glb、贴图 png/jpg、`智能网格/v1..vN`、`智能UV/` |
| `asset.json` `说明.md` | 资产级指针 |

## 不收什么

`绑定成品/`、`.work/`、`*.blend1`、重渲的截图。这些是**产物**，会随绑定迭代不断变大变多，属于本地工作树，不属于不变量。判据不是扩展名，是目录：`生成源*/` 进，`绑定成品/` 不进。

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
- 不变量一次性入库后基本不再增长；绑定件膨胀留在本地。
- 路径用中文（面向中文用户防呆），对外标识（release 名、tag、脚本 id）用 ASCII。
