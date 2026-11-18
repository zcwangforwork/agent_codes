# combination 平台 · Agent 技术架构图 —— Mermaid 源码版

> 基线：dev @ `70e52eb`（2026-11-17 代码级核查）｜ 绘制：2026-11-18
> 配套：`combination_agent_架构图集_2026-11-18.html`（演示版图集，同一套图的精美渲染）
> 用法：以下代码块可直接嵌入 GitHub/GitLab Markdown、飞书文档（Mermaid 代码块）、VS Code（Mermaid 插件）渲染，或粘贴到 https://mermaid.live 导出 PNG/SVG。

---

## D1 平台总体架构

```mermaid
flowchart TB
    subgraph USER["用户层 · 浏览器 :3000"]
        SPA["Vue 3 SPA + Element Plus（CDN 零构建）<br/>侧边栏统一入口：AI写作 / AI审核 / 知识库 / 体系管理"]
    end

    subgraph APP["应用服务层"]
        UM["UM 体系管理系统<br/>Spring Boot :8080 · 16 Controllers<br/>签发 JWT · N1-N4 质量闭环"]
        DP["DP 写作 Agent<br/>FastAPI :8003→8004<br/>LangGraph 多子代理 · 163 类文档"]
        DR["DR 审核 Agent<br/>FastAPI :8012→8013/8014<br/>多 Agent Send API · 七档专项"]
        KB["KB 知识库页<br/>kb.html token-relay<br/>知识库 Agent 9 工具"]
    end

    subgraph AI["AI 基础设施层 · 单卡 RTX PRO 6000 96GB"]
        VLLM["vLLM :8101<br/>Qwen3.5-122B-A10B GPTQ-Int4<br/>65k 窗口 · 三系统共用"]
        MINERU["vLLM · MinerU 视觉解析<br/>PDF/扫描件 28页/14.7s"]
        OLLAMA["Ollama :11434<br/>qwen3-embedding:4b · 2560维"]
        RERANK["bge-reranker-v2-m3<br/>Cross-Encoder 精排"]
    end

    subgraph DATA["数据层"]
        PG[("PostgreSQL<br/>UM 业务库 + pgvector 记忆")]
        CHROMA[("ChromaDB 多向量库<br/>法规363MB/用户上传/自建/UM同步")]
        SQLITE[("SQLite<br/>LangGraph 检查点")]
    end

    SPA --> UM & DP & DR & KB
    DP & DR --> VLLM
    DP --> MINERU & RERANK
    DP & DR --> OLLAMA
    DP & DR --> CHROMA
    DP & DR --> SQLITE
    UM --> PG
    DP -. "um_sync 差量同步" .-> PG
    SPA -. "L2 AI预审 直连" .-> DR
```

---

## D2 DP 写作 Agent · LangGraph ReAct 运行图

> `agent_engine.py:1402 _build_graph()`

```mermaid
flowchart TD
    START(["START · 用户消息"]) --> OV["ov_recall<br/>OpenViking 跨会话记忆检索"]
    OV --> LTM["ltm_recall<br/>PG+pgvector 长期记忆检索"]
    LTM --> AGENT["agent · 主 LLM 节点<br/>vLLM Qwen3.5-122B<br/>9 阶段提示词 + 规则锚定块"]
    AGENT --> DEC{"tools_condition<br/>条件路由"}
    DEC -- "有 tool_calls" --> PRE["pre_tools · HITL 检查点<br/>generate_section 触发 interrupt()<br/>→ 前端确认 → Command 恢复"]
    PRE --> TOOLS["tools · ToolNode<br/>PHASE1_TOOLS 45+ 工具<br/>+ OpenViking capture + MCP"]
    TOOLS --> AFTER["after_tools<br/>工具结果写回 state"]
    AFTER -- "循环：回到记忆召回" --> OV
    DEC -- "无 tool_calls" --> ENDN(["END · 最终回答"])

    CKPT[("SQLite Checkpoint<br/>AsyncSqliteSaver 每跳持久化")]
    TOOLS -. checkpoint .-> CKPT
    PRE -. interrupt/Command .-> CKPT
```

---

## D3 DP 文档生成流水线（框架流 + write_chapter 内部）

> `agent_tools.py:4606 design_outline · :5002 write_chapter · :3205 generate_section`

```mermaid
flowchart TD
    REQ["用户对话请求<br/>（163 类文档 + 附件/模板）"] --> MAIN["主 Agent · SOP 流程引导"]
    MAIN --> OA["子代理 A · design_outline<br/>search_kb 检索标准<br/>→ 4 级章节框架 JSON（双挂靠）"]
    OA --> HITL1["👤 HITL · 框架确认"]
    HITL1 --> PREP["章节准备（懒加载缓存）<br/>附件→章节预分配映射 · 模板风格+对位映射<br/>covered_digest 跨章去重摘要"]
    PREP --> QGEN["每小节 LLM 生成 3 条检索词"]
    QGEN --> RAGP["并行 RAG<br/>Semaphore(6) 并发 search_kb<br/>附件检索命中置最高优先"]
    RAGP --> GEN["小节并行生成<br/>asyncio.gather + rAF 流式"]
    GEN --> SEC{ "策划确认流?" }
    SEC -- "generate_section" --> HITL2["👤 interrupt() 逐节确认"]
    HITL2 --> GEN
    SEC -- "框架流" --> DOCX["build_docx 排版导出 .docx<br/>+ L1 秒级预检（缺章/引用年份/术语）"]
    DOCX --> UMSYNC["um_sync 回写 UM 入库（可选）"]
    DOCX --> L2["L2 AI 预审 → 送 DR 七档审核"]
```

---

## D4 DP 多子代理协作体系

> `subagents.py`

```mermaid
flowchart TD
    MAIN["主 Agent · StateGraph<br/>PHASE1_TOOLS 45+ · SOP 决策"]

    MAIN -- design_outline --> A["子代理 A · outline_agent（静态）<br/>独立 LLM 实例 max_tokens 16384<br/>4 级框架 JSON · 15-30+ 章"]
    MAIN -- write_chapter --> B["子代理 B · chapter_agent（静态）<br/>search_kb → Markdown 章节<br/>短句/列表/小表格风格 · 可多章并行"]
    MAIN -- summarize_section --> C["子代理 C · summary_agent（静态）<br/>纯文本精简 · 零工具<br/>条款号/参数/表格结构不可变"]
    MAIN -- spawn_subagent --> D["动态子代理（现场组装·用完即弃）<br/>主代理撰写角色提示词<br/>SUBAGENT_TOOL_WHITELIST 白名单选工具<br/>不可再派生（单层）· max_tokens 8192"]

    A & B & C & D -- "结果摘要回传（截断保护主上下文）" --> MAIN
```

---

## D5 DR 审核 Agent · Supervisor 多 Agent 图（Send API）

> `multi_agent/supervisor_graph.py:582 build_supervisor_graph()`

```mermaid
flowchart TD
    UP["上传文档 .docx/.pdf<br/>doc_processor 结构解析"] --> AN["analyze_structure<br/>章节切分 → chapter_structure"]

    AN --> CK1["👤 checkpoint_structure<br/>interrupt · 分章确认"]
    CK1 --> DISP{"_dispatch_chapters<br/>每章一个 Send(packet)"}

    DISP -- "Send() fan-out ×N 并行" --> AC1["audit_chapter #1"]
    DISP -- "Send() fan-out" --> AC2["audit_chapter #2"]
    DISP -- "Send() fan-out" --> ACN["audit_chapter …N<br/>（信号量限流）"]

    AC1 & AC2 & ACN -- "reducer: chapter_results<br/>← operator.add 自动汇集" --> DEDUP["dedupe_chapters 去重合并"]
    DEDUP --> CK2["👤 checkpoint_post_audit<br/>interrupt · 审核结果确认"]

    CK2 -- "re_audit（定点重审）" --> CLR["re_audit_clear<br/>换标准/聚焦整改/补充上下文<br/>≤ MAX_RE_AUDIT_CYCLES"]
    CLR -. "重新 Send 派发" .-> AC1
    CK2 -- "synthesize" --> SYN["synthesize_report<br/>交叉验证 + 综合 + 章节摘要"]

    SYN --> CK3["👤 checkpoint_post_completion<br/>interrupt · 报告完成确认"]
    CK3 -- "chat" --> CHAT["chat_response 自由问答"]
    CK3 -- "summarize" --> SUMZ["summarize_conversation 长对话摘要"] --> CHAT
    CHAT -. "对话环" .-> CK3
    CK3 -- "end" --> ENDN(["END · Word 报告导出<br/>会话状态落库可恢复"])
```

---

## D6 DR 章节审核节点内部流程（含条款引用客观校验）

> `multi_agent/agents.py:259 audit_chapter_agent` · `clause_citation_validator.py`

```mermaid
flowchart TD
    PKT["ChapterAuditPacket（Send 输入态）<br/>chapter_idx / subsections[] / doc_type 七档"] --> SEM["小节级并发调度<br/>asyncio.Semaphore（默认 3）"]

    SEM --> RET["① _retrieve_section_knowledge<br/>按小节标题+doc_type 检索法规条款<br/>（RAG · 附件最高优先）"]
    RET --> AUD["② LLM 对照法规逐条比对<br/>_audit_one_subsection"]

    AUD --> SEV["严重度锚定<br/>🔴critical / 🟡major / 🟢minor / 💡suggestion<br/>章节级四色统计"]
    AUD --> EVID["证据锚定<br/>每条发现 ≤50 字原文摘录定位"]
    AUD --> CLS["🛡️ 条款引用客观校验<br/>正则提取「标准号+条款号」<br/>与检索片段白名单比对<br/>未命中 → 标注「⚠ 待核实」<br/>片段条款号<2 跳过 · 异常不阻断"]

    SEV & EVID & CLS --> OUT['{"chapter_results": [结果]}<br/>reducer 自动汇集进全局状态"]
```

---

## D7 RAG 混合检索管线 + 安全闸门

> `rag/vector_store.py retrieve_hybrid()` · `rag/sec_filter.py` · `um_auth.py`

```mermaid
flowchart LR
    Q["查询"] --> QG["LLM 检索词生成<br/>每小节 3 条"] --> FORK{"双路召回"}
    FORK --> VEC["向量路 · ChromaDB<br/>qwen3-embedding 2560维<br/>密级 where 前置"]
    FORK --> BM25["关键词路 · BM25<br/>中文分词 · 仅<5万chunk"]
    VEC & BM25 --> RRF["RRF 融合 0.5/0.5<br/>（对分数量纲免疫）"]
    RRF --> RECHECK["候选复核<br/>overfetch + 逐条标记 denied"]
    RECHECK --> CE["Cross-Encoder 重排<br/>bge-reranker-v2-m3（单例+推理锁）"]
    CE --> TOPK["top-k 注入<br/>附件命中置最高优先"]

    SEC["🛡️ SEC 密级过滤 enforce/shadow/off<br/>fail-closed：无密级chunk按3 · 无密级用户按0"] -. 前置 .-> VEC
    P2["🛡️ P2 按人授权<br/>um_doc_auth.json 清单<br/>UMR- 查清单 · 缺失拒绝"] -. 前置 .-> FORK
    L3["🛡️ L3 流式拦截<br/>回答含超密级内容 → 前端拦截"] -. 生成侧 .-> TOPK
```

---

## D8 三层记忆体系

> `agent_memory.py` · `openviking_client.py`

```mermaid
flowchart TD
    subgraph L1["L1 短期 · 滑动窗口（会话内）"]
        W["近期消息窗口 + 压缩摘要<br/>手动/自动压缩 · 时间戳随 checkpoint"]
    end
    subgraph L2["L2 长期 · PG+pgvector（跨会话）"]
        PGST["AsyncPostgresStore<br/>capture_conversation_turn_atomic 原子抽取<br/>向量近邻去重防膨胀"]
    end
    subgraph L3["L3 跨会话 · OpenViking（capture-only）"]
        OV["viking_store / viking_add_resource<br/>每轮 ov_recall 检索 · 静默降级"]
    end

    START(["每轮 START"]) --> OVR["ov_recall（L3 召回）"] --> LTMR["ltm_recall（L2 召回）"]
    LTMR --> AGENT["agent 决策（记忆先行）"]
    AGENT --> CKPT[("SQLite Checkpoint · HITL 恢复 · 多任务切换续播")]
```

---

## D9 安全与权限链路（JWT + SEC + P2）

```mermaid
flowchart LR
    LOGIN["① 登录<br/>UM :8080"] --> JWT["② 签发 JWT HS256<br/>claims: sub/role/sec_level"]
    JWT --> CARRY["③ SPA Bearer 携带<br/>token-relay 至 kb 页"]
    CARRY --> VERIFY["④ DP/DR 全端点验签<br/>共享密钥双侧持久化"]
    VERIFY --> ISO["⑤ 会话按用户名隔离"]

    VERIFY --> AUTH{"授权 = 密级 ∩ 按人"}
    AUTH --> SEC["SEC 密级 0-3<br/>CONFIDENTIAL 限同部门<br/>TOP_SECRET 不可分享"]
    AUTH --> P2["P2 研发文档清单授权<br/>ASSIGNEES+分享表 → 同步清单"]
    AUTH --> N4["N4 审计哈希链防篡改<br/>预览水印工号溯源"]
```

---

## D10 MCP 工具扩展与热重载

> `mcp_manager.py` + `agent_engine.reload_mcp_tools()`

```mermaid
flowchart TD
    CFG["mcp_servers.json 声明式配置<br/>stdio / streamable_http / sse"] --> LOAD["init_agent / reload_mcp_tools<br/>MultiServerMCPClient 工具发现（30s 超时）<br/>适配为 LangChain BaseTool"]
    LOAD --> MERGE["合入 PHASE1_TOOLS → ToolNode 绑定 LLM"]
    MERGE --> REBUILD["配置变更 → 重建 StateGraph<br/>复用 checkpointer/store 重新 compile<br/>会话状态不丢失"]

    MERGE --> SRCH["千问联网搜索 search_pro<br/>search_priority 置顶 · 失败回退内置"]
    MERGE --> GH["GitHub MCP"]
    MERGE --> SEC["🛡️ stdio=任意命令 → 管理端点仅 ADMIN<br/>Windows 建议 http/sse 传输"]
```

---

## D11 质量闭环（L1 预检 → L2 AI 预审 → 黄金评测）

> `agent-chat.js:2872/:2902` · `evals/golden_dataset.json + run_eval.py`

```mermaid
flowchart LR
    GEN["文档生成完成"] --> L1["L1 秒级预检<br/>缺章/引用年份/术语"]
    L1 --> L2["L2 AI 预审（一键）<br/>端口探测 8012→8013→8014"]
    L2 --> MAP["_mapAuditType 七档映射"]
    MAP --> DR["DR 多 Agent 审核"]
    DR --> BACK["报告卡片回流写作对话<br/>→ 修订 → 再生成"]
    BACK -. "迭代" .-> GEN

    EVAL["黄金评测集 38 键 + run_eval<br/>cn_norm_lint / citation_ledger / evidence_cards"] -. "提示词变更即跑分防回归" .-> GEN
```

---

## 讲解路径建议

| 时长 | 路径 | 说明 |
|------|------|------|
| 5 分钟 | D1 → D5 → D3 | 系统全景 → 审核并行亮点 → 写作流水线亮点 |
| 15 分钟 | D1 → D2 → D3 → D4 → D5 → D6 | LangGraph 两类图编排完整走一遍 |
| 完整 | D1 → D11 顺序 | 全部 11 张，含 RAG/记忆/安全/MCP/质量闭环 |

## 源码索引（图 ↔ 代码对照）

| 图 | 关键源码 |
|----|----------|
| D2 | `design_planning_generation_local_model/app/services/agent_engine.py:1402` |
| D3/D4 | `app/services/agent_tools.py` · `app/services/subagents.py` |
| D5 | `documents_review_local_model/backend/multi_agent/supervisor_graph.py:582` · `state.py` |
| D6 | `backend/multi_agent/agents.py:259` · `backend/clause_citation_validator.py` · `prompts.py` |
| D7 | `app/services/rag/vector_store.py` · `reranker.py` · `sec_filter.py` · `um_auth.py` |
| D8 | `app/services/agent_memory.py` · `openviking_client.py` |
| D9 | `app/services/agent_auth.py` · `backend/review_auth.py` |
| D10 | `app/services/mcp_manager.py` |
| D11 | `user_management/frontend/js/agent-chat.js` · `evals/` |
