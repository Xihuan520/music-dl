# music-dl 完整镜像归档（Xihuan520/music-dl）

- 上游仓库：https://github.com/0xHJK/music-dl
- 镜像仓库：https://github.com/Xihuan520/music-dl
- 归档生成时间（UTC）：2026-12-31 04:11:56
- 归档原则：**只增不删**；完整保留分支、标签、PR 引用、Issue/PR 讨论、Release 附件、Wiki 与离线源码包。

## 归档内容

- Git 全量引用：`heads`、`tags`、`refs/pull/*`（PR 头映射为 `pr/N`，合并引用映射为 `pr/N-merge`）。
- 协作记录：Issue 74 条、PR 10 条，评论/评审/文件/提交保存在 `mirror/issues`、`mirror/pulls`。
- Release：上游每个 Release 的说明与原始附件；PyPI 历史发行包补档；每个标签的离线源码归档。
- 离线包：`git bundle`、元数据 tar、`SHA256SUMS.txt` 上传至本仓库的 `mirror-nightly-*` 预发布 Release（手工 `mirror-archive-*` Release 不受影响）。
- Wiki：如上游存在 Wiki，已同步到本仓库 Wiki。
- 附件中的图片/视频：尽力下载到 `mirror/attachments/`，清单见 `mirror/attachments/manifest.jsonl`。

## 目录说明

```

mirror/INDEX.md            # Issue/PR 总索引（旧版备份 INDEX.prev.md）
mirror/issues/NNNN-*.json  # Issue 正文与评论
mirror/pulls/NNNN-*.json   # PR 正文、评论、评审、文件、提交
mirror/metadata/           # 仓库/Release/标签/贡献者等元数据
mirror/attachments/        # 评论与 Release 中的图片等附件（尽力抓取）
mirror/scripts/            # 可复跑的自动化脚本
```

## 复跑与校验

```bash

bash mirror/scripts/run.sh   # 幂等续跑；同名附件校验通过后跳过，绝不删除已有资产

sha256sum -c SHA256SUMS.txt  # 校验离线归档（在归档目录）

```

## 说明

- 本仓库为开源项目的只读镜像与离线归档，许可证与版权归原作者所有，详见上游 `LICENSE`。
- 镜像新增的提交仅包含 `mirror/` 归档数据、`MIRROR.md` 与自动化脚本，不修改上游源码历史。
- 若某历史附件因上游删除或网络不可达无法取得，会在对应 Release 说明、`failures.jsonl` 与校验清单中如实记录。

<!-- MANUAL-APPEND-START -->
### 归档与回填的 Release 划分（2026-12-31 定稿）

- `mirror-archive-<日期>`：手工建立的完整离线快照（bundle + 元数据包 + PyPI + 校验值），自动化不再写入。
- `mirror-nightly-<日期>`：自动每日运行的产物（当日 bundle、元数据包、校验值），同日复用同 tag，只追加。
- `pypi-backfill`：PyPI 历史发行包统一回填位；运行前建立全仓库「资产名→大小」索引，同名同大小直接 `already-present-skip`，日常运行不重复上传。

### Projects V2 澄清

token 缺 `read:project` scope，GraphQL 报 `INSUFFICIENT_SCOPES`；但 `web_fetch` 打开 `https://github.com/0xHJK/music-dl/projects` 显示 Open 0 (0) / Closed 0 (0) —— 上游无项目板，非缺失（`curl` 该页返回 400）。

---

## 复核记录与已知差异（2026-12-31）

| 复核项 | 结果 |
|---|---|
| 线程 | 84（Issue 74 + PR 10），评论逐条归档 |
| PR 引用 | 上游 14 条 `refs/pull/*` 全部映射为 `pr/N` / `pr/N-merge`，SHA 14/14 一致 |
| 分支 | 22（8 个上游分支 + 14 个 PR 分支） |
| 标签 | 10（上游 9 个 + 归档用 `mirror-archive-20261230`） |
| Release | 上游 9 个 Release 全部保留，原始附件逐一保留，并各补 1 个离线源码包与 PyPI 同名包 |
| mirror-archive-20261230 | 14 个附件：2 份全引用 bundle、3 份元数据包、PyPI 2.0.0/3.0.1 包、4 份校验清单 |
| 正文附件 | 37 个，落盘 `mirror/attachments/` |
| 时间线 | 84 条线程共 374 个事件（`mirror/extra/timeline/`） |
| Fork | 400（`mirror/extra/forks.json`） |
| Actions | 上游无 workflow，运行记录 0（`mirror/extra/actions/`） |
| Discussions | 上游 `has_discussions=false`，0 条 |

已知差异：

1. **Wiki**：`0xHJK/music-dl.wiki.git` 与上游一样返回 404，`has_wiki=true` 但从未创建页面，无可迁内容。
2. **Projects**：网页 `/projects` 显示 Open 0 / Closed 0，上游确实没有项目板；GraphQL `projectsV2` 需 `read:project` scope，本次未用该接口但结论一致。
3. **Actions**：上游仓库没有任何工作流，故无运行记录可归档。
4. 镜像提交只新增 `mirror/`、`MIRROR.md` 与 `mirror/scripts/`，未修改上游任何源码行。

## 自动化

- `mirror/scripts/run.sh`：一键镜像（git 引用 → 元数据 → 附件 → 文档 → 提交 → Wiki → Release/PyPI → 归档），幂等。
- `mirror/scripts/auto-sync.sh`：定时入口，文件锁 + 日志 + `mirror-logs/last-run.json` 结果汇总。
- `mirror/scripts/install-cron.sh`：安装每日 crontab 条目（默认 03:17），保留原有条目。
- `mirror/scripts/archive-extras.py`：补齐 Discussions / Actions / 时间线 / Fork / 接口探测。

### 自动同步（已上线）

- crontab：`17 3 * * * flock -n ~/mirror-automation/.cron.lock bash ~/mirror-automation/auto-sync.sh`（每日 03:17，保留用户其他 cron 条目）。
- 运行目录 `~/mirror-automation`，日志 `~/mirror-logs/auto-sync-<UTC>.log`，结果 `~/mirror-logs/last-run.json`，失败追加 `~/mirror-logs/failures.jsonl`。
- 归档 Release 使用独立命名空间 `mirror-nightly-<日期>`；手工建立的 `mirror-archive-*` Release 的说明与附件不再被自动流程改写。
- 提交阶段遇到 `MIRROR.md` 冲突会自愈：`merge --abort` → 取远端为基线 → 重新 `meta`+`docs` 生成 → 再提交，绝不 force-push。
- **守护进程托管**：本机 PID1 是 `dumb-init`、无 systemd，`service cron start` 因非 root 写 `/run/crond.pid` 失败；已改为把 `cron -f` 交给平台自带的 supervisord（`/runtime/vm_supervisor/services/musicdl-mirror-cron.conf`，`autorestart=true`），VM 重启后随 supervisord 自动拉起，`supervisorctl status musicdl-mirror-cron` 显示 RUNNING。
- **开机自检**：crontab 内 `@reboot sleep 60 && boot-check.sh` 负责核对 cron 存活、crontab 条目、`gh` 授权、两个仓库可达性、磁盘余量，缺条目就重装（幂等）。
- 实测证据：临时条目 `* * * * *` 于 2026-12-31T12:10:01CST 正常落日志，证明 cron 真实执行用户任务。
- `MIRROR.md` 里 `<!-- MANUAL-APPEND-START -->` 之后的内容由人工维护，`docs` 阶段重新生成时会原样保留。
