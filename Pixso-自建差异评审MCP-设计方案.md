# Pixso 自建 MCP Server 设计方案 —— UI 设计转代码与差异归因(早期设计 v2.2)

> **文档定位**:本文是**早期方案设计**,不含完整代码实现。当前评估环境无法访问企业团队资源(无 OpenAPI 应用凭据、无真实文件数据、出网受限),凡涉及真实接口行为的结论均标注**「待验证」**,并给出可执行验证计划(§10)。
>
> **v2 变更(开发视角优先)**:应开发侧诉求,方案重心从"差异评审工具"升级为**"设计转代码 → 渲染比对 → 差异归因"闭环**。明确回答四件事:① 元素**样式/布局**如何获取;② agent 如何据**完整页面结构**生成前端 UI;③ 生成的 UI 与设计**是否一致/相仿**如何判定;④ 不一样时**哪里不一样**如何归因。设计侧仅要求评审,复用同一套 diff 能力,不单独建栈。
>
> **v2.2 变更(开发工作流重构)**:§2.1 重构为**开发四步工作流全景(W1 取设计稿 → W2 定结构+出文档 → W3 编码+比对迭代 → W4 自动化测试)**,明确三个人工 gate(Gate A 层级确认 / Gate B 文档+计划评审 / Gate C 每轮 diff 评审)与产物(确认版 IR、UI 设计文档、实施计划、测试报告);原技术闭环降为 W3 的内部引擎(§2.1.4);新增 §2.8 自动化测试集成(W4)。
>
> **前置阅读**:《[Pixso-UI差异评审-可行性分析与架构建议.md](./Pixso-UI差异评审-可行性分析与架构建议.md)》(背景、可行性矩阵与结论)。

---

## 0. 一句话结论

不依赖 Pixso 官方 MCP(需全功能/研发席位,viewer + 企业 SSO 场景不可用),**自建 MCP Server**,以**企业 OpenAPI 应用凭据(client_id/secret)**为统一、合规、不占个人席位的数据通道。对开发侧提供三件核心能力:

1. **结构提取**:把 Pixso 页面归一化为**设计规范 IR**(完整页面结构 + 每个元素的样式/布局),供 agent 生成前端代码;
2. **生成辅助**:MCP 只供数据(IR + 设计稿渲染图),**代码由 agent 生成**,IR 提供 IR→CSS 映射线索;
3. **差异归因**:对"设计稿渲染图 vs 生成 UI 截图"做像素 diff + **区域→元素映射 + 样式级归因**(位置偏移/尺寸/颜色/文本),输出**像不像**的判定与**差在哪**的清单,支撑"生成→比对→修复"收敛闭环。

设计侧评审(版本对比/组件库对比)复用 `pixso_visual_diff` / `pixso_diff_versions` / `pixso_structural_diff`。

---

## 1. 需求与角色(开发优先)

| 角色 | 诉求 | 对应能力 | 优先级 |
|---|---|---|---|
| **研发** | 关注元素**样式/布局**;要 agent 从**完整页面结构**生成前端 UI;要知道生成结果与设计**是否一致/相仿**;不一样时要能**分析差在哪** | 结构提取(IR)+ 生成辅助 + 差异归因闭环 | **P0(本方案核心)** |
| 设计 | 仅要求评审(版本对比、组件库一致性) | 复用 visual_diff / diff_versions / structural_diff | P2(顺带支持) |

**约束不变**:官方 Pixso MCP 需全功能/研发席位,viewer + SSO 研发场景不可用;合规底线上**不逆向 Web 内部接口**,只用公开 OpenAPI;企业可能为 SaaS 企业版或私有化部署。

**研发诉求拆解 → 方案落点**

| 诉求 | 落点章节 |
|---|---|
| 元素样式/布局如何拿到 | §2.2 设计规范 IR |
| agent 能否从完整页面结构生成前端 UI | §2.3 生成流程 + IR→CSS 映射 |
| 生成 UI 是否与设计一致/相仿 | §2.6 相似度判定与收敛准则 |
| 不一样时如何分析差在哪 | §2.5 差异归因算法 |
| 开发四步工作流(取稿→定结构→编码→测试)如何走 | §2.1 工作流全景(W1–W4)+ 三个 gate |
| 前端自动化测试如何验证 UI/UX 符合预期 | §2.8 自动化测试集成(W4) |

---

## 2. 开发优先:设计 → 代码 → 比对 → 归因 闭环(核心)

### 2.1 开发工作流全景:从设计稿到可测试 UI(四步)

> 本节是**主线视角**:开发把一次 UI 开发拆成四步 W1–W4,每步标注「开发在做什么 / MCP 供什么 / agent 做什么 / 产出物 / 人工 gate」。§2.2–§2.7 的技术闭环是 **W3 的内部引擎**(§2.1.4);W1/W2/W4 所需的新增能力与产物在 §2.1.1–§2.1.3 与 §2.8 展开。

| 步骤 | 开发在做什么 | MCP 提供 | agent 职责 | 产出物 | 人工 gate |
|---|---|---|---|---|---|
| **W1 取设计稿**(可选) | 给出设计文档链接 + 指定具体稿子;若之前已下载则复用本地图 | 链接→`file_key` 解析;`pixso_export_render` 导出 svg/png/webp;**本地资产缓存**(按 version/content_hash 幂等,命中即跳过) | 解析链接、命中缓存则免导出 | 本地设计稿渲染图(svg/png)+ `file_key`/`page` 上下文 | — |
| **W2 定结构 + 出文档** | 确认元素**样式/布局/层级**;**层级需结合业务由开发确认**;评审文档与计划 | `pixso_get_page_structure`→IR;`pixso_infer_hierarchy`→归纳层级(§2.2.1);`pixso_get_element_spec`;`pixso_get_library` | 生成 **UI 设计文档**(元素清单/样式表/布局层级树/设计 token)+ **实施计划**(组件拆分/技术选型/任务分解/验收标准) | **UI 设计文档 + 实施计划**;**确认版 IR**(落盘) | ★ **Gate A** 层级确认(开发+业务);★ **Gate B** 文档+计划评审 |
| **W3 编码 + 比对迭代** | agent 据**确认版**文档编码;开发不断比对生成结果与 UI 设计文档并调整 | 确认版 IR 供编码;`pixso_export_render`(图 A)vs 生成截图(图 B);`pixso_visual_diff`/`pixso_diff_analyze` 归因 | 据确认 IR 生成前端代码;跑比对+归因;按开发反馈改代码 | 前端代码 + 每轮比对/归因报告(版本可追溯) | ★ **Gate C** 开发评审每轮 diff,决定继续/收敛 |
| **W4 自动化测试** | 前端自动化测试 UI/UX 是否符合预期 | 确认版 IR + 设计渲染图作为**测试基线/oracle**;diff 引擎可被 CI/测试脚本调用 | 把视觉回归 + 结构断言接入测试管线(Playwright 等) | 测试报告(视觉回归 + 结构/UX/a11y) | 开发 review 测试报告后放行 |

**三个 gate 是本工作流与"全自动闭环"的关键区别**:W2 的层级确认(Gate A)与文档评审(Gate B)是**前置人工决策**,W3 的每轮 diff 评审(Gate C)是**开发主导的迭代**,而非 §2.6 那种纯自动收敛。自动归因/收敛在 W3 内作**辅助**,最终判据在开发。

#### 2.1.1 W1 新增:本地资产缓存与链接解析

- **链接→file_key**:Pixso 文件 URL 含 `file_key`(及可能的 page 参数),agent 侧解析或经 `pixso_list_files`/`pixso_get_file_info` 校验;无需新端点。
- **本地缓存**:导出产物按 `file_key + version/content_hash + node_id + format` 落盘缓存;**命中即复用**,呼应"可能之前已经下载了"。支持**直接导入本地已下载文件**,跳过导出。
- 目的:避免重复导出、降低 QPS 占用、让 W1 可离线/可重入。

#### 2.1.2 W2 新增:确认版 IR 落盘(单一事实源)

- Gate A 通过后,把**确认后的层级 + 样式/布局**固化为 `confirmed IR`,落盘为本地 JSON(建议 `ir/<file_key>/<page_id>.confirmed.json`,带 `schemaVersion`/`confirmedAt`/`confirmedBy`)。
- W3 编码与 W4 断言**只消费 confirmed IR**,不再重新归纳(避免层级漂移),也不强依赖 API 在线。
- 这是"开发结合业务确认层级"的落地:归纳只是候选,确认后的 IR 才是事实源。

#### 2.1.3 W2 新增:两个评审产物

- **UI 设计文档**(人可读规格,由 confirmed IR 渲染 + 设计 token 提取):页面/画板清单、元素清单(name/type/bbox)、样式表(颜色/字体/圆角/间距/阴影)、**确认后的布局层级树**、设计 token(色板/字号阶梯/间距阶梯)、组件库映射(哪些是组件实例)、可选尺寸/间距标注。
- **实施计划**(开发评审用):组件拆分树(聚合为哪些组件/复用现有)、技术栈与文件结构约定、任务分解与依赖顺序、工作量粗估、还原风险点、**验收标准(直接对应 W4 测试)**。
- 两者由 **agent 生成**、MCP 只供数据(IR/library/渲染图);开发在 Gate B 评审确认后才进入 W3。

#### 2.1.4 W3 内部引擎:端到端技术闭环

```
 ① 设计数据提取          ② 前端生成            ③ 渲染比对            ④ 归因分析 + 修复
┌───────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐
│ get_page_structure │→ │ agent 生成        │→ │ 设计稿渲染图 vs    │→ │ diff_analyze       │
│ → 设计规范 IR      │  │ React/HTML+CSS   │  │ 生成 UI 截图       │  │ 区域→元素映射      │
│ (结构+样式+布局)   │  │ (消费 IR)        │  │ + visual_diff      │  │ + 样式级 diff       │
└───────────────────┘  └──────────────────┘  └──────────────────┘  └─────────┬─────────┘
       MCP                    agent 本身                本地渲染/手动截图          │ 未收敛
                                                                              └──◄── 回到 ② 修复
```

| 阶段 | 执行方 | 输入 | 输出 |
|---|---|---|---|
| ① 设计数据提取 | **MCP** | `file_key` / `page_id` | 设计规范 IR(§2.2,扁平稿按 §2.2.1 归纳层级)+ 设计稿渲染图 |
| ② 前端生成 | **agent**(LLM) | IR + 渲染图(可选)+ 技术栈约定 | React/HTML+CSS 代码 |
| ③ 渲染比对 | **MCP + 本地** | 设计稿渲染图 A、生成 UI 截图 B | 像素 diff + 热力图 |
| ④ 归因 + 修复 | **MCP + agent** | A、B、IR | 结构化差异清单 → agent 改代码 → 回 ③ |

> **职责边界**:MCP **不生成代码**,只供"结构数据(IR)+ 参照图 + diff 归因 + 测试基线";代码生成、文档/计划撰写是 agent(LLM)的职责;层级确认(Gate A/B)与每轮判据(Gate C)在开发。IR 是各方的契约。

### 2.2 设计规范 IR(中间表示)—— 回答"元素样式/布局如何拿到"

**为什么需要 IR**:Pixso 原生返回结构未确认(`/v1/file/content` 待验证),且各端点字段不一。MCP 的职责是把 Pixso 数据**归一化**为一份 agent 可直接消费、框架无关的**设计规范 IR**。IR 是"结构提取层"的输出、"前端生成"的输入。

**IR schema(示例:登录页局部)**

```jsonc
{
  "schemaVersion": "1.0",
  "source": { "fileKey": "abc123", "fileName": "登录页 v2", "pageId": "0:0", "pageName": "登录" },
  "canvas": { "width": 375, "height": 812, "background": "#FFFFFF" },
  "tree": [
    {
      "nodeId": "0:1", "name": "登录卡片", "type": "FRAME",
      "bbox": { "x": 16, "y": 120, "width": 343, "height": 320 },
      "layout": { "mode": "vertical", "gap": 16, "padding": [24, 24, 24, 24] },
      "style": {
        "fills": [{ "type": "SOLID", "color": "#FFFFFF", "opacity": 1 }],
        "strokes": [], "cornerRadius": 12, "opacity": 1, "effects": []
      },
      "text": null,
      "children": [
        { "nodeId": "0:2", "name": "标题", "type": "TEXT",
          "bbox": { "x": 24, "y": 24, "width": 120, "height": 28 },
          "text": { "content": "账号登录", "fontFamily": "PingFang SC", "fontSize": 20,
                    "fontWeight": 600, "color": "#1F2329", "textAlign": "left", "lineHeight": 28 } },
        { "nodeId": "0:5", "name": "登录按钮", "type": "FRAME",
          "bbox": { "x": 24, "y": 144, "width": 295, "height": 44 },
          "layout": { "mode": "horizontal", "gap": 0, "padding": [0, 0, 0, 0] },
          "style": { "fills": [{ "type": "SOLID", "color": "#1677FF" }], "cornerRadius": 8 },
          "children": [
            { "nodeId": "0:6", "name": "按钮文字", "type": "TEXT",
              "bbox": { "x": 127, "y": 12, "width": 40, "height": 20 },
              "text": { "content": "登录", "fontSize": 16, "fontWeight": 500, "color": "#FFFFFF" } }
          ] }
      ]
    }
  ]
}
```

**IR 字段语义**(覆盖研发最关心的"样式 + 布局")

| 字段组 | 字段 | 说明 |
|---|---|---|
| 标识 | `nodeId` `name` `type` | 节点 id、图层名、类型(FRAME/TEXT/RECTANGLE/COMPONENT/GROUP…) |
| **布局** | `bbox{x,y,width,height}` | 元素位置与尺寸(画布坐标) |
| **布局** | `layout{mode,gap,padding}` | auto-layout:方向(horizontal/vertical)、间距、内边距 |
| **样式** | `style.fills[]` | 填充(纯色/渐变),含 color/opacity |
| **样式** | `style.strokes[]` `cornerRadius` | 描边、圆角 |
| **样式** | `style.opacity` `effects[]` | 透明度、阴影/模糊 |
| 文本 | `text{content,fontFamily,fontSize,fontWeight,color,textAlign,lineHeight}` | 文本内容与字体样式 |
| 递归 | `children[]` | 子节点,构成完整页面结构树 |

**IR 字段 ← Pixso 数据来源映射**(决定可行性,**均待 spike 验证**)

| IR 字段 | 可能的 Pixso 来源 | 验证状态 |
|---|---|---|
| `bbox` / `layout` | `/v1/file/content` 节点几何 / auto-layout | ⚠️ 待验证(内容结构未确认) |
| `style.fills` | `/v1/file/library` 的 `meta.fillPaints`(已确认存在)/ content JSON | ⚠️ library 确认有,粒度待验证 |
| `text.*` | content JSON 文本节点 | ⚠️ 待验证 |
| `nodeId` / `component_key` | `/v1/file/library`(`node_id`/`component_key` 已确认) | ✅ 字段存在,映射待验证 |
| 参照渲染图 | `canvas_url`(library 已确认)/ `/v1/file/export` | ⚠️ 可访问性待验证 |

> **关键判断**:IR 的完备度取决于 `/v1/file/content` 能否返回**图层树 JSON**(含节点几何/填充/文本/auto-layout)。这是 spike **第一优先**验证项(§10);拿不到则走 §2.7 的"图 + 视觉"降级。

#### 2.2.1 从扁平图层到开发层级:层级结构归纳

**问题**:设计师给的设计稿**往往不是开发期望的层级**。常见两种情况:① 设计师未用 auto-layout/分组,所有图层**扁平并列**(绝对定位铺在画布上);② 设计师按**视觉图层**分组(背景层/文字层/图片层并列),而非按**语义组件**。而开发需要的是**有语义的组件层级**——例如"一个标题 + 一个图像显示区 + 几个 label"应被聚合为一个"卡片"整体,但设计稿里它们是并列兄弟节点。若 IR 直接照搬扁平图层,agent 会生成扁平、不可复用、不符合开发习惯的代码。**因此 IR 层必须能把扁平图层列表"归纳"成适合开发的嵌套树。**

**归纳信号**(多信号融合,不依赖单一判据)

| 信号 | 说明 | 典型用途 |
|---|---|---|
| 几何包含 | A 的 bbox 完全包含 B | B 归属 A(卡片含内容) |
| 空间邻近 | 节点彼此靠近(格式塔邻近原则) | 同一区块 |
| 对齐 | 共享 x/y(左对齐/顶对齐)、同宽/同高 | 同一行/列/组 |
| 间距一致性 | 一组节点间距相等 | 列表/分组(auto-layout 强信号) |
| 视觉重复 | 同类型/同尺寸/同样式、规律排布 | 组件实例(列表里的每张卡片) |
| 语义提示 | 节点名("标题"/"btn")、文本内容、位置(顶部=header) | 区块命名与微调 |
| Z-order | 设计稿图层顺序 | 背景在前、前景在后;辅助包含判断 |

**算法流程**(确定性、可测试)

```
输入:扁平节点列表(bbox, type, style, text, name, z-order)
 Step 0 预处理
   · 过滤不可见 / 零尺寸 / 画布外节点
   · 识别背景:bbox≈画布 或 面积>80% 且纯色填充 → 标为根容器
   · 坐标归一(相对页面原点)
 Step 1 空间聚类(主分组)
   · 投影法:节点投影到 y 轴找空隙(gap>阈值)→ 切水平带;
     带内再投影到 x 轴找空隙 → 切列
   · gapThreshold 自适应(如带内相邻节点中位间距 ×1.5)或固定值
   · 不规则布局补充距离聚类(DBSCAN,距离=bbox 间隙)
   → 输出初始区块候选
 Step 2 包含关系修正
   · A 包含 B 且 B 非背景 → B 设为 A 子节点(递归,支持多层嵌套)
   · 部分重叠(文字压图):按类型/面积占比判定(文字设为图的子节点,
     或保留兄弟并标注 overlay)
 Step 3 重复检测(组件归纳)★
   · 分组键 ≈ (type, 取整 w/h, fills, cornerRadius, fontSize, fontWeight)
   · 组内检查规律排布 + 等间距(gap 方差 < 阈值)
   · 命中 ≥2 → 标记为组件实例,抽取公共模板,赋虚拟 componentKey
     (如 5 张同尺寸卡片等间距 → 归纳出 Card,每张为实例)
 Step 4 语义命名(可选,规则优先)
   · 名称关键词(标题/头部/卡片/btn)直接沿用;区块内最大文本 → "标题";
     最上区块 → header,最下 → footer
   · method=llm:agent 结合节点 + 渲染图给语义名并微调分组
 Step 5 输出嵌套 IR
   · 每个区块 → FRAME/GROUP 节点(标 inferred=true)
   · 每个分组决策标 groupBasis + confidence
   · 低置信分组标 needsReview,待确认
```

**可解释性与置信度**

- 每个分组决策输出 `{groupBasis: proximity|alignment|repetition|containment|semantic, confidence: 0–1}`,避免"黑箱层级";
- 置信度规则:**重复检测命中 / 投影空隙边界清晰 = 高**;邻近聚类 / 包含关系 = 中;**语义猜测 / 模糊重叠 = 低**;
- 低置信分组标 `needsReview: true`,提示研发/agent 确认,而非强行套用。

**两种模式**

| 模式 | 触发 | 特点 | 适用 |
|---|---|---|---|
| **自动(geometric)** | 默认 | 纯算法(投影+包含+重复),确定性、可测试、可复现 | 多数场景,首选 |
| **LLM 辅助** | `method=llm` | agent 结合视觉+结构命名与微调,更智能但确定性弱 | 复杂/不规则布局、语义命名 |

**人在回路与设计规约协同**

- **研发可覆盖**:归纳只是候选,研发/agent 可手动调整树(拆分/合并/移动节点);**确认即固化为"确认版 IR"并落盘,作为 W3 编码/W4 断言的单一事实源(§2.1.2)**;调整结果可回流为规约;
- **推荐设计规约**:提示设计师尽量用 auto-layout/分组/规范命名——**设计稿本身有层级时,IR 直接沿用原始层级、无需归纳**(归纳只是扁平稿的兜底);
- **回流设计师**:归纳结果(如"这 5 个节点可归为一个 Card 组件")可反馈给设计师,推动设计侧规范化,从源头减少扁平稿。

**输出**:嵌套 IR(节点可带 `inferred` / `groupBasis` / `confidence` / `componentTemplate`)+ 归纳报告(找到的分组列表、依据、置信度、低对待确认清单)。

### 2.3 IR → 前端生成 —— 回答"agent 能否从完整页面结构生成前端 UI"

**能,且 IR 正是为此设计**。MCP 产出 IR 后,agent 据此生成代码:

- **框架无关**:IR 只描述结构与样式,agent 按目标技术栈(React/Vue/原生 HTML+CSS)生成;
- **结构 → 组件**:重复出现的同构节点(如列表项)由 agent 抽为可复用组件;
- **auto-layout → flex**:`layout.mode/gap/padding` 直接映射 flex 布局;
- **颜色 → token**:重复出现的颜色由 agent 抽为 design token / CSS 变量。

**IR → CSS/前端 映射表**(作为 agent 生成的提示线索,降低幻觉)

| IR 字段 | 前端/CSS 映射 | 说明 |
|---|---|---|
| `bbox` | `position` + `width/height`,或作为 flex 子项 | 绝对定位 vs 布局流,由 agent 判断 |
| `layout.mode=horizontal/vertical` | `display:flex; flex-direction:row/column` | auto-layout 核心映射 |
| `layout.gap` / `layout.padding` | `gap` / `padding` | |
| `style.fills[SOLID].color` | `background-color` | |
| `style.cornerRadius` | `border-radius` | |
| `style.strokes` | `border` | |
| `style.opacity` | `opacity` | |
| `style.effects`(shadow) | `box-shadow` | |
| `text.fontSize/fontWeight` | `font-size` / `font-weight` | |
| `text.color` / `textAlign` / `lineHeight` | `color` / `text-align` / `line-height` | |

**生成输入给 agent 的上下文**:`pixso_get_page_structure` 返回 IR(可附 IR→CSS 映射表说明)+ `pixso_export_render` 返回的设计稿渲染图(供视觉核对)。agent 同时拿到"结构化数据 + 参照图",生成准确度高于仅凭截图。

### 2.4 渲染与比对

| 图 | 来源 | 说明 |
|---|---|---|
| **设计稿渲染图 A** | OpenAPI `export` / `canvas_url` / `download_static`(待验证);兜底:设计手动导出 | 作为"真值"参照 |
| **生成 UI 截图 B** | 本地 headless 浏览器(playwright/puppeteer,研发环境)渲染生成代码后截图;兜底:研发手动截图 | 与 A 同视口尺寸 |

**尺寸归一化**:A/B 画布尺寸或 DPI 不一致时,按 DPI 比例缩放或最近邻重采样(默认开,可关);重采样会引入噪声,建议同时调大 diff 阈值。

### 2.5 差异归因算法(`pixso_diff_analyze`)—— 回答"不一样时如何分析差在哪"

在基础像素 diff 之上增加**归因**,输出"差在哪、差多少、属于哪个元素":

```
输入:设计稿渲染图 A、生成 UI 截图 B、设计规范 IR(可选)
 1. 归一化:A/B 尺寸/DPI 对齐
 2. 像素 diff:单通道 maxΔ > threshold → 差异 mask
 3. 热区聚类:按行带分组(gapTol 合并)→ 区域列表 [{x,y,w,h,像素数}]
 4. 元素映射(有 IR 时):每个区域与 IR 元素 bbox 求 IoU/包含关系
      → 命中则关联 {nodeId, name, type};未命中标记 orphan
 5. 样式级 diff(逐区域):
      · 颜色:区域在 A/B 的平均色 → 通道差 / CIE ΔE
      · 位置:A 区域为模板,在 B 邻域 ±W 窗内做归一化互相关(NCC)
            → 最佳偏移 (dx,dy) 与置信度;峰值显著 → 位置偏移
      · 尺寸:A/B 元素 bbox 尺寸对比(有 IR)或区域跨度对比
      · 文本:标记"文本差异待确认"(需 OCR/视觉,本期纯 JS 不做,交 agent 视觉核对)
 6. 输出:结构化差异清单(§2.5.1)+ 人类可读表
```

**2.5.1 归因输出示例**

```jsonc
{
  "summary": { "verdict": "部分相仿", "diffRatio": 0.023, "ssim": 0.958,
               "regionCount": 3, "majorRegions": 1, "mediumRegions": 2 },
  "regions": [
    { "id": 1, "bbox": { "x": 24, "y": 144, "width": 295, "height": 44 },
      "severity": "major",
      "element": { "nodeId": "0:5", "name": "登录按钮", "type": "FRAME" },
      "diffs": [
        { "type": "color", "designAvg": "#1677FF", "implAvg": "#3B82F6", "deltaE": 14.2 },
        { "type": "position", "dx": 0, "dy": 3, "confidence": 0.72 }
      ] },
    { "id": 2, "bbox": { "x": 48, "y": 18, "width": 80, "height": 20 },
      "severity": "medium",
      "element": { "nodeId": "0:2", "name": "标题", "type": "TEXT" },
      "diffs": [ { "type": "color", "designAvg": "#1F2329", "implAvg": "#374151", "deltaE": 8.1 } ] }
  ]
}
```

> 研发拿到这份清单即可精准定位:"登录按钮颜色偏了(ΔE 14.2)、下移 3px;标题颜色偏灰"。agent 可据此自动修复。

**性能与边界**:NCC 模板匹配限制在区域邻域小窗内(避免全图搜索);区域数量设上限(如 top 50);无 IR 时跳过元素映射,区域仅含几何 + 颜色/位置信息。

### 2.6 相似度判定与收敛准则 —— 回答"是否一致/相仿"

**指标分层**

| 层 | 指标 | 说明 |
|---|---|---|
| 像素级 | `diffRatio`(差异像素占比)、`SSIM`(结构相似度) | 整体接近度 |
| 结构级 | 元素数差异、布局树编辑距离(有 IR 时) | 结构是否同构 |
| 语义级 | 文本内容一致、色板一致 | 内容/品牌一致性 |

**判定分级**(区域 severity:区域面积占画布 >2% 为 major,0.5%–2% 为 medium,<0.5% 为 minor)

| 判定 | 像素条件 | 结构条件 | 含义 |
|---|---|---|---|
| **完全一致** | diffRatio < 0.1% 且 SSIM > 0.999 | 元素树同构 | 像素级一致 |
| **高度相仿** | diffRatio < 1% 且无 major 区域 | 元素数差 ≤ 2 | 仅抗锯齿/微差 |
| **部分相仿** | diffRatio < 5% 或存在 medium 区域 | 部分元素样式差异 | 个别元素不同 |
| **显著差异** | diffRatio ≥ 5% 或存在 major 区域 | 元素缺失/新增 | 布局/内容级差异 |

**收敛准则(W3 迭代的辅助,非主循环)**

> 在开发工作流(§2.1)中,W3 是**开发主导的迭代**(Gate C):每轮 diff 报告是开发判断"继续调整/收敛"的依据。下面的自动收敛只作**辅助证据**,避免无效循环,最终判据在开发。

- 目标判定:**高度相仿及以上,且无 major 区域**;
- 辅助循环:`diff_analyze` → agent 修复 → 重渲染 → 重 diff,最多 N 轮(建议 5);若开发在 Gate C 已判收敛则立即终止;
- 每轮记录 diffRatio 增量;若连续 2 轮增量 < 0.1% 仍未达标 → 升级人工介入(避免无效循环)。

### 2.7 结构数据不可用时的降级("图 + 视觉"模式)

**触发**:`/v1/file/content` 无法返回图层树 JSON,或缺节点几何/填充/文本。

**降级方案**:

| 环节 | 结构模式(IR 可用) | 降级模式(仅图) |
|---|---|---|
| 生成 | agent 消费 IR(精确坐标/样式) | agent 直接看设计稿渲染图(视觉能力)生成代码 |
| 比对 | 像素 diff + 归因 | 像素 diff(仍可用) |
| 归因 | 区域→元素映射 + 样式级 diff | 仅区域几何 + 颜色/位置,**无元素命名** |

> 该降级保证:**无论 OpenAPI 结构数据是否可得,闭环都可用**;差别仅在归因报告是否带元素语义。这使方案不被单一 OpenAPI 能力卡死。

### 2.8 自动化测试集成(W4)—— 回答"前端自动化测试如何验证 UI/UX 符合预期"

> W4 相对原"闭环"是**全新环节**:把比对能力接入前端测试管线,让"是否还原设计稿"成为可重复执行的测试,而非一次性人工核对。

**分工**:MCP 提供**测试基线/oracle**(confirmed IR + 设计渲染图 + 设计 token + diff 引擎);**测试执行与断言**由前端测试工具链(Playwright / Vitest / CI 等)承担。

| 测试类型 | MCP 提供 | 前端工具链负责 |
|---|---|---|
| **视觉回归** | 设计渲染图(图 A)+ `visual_diff`/`diff_analyze`(阈值/SSIM/ΔE) | 截图生成 UI(图 B)、触发 diff、断言 diffRatio/SSIM 达标 |
| **结构断言** | confirmed IR(元素树/关键 bbox/样式 token) | 断言生成 DOM 组件树同构、关键元素存在、计算样式与 IR 一致 |
| **UX/a11y 基线** | 设计 token(色板/对比度/字号阶梯) | 对比度/语义标签/响应式断点检查(部分超出 MCP 范畴) |

**关键设计点**:

- **confirmed IR 作 oracle**:W4 断言只认 confirmed IR(§2.1.2),保证"预期"与 W3 编码"依据"一致,避免断言随重新归纳漂移。
- **diff 引擎可被 CI 调用**:`pixso_diff_analyze` 现走 MCP stdio;要被测试脚本调用,需 (a) 测试 harness 直接讲 JSON-RPC/MCP,或 (b) 提供薄 CLI/可编程模块封装比对逻辑。这是 W4 对工具面的新增要求(见 §6)。
- **基线管理**:设计渲染图与 confirmed IR 落盘为测试基线产物(带 version/content_hash),支持增量比对与回归追踪。
- **验收标准闭环**:实施计划(W2,§2.1.3)中的"验收标准"直接对应 W4 测试用例,形成"计划→测试"闭环。

---

## 3. 总体架构

```
┌────────────────────────────────────────────────────────────┐
│  AI agent(DSH / Claude / Cursor)—— 代码生成 + 修复循环      │
└───────▲──────────────────────────────────────▼─────────────┘
        │ MCP:IR / 渲染图 / diff 归因报告           │ MCP:工具调用
┌───────┴──────────────────────────────────────▲─────────────┐
│                  自建 Pixso MCP Server                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ 设计数据提取层 │→ │ 设计规范 IR   │→ │ diff 与归因引擎    │  │
│  │ (OpenAPI 客户端│  │  归一化      │  │ 像素diff+区域→元素 │  │
│  │  + token 管理)│  │ (IR schema) │  │ +样式级diff+判定   │  │
│  └──────┬───────┘  └──────────────┘  └─────────▲────────┘  │
│         │                                 生成图截图        │
│         ▼                                 ┌────────────────┐│
│  ┌──────────────┐                         │  渲染比对层     ││
│  │ L1 OpenAPI   │                         │ (尺寸归一化)   ││
│  │ L2 本地文件   │                         └────────────────┘│
│  │ L3 Web(默认关)│                                           │
│  └──────────────┘                                           │
└────────────────────────────────────────────────────────────┘
        ▲
   Pixso 企业 OpenAPI(api.pixso.cn / openapi.pixso.cn / 私有化域名)
```

**分层职责**

| 层 | 职责 | 关键点 |
|---|---|---|
| 传输层 | stdio(本地)/ streamable HTTP(远程) | stdio 零依赖首选 |
| 设计数据提取层 | 调 OpenAPI 取结构/渲染图,归一化为 IR | client_credentials;token 缓存 |
| IR 归一化 | 把 Pixso 原生数据映射为 §2.2 IR | 字段缺失则降级标注 |
| diff 与归因引擎 | 像素 diff + 区域→元素 + 样式级 diff + 判定 | 纯 JS;NCC 局部窗 |
| 渲染比对层 | A/B 尺寸归一化 | DPI/重采样 |

---

## 4. 数据源分层与降级链

| 层级 | 数据源 | 凭据 | 定位 |
|---|---|---|---|
| **L1** | 企业 OpenAPI | client_id/secret(应用级) | **主通道**,不占个人席位 |
| **L2** | 本地文件 / URL 图片 | 无 | **兜底**,设计导出图 vs 生成截图 |
| **L3** | Web 内部接口适配器 | 逆向 | **应急 spike**,默认关闭,不进生产 |

**降级链**:

```
结构提取:content JSON(L1)→ 缺字段则 IR 降级 → 不可得则"图+视觉"模式(§2.7)
取渲染图:export(L1)→ download_static(L1)→ canvas_url(L1)→ 设计手动导出(L2)
比对:生成截图(本地渲染)→ 兜底手动截图(L2)
```

> L1 失败不阻塞闭环,总能落到 L2;L3 仅 spike 阶段、经明确授权临时启用。

---

## 5. OpenAPI 能力盘点(公开文档,标注验证状态)

> 来源:[Pixso 开发者文档(中)](https://pixso.net/developer/zh/open-api/README.html) / [英](https://pixso.net/developer/en/open-api/README.html)。✅=文档确认存在;⚠️=细节待验证。

### 5.1 认证与通用约定

| 项 | 内容 | 状态 |
|---|---|---|
| 凭据 | 企业后台 → OpenAPI 管理 → 应用详情 → `client_id`/`client_secret` | ✅(入口是否存在于企业版/私有化 **待验证**) |
| Token 端点 | `POST /api/oauth/oauth/token`,`multipart/form-data` | ✅ |
| 请求体 | `grant_type=client_credentials`(固定)、`scope`、`client_id`、`client_secret` | ✅ |
| 返回 | `{access_token: JWT, expires_in: 1800, scope, token_type: bearer}` | ✅ |
| Auth 域名 | SaaS `https://api.pixso.cn`(EN `.net`);BoardMix `api.boardmix.cn/.net` | ✅ |
| API 域名 | `https://openapi.pixso.cn`(EN `.net`);私有化 `{内部域名}` + `{域名}/openapi` | ✅ |
| 响应约定 | `{code, msg, data}`;`code != 0 && != 200` 失败;`Authorization: Bearer {token}` | ✅ |

### 5.2 与"结构提取 + 差异归因"相关端点

| 端点 | 方法 | 用途 | 相关性 | 状态 |
|---|---|---|---|---|
| `/v1/file/query` | GET | 列目录文件 | 定位文件 | ✅ |
| `/v1/file?file_key=` | GET | 文件信息 | 元数据 | ✅ |
| **`/v1/file/content?file_key=&type=`** | GET | **文件内容(图层树?)** | **IR 结构提取核心** | ⚠️ **返回结构未确认(P0 第一优先)** |
| `/v1/file/version/download?file_key=&id=&type=` | GET | 下载版本 | 版本对比 | ✅(type:1 自动/2 手动/3 修改自动/4 离线) |
| `/v1/file/download/static` | POST | 静态资源 | 取渲染图兜底 | ⚠️ 参数待确认 |
| **`/v1/file/export`** | POST | **导出渲染图** | **取图首选** | ⚠️ 参数未确认 |
| **`/v1/file/library?file_key=`** | GET | **组件元数据** | **fillPaints/node_id/component_key/canvas_url** | ✅ 字段存在,粒度待验证 |
| `/v1/staff?name=` | GET | 成员查询 | 辅助 | ✅ |
| `/v1/team`、`/v1/team/folder/list` | GET | 团队/目录 | 辅助定位 | ✅ |

### 5.3 关键未知项(spike 必验,见 §10)

1. **`/v1/file/content` 是否返回图层树 JSON**(含节点 bbox/fills/text/auto-layout)——**决定 IR 结构路线成败**。
2. **`/v1/file/export` 参数与产物**(能否直接出 PNG)——决定视觉比对取图路径。
3. **`canvas_url` 可访问性**(library 字段)——渲染图备选来源。
4. **节点级(画板/图层)粒度**——公开文档未见,若无则文件级/页面级。

---

## 6. MCP 工具面设计(按开发优先分组)

> 统一约定:成功 `{content:[{type:"text"|"image",...}]}`;失败 `{content:[{type:"text"}], isError:true}` 且消息可读;未确认端点**返回原始响应 + 落盘路径**,让 agent/用户判断。★ = 开发核心路径。

### A. 连接与探索(2)

| 工具 | 输入 | 输出 | 说明 |
|---|---|---|---|
| `pixso_status` | 无 | 配置 + token 状态 | 首先调用,验证 env/域名/凭据 |
| `pixso_api_probe` | `path`(限 `^/v1/`)、`query` | 原始响应 | **仅 GET** 只读探测,spike 用 |

### B. 设计数据提取(开发核心,6)★

| 工具 | 关键输入 | 对应 OpenAPI | 说明 |
|---|---|---|---|
| `pixso_list_files` | `folder_id`, `page`, `page_size` | `/v1/file/query` | 定位目标文件 |
| **`pixso_get_page_structure` ★** | `file_key`, `page_id?`, `infer?` | `/v1/file/content` | **页面结构树 → 设计规范 IR(§2.2);扁平稿可触发层级归纳(§2.2.1)** |
| **`pixso_infer_hierarchy` ★** | `file_key`, `page_id?`, `method=auto\|geometric\|llm`, `gap_threshold?`, `detect_repetition` | content(服务端归纳) | **扁平图层 → 嵌套 IR 的层级归纳(§2.2.1)** |
| **`pixso_get_element_spec` ★** | `file_key`, `node_id` | content / library | 单元素样式/布局规格(归因映射用) |
| **`pixso_export_render` ★** | `file_key`, `query`, `body` | `/v1/file/export`(兜底 static/canvas_url) | 设计稿渲染图 |
| `pixso_get_library` | `file_key` | `/v1/file/library` | 组件元数据(设计侧评审 + fillPaints) |

### C. diff 与归因(开发核心,3)★

| 工具 | 关键输入 | 说明 |
|---|---|---|
| **`pixso_diff_analyze` ★** | `image_a`, `image_b`, `ir?`, `threshold=32`, `report_html?` | **归因增强**:像素 diff + 区域→元素映射 + 样式级 diff + 判定(§2.5/§2.6) |
| `pixso_visual_diff` | `image_a`, `image_b`, `threshold=32`, `auto_resize` | 基础像素 diff + 热力图(无归因) |
| `pixso_structural_diff` | `json_a/b` 或 `file_a/b`, `use_keys` | JSON 深比较,按 ID 对齐(组件库一致性) |

### D. 版本对比(设计侧评审,2)

| 工具 | 关键输入 | 说明 |
|---|---|---|
| `pixso_diff_versions` | `file_key`, `version_id_a`, `version_id_b?`, `type=2` | 版本 vs 版本视觉 diff |
| `pixso_download_version` | `file_key`, `version_id`, `type` | 下载指定版本 |

### E. 数据获取兜底(1)

| 工具 | 关键输入 | 说明 |
|---|---|---|
| `pixso_get_file_info` | `file_key` | 文件信息(元数据) |

**核心路径串联**(开发工作流 W1–W4,§2.1):

```
W1  pixso_status → [链接解析得 file_key] → pixso_export_render(得设计稿图 A;本地缓存命中即跳过)
W2  pixso_list_files → pixso_get_page_structure(得 IR;扁平稿触发 pixso_infer_hierarchy)
    → [Gate A 层级确认 → confirmed IR 落盘 §2.1.2]
    → [agent 出 UI 设计文档 + 实施计划 → Gate B 评审 §2.1.3]
W3  [agent 据 confirmed IR 编码] → pixso_export_render(图 A)vs 生成截图(图 B)
    → pixso_diff_analyze(A, B, IR)(得归因报告)
    → [Gate C 开发评审 → agent 修复 → 再 diff_analyze]
W4  [CI/测试脚本调 diff_analyze + confirmed IR 断言] → 测试报告(§2.8)
```

> W4 需 diff 引擎可被 CI/测试脚本调用(非仅 agent 交互调用),工具面形态见 §2.8;W1 本地资产缓存(按 version/content_hash 幂等)为 agent/MCP 调用方约定。

---

## 7. 认证与令牌管理

### 7.1 Token 生命周期

```
getToken(force=false)
  ├─ 缓存命中且 expiresAt > now+60s → 直接返回
  └─ 否则 POST /api/oauth/oauth/token (multipart, client_credentials)
        └─ 缓存 {token, expiresAt=now+expires_in*1000, scope}
```

- 提前 60s 刷新;401 → 强制刷新后**单次重试**(FormData 不可复用则跳过);超时 `PIXSO_TIMEOUT_MS`(默认 30000,`AbortSignal.timeout`)。

### 7.2 密钥与最小权限

| 原则 | 做法 |
|---|---|
| `client_secret` 仅服务端 | 只存 Server 进程 env / Vault,**绝不下发给 MCP 客户端** |
| 日志脱敏 | `maskSecret()`:仅显示首 4 尾 4 位 |
| 最小权限 | `scope` 按需收窄(默认 `all_scopes` 仅为便利) |
| 配置来源 | `PIXSO_AUTH_HOST`/`PIXSO_API_HOST`/`PIXSO_CLIENT_ID`/`PIXSO_CLIENT_SECRET`/`PIXSO_SCOPE`/`PIXSO_WORK_DIR`/`PIXSO_TIMEOUT_MS` |

### 7.3 私有化部署

- `PIXSO_AUTH_HOST`/`PIXSO_API_HOST` 指向企业内部域名(API 前缀 `{域名}/openapi`);
- 自签证书:内置企业根证书,**不建议**全局关闭 TLS 校验。

---

## 8. 部署与接入

### 8.1 形态 A:stdio 本地进程(推荐先行)

- 每个研发本地起一个 Server 进程,AI 客户端经 stdio 通信;**零依赖**(Node ≥18,用 `fetch`/`FormData`/`zlib`)。

```jsonc
{
  "mcpServers": {
    "pixso-diff": {
      "command": "node",
      "args": ["C:/path/to/pixso-diff-mcp/src/server.mjs"],
      "env": {
        "PIXSO_CLIENT_ID": "<企业应用 client_id>",
        "PIXSO_CLIENT_SECRET": "<企业应用 client_secret>",
        "PIXSO_AUTH_HOST": "https://api.pixso.cn",
        "PIXSO_API_HOST": "https://openapi.pixso.cn"
      }
    }
  }
}
```

### 8.2 形态 B:streamable HTTP 远程(规模化)

统一凭据、集中审计、私有化内网部署、研发零安装;需加 HTTP/SSE 传输层与访问鉴权,为演进项。

### 8.3 与 DSH 的接入

DSH 支持配置 MCP 连接;落地时在 DSH 设置中新增该 Server(具体入口以 DSH 文档为准)。

---

## 9. 安全与合规

| 项 | 措施 |
|---|---|
| 凭据 | `client_secret` 仅服务端;日志脱敏;最小权限 scope |
| **设计数据敏感** | IR 含业务布局/文案,属敏感数据;**仅用户主动触发**才传给 LLM,不自动上传;本地落盘目录定期清理 |
| 审计 | 远程形态记录调用日志(谁/何时/哪个 file_key) |
| 合规 | **不逆向 Web 内部接口**;仅公开 OpenAPI;L3 默认关闭 |

---

## 10. 待验证清单与 Spike 计划(关键)

> 当前环境无法访问团队资源,以下需在**企业内网 + 管理员配合**下验证。用 `pixso_api_probe`(仅 GET)或 `curl` 逐项确认。

### 10.1 验证清单

| # | 验证项 | 优先级 | 方法 | 预期 / 判据 | 不通过时的降级 |
|---|---|---|---|---|---|
| 1 | 企业版/私有化是否有 **OpenAPI 管理**入口、能否建应用 | P0 | 企业后台 | 能建应用拿 client_id/secret | 无 OpenAPI → 仅 L2 本地图 + 视觉模式 |
| 2 | Token 获取与 scope | P0 | `POST /api/oauth/oauth/token` | 返回 access_token(JWT,1800s) | 调整 scope/域名 |
| 3 | **`/v1/file/content` 是否返回图层树 JSON** | **P0 最高** | GET file_key | 是 JSON 且含节点树 | 非 JSON → "图+视觉"模式(§2.7) |
| 4 | **content 是否含 bbox/fills/text/auto-layout** | **P0** | 解析返回 JSON | 字段齐全 → IR 完备 | 缺字段 → IR 降级,归因缺元素映射 |
| 5 | `/v1/file/export` 参数与 PNG 产物 | P0 | POST export | 能出 PNG | 失败 → download_static → L2 |
| 6 | `canvas_url` 可访问性(library) | P1 | GET canvas_url | 可下载渲染图 | 不可 → export 渲染图 |
| 7 | 版本列表端点是否存在 | P1 | 探测 `^/v1/` | 找到列表端点 | 无 → 用户显式给 version_id |
| 8 | 节点级(画板/图层)端点 | P1 | 探测 `^/v1/` | 存在 | 无 → 文件级/页面级 + library node_id |
| 9 | content JSON 是否含**图层顺序(z-order)与图层名** | P1 | 解析返回 JSON | 有名称/z-order → 归纳精度提升 | 无 → 归纳仅靠几何 |
| 10 | 设计稿本身是否有层级(设计师是否用 auto-layout/分组) | P1 | 观察 content JSON 树深度 | 有层级 → 直接沿用原始层级 | 扁平 → 触发层级归纳(§2.2.1) |

### 10.2 Spike 一周计划

| 天 | 任务 | 产出 |
|---|---|---|
| D1 | 开通 OpenAPI 应用,验证 token(项 1–2) | 可用凭据 + 域名结论 |
| D2 | **攻关 content JSON 结构(项 3–4)** | IR 可行性结论(结构路线 or 降级) |
| D3 | 攻关 export/canvas_url(项 5–6)+ 探测版本/节点(项 7–8) | 取图与粒度结论 |
| D4 | 用真实文件跑通:IR 提取 → 生成代码 → 截图 → diff_analyze | 闭环端到端 demo |
| D5 | 汇总验证结论,冻结/调整工具面与 IR schema | 《验证报告》+ 修订方案 |

---

## 11. 实施路线图

| 阶段 | 内容 | 前置 |
|---|---|---|
| **P0** | Spike 验证(§10),**content JSON 结构第一优先** | 管理员配合、内网 |
| **P1** | 闭环 MVP:`get_page_structure`(IR)+ `export_render` + `visual_diff` + `diff_analyze` 基础版(区域 + 颜色/位置,暂不做元素映射) | P0 通过 |
| **P2** | 归因增强:区域→元素映射(IR bbox IoU)+ NCC 偏移 + 判定分级 + 收敛循环;streamable HTTP 远程 + 统一凭据 | P1 稳定 |
| **P3** | 粒度增强(节点级/画板级,若 OpenAPI 支持);CI 集成(PR 评论机器人);设计侧评审工具链 | P0 项 8 有结论 |

> 工作流映射:W1(取稿 + 本地缓存)、W2(结构确认 + 文档/计划)落 P1–P2;W3(编码 + 比对迭代)贯穿 P1–P2;W4(自动化测试)落 P3(CI 集成)。

---

## 12. 风险与开放问题

| 风险 / 开放问题 | 影响 | 应对 |
|---|---|---|
| **content JSON 结构不及预期** | IR 结构路线受阻 | "图+视觉"降级(§2.7),闭环仍可用 |
| IR 字段缺失(无 auto-layout/文本) | 生成与归因精度下降 | 字段级降级标注;归因退化为几何+颜色 |
| **扁平设计稿归纳精度** | IR 层级与开发预期不符 | 多信号归纳 + 置信度标注 + 人在回路覆盖;建议设计师用 auto-layout(§2.2.1) |
| 无节点级粒度 | diff 只能文件/页面级 | library `node_id` 组件对齐 + 手动版本快照 |
| 字体/抗锯齿噪声 | 视觉 diff 误报 | 调大 threshold + SSIM + ΔE 综合判断 |
| NCC 模板匹配计算量 | 归因慢 | 限制局部窗 + 区域数上限 |
| 企业版/私有化无 OpenAPI 入口 | L1 不可用 | 降级 L2 + 视觉;联系 Pixso 确认 |
| 逆向接口合规风险 | 法务/ToS | **明确不做**,仅公开 OpenAPI |
| 设计数据(IR)敏感 | 数据泄露 | 仅主动触发传 LLM;落盘清理;审计 |

---

## 附录 A:参考链接

- Pixso 企业 OpenAPI 文档(中文):`https://pixso.net/developer/zh/open-api/README.html`
- Pixso 企业 OpenAPI 文档(英文):`https://pixso.net/developer/en/open-api/README.html`
- MCP 规范(Model Context Protocol):`https://modelcontextprotocol.io`
- 前置可行性分析:《[Pixso-UI差异评审-可行性分析与架构建议.md](./Pixso-UI差异评审-可行性分析与架构建议.md)》

> 注:文中所有 `pixso.net` 接口与行为描述以官方公开文档为准;标注「待验证」处需在目标企业环境实测后修订。