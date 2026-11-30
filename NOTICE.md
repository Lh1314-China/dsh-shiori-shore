# NOTICE

`dsh-shiori-shore`（中文名「汐岸」）是 MIT 许可的第三方说明页。

## Python 侧

`python/shore/` 共 13 个模块**全部自研**，不包含任何第三方代码：

- 不依赖 `bilibili-api-python`（GPL-3.0-or-later）。HTTP 用 Python 标准库，
  WBI 签名、cookie、412 退避、弹幕解压均为自写实现；依赖清单只有 `mcp`。
- 不包含 **bilibili-mcp**（AGI_Ananas）、**dsh-bili-pond**（YOYOLnFu）、
  **dsh-bili-scroll**（dsh-bili-duty contributors）的代码、注释或字符串。
- 因此 Python 侧按 **MIT** 分发。

## 宿主侧保留的第三方 MIT 部分

- `lib/hostdeps.mjs` 与 `dsh-bili-pond 1.3.14` 的同名文件逐字节相同
  （MIT，Copyright (c) 2026 YOYOLnFu）。
- `lib/mcp.mjs` 基于 `dsh-bili-pond` 的同名文件改写（MIT）。
- `dsh-bili-pond` 自身衍生自 **dsh-bili-scroll**
  （MIT，Copyright (c) 2026 dsh-bili-duty contributors）。

上述 MIT 代码的版权声明保留在各自文件内。

## 本项目原创部分

- `index.js`、`lib/schema.mjs`、`lib/python.mjs`、`lib/mcp.mjs` 的扩展
- `python/shore/` 全部 13 个模块、`python/shore_server.py`
- `test/` 下的全部测试（含 manifest-check、live-probe、define-live、list-tools）

MIT © 2026 Lh1314-China
