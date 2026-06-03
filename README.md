# Qwen 本地助手 (chat-ui)

纯 HTML/CSS/JS 单文件聊天界面，通过 MLX-LM 的 OpenAI 兼容 API 与本地 Qwen 模型对话。

## 快速开始

### 1. 启动模型服务

```bash
source ~/qwen-mlx/bin/activate

# 4B 模型 → 端口 8080
mlx_lm.server --model mlx-community/Qwen3.5-4B-OptiQ-4bit --host 0.0.0.0 --port 8080 --allowed-origins "*"

# 9B 模型 → 端口 8081（另开终端）
mlx_lm.server --model mlx-community/Qwen3.5-9B-MLX-4bit --host 0.0.0.0 --port 8081 --allowed-origins "*"
```

> 同时跑两个模型约需 9GB 内存。内存不足可只启动一个，在界面中切换端口。
>
> 图片/PDF 识别需要 Vision-Language 模型（如 `Qwen2.5-VL-7B-MLX-4bit`）。

### 2. 打开界面

浏览器直接打开 `index.html`，无需 Web 服务器。

## 功能

- **模型选择** — 下拉切换 4B / 9B，不同端口独立运行
- **流式对话** — SSE 实时逐字输出，支持中途停止，120s 超时保护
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

Qwen 等推理模型可能在 `reasoning` 阶段陷入重复输出（思考死循环），烧光 token 配额而永远不生成实际回复。本界面实现了三层防护：

### 第一层：API 参数抑制（预防）

| 参数 | 值 | 作用 |
|------|-----|------|
| `temperature` | 0.6 | 降低随机性，减少跑偏概率 |
| `top_p` | 0.9 | 截断低概率 token |
| `repetition_penalty` | 1.05 | 惩罚已出现过的 token，直接抑制重复 |
| `frequency_penalty` | 0.1 | 按频率惩罚，进一步降低循环 |

### 第二层：客户端实时检测（止损）

在流式接收 `delta.reasoning` 时同步检测两项指标：

- **行级重复** — 最后 3 个非空行内容完全相同（每行 >15 字符），判定为陷入循环
- **思考 runaway** — thinking 超过 2500 字符但仍无任何 `content` 输出，判定为思考卡死

任一触发 → 立即 `AbortController.abort()` 中断请求，保留已生成内容并标注 `⚠️ 检测到思考循环，已自动停止`。

### 第三层：UI 预警（提醒）

- thinking > 1000 字符无回复 → 状态显示"思考中...（较长）"
- thinking > 2000 字符无回复 → 状态变红"⚠️ 思考过长，可能陷入循环..."，边框变红

用户可在任意时刻手动点击 ■ 停止按钮提前干预。
```

## 数据存储

所有数据存储在浏览器的 **localStorage** 中（不是磁盘文件），清除浏览器数据会丢失对话。

| Key | 内容 |
|-----|------|
| `qwen-chat-conversations` | 所有会话 JSON（含消息、附件、思考过程） |
| `qwen-chat-active-id` | 当前打开的会话 ID |
| `qwen-chat-selected-model` | 当前选中的模型 |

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
  },
  qwen9b: { /* ... */ },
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
  apiBase: "http://localhost:8082/v1",
  modelPath: "mlx-community/Qwen2.5-VL-7B-MLX-4bit",
},
```

## 技术栈

- 前端：原生 HTML/CSS/JS，零构建，~1300 行
- Markdown：marked.js v4.3.0（本地文件，无需网络）
- 存储：浏览器 localStorage
- 接口：MLX-LM OpenAI-compatible `/v1/chat/completions`（SSE 流式，支持 `reasoning` + `content` 双通道）
- 完全离线：无任何 CDN 或外部网络依赖，`file://` 协议直接运行
