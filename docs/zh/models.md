# 模型与推理

[返回主文档](../../README.zh-CN.md) · [配置项全表](config.md)

## 接口类型

Myna 按**协议**而不是厂商来组织配置，共支持四种：

| `api` | 说明 |
|---|---|
| `openai-completions` | OpenAI Chat Completions 兼容端点（DeepSeek、OpenAI、Ollama、vLLM 等） |
| `openai-responses` | OpenAI Responses API |
| `anthropic-messages` | Anthropic Messages API |
| `google-generative-ai` | Google Generative AI（Gemini） |

四种协议都由 [pi-ai-swift](https://github.com/quyansiyuanwang/pi-ai-swift) 原生实现，无需任何代理或转换层。

> 内置兜底运行时（`agent_runtime = builtin`）只支持 `openai-completions`；选择其他协议时会自动走 Swift 包运行时。

## 供应商与模型

模型按**供应商**组织：每个供应商有自己的名称、接口协议、地址、API Key，以及属于它的模型列表。

「设置 → 模型」是一棵**供应商 → 模型**整合树：点供应商行体即把它设为当前供应商（打勾并显示「当前」徽标），点箭头展开后可就地编辑名称 / 协议 / 地址 / Key，并管理该供应商的模型：

| 操作 | 说明 |
|---|---|
| 添加 | 手动输入模型 id（发送给接口的模型名） |
| 探测模型 | 请求该供应商的模型列表接口，弹出**可筛选、可全选 / 全不选**的多选列表；已在列表中的模型会标为「已添加」且不可选，确认后只把选中的 id 并入（标记为「探测」） |
| 选中 | 点模型行即把该模型设为当前：供应商的协议 / 地址 / Key 与模型的 id / 推理参数 / 采样参数写入顶层扁平字段 |
| 编辑 | 显示名、最大 tokens（0 = 全局）、温度（-1 = 全局）、上下文窗口、可用思考强度（芯片）、默认等级、思考预算 |
| 复制 / 删除 | 复制一份或删除该模型 |

模型条目字段：`id`、`name`（模型 id）、`display_name`、`reasoning_effort`（该模型选中的思考等级）、`thinking_levels`（该模型声明支持的等级）、`thinking_budget`、`max_tokens`、`temperature`、`context_window`、`discovered`。供应商另有 `selected_model_id`，记住该供应商上次使用的模型，切换回来时自动恢复。

顶层的扁平字段（`base_url` / `api_key` / `model` / `api` 与推理、采样参数）始终是**当前生效**的配置；直接编辑它们同样生效，且不会回写已保存的供应商。

聊天输入栏的模型控件是同一棵**供应商 → 模型**树：点击模型名右侧的箭头，在输入栏上方展开一个内联面板（不是弹窗，避免与外层 transient 面板冲突），面板顶部是「切换模型」行，点开后就地展开供应商 / 模型列表，点模型行即切换（面板保持打开，便于接着调整思考强度）。供应商用 `server.rack` + 半粗名称、模型用 `cube` + 等宽名称表示，当前项以强调色标记。点击面板以外的区域、按 `Esc` 或发送消息都会收起面板。

「设置 → 模型」默认只展示「供应商与模型」这一块；生成参数、运行时、高级（轮数 / 历史）、子agent 与系统提示词都收在默认折叠的「更多」中，展开状态会记住。每个模型的思考等级在模型编辑器（点模型行右侧的「编辑」）中配置。

## 配置方案

配置方案保存的是**全部设置**（供应商与模型、外观、语音、对话、行为、工具、系统提示词等），而不只是模型。每个方案是 `~/.config/myna/profiles/<名称>.json` 里的一份完整配置快照。

「设置 → 配置」可保存当前为新方案、应用、重命名、删除、导出 / 导入方案，以及导出 / 导入完整配置（直接读写 `config.json` 的内容）。

> 从旧版本升级时，首次加载会把旧的 `model_profiles` / `model_list` 自动迁移成供应商与模型，并把这两个键写回空数组。

## 模型探测

选中供应商后点「探测模型」（或命令行 `myna models`）会按该供应商的协议请求端点：

| 协议 | 请求 |
|---|---|
| openai-completions / openai-responses | `GET {base_url}/models` |
| anthropic-messages | `GET {base_url}/v1/models` |
| google-generative-ai | `GET {base_url}/v1beta/models` |

探测**不会直接把结果写入模型列表**。请求成功后弹出一个多选列表：

- 顶部输入框按 id 做不区分大小写的子串筛选；
- 每一行是一个可勾选的模型 id，已在列表中的会标为「已添加」并禁用；
- 「全选」/「全不选」作用于**当前筛选后**的集合；
- 底部实时显示「已选 N / 共 M」，点「添加选中」只把选中的 id 并入该供应商（标记为「探测」，按 id 去重）。

命令行只探测并打印，不写入配置；如需脚本化确认合并，可用 `myna merge-models <id> [id...]`。

## 视觉输入

模型编辑器中的「支持图片输入（视觉）」开关写入该模型的 `supports_vision`，并同步到顶层扁平字段。开启后：

- `view_image` 会把本地图片缩放为最长边 1568 px 的 JPEG，并作为 `ImageContent` 随工具结果发送；
- `screenshot` 仍然只返回路径与屏幕元数据，是否把截图发给模型由后续 `view_image` 决定；
- OpenAI Chat Completions 的 `tool` 消息不能带图片。pi-ai-swift 0.1.8 会先发送同一批次的全部 tool 结果，再把其中的图片合并为一条后续 user 多模态消息，确保每个 `tool_call_id` 都在下一条非 tool 消息前得到响应；Anthropic / OpenAI Responses / Google 则直接在工具结果里带图。

未开启时 `view_image` 只返回路径与尺寸，不会把图片发给不支持视觉的端点；读屏请改用 `read_screen` 的本地 OCR。该开关只改变模态声明，端点是否真的支持视觉仍以供应商为准。

DeepSeek 的 API 已支持图片输入：基址为 `api.deepseek.com` 的供应商在新建 / 探测模型时会默认勾选视觉；旧配置首次加载时会自动补上 `supports_vision`（只在该键不存在时执行，显式关闭后不会再打开）。

## 思考强度

每个模型可以声明自己支持的**思考等级**（`thinking_levels`），并按协议映射到具体请求参数。规范等级共七级，顺序固定：

`off` → `minimal` → `low` → `medium` → `high` → `xhigh` → `max`

界面显示名依次为：关闭 / 极简 / 低 / 中 / 高 / 极高 / 最大。

在「设置 → 模型」里编辑某个模型时，可以：

- **可用思考强度**：用芯片逐个启用 / 停用该模型支持的等级（点击即保存，保留规范顺序并去重）；
- **默认等级**：在已启用的等级中选择该模型当前使用的等级（写入 `reasoning_effort`）；
- **思考预算**（仅 Anthropic / Gemini）：显式覆盖思考预算，`0` 表示由等级推导。

### 请求参数映射

| 协议 | 发送方式 | 新建模型时的默认等级 |
|---|---|---|
| `openai-completions` | 以 `reasoning_effort` 发送所选等级（`off` 不发送） | `off`/`minimal`/`low`/`medium`/`high` |
| `openai-responses` | 以 `reasoning.effort` 发送所选等级（`off` 不发送） | 全部七级 |
| `anthropic-messages` | 以 `thinking.budget_tokens` 发送解析后的预算 | `off`/`low`/`medium`/`high`/`xhigh`/`max` |
| `google-generative-ai` | 以 `generationConfig.thinkingConfig.thinkingBudget` 发送解析后的预算 | 同 Anthropic |

预算协议下，预算优先取模型的 `thinking_budget`（`> 0`），否则由所选等级推导：

| 等级 | off | minimal | low | medium | high | xhigh | max |
|---|---|---|---|---|---|---|---|
| 预算（tokens） | 0 | 1024 | 2048 | 4096 | 8192 | 16384 | 32768 |

### 在聊天中切换

聊天输入栏右侧的模型控件显示当前模型名，点开后会在输入栏上方展开一个内联面板：顶部「切换模型」行可就地展开供应商 / 模型列表并切换模型；下方是**思考强度滑块**，范围覆盖当前模型声明的全部等级（按声明顺序），拖动即切换，实时写入模型条目（`reasoning_effort`）与顶层扁平字段，下一条消息生效；Agent 会按新配置重建，但对话上下文会保留。滑块下方把各等级名均匀铺开，便于看出离散档位。

若当前模型未声明任何等级，该区域改为提示「该模型未声明可用的思考强度」，可在「供应商与模型 → 模型 → 编辑」中添加。

## 采样参数

| 参数 | 默认 | 说明 |
|---|---|---|
| 温度 | 0.7 | 越高越随机 |
| Top P | 1.0 | 核采样 |
| 频率惩罚 | 0.0 | 抑制重复用词 |
| 存在惩罚 | 0.0 | 鼓励新话题 |
| 最大 tokens | 8192 | 单次输出上限 |
| 失败重试 | 2 | 网络错误与 429/5xx 的退避重试 |

所有参数在**每次请求时注入**，调整它们不会重建 Agent、不会丢失对话上下文。

## 上下文与轮数

| 设置 | 说明 |
|---|---|
| 工具执行最大轮数 | 单次提问最多执行多少次工具；`0` = 不限制，也可直接勾选「无限」（字段随即禁用） |
| 保留最近对话轮数 | 内置运行时的上下文裁剪，默认 `0`（保留全部）；也可直接勾选「无限」。删除旧轮次会让缓存从删除位置起失效 |

> Swift 包运行时的上下文由 PiAgentCore 自行管理；`保留最近对话轮数` 仅对内置运行时生效。两项都在「设置 → 模型 → 更多 → 高级」中，默认收起。
