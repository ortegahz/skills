# skills · 项目无关 Skill 的唯一 git 管理工程

> **定位**：只收**跨项目通用**（项目无关）的 skill；项目专属 skill 留在各自工程（清单见 `REGISTRY.md` §3）。
> **单一真值**：`<name>/SKILL.md`；`~/.codex/skills/` 等运行期副本由安装脚本复制生成。
> **git**：本仓库由用户自行管理 —— Agent 只改工作区，不 commit / push。

## 1. 目录结构

```
skills/
├── README.md                  # 本文件
├── REGISTRY.md                # 索引 / 逐文件溯源 md5 / 去重记录 / 未迁清单 / 可移植性缺口
├── mmx-quota-router/          # 双账号配额路由（前台 scale 稳坐 / 后台 ultra 优先烧）
│   ├── SKILL.md
│   ├── references/deployment-and-tuning.md
│   └── scripts/mmx_quota_router.py   # 路由器本体（含 install 自举子命令）
├── codex-minimax-config/      # Codex × MiniMax 配置（主 agent M4 + 子代理 Flash）
├── codex-handoff-to-server/   # Codex 对话跨机交接
├── mcode-session-handoff/     # MCode / MiniMax Code 对话跨机交接
└── tools/
    └── install_to_runtime.sh  # 把本仓库 skill 复制到 ~/.minimax/skills 与 ${CODEX_HOME:-~/.codex}/skills
```

## 2. 新机一键部署（双账号路由）

1. `git clone <本仓库>` 并 `cd skills`
2. 手工填 `~/.codex/config.toml`：`model_provider = "minimax_scale"` ＋ `[model_providers.minimax_scale]` / `[model_providers.minimax_ultra]` 两段 `experimental_bearer_token`（🔴 两把明文 Key 严禁入库）
3. 一键自举（**幂等**，可重复跑）：

   ```bash
   python3 mmx-quota-router/scripts/mmx_quota_router.py install
   # 只看计划不落盘： … install --dry-run
   # 自测用假 HOME：   … install --home /tmp/fakehome
   ```

4. 验收：

   ```bash
   grep '^model_provider' ~/.codex/config.toml          # 应为 minimax_scale
   grep -c 'MiniMax 双账号配额路由' ~/.codex/AGENTS.md    # 应 >= 1
   mmx-quota-router status                              # 两个账号都能探测，且余量不同
   ```

🔴 装完**必须新开会话**：skill 与 `AGENTS.md` 都在会话启动时载入，运行中的会话不会热更新。

只想装 skill、不碰 `~/.local/bin` 与 `AGENTS.md`：`bash tools/install_to_runtime.sh`

## 3. 约定

1. 一级目录 = 一个 skill；目录名必须 kebab-case 且与 `SKILL.md` frontmatter 的 `name` **完全一致**（运行时强制，不符会被静默丢弃）。
2. 每个 skill 目录必须含 `SKILL.md`；`references/`、`scripts/` 可选。根级 `*.md` 与 `tools/` 不是 skill。
3. 🔴 **严禁把 API Key / token 写进本仓库**。
4. 改完仓库要重跑安装（运行期副本不会自动更新），且新开会话才会载入。
5. git 由用户管理：Agent 只改工作区，不 commit / push。

## 4. 当前 skill

见 `REGISTRY.md` §1（已迁入 4 个）与 §3（未迁的 5 个项目专属 skill 及原因）。
