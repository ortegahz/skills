# Skill Registry · 项目无关 Skill 索引

> **定位**：本仓库只收**跨项目通用**的 skill；项目专属 skill 留在原工程（见 §3）。
> **单一真值**：`<name>/SKILL.md`。运行期副本（`~/.codex/skills/` 等）由安装脚本复制生成，改完仓库要重跑安装。
> **git**：由用户管理（Agent 不 commit / push）。

---

## 1. 已迁入的 Skill（4 个）

| name | 一句话 | 典型触发语 | 来源 | 迁移日期 |
|:--|:--|:--|:--|:--|
| `mmx-quota-router` | 纯本地双账号配额路由：前台永远 `minimax_scale`，实质性重活 fork 到后台 `minimax_ultra`，`watch` 触顶即掐断并让前台接回 | "把重活派给 ultra"、"额度还剩多少"、"为什么前台在烧 scale" | qlib `manu_dev_v0` | 2026-12-07 |
| `codex-minimax-config` | 把 Codex 接到 MiniMax：主 agent M4 + 子代理 Flash、`config.toml`、能力目录、验收四步、远端接力机补齐 | "把 codex 配成 minimax"、"主 agent 用 m4 子代理用 flash" | qlib `manu_dev_v0` | 2026-12-07 |
| `codex-handoff-to-server` | 把 Codex 对话交接到训练服务器：cwd 可见性规则、adopt/import/resume、无网只读验收、agent 无网时的 git 钩子触发器 | "把对话交接到服务器"、"host 要关机了" | ultralytics `manu_dev_v2` | 2026-12-07 |
| `mcode-session-handoff` | 把 MCode/MiniMax Code 对话交接到训练服务器：v2/sessions + runtime-state.sqlite、搬运清单、activeRevision 指纹三坑 | "把 mcode 对话交接到服务器"、"会话迁移到训练机" | ultralytics `manu_dev_v2` | 2026-12-07 |

## 2. 逐文件溯源（md5 取前 12 位；改动后请重跑本表，勿手抄）

| 目标文件 | 源 | 源 md5 | 目标 md5 | 状态 |
|:--|:--|:--|:--|:--|
| `mmx-quota-router/SKILL.md` | `qlib/manu/skills/mmx-quota-router/SKILL.md` | `d59f341edd11` | `9547109e11ad` | **已修改**（新增「新机迁移与一键部署」章节 + 3 处脚本路径） |
| `mmx-quota-router/references/deployment-and-tuning.md` | 同上 `references/` | `7f41a1451147` | `7f41a1451147` | 逐字节一致 |
| `mmx-quota-router/scripts/mmx_quota_router.py` | `qlib/manu/tools/mmx_quota_router.py` | `055d8913bcca` | `8cb0ddd423a4` | **已修改**（新增 `install` 子命令 + AGENTS 章节内脚本路径） |
| `codex-minimax-config/SKILL.md` | `qlib/manu/skills/codex-minimax-config/SKILL.md` | `ff6d92edd568` | `ff6d92edd568` | 逐字节一致（**采用 qlib 变体**） |
| `codex-minimax-config/references/config-templates.md` | 同上 | `d349fc5b7f4a` | `d349fc5b7f4a` | 逐字节一致 |
| `codex-minimax-config/references/verification.md` | 同上 | `45be440be479` | `45be440be479` | 逐字节一致 |
| `codex-handoff-to-server/SKILL.md` | `ultralytics/manu/skills/codex-handoff-to-server/SKILL.md` | `e89e138d9465` | `e89e138d9465` | 逐字节一致 |
| `codex-handoff-to-server/references/permissions.md` | 同上 | `70caf3d940e3` | `70caf3d940e3` | 逐字节一致 |
| `codex-handoff-to-server/references/skill-installation.md` | 同上 | `3d9a722e2546` | `3d9a722e2546` | 逐字节一致 |
| `mcode-session-handoff/SKILL.md` | `ultralytics/manu/skills/mcode-session-handoff/SKILL.md` | `09136663cc0c` | `1f5b9e06c6f8` | **已修改**（自引用脚本路径 → `$SKILLS_REPO/...`） |
| `mcode-session-handoff/scripts/mcode_handoff.py` | 同上 `scripts/` | `ff62f0113492` | `ff62f0113492` | 逐字节一致 |
| `mcode-session-handoff/scripts/mcode_handoff_to_server.sh` | 同上 | `ecc900f91f75` | `ecc900f91f75` | 逐字节一致 |
| `mcode-session-handoff/scripts/mcode_pullback_from_server.sh` | 同上 | `cfa1ef74ffb0` | `cfa1ef74ffb0` | 逐字节一致 |
| `mcode-session-handoff/scripts/mcode_session_tool.mjs` | 同上 | `f93f57c7a33e` | `f93f57c7a33e` | 逐字节一致 |
| `tools/install_to_runtime.sh` | `ultralytics/manu/skills/install_to_runtime.sh` | `092f1d7223e8` | `939f21fdb0bf` | **已修改**（源根 `manu/skills` → **仓库根**） |

## 3. 未迁入（项目专属，留在原工程）

| name | 所在工程 | 不迁原因 |
|:--|:--|:--|
| `qlib-smtp-mail` | qlib `manu_dev_v0` | 描述与正文写死 `manu/tools/send_test_mail.py`、`manu/etf_rotation/daily/notify_email.py`（qlib ETF 轮动管线专属） |
| `domain-data-curator` | ultralytics `manu_dev_v2` | 红外弱小无人机检测 · 领域数据接入专属 |
| `mixed-ft-orchestrator` | ultralytics `manu_dev_v2` | 路线 B 全帧对等混训流水线专属 |
| `three-track-gatekeeper` | ultralytics `manu_dev_v2` | 三轨门禁与裁决专属 |
| `hparam-search-operator` | ultralytics `manu_dev_v2` | 本项目 Optuna 多卡搜索专属（脚本路径与协议绑定该工程） |

## 4. 去重记录

- `codex-minimax-config` 两处副本的 `SKILL.md` **不同**：采用 **qlib 版**（`ff6d92edd568…`，181 行，2026-12-07，含「本机已是双 provider，别套单一 provider 模板」警告）；
  **丢弃 ultralytics 版**（`4b804268eea6…`，176 行，2026-12-04）。两边 `references/config-templates.md`（`d349fc5b…`）与 `references/verification.md`（`45be440b…`）逐字节相同。
- `mmx-quota-router`：qlib 副本与 `~/.codex/skills/mmx-quota-router` 逐字节相同 ⇒ 无冲突。
- 全局 `~/.codex/skills/` 与 `~/.agents/skills/` 下的 `codex-minimax-config` 与本仓库采用的 qlib 变体逐字节相同 ⇒ 本仓库即唯一真值，运行期副本由安装脚本生成。

## 5. 可移植性缺口（已知，本轮未改）

- `codex-handoff-to-server` / `mcode-session-handoff` 正文里仍有**本机绝对路径**（如 `…/workspace/handoff/*.sh`、`…/workspace` 根）。
  这些 `handoff/` 脚本**不在本仓库**、属外部工具；彻底泛化需连带把 `workspace/handoff/` 迁进来，属范围外，未动。
- `mcode-session-handoff/scripts/mcode_pullback_from_server.sh` 里 `WORKSPACE=` 的默认值仍是本机绝对路径。

## 6. 本轮改动（2026-12-07）

1. 新增 `mmx-quota-router/scripts/mmx_quota_router.py`（自 qlib `manu/tools/` 复制），并新增 **`install` 子命令**（幂等：写 `~/.local/bin` wrapper、复制 skill 到 `~/.codex/skills/`、幂等追加 `~/.codex/AGENTS.md` 章节、打印 `config.toml` 检查清单；支持 `--dry-run` / `--home` / `--codex-home`）。
2. `mmx-quota-router/SKILL.md` 新增「新机迁移与一键部署」章节；3 处 `/path/to/qlib/manu/tools/...` 改为本仓库 `scripts/` 路径。
3. `tools/install_to_runtime.sh` 泛化：源根从 `$REPO/manu/skills` 改为**仓库根**（只装含 `SKILL.md` 的子目录）。
4. `mcode-session-handoff/SKILL.md` 的自引用脚本路径改为 `$SKILLS_REPO/mcode-session-handoff/scripts/...`。
5. 幂等自测（假 HOME）：`install` 连跑两次 ⇒ 第二次三步全 SKIP；`AGENTS.md` 章节计数 = 1；wrapper 可执行；未误拷 `__pycache__`；测试目录已删。
