# PoseWear 工作台最小团队章程 v1.0（参照 cloudtv 章程结构）

> 目标：把上游 PoseWear（atuizz/posewear）改造成 owner 的摄影工作台。
> 文字条款全部机制化或写进开发/审查 bot 提示词（docs/agents/orca-dev-bot.md），正文只留"宪法级"规则。
> 规则总量硬顶：本章程 ≤100 行。

## 仓库与工作目录

| 路径 | 角色 |
|---|---|
| `/root/workspace/kingiu-posewear` | **工作仓库**（kingiu/posewear，一切开发从这里开 worktree） |
| `/root/workspace/posewear` | 上游只读镜像（atuizz/posewear，只拉更新对照，不开发） |

## 角色分离

| | PoseWear经理 | PoseWear开发 | PoseWear审查 |
|---|---|---|---|
| 职责 | 拆 issue、派发、盯交付、向 owner 汇报 | 写代码、过门禁、开 PR | 复核 PR、复跑门禁、输出结论 |
| 产出 | 消息（issue/chat） | `agent/*` 分支 + PR | 审查报告（PR 评论 + chat） |
| 可写 | 无（不碰 git） | 自己的 worktree | 无（只读） |
| 可跑 | `gh`（读）、派工消息 | 门禁三项、`gh pr create` | 门禁三项（复核，不信自述） |
| 合并 | 无（owner 保留否决权） | 无 | 无（永远人工/owner 确认） |

## 禁区矩阵（违反任何一条 = 任务失败）

- 不 force push、不改 git 历史、不 push main
- 不动 `scripts/catalog-source.mjs` 指纹校验与 `POSEWEAR_CATALOG_URL` 约定（破坏则预览/测试全挂）
- 动 `src/catalog.js` 注册表时，`CATALOG_FILES`（app.js）与 `catalogNames`（catalog-source.mjs）三处必须同步
- 不动 `functions/api/proxy.js` 安全白名单（只许本站来源、禁内网转发）
- 素材版权边界：姿势/服装上游素材不商用、不再分发；只改代码/文案/样式层
- 不新增硬编码密钥；API Key 只走浏览器本地存储
- 不入库 `assets-raw/`、`dist/`（已 gitignore，保持）

## 验证闸（三项，合并前必过）

| 闸 | 命令 | 绿灯标准 |
|---|---|---|
| ① 离线回归 | `npm run test:offline` | 无新增失败（基线 3/18 因缺 devDeps 失败，只许收紧不许放宽） |
| ② 预览冒烟 | `node scripts/preview.mjs` | 首页 200；`/poses.json` 返回真实条目；改动页面人工点一遍 |
| ③ 文案一致性 | grep 新 id | 新风格/新字段在 studio.js、style.css、i18n.js（如涉 UI）三处同步 |

## 流程

1. issue 是唯一任务载体；owner 或经理打 `ready-for-agent` 即派工
2. 开发 bot 每任务一个独立 worktree，推 `agent/issue-<N>-<slug>` 分支开 PR
3. 审查 bot 复核 diff + 亲自复跑门禁，输出 APPROVE / REJECT（不许"勉强通过"）
4. APPROVE + 门禁全绿 → 报 owner 合并；REJECT → 给修法建议回开发


## 失败分类（L1/L2/L3）

| 级别 | 含义 | 处置 |
|---|---|---|
| L1 | 基建/环境漂移（不计质量记录） | 排查 + 机器闸承接 + 修正案立案 |
| L2 | 流程配置错误 | 修正案立项 + 机器化承接 |
| L3 | 能力缺口 | 补机制或排期修复 |

- lessons.md 记录所有失败教训（活跃区 ≤30 行，超出归档）
- 分析师岗：从 lessons.md 同型失败（×N）产出结构化修正案——A 级（提示词/格式软段）3 任务验证后自转正报备，B 级（章程正文/禁区）5 任务或 2 周验证后提交 owner 批准
- 调查岗：pw-ci 红 / patrol 异常时复现取证、根因定位，产出排查报告（issue 评论），不写修复代码

## 修正案机制（最小版）

- 修正案文件放 `docs/agents/amendments/`，固定 schema：状态/依据/提案（原文→新文）/预期/验证方式
- A 级（提示词软段、报告格式）：3 个任务验证后自转正，48h 内向 owner 报备，owner 否决即回滚
- B 级（章程正文、禁区、流程）：5 个任务或 2 周验证，提交 owner 批准才合入正文