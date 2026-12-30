# Lessons（PoseWear 工作台教训库）

活跃区 ≤30 行；超出归档至 lessons-archive.md。
追加格式：`| 日期 | 级别 | 类别 | 事件描述 | 教训 |`

| 日期 | 级别 | 类别 | 事件描述 | 教训 |
|---|---|---|---|---|
| 2026-12-30 | L1 | 基建 | e2e 首跑：push remote 与 fetch remote 不一致（token 只嵌了 fetch），push 403 误判为权限缺失 | 排查 403 先查 `git remote -v` 的 fetch/push 两条，再查凭据 |
| 2026-12-30 | L2 | CI | pw-ci.sh 首版两处 bug：`PORT` 未 export 被 `set -u` 拦截；STYLES 正则多引号导致全量误报 | 脚本上线前必须本地全跑一遍，`set -u` 下所有变量先赋值 |
