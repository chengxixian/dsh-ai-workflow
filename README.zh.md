<div align="center">

<img src="docs/icon.png" width="92" alt="AI 工作流图标">

# dsh-ai-workflow

**在 DeepSeek Harness 右侧栏里放一张 ComfyUI 式画布：把智能体、模型、对话出入口和 ComfyUI 工作流接成一张图并运行。**

[![License](https://img.shields.io/github/license/chengxixian/dsh-ai-workflow?color=22c55e)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.0-3b82f6)](package.json)
[![Tests](https://img.shields.io/badge/tests-24%20passing-22c55e)](test)
[![Platform](https://img.shields.io/badge/platform-DeepSeek%20Harness-111827)](https://github.com/deepseek-ai)

[English](README.md)

</div>

<img src="docs/canvas.png" alt="画布：Leader 节点、模型成员、输入节点、输出节点和一个 ComfyUI 节点，各自配色与端口，连线画在卡片之上">

---

## 它是什么

一个 DSH 插件，给右侧栏加第二个标签页。标签页是一张可拖动缩放的画布，每个方块都是能跑的东西：一次模型调用、一个智能体成员、一个 ComfyUI 工作流、对话输入栏、对话回复。

- **节点就是智能体。** 模型节点自带 provider/model、工具、skill、MCP 和自己的提示词，运行时上下文互相隔离。
- **Leader 就是这场对话。** 放一个 Leader 节点，它把对话派给成员，收集成员回报，再把汇总结果发回主界面。
- **ComfyUI 是一等公民。** 本机工作流会自动列出、转成可执行图、用 litegraph 语义画在卡片里，出的图还能喂给视觉模型。

## 安装

前提：DSH 带右侧栏插件（`@deepseek-ai/dsh-client-ui-sidebar-right`），并且至少配好一个模型 provider。

```bash
# 在 profile 目录下
pnpm add link:<这个仓库的路径>
```

再把 bundle 加进 profile 的 `package.json`：

```json
{
  "dsh": { "profile": { "bundles": ["dsh-ai-workflow"] } }
}
```

重启应用（或在插件里启用一次），点窗口右边缘的胶囊按钮，就打开「AI 工作流」标签页。

## 六类节点

| 节点 | 作用 | 端口 |
|---|---|---|
| **Leader** | 就是这场对话：接过用户消息、派单、收集成员结果、发出回复 | 用户消息 / 成员回报（入）、分发（出） |
| **输入** | 取主界面对话栏最新文字 | 出 |
| **输出** | 收到什么就作为主界面回复发出去（文本与图片） | 入 |
| **模型** | 一个智能体成员：provider/model、工具、skill、MCP、自己的提示词 | 入 · 交换（进/出）、出 |
| **交换** | 按自己的提示词收集上游、改写、按目标分发 | 入、分发 |
| **ComfyUI** | 跑本机 ComfyUI 工作流，可注入正向/负向提示词与参考图 | 正向 · 负向 · 参考图（入）、出 |

### 三条关键约定

- **上下文隔离。** 每个模型节点都从自己的 system 提示词和消息数组起步，别的节点只能看到连线上带过来的那段文字，成员之间互不泄漏。
- **每轮重新加载。** 节点的提示词、工具、skill、MCP 列表每次运行都重新从磁盘读取，改完下一次运行就生效，不跨轮缓存。
- **Leader 有两条入管线。** 一条走用户消息，一条收成员回报；指向 Leader 的成员边不参与执行顺序，所以 Leader → 成员 → Leader 不会成环或死锁。

## ComfyUI 桥

<img src="docs/canvas-comfy.png" alt="ComfyUI 节点：卡片里渲染真实工作流节点图，检查器里指定注入目标">

- 扫描本机三个工作流目录，UI 格式与 API 格式的 JSON 都会列出。
- UI 工作流经 `/object_info` 的 widget 顺序转成可执行图，动态下拉自动填合法默认值，`/prompt` 才不会因为缺参数报 400。
- 存档里的真实节点图用 litegraph 语义画在卡片中：标题栏分类配色、带类型的插槽、widget、贝塞尔连线。点卡片里的节点即可把它设为注入目标。
- 图片以附件形式回传，可以继续交给下游视觉模型。
- 检查器能启动本地 ComfyUI 后端、刷新列表、检查工作流更新、预览将提交的 payload。

## 存储

一场对话一个文件，图属于它被画在的那场对话：

```
<工作区>/dsh-workflows/<会话 id>/main.json
```

面板自动保存；手改这个文件也可以，重新加载即生效。

## 测试

```bash
node --test test/workflow.test.mjs   # 24/24
```

覆盖图规范化与拓扑、节点上下文隔离、交换节点分发、输入/输出闭环、Leader 两条管线、以及提示词与 skill 的每轮重载。

## 结构

| 文件 | 作用 |
|---|---|
| `index.js` | Host 半边：注册 `/api/ai-workflow` 路由。 |
| `workflow.js` | 图存储、节点执行、模型调用、工具循环、ComfyUI 扫描/转换/运行、把结果发回对话。 |
| `client.js` | 浏览器半边：画布、卡片、检查器、litegraph 渲染器、边缘胶囊。 |
| `cordis.patch.yml` | 给 profile loader 的 bundle 条目。 |

## 已知限制

- ComfyUI 节点需要后端在跑（默认 `http://127.0.0.1:8188`），没就绪时检查器会提示。
- 一张图只允许一个 Leader 节点——它代表这场对话。
- ComfyUI 运行中的节点高亮靠轮询，没有接原生 WebSocket。

## 许可证

GPL-3.0-or-later，全文见 [LICENSE](LICENSE)。
## 画布操作

| 操作 | 方式 |
|---|---|
| 平移 | 拖动空白画布 |
| 缩放 | 滚轮（以指针为中心） |
| 移动节点 | 拖节点标题栏 |
| 编辑节点 | 右键点节点 |
| 连线 | 从一个端口拖到另一个端口 |
| 删除连线 | 右键点线 → **删除连线** |
| 撤销 / 重做 | 工具栏 **撤销** / **重做**；画布聚焦时也可 Ctrl+Z / Ctrl+Shift+Z |
| 删除节点 | 选中后按 Delete（画布聚焦） |
| 收整张图进视野 | **适应** |
| 导出图 | **导出**（JSON 写入剪贴板） |
| 导入图 | **导入**（替换本对话的图） |

### 派单说明

Leader 会把同一条任务发给每个成员。模型节点还能单独写一段**派单说明**——这个成员自己负责的那部分——于是「写手」和「画师」收到同一条需求但指令不同。派单说明和节点提示词一样，每轮重新读取。

### ComfyUI 进度

图在跑的时候，ComfyUI 节点会去查服务端队列，显示 `队列 3/7 · 执行中` 和进度条，而不是无限转圈。
### 节点状态配色

节点把状态画在卡片上：运行中**绿色脉冲边框**，完成是一圈细绿边，失败是红边 —— 长流程里一眼能看出卡在哪。

### 自动运行（实验性）

**自动运行** 开关会让这张图代替本对话作答：新消息应当启动图，并压住聊天代理自己那一轮。
管线已经接好（`agent/inbox/inserted` / `session/event` 监听、`run/active` 让画布接管不是自己发起的运行、pre-step 拒绝），但这一版触发还不稳定 —— 请先用 **运行** 按钮。
### Leader 能自己建工作流

在 Leader 节点上勾选 **自建工作流** 并选好 provider/model。运行时 Leader 先让模型给出计划——节点、连线、每个节点的提示词与派单说明——Host 再把它变成真正的图：

- 计划 JSON 宽松解析（```json 围栏、夹在说明文字里都能取出来）；
- 节点类型限定 `input` / `output` / `model` / `exchange` / `leader`，最多 8 节点 12 连线，计划里不会出现 `comfy`；
- 生成的图直接写成本会话的 `main.json`，画布自动重载并收进视野，Leader 回报它建了什么；
- 模型连续两次只给散文时，退回「输入 → 模型 → 输出」三段式，而不是直接失败。

Leader 的回复会逐条列出它建的节点，计划可审计。
### 把对话交给工作流（实验性）

工具栏的 **交给工作流** 开关，目标是让工作流成为这场对话的作答者：第一条消息就为它建一张图，之后每条消息都跑这张图。

已经就位的是：工作区级 `dsh-workflows/.handover` 开关（对话还没有 id 时也生效）、建图调用、运行、以及回复。这一版 DSH 没有给插件“结束聊天代理自己那一轮”的手段：`agent/pre-step` 和 `agent/inbox/inserted` 是 agent 作用域事件，插件收不到，所以聊天代理的回答仍会和工作流的回答并列出现。