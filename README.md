# Qwen 本地助手 (chat-ui)

纯 HTML/CSS/JS 单文件聊天界面，通过 MLX-LM 的 OpenAI 兼容 API 与本地 Qwen 模型对话。

## 快速开始

### 1. 启动模型服务

```bash
source ~/qwen-mlx/bin/activate

# 4B 模型 → 端口 8080
mlx_lm.server \
  --model mlx-community/Qwen3.5-4B-OptiQ-4bit \
  --use-default-chat-template \
  --host 0.0.0.0 --port 8080 \
  --allowed-origins "*"

# 9B 模型 → 端口 8081（另开终端）
mlx_lm.server \
  --model mlx-community/Qwen3.5-9B-MLX-4bit \
  --use-default-chat-template \
  --host 0.0.0.0 --port 8081 \
  --allowed-origins "*"

# 微调小说模型 → 端口 8082（另开终端）
mlx_lm.server \
  --model mlx-community/Qwen3.5-4B-OptiQ-4bit \
  --adapter-path ../fine-tune/qwen-novel-lora-mlx \
  --use-default-chat-template \
  --host 0.0.0.0 --port 8082 \
  --allowed-origins "*"
```

> **`--use-default-chat-template` 是必须的。** Qwen3.5 使用 ChatML 格式（`<|im_start|>` / `<|im_end|>` 标记对话边界），但模型目录中的 `chat_template.jinja` 文件未被 MLX-LM 自动加载。不加此 flag 时 server 回退到一个通用模板（`USER: ... ASSISTANT: ...`），模型无法识别 `<|im_end|>` 结束标记，导致无限生成的死循环。详见[思考循环防护](#思考循环防护)。
>
> 同时跑三个模型约需 12GB 内存。内存不足可只启动需要的，在界面中切换端口。
>
> 图片/PDF 识别需要 Vision-Language 模型（如 `Qwen2.5-VL-7B-MLX-4bit`），启动时同样需要 `--use-default-chat-template`。

### 2. 打开界面

浏览器直接打开 `index.html`，无需 Web 服务器。

## 功能

- **模型选择** — 下拉切换 4B / 9B / 微调小说模型，不同端口独立运行
- **思考模式开关** — 侧边栏复选框一键开关 Thinking 模式，默认关闭避免 <think> 过长阻塞输出
- **流式对话** — SSE 实时逐字输出，支持中途停止，300s 超时保护
- **思考过程** — 展示模型推理链（`delta.reasoning`），可折叠，实时流式更新
- **文件上传** — 图片 / PDF / 代码 / 文档，拖拽、粘贴、按钮三种上传方式
- **Markdown 渲染** — 代码块（带一键复制）、表格、列表、引用
- **历史会话** — 自动保存到浏览器 localStorage，搜索和删除，标题自动生成
- **深色模式** — 跟随系统 `prefers-color-scheme`
- **移动端** — 抽屉式侧边栏适配小屏

## 文件上传

### 支持格式

| 类别 | 扩展名 | 处理方式 |
|------|--------|----------|
| 图片 | PNG JPG JPEG WebP GIF BMP SVG | base64 → `image_url` 多模态格式 |
| 文档 | PDF | base64 → `image_url`（VL 模型可识别） |
| 文本/代码 | TXT MD CSV JSON XML PY JS TS HTML CSS 等 30+ 种 | 提取文本 → 拼接到消息 |
| 其他 | 未知二进制格式 | base64 附带 |

### 上传方式

- **按钮** — 点击输入框旁 📎 按钮选择文件
- **拖拽** — 拖拽文件到聊天区域
- **粘贴** — Ctrl+V / Cmd+V 粘贴剪贴板中的图片
- **多选** — 支持一次选择多个文件

### API 格式

纯文本和含图片时自动切换请求格式，兼容 OpenAI 多模态 API：

```js
// 纯文本
{ "content": "你好" }

// 含图片
{ "content": [
    {"type": "text", "text": "描述这张图片"},
    {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
  ]
}
```

## 思考循环防护

Qwen3.5 是思考型模型，默认会在 `<think>...</think>` 中输出推理过程。推理可能过长甚至陷入死循环，导致永远不输出实际回复。

### 第〇层：关闭思考模式（预防）

Qwen3.5 支持通过 `enable_thinking=False` 参数直接关闭思考模式，模型跳过 `<think>` 推理阶段直接输出回复。参考 fine-tune 项目的处理方式：

```python
# MLX 推理时关闭思考
prompt = tokenizer.apply_chat_template(
    messages, enable_thinking=False, add_generation_prompt=True
)
```

在 chat-ui 中对应：
- **侧边栏「思考模式」复选框**：默认关闭，API 请求中传 `enable_thinking: false`
- **模型默认值**：所有模型 `enableThinking: false`，切换模型时自动同步
- 如需启用思考模式，勾选复选框即可

### 根因：ChatML 模板缺失

Qwen3.5 使用 ChatML 格式标记对话边界：

```
<|im_start|>user
你好
<|im_end|>
<|im_start|>assistant
<think>...</think>
回复内容
<|im_end|>
```

`<|im_end|>` 是模型识别"该停了"的唯一信号。MLX-LM 未自动加载模型目录中的 `chat_template.jinja`，回退到一个通用 fallback（`USER: ... ASSISTANT: ...`），没有任何边界标记，模型不知道在哪里结束回答，陷入无限生成。

**修复**：启动命令必须加 `--use-default-chat-template`，强制使用 ChatML 格式。这是解决死循环的**前提条件**——以下多层防护是在模板正确的基础上起作用的。

### 第一层：API 参数抑制（预防）

| 参数 | 值 | 原理 |
|------|-----|------|
| `chat_template_kwargs.enable_thinking` | false | **核心参数**。MLX-LM server 从请求 body 中读取 `chat_template_kwargs` 并传给 `apply_chat_template`，`enable_thinking=False` 使模型跳过 `<think>` 推理阶段直接输出回复 |
| `presence_penalty` | 1.5 | 对"是否出现过"一刀切惩罚。一旦某 token 被生成过，后续再选它就要承受固定惩罚，直接打断重复链条 |
| `temperature` | 0.6 | 控制采样的随机程度。过高 (>0.8) 会导致输出发散；过低 (<0.3) 会使模型几乎只选最高概率 token，反而导致机械重复 |
| `top_k` | 30 | 将每步候选 token 限制在概率最高的 30 个。收窄候选池直接阻断低质量长尾 token 的自我强化 |
| `top_p` | 0.9 | 核采样，只保留累积概率 ≥90% 的最可能 token。与 `top_k` 取交集 |
| `repetition_penalty` | 1.05 | n-gram 级别的重复惩罚。>1.2 会导致生成断裂 |
| `max_tokens` | 4096 | 总 token 预算（reasoning + content 共享）。给推理留足空间，过长由客户端检测兜底 |

### 第二层：客户端实时检测（止损）

在流式接收 `delta.reasoning` 时同步检测，四种策略互补：

- **策略 1 — 超长截断**：思考超过 3000 字符仍无正文输出 → 强制终止
- **策略 2 — 行级重复**：连续 5 个非空行内容完全相同（每行 >10 字符）→ 判定死循环
- **策略 3 — 交替循环**：2-3 行短片段交替重复 ≥ 3 轮 → 判定交替循环陷阱
- **策略 4 — 字符退化**：尾部 120 字符中仅有 ≤ 5 种不同字符 → 判定输出退化

触发任意一种 → 立即 `AbortController.abort()` 中断请求，保留已有内容并标注原因。

### 第三层：UI 状态提示（告知）

- thinking > 1000 字符无回复 → "思考中...（较长，可关闭思考模式加速）"
- thinking > 2000 字符无回复 → "深度思考中...（接近上限，若长时间无输出建议关闭思考模式）"
- thinking > 2800 字符无回复 → "⚠️ 思考过长，接近自动停止阈值..."

用户可在任意时刻手动点击 ■ 停止按钮提前干预。

## 数据存储

所有数据存储在浏览器的 **localStorage** 中（不是磁盘文件），清除浏览器数据会丢失对话。

| Key | 内容 |
|-----|------|
| `qwen-chat-conversations` | 所有会话 JSON（含消息、附件、思考过程） |
| `qwen-chat-active-id` | 当前打开的会话 ID |
| `qwen-chat-selected-model` | 当前选中的模型 |
| `qwen-chat-thinking-enabled` | 思考模式开关状态（"0" 或 "1"） |

可在 DevTools → Application → Storage → Local Storage 中查看。

## 快捷键

| 键 | 操作 |
|----|------|
| `Enter` | 发送消息 |
| `Shift+Enter` | 换行 |
| `Ctrl+N` / `Cmd+N` | 新建对话 |
| `Ctrl+V` / `Cmd+V` | 粘贴图片（剪贴板中有图片时） |
| `Esc` | 关闭侧边栏（移动端）/ 关闭图片灯箱 |

## 配置模型

编辑 `index.html` 顶部 `MODELS` 对象：

```js
const MODELS = {
  qwen4b: {
    name: "Qwen3.5-4B (OptiQ-4bit)",
    shortName: "Qwen3.5-4B",
    apiBase: "http://localhost:8080/v1",
    modelPath: "mlx-community/Qwen3.5-4B-OptiQ-4bit",
    supportsVision: false,
    enableThinking: false,   // 默认关闭思考模式
  },
  qwen9b: { /* ... */ },
  qwenNovel: {
    name: "Qwen3.5-4B-Novel (微调·小说创作)",
    shortName: "Qwen3.5-4B-Novel",
    apiBase: "http://localhost:8082/v1",
    modelPath: "mlx-community/Qwen3.5-4B-OptiQ-4bit",
    adapterPath: "../fine-tune/qwen-novel-lora-mlx",
    supportsVision: false,
    enableThinking: false,
  },
};
```

添加新模型只需新增一个条目，并在侧边栏 `<select>` 中加对应 `<option>`。例如添加 VL 模型：

```html
<option value="qwenvl">Qwen2.5-VL-7B (MLX-4bit)</option>
```

```js
qwenvl: {
  name: "Qwen2.5-VL-7B (MLX-4bit)",
  shortName: "Qwen2.5-VL",
  apiBase: "http://localhost:8083/v1",
  modelPath: "mlx-community/Qwen2.5-VL-7B-MLX-4bit",
  supportsVision: true,
  enableThinking: false,
},
```

## 技术栈

- 前端：原生 HTML/CSS/JS，零构建，~1300 行
- Markdown：marked.js v4.3.0（本地文件，无需网络）
- 存储：浏览器 localStorage
- 接口：MLX-LM OpenAI-compatible `/v1/chat/completions`（SSE 流式，支持 `reasoning` + `content` 双通道）
- 完全离线：无任何 CDN 或外部网络依赖，`file://` 协议直接运行
