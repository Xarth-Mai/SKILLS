# 本地 Codex 快速盘点

## Linux 只读命令

先按实际路径调整这两个变量。顶层排序包含 SQLite、WAL 等直接放在 Codex 根目录的文件

```bash
codex_dir=${CODEX_HOME:-"$HOME/.codex"}
codex_tasks="$HOME/Documents/Codex"
df -B1 -- "$codex_dir" "$codex_tasks"
du -scB1 -- "$codex_dir" "$codex_tasks"
du -a -d 1 -B1 -- "$codex_dir" "$codex_tasks" | sort -nr | head -25
```

按结果选择相应检查。日期任务目录若集中于一天，只扫描当天，优先找 OCI 镜像、Rust 编译目录（如 `*-target/debug`）和正式交付目录。先用 `du` 看实际占用，再用 `find -size +500M` 定位大文件。日期目录里可能混有源码、发布镜像和交付物，应先分辨用途

```bash
find "$codex_dir/sessions" "$codex_dir/archived_sessions" -type f -name 'rollout-*.jsonl*' -printf '%f\n' |
  awk '/\.jsonl\.zst$/{compressed++; next} /\.jsonl$/{plain++} END{printf "jsonl=%d jsonl.zst=%d\n", plain, compressed}'
pkg="$codex_dir/packages/app-server-daemon"
readlink -e -- "$pkg/current"
printf "auto-update-version=%s\n" "$(cat -- "$pkg/auto-update-version")"
du -d 1 -B1 -- "$pkg/releases" | sort -nr
```

## 会话和 SQLite

- 从 `session_index.jsonl` 获取同名候选 ID，从 `state_5.sqlite` 读取当前名称、归档标记、工作目录和 `rollout_path`。先用 `PRAGMA table_info(threads)` 核对 schema。较新版本的显示名可能在 `name` 而非 `title`；保留路径和子会话也以当前记录为准。保留会话的其他历史分段可能包含 `线程ID_分段ID`，跨日期或落在压缩归档中
- 先测 SQLite 可回收空间。空页字节数是 `page_size × freelist_count`。下列命令同时列出库占用的逻辑页和 WAL 表观大小，后者要结合 `du` 核对。WAL 很大时先做 checkpoint 再重新估算，有大量空页时才需要 `VACUUM`

```bash
python3 - "$codex_dir" <<'PY'
from pathlib import Path
import sqlite3
import sys

root = Path(sys.argv[1]).resolve()
for name in ("thread_history_1.sqlite", "state_5.sqlite", "logs_2.sqlite"):
    path = root / name
    if not path.is_file():
        continue
    with sqlite3.connect(path.as_uri() + "?mode=ro", uri=True) as db:
        page_size, count, free = (
            db.execute("PRAGMA " + key).fetchone()[0]
            for key in ("page_size", "page_count", "freelist_count")
        )
    wal = path.with_name(path.name + "-wal")
    wal_size = wal.stat().st_size if wal.exists() else 0
    print(f"{name}: pages_bytes={page_size * count} free_bytes={page_size * free} wal_bytes={wal_size}")
PY
```

`wal_checkpoint(TRUNCATE)` 返回值第一列为 `0` 表示未遇到 busy。压缩后复查保留线程和记录文件，并再次测量总占用。若 `du` 的下降大于 `df` 的增量，以 `df` 单独报告当时可用空间的实际变化
