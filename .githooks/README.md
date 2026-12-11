# 资源区 hook（ADR-009 §二十.222）

`pre-commit` 跑 `_rigcheck/assets_purity_gate.py --staged`：暂存区里出现 `.blend` 或带 `skins[].joints`
的 `.glb` 就拒绝提交。判据是字节内容，不是目录名——历史上 v17/v19/v20 就是靠目录名叫 `绑定基线/`
（不在 `.gitignore` 的 `**/绑定成品/` 黑名单里）混进资源区的。

**每台克隆启用一次**（`core.hooksPath` 不进 git，所以必须写明）：

```sh
git config core.hooksPath .githooks
git config --get core.hooksPath   # 应回 .githooks
```

`_rigcheck` 工具仓不在旁边时降级为只拦 `.blend`，并打印降级提示；不会静默放行。
临时绕过（明确知道自己在干什么）：`git commit --no-verify`——这条会写进 ADR 会被人问，别习惯性用。

手动全量体检：`python3 ../_rigcheck/assets_purity_gate.py`（不带 `--staged`）。

## 六仓体检（一条命令，别只盯本仓）

```sh
python3 ../_rigcheck/run.py hooks          # 只体检
python3 ../_rigcheck/run.py hooks --fix    # 补 hooksPath / 执行位，修完重读
```

状态口径：`VERSIONED_OK` / `VERSIONED_NOT_CONFIGURED` / `VERSIONED_NOT_EXECUTABLE`（后两者 FAIL）/
`LOCAL_ONLY` / `NONE`（WARN，不影响退码）。详见 ADR-009 §二十.224。
