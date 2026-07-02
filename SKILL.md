# Open Design 提取 Figma 视觉规范为 Claude Design 操作指引

> 本文档介绍如何将 Figma 设计规范提取并转换为 Claude Design 格式，以便在 Open Design 中使用自定义设计系统。

---

## 项目出处

本操作指引基于以下开源项目：

| 项目 | 详情 |
|:---|:---|
| **项目名称** | cursor-talk-to-figma-mcp |
| **作者/组织** | [grab](https://github.com/grab) (GitHub) |
| **GitHub 地址** | https://github.com/grab/cursor-talk-to-figma-mcp |
| **许可证** | MIT |
| **星标数** | 6.9k+ |
| **功能** | 通过 MCP (Model Context Protocol) 协议实现 AI Agent 与 Figma 的通信，支持读取和修改设计 |

### 项目架构

```
cursor-talk-to-figma-mcp/
├── src/talk_to_figma_mcp/    # TypeScript MCP 服务器
├── src/cursor_mcp_plugin/    # Figma 插件（与 Cursor 通信）
└── src/socket.ts             # WebSocket 服务器（桥接 MCP 与 Figma 插件）
```

### 核心能力

该项目使 AI 代理（Cursor、Claude Code、Codex）能够与 Figma 通信：
- **读取设计**：获取文档信息、节点详情、样式、组件等
- **修改设计**：创建/修改元素、调整布局、替换文本、设置颜色等
- **批量操作**：支持文本批量替换、实例覆盖传播等高级功能

---

## 一、前置准备

### 1.1 安装 Talk to Figma 插件

Talk to Figma 是连接 Figma 与 Claude 的桥梁插件，安装步骤如下：

#### 方法一：通过 Figma 社区安装（推荐）

1. **打开 Figma 桌面端或网页端**
   - 访问 [Figma 社区插件页面](https://www.figma.com/community/plugin/1485687494525374295/cursor-talk-to-figma-mcp-plugin)
   - 或直接搜索 "Talk to Figma"

2. **搜索并安装插件**
   - 在 Figma 左侧工具栏点击 **Plugins** → **Browse plugins in Community**
   - 搜索框输入 **"Talk to Figma"**
   - 找到插件后点击 **Install**

3. **授权插件访问权限**
   - 安装完成后，Figma 会弹出授权窗口
   - 点击 **Allow access** 授予插件读取设计文件的权限

#### 方法二：本地开发版安装（开发者适用）

如果你需要从源码安装或自定义插件：

```bash
# 克隆插件仓库
git clone https://github.com/grab/cursor-talk-to-figma-mcp.git

# 进入目录
cd cursor-talk-to-figma-mcp

# 安装依赖（需先安装 Bun）
curl -fsSL https://bun.sh/install | bash
bun install

# 在 Figma 中加载本地插件：
# 1. Figma 菜单 → Plugins → Development → New Plugin → "Link existing plugin"
# 2.选择 src/cursor_mcp_plugin/manifest.json
```

#### 方法三：启动 WebSocket 服务器（必需）

Talk to Figma 依赖 WebSocket 服务器进行通信，必须启动：

```bash
# 方式1：使用 npx 直接运行
bunx cursor-talk-to-figma-mcp@latest

# 方式2：本地开发模式
bun socket

# 方式3：配置到 Cursor MCP
# 编辑 ~/.cursor/mcp.json：
{
  "mcpServers": {
    "TalkToFigma": {
      "command": "bunx",
      "args": ["cursor-talk-to-figma-mcp@latest"]
    }
  }
}
```

**注意**：Windows + WSL 用户需取消 `src/socket.ts` 中 `hostname: "0.0.0.0"` 的注释。

### 1.2 验证插件安装

安装完成后，验证插件是否可用：

1. 在 Figma 中打开任意设计文件
2. 右键画布 → **Plugins** → **Talk to Figma**
3. 如果看到插件面板弹出，说明安装成功

### 1.3 MCP 工具清单

连接成功后，Claude 可通过以下 MCP 工具与 Figma 交互：

| 类别 | 工具 | 用途 |
|:---|:---|:---|
| **文档与选择** | `get_document_info` | 获取文档概览 |
| | `get_selection` | 获取当前选中节点 |
| | `read_my_design` | 读取设计详情 |
| | `get_node_info` / `get_nodes_info` | 获取节点信息 |
| **文本操作** | `scan_text_nodes` | 扫描文本节点 |
| | `set_text_content` / `set_multiple_text_contents` | 修改文本内容 |
| **创建元素** | `create_rectangle` / `create_frame` / `create_text` | 创建图形 |
| **布局调整** | `set_layout_mode` / `set_padding` / `set_axis_align` | 自动布局 |
| | `set_layout_sizing` / `set_item_spacing` | 尺寸与间距 |
| **样式设置** | `set_fill_color` / `set_stroke_color` / `set_corner_radius` | 颜色/圆角 |
| **布局组织** | `move_node` / `resize_node` / `delete_node` / `clone_node` | 移动/调整/删除 |
| **组件与样式** | `get_styles` / `get_local_components` | 获取样式/组件 |
| | `create_component_instance` / `get_instance_overrides` | 组件实例 |
| **导出** | `export_node_as_image` | 导出为图片 |
| **连接管理** | `join_channel` | 连接通道 |

---

## 二、提取 Figma 设计规范

### 2.1 连接 Claude 与 Figma

1. **在 Open Design 中启动对话**
   - 打开 Open Design 应用
   - 创建新项目或打开现有项目

2. **获取连接通道**
   - 在对话中告诉 Claude："我要连接 Figma"
   - Claude 会生成一个连接通道 ID（如 `g9qh4r2y`）

3. **在 Figma 中激活连接**
   - 打开 Talk to Figma 插件面板
   - 找到 **Join Channel** 或 **Connect** 按钮
   - 输入 Claude 提供的通道 ID
   - 点击确认连接

4. **验证连接状态**
   - 成功连接后，插件面板会显示 "Connected"
   - Claude 端也会收到连接成功的确认

### 2.2 提取设计 Token

连接成功后，开始提取设计规范：

#### 步骤 1：提取颜色系统

```
用户指令示例：
"提取当前 Figma 文件中的所有颜色规范，包括主色、辅助色、中性色"
```

Claude 会通过 Talk to Figma 插件读取：
- 主色调（Primary colors）
- 语义色（Success / Warning / Danger / Info）
- 中性色（Text / Border / Fill / Background）
- 遮罩色（Mask / Overlay）

#### 步骤 2：提取字体系统

```
用户指令示例：
"提取字体规范，包括字体族、字号、字重、行高"
```

提取内容：
- 字体族（Font family）
- 字号层级（Font size scale）
- 字重（Font weight）
- 行高（Line height）

#### 步骤 3：提取间距与布局

```
用户指令示例：
"提取间距系统和圆角规范"
```

提取内容：
- 间距单位（Spacing unit / 4px grid）
- 圆角层级（Border radius）
- 断点系统（Breakpoints）

#### 步骤 4：提取组件规范

```
用户指令示例：
"提取 Button、Input、Tag 等组件的设计规范"
```

提取内容：
- 组件尺寸（Size variants）
- 颜色状态（Default / Hover / Active / Disabled）
- 间距与内边距

---

## 三、转换为 Claude Design 格式

### 3.1 标准文件结构

提取完成后，需要整理为 Claude Design 标准格式：

```
design-systems/<slug>/
├── manifest.json          ← 机器可读的项目入口（必需）
├── DESIGN.md              ← 设计规范文档（必需）
├── tokens.css             ← CSS 变量文件（必需）
├── components.html        ← 组件展示页面（可选）
├── components.manifest.json ← 组件清单（可选）
├── USAGE.md               ← 使用指南（可选）
├── assets/                ← 品牌资源（可选）
├── fonts/                 ← 字体文件（可选）
├── preview/               ← 预览页面（可选）
└── source/                ← 原始素材（可选）
```

### 3.2 创建 manifest.json

```json
{
  "schemaVersion": "od-design-system-project/v1",
  "id": "your-design-system",
  "name": "Your Design System",
  "category": "Custom",
  "description": "基于 Figma 设计规范提取的设计系统",
  "source": {
    "type": "imported",
    "origin": "Figma"
  },
  "files": {
    "design": "DESIGN.md",
    "tokens": "tokens.css",
    "components": "components.html"
  }
}
```

### 3.3 编写 DESIGN.md

DESIGN.md 是 Claude Design 的核心文档，需包含以下章节：

```markdown
# 设计系统名称

> Category: 分类名称
> 简短描述

## 1. Visual Theme & Atmosphere

视觉主题与氛围描述

## 2. Color Palette & Roles

### Primary
- **主色名称** (`#hex`): 用途描述

### Secondary & Accent
- **辅助色** (`#hex`): 用途描述

### Surface & Background
- **背景色** (`#hex`): 用途描述

### Neutrals & Text
- **文本色** (`#hex`): 用途描述

## 3. Typography Rules

### Font Family
- **Display / headings**: 字体栈
- **Body**: 字体栈
- **Mono**: 字体栈

### Hierarchy
| Role | Font | Size | Weight | Line Height |
|------|------|------|--------|-------------|
| Display | ... | ... | ... | ... |

## 4. Component Stylings

### Buttons
按钮规范描述

### Cards & Containers
卡片规范描述

### Inputs & Forms
输入框规范描述

## 5. Layout Principles

### Spacing System
间距系统描述

### Grid & Container
网格与容器规范

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | ... | ... |

## 7. Do's and Don'ts

### Do
- ✅ 正确的做法

### Don't
- ❌ 避免的做法

## 8. Responsive Behavior

响应式行为描述

## 9. Agent Prompt Guide

给 AI 的提示词指南
```

### 3.4 编写 tokens.css

```css
:root {
  /* Surface */
  --bg: #fafafa;
  --surface: #ffffff;
  --surface-warm: var(--surface);

  /* Foreground */
  --fg: #111111;
  --fg-2: var(--fg);
  --muted: #6b6b6b;
  --meta: var(--muted);

  /* Border */
  --border: #e5e5e5;
  --border-soft: var(--border);

  /* Accent */
  --accent: #2f6feb;
  --accent-on: #ffffff;
  --accent-hover: color-mix(in oklab, var(--accent), black 8%);
  --accent-active: color-mix(in oklab, var(--accent), black 14%);

  /* Semantic */
  --success: #17a34a;
  --warn: #eab308;
  --danger: #dc2626;

  /* Typography */
  --font-display: "Inter", -apple-system, system-ui, sans-serif;
  --font-body: "Inter", -apple-system, system-ui, sans-serif;
  --font-mono: ui-monospace, "JetBrains Mono", monospace;

  /* Type scale */
  --text-xs: 12px;
  --text-sm: 14px;
  --text-base: 16px;
  --text-lg: 20px;
  --text-xl: 24px;
  --text-2xl: 32px;
  --text-3xl: 48px;
  --text-4xl: 64px;

  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-20: 80px;

  /* Radius */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-pill: 9999px;

  /* Elevation */
  --elev-flat: none;
  --elev-ring: 0 0 0 1px var(--border);
  --elev-raised: 0 2px 8px color-mix(in oklab, var(--fg), transparent 92%);

  /* Focus */
  --focus-ring: 0 0 0 3px color-mix(in oklab, var(--accent), transparent 70%);

  /* Motion */
  --motion-fast: 150ms;
  --motion-base: 200ms;
  --ease-standard: cubic-bezier(0.2, 0, 0, 1);

  /* Layout */
  --container-max: 1200px;
  --container-gutter-desktop: 24px;
  --container-gutter-tablet: 16px;
  --container-gutter-phone: 12px;
}
```

### 3.5 创建 components.html

components.html 是设计系统的可视化展示页面，建议包含：

1. **颜色展示**
   - 主色色阶
   - 语义色
   - 中性色（文本/边框/填充/背景）

2. **字体展示**
   - 字体族
   - 字号层级
   - 字重

3. **组件示例**
   - Button（各种类型和尺寸）
   - Input
   - Tag
   - Card

4. **间距展示**
   - 间距单位可视化

5. **设计 Token 参考表**

---

## 四、导入 Open Design

### 4.1 打包 ZIP 文件

将所有文件打包为 ZIP：

```bash
# 进入设计系统目录
cd your-design-system/

# 创建 ZIP（确保包含 index.html 作为入口点）
zip -r design-system.zip \
  manifest.json \
  DESIGN.md \
  tokens.css \
  components.html \
  index.html \
  assets/ \
  fonts/
```

**注意**：ZIP 必须包含 `index.html` 作为入口点文件。

### 4.2 导入 Open Design

1. **打开 Open Design 应用**

2. **进入设计系统导入界面**
   - 点击顶部菜单 **Design System**
   - 选择 **Import** 或 **Upload**

3. **上传 ZIP 文件**
   - 点击 **Upload ZIP** 按钮
   - 选择打包好的 `design-system.zip`
   - 等待上传完成

4. **验证导入结果**
   - 导入成功后，设计系统会出现在列表中
   - 点击预览，检查颜色、字体、组件是否正确显示

### 4.3 激活设计系统

1. 在设计系统列表中找到导入的系统
2. 点击 **Activate** 或 **Set as Default**
3. 确认激活后，该设计系统的 token 和规则会自动应用到当前项目

---

## 五、常见问题排查

### 5.1 Talk to Figma 连接失败

| 问题 | 解决方案 |
|------|---------|
| 插件无法安装 | 检查 Figma 版本，尝试更新到最新版 |
| 连接通道 ID 无效 | 重新向 Claude 请求通道 ID，确保在有效期内使用 |
| 插件显示 "Not connected" | 检查网络连接，重新点击 Join Channel |
| Figma 文件权限不足 | 确保你有该文件的查看/编辑权限 |

### 5.2 提取数据不完整

| 问题 | 解决方案 |
|------|---------|
| 颜色提取不全 | 确保颜色已创建为 Figma Styles（非临时填充） |
| 字体信息缺失 | 检查字体是否已上传到 Figma 字体库 |
| 组件规格不对 | 确认组件已发布到 Team Library |

### 5.3 ZIP 导入失败

| 问题 | 解决方案 |
|------|---------|
| "zip does not contain an HTML file" | 确保 ZIP 根目录包含 `index.html` |
| 设计系统不显示 | 检查 `manifest.json` 格式是否正确 |
| 颜色显示异常 | 确认 `tokens.css` 中的颜色格式正确（hex/rgb） |

### 5.4 设计系统应用后效果不符

| 问题 | 解决方案 |
|------|---------|
| 颜色未生效 | 检查 CSS 变量名是否与 DESIGN.md 描述一致 |
| 字体不对 | 确认字体文件已包含在 ZIP 中或 CDN 可访问 |
| 组件样式错乱 | 检查 `components.html` 中的 CSS 是否完整 |

---

## 六、最佳实践

### 6.1 Talk to Figma 使用最佳实践

参考 [cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) 项目建议：

1. **始终先 `join_channel` 再发送命令**
   - 连接通道是通信的前提，未连接时所有操作都会失败

2. **先用 `get_document_info` 获取文档概览**
   - 了解文档结构后再进行精细操作

3. **修改前用 `get_selection` 确认当前选择**
   - 避免误操作未预期的节点

4. **大规模设计使用 `scan_text_nodes` 的分块参数**
   - 避免一次性读取过多节点导致超时

5. **批量操作优先，文本操作考虑结构关系**
   - 使用 `set_multiple_text_contents` 批量替换文本
   - 组件实例优先保证一致性

### 6.2 Figma 文件组织建议

1. **使用 Figma Styles 管理颜色**
   - 将所有颜色创建为 Color Styles
   - 按语义命名（如 `primary/500`, `text/primary`）

2. **使用 Text Styles 管理字体**
   - 创建层级化的 Text Styles
   - 包含字号、字重、行高信息

3. **组件库规范化**
   - 使用 Variants 管理组件状态
   - 为组件添加清晰的命名规范

### 6.3 设计系统维护

1. **版本管理**
   - 在 `manifest.json` 中维护版本号
   - 重大更新时重新打包 ZIP

2. **文档同步**
   - Figma 设计变更后，及时更新 DESIGN.md
   - 保持 tokens.css 与 Figma Styles 同步

3. **团队协作**
   - 将设计系统文件纳入版本控制
   - 团队成员共享同一套设计规范

---

## 七、参考资源

### 官方资源

| 资源 | 链接 |
|:---|:---|
| **Talk to Figma MCP 项目** | https://github.com/grab/cursor-talk-to-figma-mcp |
| **Figma 社区插件** | https://www.figma.com/community/plugin/1485687494525374295/cursor-talk-to-figma-mcp-plugin |
| **Figma 官方文档** | https://help.figma.com/ |
| **Open Design 文档** | 见应用内 Help 菜单 |
| **Claude Design 规范** | 见 Open Design 设计系统目录 |

### MCP 提示模板

cursor-talk-to-figma-mcp 项目提供以下提示模板：

- `design_strategy` — Figma 设计最佳实践
- `read_design_strategy` — 读取设计最佳实践
- `text_replacement_strategy` — 文本替换系统化方法
- `annotation_conversion_strategy` — 手动标注转原生标注
- `swap_overrides_instances` — 组件实例覆盖转移
- `reaction_to_connector_strategy` — 原型反应转连接器

---

> 本文档基于实际项目经验整理，如有更新请以官方文档为准。
>
> **项目出处**: [cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) by [grab](https://github.com/grab) (MIT License)

## Provenance

Formalized by Open Design from candidate 50346cd3-f2a7-40da-80b5-ccb802fc5eb4.
