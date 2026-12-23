# umaai-rs-fanfix
粉丝数达标判定修复实验仓（独立于 umaai-rs-fanskip，避免与另一 AI 冲突）— 上游 xulai1001/umaai-rs

## CI 红说明（2026-12-23 核定：故意保留的基线红，不是待修故障）

- `umasim-test` 只在 `workbench/**` 实验分支上跑，不在 main 上；main 只有已退役的 `bootstrap-mirror`（惰性占位）。
- 其中 `libtests` job（`cargo test -p umasim --lib`）红是**上游既有基线红**，步骤名已写明“不背不藏（红线4）”：实验仓不替上游修、也不删测试/加 continue-on-error 把它藏成假绿。
- 同 run 的 `repro` / `repro-patched` / `bench` / `libtest-tri` 均为绿，实验结论（bench v10/v11 等）已在各 workbench 分支留档；2026-09-13 后无新提交，实验线已收尾。
- 若将来重启实验：先在上游确认 lib tests 基线是否已修复，再决定是否更新基线；不要直接删 `libtests` job。
