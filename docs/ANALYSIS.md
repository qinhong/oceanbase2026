# qinhong/oceanbase2026 代码分析

- 分析对象：https://github.com/qinhong/oceanbase2026（本地浅克隆 `--depth 1`）
- 分析时 HEAD：`d375c6d7`（2026-11-11，`test(palf): reproduce follower ack config log rollback via errsim in obtest`）
- 方法：静态阅读 + 统计；**未编译、未运行**（OceanBase 需专用工具链 `deps/3rd`，本环境未具备）。标注"推断"的内容为阅读代码后的判断，未经运行验证。

## 1. 仓库定位

| 项 | 结论 |
|---|---|
| 性质 | `oceanbase/oceanbase` 的 fork（默认分支 `master`） |
| 与上游差异 | `compare master...qinhong:master` → **identical，ahead 0 / behind 0**，即纯镜像，无个人定制提交 |
| 产品 | OceanBase：蚂蚁集团自研分布式关系数据库（Paxos 高可用、水平扩展、MySQL/Oracle 兼容、HTAP） |
| 版本 | `OB_BUILD_VERSION "5.0.2.0"`（根 `CMakeLists.txt`） |
| 语言/规模 | C/C++；全仓 16,428 个文件；`src/` 下 C/C++ 约 **593 万行** |
| 许可证 | Apache-2.0 |

## 2. 顶层目录

| 目录 | 文件数 | 作用 |
|---|---|---|
| `src/` | — | 数据库内核（见第 3 节） |
| `deps/oblib` | 1703 | 基础库：内存分配、容器、线程/协程、网络/RPC、字符集、压缩、tracepoint(ERRSIM) 等 |
| `deps/easy` / `deps/ussl-hook` / `deps/init` | 111/29/10 | 网络框架（libeasy）、SSL hook、初始化 |
| `unittest/` | 1751 | 单元测试 |
| `mittest/` | 405 | 集成测试：`simple_server`、`logservice`(palf)、`multi_replica`、`mtlenv`、`palf_cluster`、`hybrid_search` |
| `tools/` | 1118 | `ob_admin`、`ob_error`、`ob_sandbox`、升级脚本、时区/空间参考数据、systemd、ocp |
| `docs/` | 72 | `coding_standard.md`、`logging.md`、`memory.md`、mkdocs（中/英文） |
| `cmake/`、`build.sh` | — | 构建系统与入口 |
| `.github/`、`.gitlab-ci.yml` | — | GitHub Actions（compile/codeql/docker/farm 等）+ 内部 Farm2 CI |

## 3. 内核模块（`src/`，C/C++ 行数）

| 模块 | 行数 | 职责 |
|---|---|---|
| `share` | 176 万 | 公共基础：schema、配置/参数、系统变量、定位缓存、资源管理、备份恢复、内部表、向量/全文/AI 服务(`ai_service`)等 |
| `sql` | 166 万 | SQL 引擎，子模块：`parser`→`resolver`→`rewrite`→`optimizer`→`code_generator`→`engine`(含 px 并行执行、pdml、window、递归 CTE…)；另有 `plan_cache`、`das`(数据访问服务)、`dtl`、`spm`、`udr`、`hybrid_search`、`privilege_check` |
| `storage` | 129 万 | LSM 存储：`memtable`、`blocksstable`、`compaction`、`tx`(事务)、`tx_table`、`ls`(日志流)、`tablet`、`ddl`、`direct_load`、`high_availability`(迁移/转移)、`backup/restore`、`mview`、`fts`、`vector_index`、`column_store`、`macro_cache`、`slog` |
| `observer` | 38 万 | 进程入口(`main.cpp`、`ob_server.cpp`)、MySQL 协议(`mysql`)、多租户线程模型(`omt`)、虚拟表、inner SQL、心跳/租约、RPC |
| `rootserver` | 36 万 | 集群管控：DDL 服务、负载均衡(`balance`)、冻结(`freeze`)、备份/恢复、standby、租户快照、`ob_bootstrap` |
| `logservice` | 27 万 | 日志服务：`palf`(Paxos 复制日志)、`palf/election`、apply/replay、archive、restore、logfetcher/cdc/libobcdc/logminer、leader_coordinator |
| `pl` | 14 万 | PL/SQL 与存储过程引擎 |
| `objit` | 4.8 万 | 基于 LLVM 的 JIT |
| `libtable` / `plugin` / `diagnose` | 1.8/1.4/0.25 万 | OBKV table API / 插件体系(legacy、v2，外表) / 诊断 |

分层关系（推断自目录依赖）：`observer` → `sql`/`pl` → `storage`(tx/memtable/sstable) → `logservice`(palf) → `deps/oblib`；`rootserver` 通过 inner SQL/RPC 管理集群元数据；`share` 被各层共用。

## 4. 构建与测试

- 入口：`./build.sh [debug|release|errsim|dissearray|rpm] [--init] [--make]`；CMake ≥ 3.20，依赖预置于 `deps/3rd/...`。
- 关键宏：`OB_ERRSIM`→`-DERRSIM`（故障注入，测试专用构建）、`ENABLE_DEBUG_LOG`、`OB_USE_ASAN`、`ENABLE_LATCH_DIAGNOSE`、`OB_BUILD_OPENSOURCE/STANDALONE` 等（根 `CMakeLists.txt`）。
- CI：`.github/workflows/compile.yml`（Ubuntu 22.04 编译，缓存 deps）、`codeql.yml`、`docker.yml`；内部 `.gitlab-ci.yml` 按 `FARM2_TEMPLATE_NAME` 选择 `test/ci/templates/*.yml`（该目录在当前快照中不存在，推断为内部文件）。
- 测试层次：`unittest`（纯单测）→ `mittest`（进程内多节点/单 server 集成）→ `test/`（Farm、obproxy 配置）。

## 5. 最新提交深入分析（`d375c6d7`）

仅修改 `src/logservice/palf/log_config_mgr.cpp`（+31 行）：

1. 新增 3 个 ERRSIM 点：`EN_LOG_CONFIG_MGR_RECEIVE_CONFIG_LOG_FAIL`（返回的错误码）、`..._TENANT_ID`、`..._LS_ID`（用 `error_code_` 的绝对值携带目标租户/LS；0 表示 "任意非 sys 租户" / "任意 LS"）。同类用法见 `logservice/logrouteservice/ob_log_systable_queryer.cpp:60`。
2. `check_receive_config_log_errsim()`（仅 `#ifdef ERRSIM`）：租户、LS 命中后 `OB_E(EN_..._FAIL, palf_id)` 返回注入错误。
3. 注入位置在 `LogConfigMgr::receive_config_log`：**`submit_flush_change_config_meta_task` 成功之后、`update_election_meta_` / `append_config_info_` / `log_ms_meta_ = meta` 之前**。

**要复现的场景（推断）**：
- flush 为异步，完成后回调 `PalfHandleImpl::after_flush_config_change_meta_`（`palf_handle_impl.cpp:4651`）→ `LogConfigMgr::after_flush_config_log` 更新 `persistent_config_version_`，并 `submit_change_config_meta_resp` 向 leader 发 ack；该回调不关心 `receive_config_log` 的返回值。
- 因此注入后：新配置已落盘并 ack 给 leader（leader 的 `ack_config_log` 据此统计多数派），但 follower 内存中的 `log_ms_meta_`、选举元信息、config info 仍是旧版本——即提交信息所说的 "ack 之后配置回滚/不一致"。
- 重试路径同样成立：`can_receive_config_log`（`log_config_mgr.cpp:2090`）里若 `persistent_config_version_ == config_version` 会直接再发 resp，而内存版本仍旧。

**观察/风险**：
- 该提交只有注入点，**仓库内没有任何测试引用这些 ERRSIM 点**（全仓 grep 仅命中 `log_config_mgr.cpp`），提交信息中的 "obtest" 用例不在此提交里（可能在后续/别处提交）。
- 运行需 errsim 构建（`./build.sh errsim`）；非 ERRSIM 构建下三个 `ERRSIM_POINT_DEF` 静态对象仍会存在但无副作用，与 `palf_handle_impl.cpp:1044` 的写法一致。
- 新增 `#include "share/rc/ob_tenant_base.h"`（取 `MTL_ID()`）使 palf 目录多依赖一层 `share`；`std::abs(int64_t)` 依赖间接包含 `<cstdlib>`——**未编译验证**。
- 复用 `error_code_` 携带参数是 OceanBase 既有 hack，可读性一般，但与现有惯例一致。

## 6. 提交活动特征（最近 15 条）

多位不同作者，混合 `[CP]`(cherry-pick)、`[OC]`、`[master]` 前缀；主题涵盖事务/表迁移幂等性、DDL 版本检查、审计日志轮转、位置缓存内存 ctx、全文检索 BM25 跨分区估计、向量索引 advisor、LOB 可见性、ENUM/SET CAST 排序、restore errsim——说明这是上游主干的高频同步镜像。

## 7. 建议的后续动作

1. 若要研究 palf 配置变更：从 `log_config_mgr.cpp`（`receive_config_log`/`ack_config_log`/`after_config_log_majority`）与 `palf_handle_impl.cpp`（`receive_config_log`/`inner_after_flush_meta`）入手，对照 `mittest/logservice/test_ob_simple_log_config_change*.cpp`。
2. 若要复现该 ERRSIM 场景：用 errsim 构建，在 mittest 的 3 副本环境中对 follower 设置 `..._FAIL` 并指定 TENANT_ID/LS_ID，再触发 `add_member`/`change_config`，观察 leader 是否在 follower 内存未更新时判定多数派。
3. 若想保留这份 fork：因与上游相同，建议直接 `gh repo sync`，需要个人改动时另起分支。
