# Pixso UI 差异评审:可行性分析与架构建议

> 场景约束:设计师持有付费席位(全功能/研发);开发人员通过**企业内部办公通道(SSO)**登录 Pixso,仅有**可查看(viewer)席位**;企业可能使用**企业版(公有云)**或**私有化部署**。
> 目标:评估能否为开发人员搭建一套自动化的 **UI 差异评审**能力(对比设计稿新旧版本 / 设计稿与实现,产出差异报告),并给出推荐架构。

---

## 一、结论摘要(TL;DR)

1. **可行,且有一条明显优于"网页 API 逆向"的官方路径:Pixso 企业版 OpenAPI。**
   它使用**企业后台创建的应用级凭证(client_id / client_secret)+ client_credentials 授权**,在服务端换取 Bearer Token 调用接口——**完全不依赖开发人员个人席位,也不依赖个人 SSO 登录态**。开发人员只访问你们自建的评审平台(平台自身接企业 SSO),Pixso 数据全部由应用身份拉取。
2. **MCP 路径对"只读席位开发人员"基本不可行(个人维度)。**官方文档明确:使用 Pixso MCP 需要**全功能席位或研发席位**,读取设计还需要文件可查看权限。因此本地 MCP(桌面端)和"开发人员用自己账号连远程 MCP"都走不通;唯一可行的 MCP 用法是**借用设计师席位账号的令牌**(远程 MCP + 设计师 PAT),属于共享凭证的次优方案。
3. **企业 OpenAPI 的接口面已覆盖差异评审所需的关键原料**:文件信息查询、文件内容获取(`/v1/file/content`)、**历史版本下载**(`/v1/file/version/download`,支持自动保存/手动保存版本)、静态文件导出、组件库元数据(含填充色等样式)、团队/项目/文件/成员管理。其中"历史版本下载"对"新旧版本差异评审"价值极高。
4. **推荐架构:以企业 OpenAPI 为主干的服务端差异评审服务**(拉取两个版本 → 导出/渲染图像 → 视觉 diff + 结构 diff → 生成报告),MCP(设计师令牌)或自定义插件作为结构数据不足时的补充手段;**不建议**走研发模式网页自动化或逆向网页内部 API(脆弱、有合规风险,且官方通道已够用)。
5. **两个待验证前提**(决定方案成立与否,需先做 spike):
   - 贵司版本(企业版/私有化)的企业后台是否有 **「OpenAPI 管理」**入口、能否由管理员创建企业应用;
   - 应用凭证授予的 scope 是否覆盖**文件/设计数据读取**,以及 `/v1/file/content`、`/v1/file/version/download` 的实际返回形态。

---

## 二、Pixso 官方集成能力盘点

### 2.1 企业版 OpenAPI(本次调研的关键发现)

文档:<https://pixso.net/developer/zh/open-api/README.html>(英文:<https://pixso.net/developer/en/open-api/README.html>)

**凭证与授权**

| 项目 | 说明 |
| --- | --- |
| 凭证获取 | 企业后台 → **OpenAPI 管理 → 应用详情 → 凭证信息** → `client_id`(App ID)/ `client_secret`(Secret);创建企业应用参照《Pixso 企业版使用说明(管理员)》 |
| 授权端点 | `POST {Host}/api/oauth/oauth/token`,`Content-Type: multipart/form-data` |
| 授权方式 | `grant_type=client_credentials`(固定),`scope`(如 `all_scopes`),携带 client_id/secret |
| 返回 | `access_token`(JWT)、`expires_in`(示例 1800 秒)、`scope`、`token_type=bearer` |
| 调用约定 | `Authorization: Bearer {AccessToken}`;响应包 `{code, msg, data}`,`code != 0 && != 200` 视为失败(判断成功别依赖 `msg`) |
| Host(公有云) | 授权:`api.pixso.cn`(文档英文版为 `api.pixso.net`;BoardMix 为 `api.boardmix.cn`);业务前缀:`openapi.pixso.cn` |
| Host(私有化) | 以实际部署域名为准,形如 `http[s]://{企业内部域名}`,OpenAPI 前缀为 `{域名}/openapi` |

**已确认的接口清单**(按与 UI 差异评审的相关度排序):

| 相关度 | 接口 | 方法/路由 | 说明 |
| --- | --- | --- | --- |
| ★★★ | 下载文件历史版本 | `GET /v1/file/version/download?file_key=&id=&type=` | type:1 自动保存版本、2 手动保存版本、3 修改过的自动保存、4 离线上报。**新旧版本 diff 的直接原料** |
| ★★★ | 获取文件内容 | `GET /v1/file/content?file_key=&type=` | 返回形态待 spike(可能是文件包/结构化数据),决定结构 diff 的可行性 |
| ★★★ | 导出文件 | `POST /v1/file/export` | 参数细节待 spike;用于生成评审用图像/资源 |
| ★★☆ | 导出静态文件 | `POST /v1/file/download/static`(body: `file_key`) | 静态资源导出 |
| ★★☆ | 获取文件信息 | `GET /v1/file?file_key=` | 返回 file_key、folder_id、team_id、space_id、creator_id、name、meta 等 |
| ★★☆ | 查询文件列表 | `GET /v1/file/query` | 按项目列出文件,用于定位设计稿 |
| ★★☆ | 组件库元数据 | `GET /v1/file/library?file_key=` | 返回组件 node_id、component_key、content_hash、`meta.fillPaints`(填充色)等——**样式级 diff 的候选数据源** |
| ★★☆ | 创建/修改/删除文件 | `POST/PUT/DELETE /v1/file` | 文件管理 |
| ★☆☆ | 项目(文件夹)管理 | `GET/POST/DELETE /v1/folder`、`/v1/folder/member`、`/v1/folder/multi-member` | 组织设计资产 |
| ★☆☆ | 团队管理 | `POST/PUT/DELETE/GET /v1/team`、`GET /v1/team/folder/list` | 组织资产 |
| ★☆☆ | 成员查询/同步 | `GET /v1/staff`(如 `?name=`)、`POST /v1/staff/sync` | 企业成员信息(e_id、user_id、email、department、is_administrator 等) |
| ★☆☆ | 文件导入 | `POST /v1/file/import/static`、`POST /v1/file/upload/design` | Axure/Sketch 等导入、设计文件 zip 上传 |

**关键判断**:OpenAPI 是**应用对应用(server-to-server)**的通道,鉴权主体是"企业应用"而非"个人账号"。这正好绕开了本场景最大的障碍——开发人员没有席位、只能 SSO 只读登录。**只要企业后台开放了 OpenAPI 管理且 scope 覆盖文件读取,这条路径在席位与登录方式上都成立。**

**尚未确认**(见第七节 spike 清单):
- scope 体系里是否有明确的"文件/设计数据读取"权限项,应用默认可见范围(全企业 or 指定项目);
- `/v1/file/content`、`/v1/file/export`、`/v1/file/version/download` 的返回体形态(图像?zip 包?JSON 文档树?);
- 是否存在**节点/画板级**的细粒度接口(目前公开文档未见 `/v1/node` 类路由;节点级读取可能要靠 MCP 或插件补位)。

### 2.2 MCP(本地 / 远程)

文档:<https://pixso.net/developer/zh/mcp/tools.html>、<https://pixso.net/developer/zh/mcp/remote-mcp.html>、<https://pixso.net/developer/zh/mcp/local-mcp.html>

- **席位硬限制(官方原文)**:"使用 Pixso MCP 需要**全功能席位或研发席位**。读取设计需要文件的可查看权限,写回修改需要可编辑权限。"
  → **只读(viewer)席位的开发人员,无论本地还是远程 MCP,都无法用自己账号合规使用。**
- 自 Pixso 3.0.10 起,本地与远程 MCP 统一为 **14 项工具**:
  - 读取类:`get_mcp_server_info`、`get_design_context`(布局/样式/资源)、`get_metadata`(图层层级)、`get_screenshot`(单图层 PNG,256–2048px)、`get_node_dsl`(图层结构树/组件引用)、`get_export_image`(远程支持 PNG/JPEG/SVG,返回临时下载链接)、`query_nodes`(按条件批量查图层属性,如**填充色、字号**)、`fetch_context`(组件/变量/样式)、`read_component_config_data`、`get_prototype_context`、`eval_script`(只读部分);
  - 写入类:`apply_design`、`code_to_design`、`apply_prototype_interactions`、`eval_script`(写)。
- 远程 MCP 地址:公有云 `https://pixso.cn/mcp`;**私有化部署使用企业内网 MCP 地址**;每次调用需 `file_key`(链接 `/file/` 后的标识),图层用 `item-id`。
- 认证:OAuth 2.1 或个人访问令牌(PAT,头像 → 用户中心 → 个人访问令牌)。
- **变通用法**:设计师(有席位)生成 PAT,配置到你们的服务端 MCP 客户端 → 以"服务账号"方式获得 `get_node_dsl`/`get_screenshot`/`query_nodes` 等节点级读取能力。代价:凭证共享、审计归到设计师名下、设计师离职/席位变动即失效。适合作为**补充**,不适合作为主干。
- 生态参考:npm 包 `@smart-tools/pixso-core` 提供 `fetchScan`(设计扫描 → SVG/HTML/LLM prompt)与 `loadCapture`,可作提取层复用的参考实现。

### 2.3 插件 API / 客户端 API / 研发模式

- **插件 API**(<https://pixso.net/developer/zh/plugin-api/README.html>):功能最全的官方编程接口(节点树、`exportAsync` 导出 PNG/SVG/JPG/PDF、样式变量读写等)。可开发一个**自定义导出插件**:设计师(或有编辑/查看权限的席位)在文件内运行,一键导出画板 JSON + 截图 zip 到评审平台。半自动,但**数据最完整、最稳定**,是很好的兜底。
- **客户端 API**(`window.pixsoDesktopJSAPI`):仅有 `version`、`viewPostMessageToMainProcess`(openTab/closeView/showHomepage)、`awakeDesktop` 协议唤起——**读不到设计数据**,与本需求无关。
- **研发模式/标注面板**:网页端对开发者开放 HTML 预览、间距/颜色/代码检查、自助切图;标注面板在**可查看模式**下也可用,甚至能在图层间量距。理论上可用浏览器自动化(Playwright + SSO 登录态)抓取,但:页面结构非公开契约、随时改版、SSO/验证码/风控都会干扰、且属于灰色地带。**仅当所有官方通道都不可用时才考虑**,且应提前与 Pixso 客户成功/售后确认合规口径。
- **D2C⁺**(<https://pixso.net/developer/zh/d2c/quick-start.html>):设计转代码增强,组件映射需要**企业版全功能/研发席位**且文件在企业空间——同样受席位限制,与差异评审关系不大。

### 2.4 网页内部 API(逆向)

不推荐。理由:非公开契约、无稳定性保证、可能违反服务条款、企业合规审查风险;而且**官方 OpenAPI 已经提供了正规通道**,没有逆向的必要。若未来 OpenAPI 能力确实缺口很大,正确动作是向 Pixso 提需求/工单,而不是逆向。

---

## 三、各路径可行性评估矩阵

| 路径 | 开发人员只读席位可用? | SSO/私有化适配 | 数据完整度 | 稳定性/合规 | 自动化程度 | 结论 |
| --- | --- | --- | --- | --- | --- | --- |
| **A. 企业 OpenAPI(应用凭证)** | ✅ 不需要个人席位 | ✅ 私有化走内网域名 `/openapi` | 文件/版本/导出/组件元数据(节点级待验证) | ✅ 官方契约 | 高(纯服务端) | **主干推荐** |
| B. 远程 MCP + 设计师 PAT | ⚠️ 借设计师席位,个人不可用 | ✅ 内网 MCP 地址 | 高(节点 DSL/截图/属性查询) | ✅ 官方,但凭证共享 | 高 | **补充手段** |
| C. 自定义插件导出 | ⚠️ 需有席位者在编辑器内运行 | ✅ 插件随企业部署 | 最高(完整文档树+切图) | ✅ 官方 Plugin API | 中(半自动) | **兜底/校准** |
| D. 研发模式网页自动化 | ✅ 可查看即可 | ⚠️ SSO 自动化脆弱 | 中(渲染态数据) | ⚠️ 灰色、易碎 | 低 | 不推荐 |
| E. 逆向网页内部 API | ✅ | ⚠️ | 高 | ❌ 合规风险 | 中 | 禁止 |

---

## 四、UI 差异评审的技术方案设计

### 4.1 差异评审的两个层次

1. **视觉差异(像素/感知层)**:把两个版本(或设计与实现)渲染成同尺寸图像,做像素级 diff 与结构相似性度量,输出差异热区。
   - 常用:pixelmatch(像素级)、SSIM/感知哈希(结构级)、OpenCV 轮廓对比;对"文案改了但布局没动"这类低像素变化,SSIM 比纯像素 diff 更稳。
2. **结构差异(语义层)**:对比图层树/样式属性,输出"哪个图层的填充色从 #1E6FFF 变为 #0958D9、字号 14→16、文本 X 改为 Y"这类**评审可直接用的变更清单**。
   - 数据源:OpenAPI `/v1/file/content`、`/v1/file/library`(组件样式元数据);或 MCP `get_node_dsl`/`query_nodes`(节点级、字段级);或插件导出的完整 JSON。
   - 对比键:节点 id / 组件 key / 名称路径;对比字段:位置尺寸、填充、描边、圆角、字号字重、文本内容、层级关系。
3. **(可选)LLM 辅助评审**:把 diff 结果(变更清单 + 差异热区截图)交给 LLM 生成评审意见初稿(是否违反设计规范、是否影响已实现代码等),人工复核后发布。

### 4.2 推荐架构(以 OpenAPI 为主干)

```
                        ┌────────────────────────────────────────────────┐
                        │              自建 UI 差异评审平台                │
                        │        (接企业 SSO,开发人员免席位访问)          │
                        └────────────────────────────────────────────────┘
                                          ▲                ▲
                              评审报告/变更清单        触发评审(CI/手动/IM 机器人)
                                          │                │
┌─────────────┐   client_credentials   ┌──┴───────────────┴──────────────┐
│ Pixso 企业   │◄──────────────────────│         差异评审服务(后端)        │
│ OpenAPI     │   Bearer JWT(30min)   │  ① 采集器  ② 渲染器  ③ 对比器  ④ 报告器 │
│ (内网域名或  │                       └──┬───────────────┬──────────────┘
│  openapi.   │   补充:节点级数据        │               │
│  pixso.cn)  │◄──────────────────────────┘               │
└─────────────┘                                          ▼
      ▲                        ┌────────────────────────────────────┐
      │ 兜底:插件导出 zip       │ 差异算法层                          │
┌─────┴─────────┐              │ 视觉:pixelmatch / SSIM / 热区图     │
│ 设计师端 Pixso │              │ 结构:图层树 JSON diff(变更清单)   │
│ 运行导出插件   │              │ 可选:LLM 评审意见初稿              │
│ (或设计师 PAT  │              └────────────────────────────────────┘
│  接远程 MCP)  │
└───────────────┘
```

**数据流(一次评审任务)**:
1. **输入**:设计文件链接(解析出 `file_key`、`item-id` 画板/图层 id)+ 两个对比对象(当前版本 vs 指定历史版本;或两个文件;或设计稿 vs 前端截图)。
2. **采集**:
   - 用应用 token 调 `GET /v1/file?file_key=` 拿元信息;`GET /v1/file/version/download` 拉历史版本;`POST /v1/file/export` / `download/static` 拉导出物;
   - 若需要节点级结构:走 MCP(设计师 PAT)的 `get_node_dsl`/`query_nodes`,或解析 `/v1/file/content` 返回体(spike 后定)。
3. **归一化渲染**:统一画板尺寸/DPI,生成成对 PNG(视觉 diff 输入)。
4. **对比**:视觉 diff(热区 + 差异图)+ 结构 diff(按节点 id 对齐的变更清单)。
5. **报告**:HTML/Markdown 报告(并排对比图、差异叠加图、变更清单、可选 LLM 评审意见),推送 IM 或挂到评审流程。

**凭证与安全**:
- `client_secret` 只存服务端密钥管理(Vault/环境变量),绝不下发给开发人员;
- Token 30 分钟过期,服务端统一缓存 + 自动刷新;
- scope 按最小化申请(先 `all_scopes` 验证能力,再收敛到文件读取相关 scope);
- 平台侧接企业 SSO 做人员权限(谁能发起评审、谁能看报告),与 Pixso 席位解耦。

### 4.3 降级与兜底链路

```
OpenAPI 能拿结构化数据? ──是──► 纯服务端全自动 diff(最优)
        │否
        ▼
设计师 PAT 接远程 MCP ──可用──► MCP 补节点级数据(次优,凭证共享)
        │不可用(私有化未开 MCP/管理员禁 PAT)
        ▼
自定义插件导出(设计师一键运行)──► 平台离线解析 diff(半自动兜底)
        │连插件都被禁
        ▼
研发模式网页自动化(最后手段,需先确认合规;预期脆弱,仅作演示级)
```

---

## 五、风险与合规提示

1. **版本能力差异**:OpenAPI 管理入口、MCP 内网地址、PAT 是否被管理员禁用,都随企业版/私有化部署策略变化。**先找 Pixso 管理员/客户成功确认贵司版本的开放清单**,这是所有方案的前提。
2. **scope 与可见范围**:应用凭证对文件的可见范围(全企业 vs 授权项目)需实测;敏感设计稿建议按项目授权最小化。
3. **MCP 席位规则是官方明文**:不要让开发人员"共享设计师账号密码"式使用 MCP;若走设计师 PAT,需内部制度认可(凭证托管、审计归属、离职回收)。
4. **逆向网页 API / 网页自动化**:有服务条款与合规风险,且随前端改版即失效;本报告不推荐纳入生产方案。
5. **历史版本语义**:`/v1/file/version/download` 的"版本"是文件级保存点(自动/手动),不一定等于"设计评审基线";落地时建议和设计师约定**手动保存版本**作为评审快照节点(如 v1.0 评审基线)。
6. **图像归一化**:视觉 diff 前必须保证两版图像尺寸/缩放一致(画板 resize 会引入大量伪差异),结构 diff 可按节点 id 对齐规避。

---

## 六、建议的落地步骤

| 阶段 | 内容 | 产出 |
| --- | --- | --- |
| 0. 前提确认 | 管理员确认企业后台「OpenAPI 管理」可用性;私有化则确认内网 OpenAPI/MCP 域名 |  go/no-go |
| 1. Spike(1–2 天) | 创建企业应用 → 取 token → 按第七节清单逐个验证接口 | 能力边界结论 |
| 2. MVP(1–2 周) | 服务端:文件定位 + 双版本导出 + 视觉 diff + HTML 报告;平台接企业 SSO | 可用的评审 Demo |
| 3. 增强 | 结构 diff(内容解析或 MCP 补位)、LLM 评审意见、IM/CI 集成、评审基线流程(手动保存版本) | 生产可用 |
| 4. 兜底 | 自定义导出插件 + 离线解析链路 | 容灾能力 |

---

## 七、Spike 验证清单(按序执行,拿到凭证后逐项打勾)

1. `POST {Host}/api/oauth/oauth/token`(multipart:`grant_type=client_credentials`、`scope=all_scopes`、client_id/secret)→ 拿到 JWT,确认 `scope` 实际授予值。
2. `GET {Prefix}/v1/team`、`GET {Prefix}/v1/staff` → 验证企业组织数据可见性。
3. `GET {Prefix}/v1/file/query`(目标项目 folder_id)→ `GET {Prefix}/v1/file?file_key={真实设计稿}` → 验证**设计文件可读**。
4. `GET {Prefix}/v1/file/content?file_key=&type=1` → **判定返回形态**(zip/.pix 包/JSON 文档树),决定结构 diff 实现路径。
5. `GET {Prefix}/v1/file/version/download?file_key=&id={历史版本id}&type=2` → 验证历史版本可下载、产物可否解析/渲染。
6. `POST {Prefix}/v1/file/export`、`POST {Prefix}/v1/file/download/static` → 验证导出产物格式(图像/zip)与粒度(整文件 or 节点)。
7. `GET {Prefix}/v1/file/library?file_key=` → 验证组件样式元数据(填充色等)可否支撑样式 diff。
8. (若 4/6 不满足节点级)远程 MCP:`https://pixso.cn/mcp`(或内网地址)+ 设计师 PAT → `get_mcp_server_info` → `get_node_dsl` / `get_screenshot` / `query_nodes` 全链路验证。
9. (兜底演练)写一个最小插件:选中画板 → `exportAsync` PNG + 序列化节点 JSON → 输出 zip。

---

## 八、参考资料

- Pixso 企业版 OpenAPI 文档(中):<https://pixso.net/developer/zh/open-api/README.html>
- Pixso 企业版 OpenAPI 文档(英):<https://pixso.net/developer/en/open-api/README.html>
- Pixso MCP 工具与指令:<https://pixso.net/developer/zh/mcp/tools.html>
- Pixso MCP 远程/本地配置:<https://pixso.net/developer/zh/mcp/remote-mcp.html> 、<https://pixso.net/developer/zh/mcp/local-mcp.html>
- Pixso 插件 API:<https://pixso.net/developer/zh/plugin-api/README.html>
- Pixso 客户端 API:<https://pixso.net/developer/zh/desktop/introduction.html>
- D2C⁺ 快速开始:<https://pixso.net/developer/zh/d2c/quick-start.html>
- 社区参考实现 `@smart-tools/pixso-core`(设计扫描/截图):<https://www.npmjs.com/package/@smart-tools/pixso-core>

> 注:本文接口信息截至调研时点的公开文档;私有化部署的实际域名、开放接口与权限策略以贵司部署环境和 Pixso 管理员说明为准。