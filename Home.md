# Home

Welcome to the GomokuAI wiki!

GomokuAI 是一个基于 **PyQt5** 的五子棋人机对弈程序：19×19 棋盘、纯 CPU 运行，
AI 核心是一套**位棋盘 + 全增量评估 + Negamax/PVS + 置换表 + 静止搜索 + VCF 连续冲四**
的搜索引擎，同一套算法有一份 Python 参考实现（`engine_local.py`）和一份 C++17
重写（`gomoku_engine`，经本地 TCP 暴露，实测快 20–30 倍）。

自 v4.1.0 起支持**可选的 RIF 禁手规则**（仅约束黑方：三三 / 四四 / 长连判负），
由第二套引擎 `engine_ban.py` + `gomoku_engine_ban` 承担，与无禁手引擎完全并列。

## 速览

| 项 | 值 |
|---|---|
| 当前版本 | v4.1.0（2026-10-14） |
| Python | 3.11 / 3.12 / 3.13；依赖仅 numpy + PyQt5 |
| C++ 计算核心 | C++17，零第三方依赖，CMake；两个 target（无禁手 / 禁手） |
| 规则 | 无禁手（自由五子棋）/ 禁手（RIF：黑方三三、四四、长连判负） |
| 对战模式 | 挑战 AI / 本地双人 / 局域网联机 |
| 界面语言 | 简体中文、繁体中文、英语、俄语、日语、韩语（6 种） |
| 测试 | 638 条用例（CI 口径 617 条，21 条机器速度相关标记 `perf`） |
| 平台产物 | Windows 安装包/免安装、Linux deb/tar.gz/裸可执行文件 |

## 页面导航

| 页面 | 内容 |
|---|---|
| [项目概览](项目概览) | 功能特性、运行方式、版本历史、设计哲学 |
| [架构总览](架构总览) | 分层与模块地图、数据流、三条架构纪律 |
| [AI-引擎](AI-引擎) | 位棋盘、棋型分类、评估、搜索、VCF、难度、开局库 |
| [禁手规则](禁手规则) | RIF 规则口径、`ban_rules.py`、`engine_ban.py`、C++ 禁手 target、协议与界面 |
| [C++-计算核心](C++-计算核心) | 源码结构、双 target、构建与自检、线程模型 |
| [通信协议](通信协议) | 引擎 TCP 协议与房间 wire 协议 |
| [界面与交互](界面与交互) | 页面流程、设计系统、棋盘渲染、图表、禁手标记、复盘 |
| [对局-会话-联机](对局-会话-联机) | Session / Room / Player / 局域网联机 |
| [国际化](国际化) | 六语言机制、漏译盘点、文案登记纪律 |
| [测试](测试) | 用例构成、禁手测试族、分叉守卫、parity 护栏 |
| [工具链](工具链) | bench / positions / selfplay / arena 等 15 个工具 |
| [打包与发布](打包与发布) | PyInstaller、Inno Setup、deb/pkg、CI |
| [开发指南](开发指南) | 环境搭建、常用命令、代码纪律、排障 |

## 仓库里有什么

```
GomokuAI/
├── main.py            # 界面组装 + 流程接线（不含搜索/评估逻辑）
├── engine.py          # 引擎门面：variant 路由 + TCP 客户端 + 静默降级（不含算法）
├── engine_local.py    # 无禁手引擎本体（Python 参考实现，零 Qt，仅 numpy）
├── engine_ban.py      # 禁手引擎本体（engine_local 的整份分叉）
├── ban_rules.py       # 禁手规则的唯一实现（纯函数、零依赖）
├── config.py          # C++ 可执行文件定位 + 端口池 + 超时（只解析，不做 IO）
├── session.py         # 对局会话：权威状态机（零 Qt、零 socket）
├── room.py            # 单房间：Session + 席位 + 消息路由
├── players.py         # 玩家抽象（AIPlayer / ScriptedPlayer）+ 进程内 AI 互斥
├── server.py / client.py / wire.py / match.py   # 联机服务端 / 客户端 / 线格式 / 无头对局
├── analysis.py        # 分值→胜率折算、symlog 映射、读数格式化（纯函数）
├── charts.py          # 面板两张自绘图表
├── theme.py / ui_kit.py / anim.py               # 设计系统 / 控件原语 / 动画
├── board_geometry.py / board_render.py          # 像素↔格子唯一真源 / 离屏渲染
├── gamelog.py         # 对局日志与棋谱坐标格式
├── i18n.py            # 六语言翻译机制
├── opening_book.py    # 开局库（生成物，勿手改）
├── cpp/               # C++17 计算核心（两个 target）
├── tests/             # pytest，638 条
├── tools/             # 基准 / 题库 / 自对弈 / 复盘 / 打包外工具
└── installer/         # Inno Setup 脚本
```

## 阅读约定

- 本 wiki 是**导航地图**：解释"是什么、为什么、去哪找"。权威细节以 `README.md`
  与各模块的 docstring 为准——这个项目的设计论证主要写在代码注释里。
- 行号会漂移，wiki 里一律用**名字**定位；下面的页面提到的常量/类名都可以直接
  在仓库里搜到。
- 历史版本号与里程碑（v1.x 打包期、v2.0.0 引擎重写、v3.x 会话/联机、v4.x 禁手）
  见 [项目概览](项目概览)。
