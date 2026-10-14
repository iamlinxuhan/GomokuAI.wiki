# C++ 计算核心

`cpp/` 下的 C++17 实现，与 Python 引擎同算法、同刻度。**零第三方依赖**
（标准库 + 平台 socket）。

## 源码结构

| 文件 | 规模 | 职责 |
|---|---|---|
| `main.cpp` | ~1000 行 | CLI 解析、`--selftest` / `--verify-tables` 自检、启动服务端 |
| `tcp_server.cpp/.h` | ~720 行 | JSON-lines TCP 服务端：accept 循环、读/工作双线程、报文分发、优雅停机。**唯一允许出现平台头文件的文件** |
| `search.cpp/.h` | ~1170/270 行 | negamax+PVS+TT+静止搜索+迭代加深+志向窗口+VCF 快通道+取消/截止 |
| `board.cpp/.h` | ~340 行 | 位棋盘 + 全增量状态（Zobrist/邻域/线评分/威胁聚合）、make/unmake、候选点 |
| `evaluate.cpp/.h` | ~180 行 | 棋型分类器（segment/lineLevel + 段缓存）+ 严格零和静态评估 |
| `tables.cpp/.h` | ~485 行 | 112 条线/窗口/邻居/Zobrist 等预计算表 + `init()` + `verify()` |
| `constants.h` | ~220 行 | 与 Python 逐字同值的常量 |
| `json_util.cpp/.h` | ~220 行 | 手写 JSON 解析 + `ObjWriter`（整数必须走 i32/i64，禁浮点化） |
| `bits361.h` / `bitops.h` | ~170/100 行 | 361 位位图（6×uint64）；popcount/ctz/clz 跨编译器封装 |
| `ban.h` | — | 禁手判定（header-only，`#if GOMOKU_BAN`） |
| `vcf.h` / `opening.cpp/.h` | 47/41 行 | VCF 三态结果类型；开局两步规则 |
| `zobrist_table.inc` | ~196 行 | 固定种子 Zobrist 表（与 Python 共用同一份，构建期校验一致） |

## 双 target

```bash
cmake -S cpp -B cpp/build -DCMAKE_BUILD_TYPE=Release
cmake --build cpp/build -j          # 产出 gomoku_engine 与 gomoku_engine_ban
./cpp/build/gomoku_engine --selftest
./cpp/build/gomoku_engine --verify-tables
```

- 两个 target 编译**同一份源文件列表**，差别只有
  `target_compile_definitions(gomoku_engine_ban PRIVATE GOMOKU_BAN=1)`。
- 构建后 `POST_BUILD` 钩子自动跑 `--verify-tables`（两个 target 都跑）。
- 两份源码不许分叉；Zobrist 表也是共用的。

## 服务端模型

- 默认监听 `127.0.0.1`（端口见 [通信协议](通信协议)）；**只监听回环**。
- **单客户端**：新连接到来时顶掉旧连接（"最后连接的客户端胜出"），旧连接的
  Python 端会读到 EOF 并静默降级到本地引擎。
- 线程模型：**一个读线程 + 一个工作线程**；读线程就地处理 `cancel` / `ping` /
  `hello` / `bancheck`（不搜索、不进队列），搜索请求交给工作线程。
- 取消只置原子标志（不进任务队列），搜索循环每 1024 节点轮询一次。
- 停机：`shutdown` 报文 → 置标志 + 取消当前搜索 → 等工作线程自然收尾 → 退出
  （不中途杀线程，否则响应写一半，对端读到坏 JSON）。

## 自检

| 命令 | 内容 |
|---|---|
| `--verify-tables` | 112 条线/窗口/邻居/Zobrist 与 Python 逐项比对；编号差一位是这个移植唯一会**静默**出错的地方（症状是"分数略偏"），必须构建期暴露 |
| `--selftest` | 表自检 + 增量一致性、连五、棋型、评估、开局、杀棋真值、搜索冒烟、增强搜索、逐候选分析等用例组（禁手 target 另有禁手组） |

## 性能基线

| 引擎 | nps 中位（5 个固定中局） |
|---|---|
| `engine_local.py`（Python + numpy） | 47k – 50k |
| `gomoku_engine`（C++17） | 0.6M – 3.3M（约 20–30 倍） |

nps 随档位下降不是退化：高档位 qply 更大，静止搜索节点占比升到 40–90%，
而静止节点比主搜索节点便宜得多。

## 客户端怎么找到服务端

界面不需要手动启动服务端：`engine.py` 惰性连接，连不上就自己拉起
（端口池里逐个试：先连现成的监听者，没有再 spawn），退出时经 `atexit` 停掉。
详见 [通信协议](通信协议)。
