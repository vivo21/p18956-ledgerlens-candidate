# LedgerLens 初始 workspace（p18956）

这是做题者的初始 workspace。完整任务说明、接口契约、性能口径与判分测试清单见 [TASK.md](TASK.md)。

- 技术栈：Django 5.1 + PostgreSQL 17 应收账款模块性能优化。
- 初始代码保留逐行查询、Python 汇总与 OFFSET 游标；初始基线不是完成态。
- 运行入口（会自动创建或复用 `.venv`、安装 [requirements.txt](requirements.txt)、用 `initdb`/`pg_ctl` 启动临时 PostgreSQL 17 集群并运行 `verifier/run.py`）：
  - PowerShell：`powershell -ExecutionPolicy Bypass -File run.ps1`
  - POSIX：`bash run.sh`
- 依赖版本：Django 5.1.15、psycopg 3.3.11、pytest 9.2.0、pytest-django 4.11.1、tzdata 2026.6。PostgreSQL 17 服务端可执行文件需能从 `PATH`、`PG_BIN_DIR` 或常见安装目录找到。
- 判分器为 `verifier/` 下的 36 例 pytest-django 测试；接口与字段语义以 TASK.md 为准。
