# AGENTS.md

本文件写给在本仓库工作的 Agent。只写工具管不住、但可判定的约定；README 与代码能直接读到的内容不在此重复。

## 项目定位

AstrBot 插件（Star），把伪造聊天记录的合并转发接进 QQ：两个指令（`/伪造消息`、`/伪造外表`）拼装本地渲染的合并转发，一个 LLM 工具（`create_forward`）让模型按 JSON 直发自定义标题的转发消息。
宿主基线 AstrBot 4.30.0（`metadata.yaml` 的 `astrbot_version` 为 `>=4.30.0`），只支持 `aiocqhttp` 平台。

## 目录职责

| 路径 | 职责与禁区 |
|---|---|
| `main.py` | Star 装配、三个指令、`create_forward` 工具、OneBot 直发。不承载文本解析规则。 |
| `parser.py` | `QQ号\|昵称\|内容` 切段与图片归属，纯函数（只依赖 `Image`/`Plain` 与 logger）。 |
| `tests/conftest.py` | 把仓库目录注册成 `fakesession_assistant` 包，并把仓库根放进 `sys.path`，供测试按顶层名导入 `parser`。 |
| `.astrbot-plugin/i18n/*.json` | 四语文案，只含 `metadata` 下的 `display_name`、`short_desc`、`desc`。 |
| `metadata.yaml`、`CHANGELOG.md`、四份 README | 版本与对外描述；版本只在 `metadata.yaml` 维护数值。 |

## 架构边界与外部契约

指令与工具

- `/伪造消息` 走 `event.chain_result([Nodes])`，由适配器渲染成合并转发；`/伪造外表` 与 `create_forward` 走 `_send_forward()` 直发 OneBot 的 `send_group_forward_msg` / `send_private_forward_msg`。原因：自定义外层标题（`news`）只有原始 action 支持，`Nodes` 组件没有入口。两条路径不得合并成一条。
- 群聊发 `group_id`、私聊发 `user_id`，目标取自 `event.message_obj.group_id` 与 `event.get_sender_id()`（`main.py:240-246`）。
- `bot.call_action` 返回已解包的 data dict，不存在 `{status, retcode, data}` 信封；按信封取值会恒取不到昵称（`main.py:29-31`）。
- 昵称解析顺序：段内显式 `nickname` > OneBot `get_stranger_info` > `QQ<号码>` 兜底（`_resolve_nicknames`）。按 QQ 去重，同一号码一轮只查一次。
- `_PLUGIN_REF` 是模块级单例：`add_llm_tools` 只接受实例，工具内拿不到插件 `self`，只能经它回到实例。`create_forward` 在它为 `None` 时返回提示，不抛异常。

解析

- `qq` 必须是 5-12 位数字（`parser.py:31`、`main.py:170`）。工具侧与指令侧都在进 `int(qq)` 之前校验，非法段静默跳过；放开这条会直接崩在 `Node(uin=int(...))`。
- 图片按字符偏移归属到前一段：段区间延伸到下一段起点，尾段延伸到 `len(raw_text)`，超出末尾的那批单独补到最后一段（`parser.py:103-115`）。改这段必须保住「不重复分配」与「命令词后紧跟的图片归第一段」两条。
- 段内无文本时不发空 `Plain`，改用 `[图片]` 占位（`main.py:61-62`、`:115-116`）；否则 OneBot 拒绝空节点。
- 指令文本取自 `event.message_str`（唤醒前缀已被管线剥离），`_extract_content` 按命令名与英文别名取剩余内容（`main.py:67-77`）。`_rebuild_components` 只为把命令词重新拼回去再解析，不改写 `event.message_obj.message`。
- `@数字QQ` 在段内按正则抽出成 `at_users`，并从文本里剔除（`parser.py:27-29`）。

工具与校验

- LLM 工具的 `parameters` 依赖 pydantic dataclass 的 `__init__` 触发 `ToolSchema` 的 jsonschema 校验：`@dataclass` 必须来自 `pydantic.dataclasses`（`main.py:12`、`:127-131`）。换回标准库 `dataclass` 会另行生成 `__init__` 而跳过校验，非法 schema 能一路通过。
- `requirements.txt` 只声明 `pydantic`、不带版本约束，跟随宿主。
- 本插件不读 `self.config`，因此没有 `_conf_schema.json`。工具启停交给宿主的 `inactivated_llm_tools` 机制（`main.py:212`）。

## 验证

```powershell
# 宿主源码根：含 astrbot/ 包的 core 目录，按本机实际位置填
$env:ASTRBOT_CORE = "<host core dir>"
$env:PYTHONPATH = $env:ASTRBOT_CORE
python -m ruff format --check .
python -m ruff check .
python -m pytest tests -q --basetemp=<可写目录>
```

- 测试要导入宿主的 `astrbot.api.message_components`：没装宿主的解释器直接收集失败，改前先把宿主源码根放进 `PYTHONPATH`。
- 系统临时目录不可写时加 `--basetemp`，指向可写目录。
- 涉及指令或发送路径的改动，在宿主实例重载后确认：`/伪造帮助` 有回、群聊与私聊各发一次合并转发、带 `news` 标题时客户端显示标题。
- 新增行为至少配一条用例；纯解析逻辑进 `tests/test_parser.py`，组件与工具函数进 `tests/test_main_utils.py`。

## 禁止

- 不引入第三方运行时依赖（`pydantic` 由宿主提供）。原因：插件只做组包与直发，多一个依赖就多一处宿主版本冲突。
- 不支持 `aiocqhttp` 以外的平台，也不写「尽力而为」的降级分支。原因：合并转发的两个 action 是 OneBot 扩展，别的适配器没有；降级只会发出半截消息。
- 不在指令里拼长文案或写死版本号。原因：版本只在 `metadata.yaml` 维护一份，帮助文案随版本漂移会与面板不一致。
- 不把 `_PLUGIN_REF` 改成 `context` 属性或依赖注入链。原因：工具实例由宿主注册，构造时拿不到插件对象。
- 不修改 `metadata.yaml` 的 `version`、不打 tag、不发 Release。原因：发版由明确指令触发。
- 不提交 `__pycache__`、`.pytest_cache`、`.ruff_cache`、`data/`。
- 日志只走 `from astrbot.api import logger`；不得 `import logging` 或 `logging.getLogger(__name__)` 兜底。原因：上架审核直接驳回。
