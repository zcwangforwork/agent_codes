# 设计开发文档写作 Agent（DP）技术架构图

> 本文档通过多视角的 Mermaid 图表，详细描述写作 Agent（`design_planning_generation_local_model`，FastAPI :8003）的技术架构、Agent 状态机、多代理协作、RAG 检索流水线、HITL 交互流程与部署拓扑。
> **基线**：dev 分支 `70e52eb`（2026-11-17）代码级核查 ｜ 2026-11-18 绘制

---

## 1. 系统总体架构图（分层视图）

```mermaid
graph TB
    subgraph CLIENT["客户端层 - SPA「AI 文档写作」视图 :3000"]
        B1["agent-chat.js<br/>构建脚本移植自 agent.html<br/>IIFE 封装 + 鉴权注入"]
        B2["生成进度面板<br/>sticky 置顶卡片<br/>阶段芯片/章节五态/进度条"]
        B3["决策选项块 · 消息撤回重发<br/>深度思考折叠 · 多任务切换"]
    end

    subgraph GATEWAY["接入层 - FastAPI :8003（回退 :8004）· 71 端点"]
        R1["Agent API<br/>/api/agent/projects/:id/messages<br/>/resume · /history · /attachments"]
        R2["SSE 流式输出<br/>astream_events<br/>15s 静默心跳 ping"]
        R3["管理端点<br/>记忆/模板/MCP(ADMIN)<br/>知识库/文献检索"]
        R4["agent_auth<br/>JWT HS256 全端点验签<br/>会话按用户名隔离"]
    end

    subgraph AGENT["Agent 编排层 - LangGraph StateGraph"]
        A1["Main Agent<br/>ReAct 循环 _agent_node<br/>9 阶段提示词 + 规则锚定块"]
        A2["记忆召回<br/>ov_recall OpenViking<br/>ltm_recall PG+pgvector"]
        A3["HITL 控制<br/>_pre_tool_node<br/>interrupt / Command 恢复"]
        A4["工具执行<br/>ToolNode PHASE1_TOOLS<br/>_after_tools_node"]
        A5["MCP 热重载<br/>reload_mcp_tools<br/>重建图复用 checkpointer"]
    end

    subgraph SUBAGENT["子代理层 - create_agent 独立实例"]
        S1["outline_agent<br/>框架设计师<br/>4 级章节框架 JSON"]
        S2["chapter_agent<br/>章节编写师<br/>小节并行生成"]
        S3["summary_agent<br/>精简专家<br/>条款/参数/表格不可变"]
        S4["动态子代理<br/>spawn_subagent<br/>白名单工具 · 单层派生"]
    end

    subgraph TOOLS["工具层 - agent_tools.py · PHASE1_TOOLS 45+"]
        T1["检索组<br/>search_kb / search_attachment<br/>search_template / literature_search"]
        T2["生成组<br/>design_outline / write_chapter<br/>generate_section / revise_*"]
        T3["构建组<br/>build_docx + L1 秒级预检<br/>缺章/引用年份/术语"]
        T4["知识与外部<br/>ingest_attachment_to_kb<br/>web_search / read_paper"]
        T5["数据与校验<br/>sql_db_* / pgsql_*<br/>lint_chinese_norms / calculate_*"]
    end

    subgraph RAG["RAG 检索层"]
        RG1["Embedder<br/>qwen3-embedding:4b<br/>2560 维"]
        RG2["Vector Store<br/>ChromaDB 四类库<br/>密级 where 前置"]
        RG3["BM25<br/>中文分词<br/>医疗词典+停用词"]
        RG4["RRF 融合<br/>0.5 / 0.5<br/>排名倒数融合"]
        RG5["Reranker<br/>bge-reranker-v2-m3<br/>Cross-Encoder"]
    end

    subgraph MEMORY["记忆层"]
        M1["OpenViking<br/>跨会话 capture<br/>静默降级"]
        M2["PG + pgvector<br/>AsyncPostgresStore<br/>原子抽取+向量去重"]
        M3["context_manager<br/>滑动窗口 85% 阈值<br/>保留最近 15 轮"]
    end

    subgraph LLM["LLM 层 - 本地化"]
        L1["vLLM :8101<br/>Qwen3.5-122B-A10B GPTQ-Int4<br/>65536 窗口"]
        L2["ChatOpenAI 兼容<br/>temperature=0.3<br/>qwen3 reasoning / step3p5 tool-call"]
    end

    subgraph PARSE["文档解析层"]
        P1["MinerU (vLLM)<br/>视觉解析 PDF/扫描件<br/>28 页 14.7s"]
        P2["docx/pdf 零依赖<br/>快速文本路径<br/>大文件摘录按需读"]
    end

    subgraph EXT["外部能力层"]
        E1["MCP<br/>千问联网 search_pro 置顶<br/>GitHub MCP · 热重载"]
        E2["文献检索<br/>OpenAlex + PubMed<br/>免 key 双源"]
    end

    subgraph SEC["安全层"]
        SE1["sec_filter<br/>密级 0-3 enforce/shadow/off<br/>fail-closed"]
        SE2["um_auth P2 闸门<br/>um_doc_auth.json 清单<br/>UMR- 按人授权"]
    end

    subgraph STORE["存储层"]
        DB1[("SQLite<br/>LangGraph checkpoints<br/>每跳持久化")]
        DB2[("ChromaDB ×4<br/>法规363MB/上传/自建/UM同步")]
        DB3[("PostgreSQL<br/>UM 业务库 + pgvector 记忆")]
        DB4[("文件系统<br/>downloads / project_store<br/>template / .env")]
    end

    CLIENT --> GATEWAY
    GATEWAY --> AGENT
    AGENT --> SUBAGENT
    AGENT --> TOOLS
    TOOLS --> RAG
    TOOLS --> PARSE
    TOOLS --> EXT
    AGENT --> MEMORY
    AGENT --> LLM
    SUBAGENT --> LLM
    RAG --> SEC
    RAG --> STORE
    AGENT --> DB1
    MEMORY --> DB3
    PARSE --> DB2

    style AGENT fill:#F0F9FF,stroke:#38BDF8
    style SUBAGENT fill:#FFF7ED,stroke:#FB923C
    style RAG fill:#F0FDF4,stroke:#4ADE80
    style MEMORY fill:#F5F3FF,stroke:#A78BFA
    style SEC fill:#FEF2F2,stroke:#F87171
    style LLM fill:#F0FDF4,stroke:#4ADE80

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class B1,B2,B3 c2
class R1,R3,A1 c1
class R2,A5,E1,E2,P1 c3
class A4,T1,T2,T3,T4,T5 c4
class A2,A3,M1,M2,M3 c10
class S1,S2,S3,S4 c8
class L1,L2,RG5 c11
class RG1,RG2,RG4 c5
class RG3,P2 c6
class R4,SE1,SE2 c12
class DB1,DB2,DB3,DB4 st
style CLIENT fill:#F0F9FF,stroke:#38BDF8
style GATEWAY fill:#ECFEFF,stroke:#22D3EE
style AGENT fill:#EEF2FF,stroke:#818CF8
style SUBAGENT fill:#FFF7ED,stroke:#FB923C
style TOOLS fill:#F0FDFA,stroke:#2DD4BF
style RAG fill:#F0FDF4,stroke:#4ADE80
style MEMORY fill:#FDF4FF,stroke:#E879F9
style LLM fill:#F5F3FF,stroke:#A78BFA
style SEC fill:#FEF2F2,stroke:#F87171
style STORE fill:#F1F5F9,stroke:#94A3B8
```

---

## 2. Agent 状态机流程图（LangGraph StateGraph）

```mermaid
stateDiagram-v2
    [*] --> ov_recall: START 用户消息

    state ov_recall: OpenViking 跨会话记忆召回
    note right of ov_recall
        capture-only 模式
        viking_store / viking_add_resource
        结果经 state 注入 agent
        服务不可用静默降级
    end note

    ov_recall --> ltm_recall

    state ltm_recall: PG + pgvector 长期记忆检索
    note right of ltm_recall
        AsyncPostgresStore
        原子记忆抽取 + 向量去重
        format_memory_context 注入
    end note

    ltm_recall --> agent

    state agent: _agent_node 主 LLM 节点
    note right of agent
        1. 上下文压缩检查 (85% 阈值)
        2. 同步文档/附件/模板上下文
        3. 构建 9 阶段 System Prompt
           (规则锚定块 + 状态快照)
        4. LLM 决策 (ReAct, vLLM)
    end note

    agent --> tools_condition: LLM 回复

    state tools_condition <<choice>>
    tools_condition --> END: 无工具调用, 直接回复
    tools_condition --> pre_tools: 有工具调用

    state pre_tools: _pre_tool_node
    note right of pre_tools
        HITL 检查:
        - generate_section 调用?
        - auto_mode = True? 跳过
        - interrupt() 暂停等待用户
    end note

    pre_tools --> HITL_PAUSE: 策划确认流且非 auto_mode

    state HITL_PAUSE {
        [*] --> 等待用户确认
        等待用户确认 --> approve: 用户确认
        等待用户确认 --> edit: 用户修改
        等待用户确认 --> reject: 用户拒绝
        approve --> [*]: Command(resume=approve)
        edit --> [*]: Command(resume=edit)
        reject --> [*]: Command(resume=reject)
    }

    HITL_PAUSE --> tools: resume 恢复
    pre_tools --> tools: 非 HITL 工具, 直接执行

    state tools: ToolNode
    note right of tools
        执行工具 (45+):
        search_kb / search_attachment
        design_outline / write_chapter
        generate_section / revise_section
        summarize_section / build_docx
        literature_search / web_search
        spawn_subagent / MCP 工具
    end note

    tools --> after_tools

    state after_tools: _after_tools_node
    note right of after_tools
        结果写回 state:
        - outline / outline_status
        - generated_sections 更新
        - 附件映射/模板映射旁路回写
    end note

    after_tools --> ov_recall: 循环继续(记忆刷新)
    END --> [*]

    note left of tools
        每跳自动落 SQLite 检查点
        MCP 变更热重载重建图
        会话状态不丢失
    end note

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class ov_recall,ltm_recall c10
class agent c1
class tools_condition,pre_tools,HITL_PAUSE c7
class approve,edit,reject c7
class tools,after_tools c4
```

---

## 3. 多代理协作架构图

```mermaid
graph LR
    USER["用户<br/>SPA 写作视图 :3000"]

    subgraph MAIN["主代理 - Main Agent"]
        MA1["ReAct Agent<br/>SOP 流程引导<br/>工具调度 · 状态管理"]
        MA2["System Prompt<br/>9 阶段领域提示词<br/>规则锚定块 + TOOL_RULES"]
    end

    subgraph TOOLS_POOL["工具池 - PHASE1_TOOLS 45+"]
        TP_SEARCH["检索工具<br/>search_kb 等"]
        TP_GEN["生成工具<br/>outline/chapter/section"]
        TP_BUILD["构建工具<br/>build_docx + L1"]
        TP_EXT["外部能力<br/>MCP / 文献 / web"]
    end

    subgraph SUB_A["子代理A - outline_agent"]
        SA1["框架设计师<br/>独立 LLM 实例<br/>max_tokens 16384"]
        SA2["输入: doc_type + product_name<br/>search_kb 检索标准"]
        SA3["输出: 4 级章节框架 JSON<br/>章/节/小节/子小节<br/>key_standards 双挂靠"]
        SA1 --> SA2 --> SA3
    end

    subgraph SUB_B["子代理B - chapter_agent"]
        SB1["章节编写师<br/>独立 LLM 实例<br/>可多章并行"]
        SB2["输入: 框架 + 并行 RAG 结果<br/>+ 附件预分配 + 模板对位<br/>+ covered_digest 去重"]
        SB3["输出: 单章节 Markdown<br/>短句/列表/小表格风格"]
        SB1 --> SB2 --> SB3
    end

    subgraph SUB_C["子代理C - summary_agent"]
        SC1["精简专家<br/>纯文本处理 · 零工具"]
        SC2["输入: 小节原文<br/>目标字数/压缩比"]
        SC3["输出: 精简内容<br/>条款号/参数/表格结构不可变"]
        SC1 --> SC2 --> SC3
    end

    subgraph SUB_D["动态子代理 - spawn_subagent"]
        SD1["现场组装 · 用完即弃<br/>主代理撰写角色提示词"]
        SD2["工具从 SUBAGENT_TOOL_WHITELIST<br/>白名单选取 · 不可再派生"]
        SD1 --> SD2
    end

    subgraph STATE["共享状态 - AgentState"]
        ST1["outline<br/>框架JSON"]
        ST2["generated_sections<br/>已生成章节"]
        ST3["chapter_write_queue<br/>待生成队列"]
        ST4["current_chapter<br/>当前章节"]
        ST5["attachment_map<br/>附件预分配映射"]
        ST6["covered_digest<br/>跨章去重摘要"]
    end

    USER -->|"POST /messages"| MA1
    MA1 -->|"design_outline"| SA1
    MA1 -->|"write_chapter"| SB1
    MA1 -->|"summarize_section"| SC1
    MA1 -->|"spawn_subagent"| SD1

    SA3 -->|"写入"| ST1
    SB3 -->|"写入"| ST2
    ST1 -->|"读取"| SB2
    ST5 -->|"读取"| SB2

    MA1 --> TP_SEARCH
    MA1 --> TP_GEN
    MA1 --> TP_BUILD
    MA1 --> TP_EXT

    TP_SEARCH -->|"search_kb"| RAG["RAG 引擎<br/>混合检索+重排"]
    TP_GEN -->|"generate_section"| HITL["HITL 暂停"]
    TP_BUILD -->|"build_docx"| DOCX["Word 输出 + L1 预检"]
    TP_EXT -->|"MCP search_pro"| WEB["千问联网搜索"]

    style MAIN fill:#F0F9FF,stroke:#38BDF8
    style SUB_A fill:#FFF7ED,stroke:#FB923C
    style SUB_B fill:#F0FDF4,stroke:#4ADE80
    style SUB_C fill:#F5F3FF,stroke:#A78BFA
    style SUB_D fill:#FFF1F2,stroke:#FB7185
    style STATE fill:#F1F5F9,stroke:#94A3B8

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class USER c2
class MA1,MA2 c1
class TP_SEARCH,TP_GEN,TP_BUILD,TP_EXT c4
class SA1,SA2,SA3,SB1,SB2,SB3,SC1,SC2,SC3 c8
class SD1,SD2,ST1,ST2,ST3,ST4,ST5,ST6 c9
class RAG c5
class HITL c7
class DOCX c4
class WEB c3
```

---

## 4. RAG 检索流水线图

```mermaid
graph TB
    QUERY["查询来源<br/>search_kb query, top_k=15 / write_chapter 每小节 3 条检索词"]

    subgraph PREPROCESS["查询预处理"]
        PP1["_generate_search_queries<br/>LLM 按产品上下文生成检索词<br/>替代硬编码拼接"]
        PP2["Tokenizer 分词<br/>医疗器件词典 + 停用词表<br/>BM25 索引缓存复用"]
        PP1 --> PP2
    end

    subgraph VECTOR["向量检索路径"]
        V1["Embedder<br/>qwen3-embedding:4b<br/>Ollama :11434 · 2560 维"]
        V2["ChromaDB<br/>余弦相似度检索"]
        V3["SEC 密级 where 前置<br/>enforce 主防线<br/>chunk 无密级按 3"]
        V4["P2 按人授权<br/>UMR- 查 um_doc_auth.json<br/>清单缺失一律拒绝"]
        V1 --> V2 --> V3 --> V4
    end

    subgraph BM25["BM25 检索路径"]
        B1["BM25Okapi<br/>中文分词匹配"]
        B2["全量语料构建索引<br/>缓存 + Event 复用"]
        B3["collection > 5 万条<br/>跳过避免内存过载"]
        B1 --> B2 --> B3
    end

    subgraph FUSION["混合融合"]
        F1["RRF 排名倒数融合<br/>向量 0.5 / BM25 0.5<br/>对分数量纲免疫"]
        F2["候选复核<br/>overfetch + 逐条标记 denied<br/>[SEC §5.4 缓存不变]"]
        F1 --> F2
    end

    subgraph RERANK["重排序层"]
        RR1["bge-reranker-v2-m3<br/>568M Cross-Encoder"]
        RR2["单例 + 推理互斥锁<br/>防 tokenizers 并发崩溃"]
        RR3["截断 top_k"]
        RR1 --> RR2 --> RR3
    end

    subgraph OUTPUT["检索输出"]
        O1["附件命中置最高优先<br/>参数/数据/条款优先采用"]
        O2["结构化上下文注入 Prompt<br/>源标注 + 相关度"]
        O1 --> O2
    end

    subgraph SOURCE["数据源 - 四类库"]
        SRC1[("insulin_pump_kb<br/>共享法规库 363MB<br/>12065+ chunks")]
        SRC2[("qms_doc_uploads<br/>用户上传库")]
        SRC3[("kb_ 个人自建库<br/>标准法规/竞品等")]
        SRC4[("qms_doc_um_documents<br/>um_sync 同步库<br/>UMR- 研发前缀")]
    end

    QUERY --> PREPROCESS
    PREPROCESS --> VECTOR
    PREPROCESS --> BM25
    VECTOR --> FUSION
    BM25 --> FUSION
    FUSION --> RERANK
    RERANK --> OUTPUT

    SRC1 --> V2
    SRC1 --> B1
    SRC2 --> V2
    SRC3 --> V2
    SRC4 --> V4

    style RERANK fill:#FFF7ED,stroke:#FB923C
    style FUSION fill:#F0FDF4,stroke:#4ADE80
    style VECTOR fill:#FEF2F2,stroke:#F87171

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class QUERY c2
class PP1 c3
class PP2 c6
class V1,V2,V3,V4,F1,F2,O2 c5
class B1,B2,B3 c6
class RR1,RR2,RR3 c11
class O1 c3
class SRC1,SRC2,SRC3,SRC4 st
```

---

## 5. HITL 人机协同交互时序图

```mermaid
sequenceDiagram
    actor U as 用户
    participant F as 前端 agent-chat.js(SPA)
    participant A as Agent Engine
    participant L as LLM vLLM :8101
    participant T as ToolNode
    participant S as AsyncSqliteSaver

    U->>F: 输入消息
    F->>A: POST /api/agent/projects/:id/messages<br/>(Bearer JWT)

    Note over A: 加载状态 (检查点恢复) + 双记忆召回
    A->>S: aget_checkpoint(thread_id)
    S-->>A: 返回历史状态
    A->>A: ov_recall + ltm_recall 记忆注入
    A->>A: 上下文压缩检查 (85% / 保留 15 轮)

    A->>L: ainvoke(messages + tools)
    L-->>A: tool_calls: [generate_section]

    Note over A: _pre_tool_node 检测到 generate_section
    Note over A: auto_mode = false

    A->>A: interrupt(generate_section_approval)
    A->>S: 保存检查点 (暂停状态)
    A-->>F: SSE event: on_interrupt<br/>{section_name, message}

    F-->>U: 决策选项块卡片<br/>[确认] [修改] [拒绝]

    alt 用户确认 (approve)
        U->>F: 点击确认
        F->>A: POST /agent/.../resume {action: approve}
        A->>S: 加载暂停检查点
        A->>A: Command(resume=approve)
        A->>T: 执行 generate_section
        T->>L: 章节内容生成
        L-->>T: 返回章节内容
        T-->>A: ToolMessage(章节内容)
        A->>S: 保存检查点
        A-->>F: SSE: 章节内容 + tool_result
        F-->>U: 进度面板章节五态更新
    end

    alt 用户修改 (edit)
        U->>F: 修改指令后提交
        F->>A: POST /agent/.../resume {action: edit, content}
        A->>A: Command(resume=edit)
        A->>T: 执行 generate_section (带修改)
        T-->>A: 返回修订后章节
        A-->>F: SSE: 修订章节
    end

    alt 用户拒绝 (reject)
        U->>F: 点击拒绝
        F->>A: POST /agent/.../resume {action: reject}
        A->>A: Command(resume=reject)
        A->>A: 跳过该章节
        A-->>F: SSE: 跳过通知
    end

    Note over A,S: 全程状态自动持久化<br/>多任务切换后台流不中断(SSE 15s 心跳)<br/>支持进程重启后恢复
```

---

## 6. 部署架构图

```mermaid
graph TB
    subgraph SERVER["企业内网服务器 ly@192.168.1.250 · RTX PRO 6000 96GB"]
        subgraph APP["FastAPI 应用 :8003（回退 :8004）"]
            AP1["uvicorn ASGI<br/>nohup 守护 dp-8003.log<br/>PYTHONFAULTHANDLER"]
            AP2["FastAPI lifespan<br/>init_agent 编译图<br/>close_checkpointer"]
        end

        subgraph VLLM["vLLM :8101 主模型"]
            VL1["Qwen3.5-122B-A10B<br/>GPTQ-Int4 · 65536 窗口<br/>qwen3 reasoning-parser<br/>step3p5 tool-call-parser"]
        end

        subgraph MINERU["MinerU 视觉解析 vLLM"]
            MN1["PDF/扫描件 OCR<br/>28 页 14.7s"]
        end

        subgraph OLLAMA["Ollama :11434"]
            OL1["qwen3-embedding:4b<br/>2560 维向量"]
        end

        subgraph RERANK_SVC["Reranker"]
            RR1["bge-reranker-v2-m3<br/>显存自适应降级"]
        end

        subgraph STORE["本地存储"]
            ST1[("SQLite checkpoints<br/>会话/项目状态")]
            ST2[("ChromaDB ×4 库<br/>chroma_db_insulin_pump<br/>chroma_db_users")]
            ST3[("PostgreSQL<br/>UM 库 + pgvector 记忆")]
            ST4["downloads/ project_store/<br/>template/ .env(JWT·端点)"]
        end

        subgraph MCPCFG["MCP 配置"]
            MC1["app/data/mcp_servers.json<br/>千问 search_pro(置顶) + GitHub"]
        end

        subgraph SIBLING["同机兄弟服务"]
            SB1["UM Spring Boot :8080"]
            SB2["DR 审核 Agent :8012-14"]
        end
    end

    subgraph FE["前端服务 :3000"]
        FE1["http-server -c-1 无缓存<br/>SPA index.html + agent-chat.js<br/>内容哈希 ?v= 自动刷新"]
    end

    USER["用户浏览器<br/>http://192.168.1.250:3000"]

    USER -->|"HTTP/SSE + JWT"| FE1
    FE1 -->|"API 调用"| AP1
    AP1 -->|"OpenAI 兼容"| VL1
    AP1 -->|"子任务"| MN1
    AP1 -->|"embedding"| OL1
    AP1 -->|"重排"| RR1
    AP1 --> ST1
    AP1 --> ST2
    AP1 --> ST3
    AP1 --> MC1
    FE1 -.->|"L2 AI预审 _mapAuditType"| SB2
    AP1 -.->|"um_sync 差量同步"| SB1

    style SERVER fill:#ECFEFF,stroke:#22D3EE
    style VLLM fill:#F0FDF4,stroke:#4ADE80
    style SIBLING fill:#FFF7ED,stroke:#FB923C
    style FE fill:#F5F3FF,stroke:#A78BFA

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class USER,FE1 c2
class AP1,AP2 c1
class VL1,OL1,RR1 c11
class MN1,MC1 c3
class ST1,ST2,ST3,ST4 st
class SB1,SB2 c8
```

---

## 7. 完整请求处理数据流图

```mermaid
graph TB
    START(["用户在「AI 文档写作」视图输入消息"])

    STEP1["1. POST /api/agent/projects/:id/messages<br/>agent_auth JWT 验签 · 项目/会话按用户隔离"]
    STEP2["2. Agent Engine 加载状态<br/>AsyncSqliteSaver aget_checkpoint<br/>恢复对话历史与状态快照"]
    STEP3["3. 双记忆召回<br/>ov_recall OpenViking 跨会话<br/>ltm_recall PG+pgvector 长期"]
    STEP4["4. 上下文压缩检查<br/>estimate_tokens 超 85% 触发压缩<br/>保留最近 15 轮 · archived_messages 归档"]
    STEP5["5. 同步上下文<br/>set_current_doc_context / attachments / templates<br/>kb_user 密级 ContextVar"]
    STEP6["6. 构建 System Prompt<br/>9 阶段提示词 + 规则锚定块 + TOOL_RULES<br/>+ 状态快照 + 记忆块 + 技能召回"]
    STEP7X["7. LLM 决策 ReAct<br/>ChatOpenAI.ainvoke · vLLM Qwen3.5-122B<br/>返回回复或 tool_calls"]

    STEP7{"tools_condition<br/>路由判断"}
    STEP8["7a. 直接回复<br/>SSE 推送 token (rAF 批量滚动<br/>思维链帧缓冲 · 15s 心跳)"]
    STEP9["7b. 调用工具"]

    STEP10{"工具类型判断"}

    STEP_RAG["search_kb / search_attachment<br/>混合检索 RRF + 重排"]
    STEP_OUTLINE["design_outline<br/>子代理A 设计框架"]
    STEP_GEN["generate_section<br/>HITL 暂停"]
    STEP_WRITE["write_chapter<br/>子代理B 小节并行编写"]
    STEP_SUM["summarize_section<br/>子代理C 精简"]
    STEP_LIT["literature_search<br/>OpenAlex+PubMed"]
    STEP_WEB["web_search<br/>MCP search_pro 优先"]
    STEP_DOCX["build_docx<br/>Word 构建 + L1 预检"]
    STEP_INGEST["ingest_attachment_to_kb<br/>附件入库(密级标注)"]
    STEP_SPAWN["spawn_subagent<br/>动态子代理一次性任务"]

    STEP_HITL{"HITL 判断<br/>auto_mode?"}
    STEP_PAUSE["暂停 interrupt<br/>SSE on_interrupt<br/>决策选项块等待确认"]
    STEP_RESUME["用户 resume<br/>approve / edit / reject"]

    STEP_AFTER["_after_tools_node<br/>结果写回 state<br/>outline / generated_sections<br/>附件映射/模板映射旁路回写"]
    STEP_SAVE["AsyncSqliteSaver 保存检查点<br/>(消息时间戳随 checkpoint)"]
    STEP_LOOP["循环回到 Step 7<br/>继续 ReAct 决策"]

    STEP_END["完成<br/>build_docx 输出 + L1 预检结果<br/>L2 AI预审送 DR / um_sync 回写<br/>进度面板完成态下载"]

    START --> STEP1 --> STEP2 --> STEP3 --> STEP4 --> STEP5 --> STEP6 --> STEP7X --> STEP7
    STEP7 -->|"无工具调用"| STEP8 --> STEP_END
    STEP7 -->|"有工具调用"| STEP9 --> STEP10

    STEP10 --> STEP_RAG
    STEP10 --> STEP_OUTLINE
    STEP10 --> STEP_GEN
    STEP10 --> STEP_WRITE
    STEP10 --> STEP_SUM
    STEP10 --> STEP_LIT
    STEP10 --> STEP_WEB
    STEP10 --> STEP_DOCX
    STEP10 --> STEP_INGEST
    STEP10 --> STEP_SPAWN

    STEP_GEN --> STEP_HITL
    STEP_HITL -->|"非 auto_mode"| STEP_PAUSE --> STEP_RESUME --> STEP_AFTER
    STEP_HITL -->|"auto_mode = true"| STEP_AFTER

    STEP_RAG --> STEP_AFTER
    STEP_OUTLINE --> STEP_AFTER
    STEP_WRITE --> STEP_AFTER
    STEP_SUM --> STEP_AFTER
    STEP_LIT --> STEP_AFTER
    STEP_WEB --> STEP_AFTER
    STEP_DOCX --> STEP_AFTER
    STEP_INGEST --> STEP_AFTER
    STEP_SPAWN --> STEP_AFTER

    STEP_AFTER --> STEP_SAVE --> STEP_LOOP --> STEP7X

    style STEP_PAUSE fill:#FFF7ED,stroke:#FB923C
    style STEP_SAVE fill:#F0FDF4,stroke:#4ADE80
    style STEP_END fill:#F0F9FF,stroke:#38BDF8
    style STEP3 fill:#F5F3FF,stroke:#A78BFA

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class START,STEP_END se
class STEP1,STEP6,STEP_LOOP c1
class STEP2,STEP_AFTER,STEP_DOCX,STEP_INGEST c4
class STEP3,STEP4 c10
class STEP5,STEP8,STEP_LIT,STEP_WEB c3
class STEP7X c11
class STEP7,STEP_HITL,STEP_RESUME c7
class STEP_OUTLINE,STEP_WRITE,STEP_SUM c8
class STEP_GEN c7
class STEP_SPAWN c9
class STEP_RAG c5
class STEP9,STEP10 c4
```

---

## 8. Agent 状态快照结构图

```mermaid
graph LR
    subgraph STATE["AgentState - TypedDict (agent_state.py)"]
        M["messages<br/>消息历史<br/>add_messages 累加<br/>+ 时间戳"]

        subgraph S1["产品画像"]
            S1A["product_name"]
            S1B["product_classification"]
            S1C["product_intended_use"]
            S1D["product_status<br/>confirmed / partial"]
        end

        subgraph S2["标准适用性"]
            S2A["confirmed_standards<br/>list"]
            S2B["candidate_standards<br/>list"]
            S2C["standards_status"]
        end

        subgraph S3["内容采集"]
            S3A["content_sections dict<br/>域: status,<br/>items_confirmed,<br/>items_skipped"]
        end

        subgraph S4["文档生成"]
            S4A["generated_sections<br/>dict 章节标题: content"]
            S4B["document_status"]
            S4C["doc_version / revision_entries<br/>受控文件升版状态机"]
        end

        subgraph S56["追溯与审核"]
            S5A["traceability_status"]
            S6A["review_status"]
        end

        subgraph MA["多代理协作"]
            MA1["outline JSON 框架"]
            MA2["outline_status<br/>not_started/draft/<br/>confirmed/revised"]
            MA3["current_chapter"]
            MA4["chapter_write_queue list"]
        end

        subgraph ATT["附件与模板"]
            ATT1["attachments list<br/>file_id/filename/preview/<br/>full_text/status"]
            ATT2["attachment_map<br/>附件→章节预分配"]
            ATT3["template_map + writing_style<br/>四档风格/自定义描述"]
        end

        subgraph CTRL["控制标志"]
            C1["doc_type<br/>163 类目标文档"]
            C2["auto_mode<br/>跳过 HITL"]
            C3["unresolved_items<br/>待处理项"]
            C4["supplementary_prompts<br/>累积补充提示词"]
            C5["archived_messages<br/>压缩归档(history 回放)"]
        end
    end

    PERSIST[("AsyncSqliteSaver<br/>SQLite 每轮自动持久化<br/>HITL 中断恢复 · 多任务切换续播")]

    STATE -.->|"自动检查点"| PERSIST
    PERSIST -.->|"恢复"| STATE

    style S1 fill:#F0F9FF,stroke:#38BDF8
    style S2 fill:#F0FDF4,stroke:#4ADE80
    style S4 fill:#F5F3FF,stroke:#A78BFA
    style MA fill:#F1F5F9,stroke:#94A3B8
    style ATT fill:#FFF7ED,stroke:#FB923C
    style PERSIST fill:#FEF2F2,stroke:#F87171

classDef c1 fill:#EEF2FF,stroke:#818CF8,stroke-width:1.5px,color:#28253D;
classDef c2 fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#28253D;
classDef c3 fill:#ECFEFF,stroke:#22D3EE,stroke-width:1.5px,color:#28253D;
classDef c4 fill:#F0FDFA,stroke:#2DD4BF,stroke-width:1.5px,color:#28253D;
classDef c5 fill:#F0FDF4,stroke:#4ADE80,stroke-width:1.5px,color:#28253D;
classDef c6 fill:#F7FEE7,stroke:#A3E635,stroke-width:1.5px,color:#28253D;
classDef c7 fill:#FEFCE8,stroke:#FACC15,stroke-width:1.5px,color:#28253D;
classDef c8 fill:#FFF7ED,stroke:#FB923C,stroke-width:1.5px,color:#28253D;
classDef c9 fill:#FFF1F2,stroke:#FB7185,stroke-width:1.5px,color:#28253D;
classDef c10 fill:#FDF4FF,stroke:#E879F9,stroke-width:1.5px,color:#28253D;
classDef c11 fill:#F5F3FF,stroke:#A78BFA,stroke-width:1.5px,color:#28253D;
classDef c12 fill:#FEF2F2,stroke:#F87171,stroke-width:1.5px,color:#28253D;
classDef st fill:#F1F5F9,stroke:#94A3B8,stroke-width:1.5px,color:#28253D;
classDef se fill:#28253D,stroke:#28253D,color:#FFFFFF;
class M c3
class S1A,S1B,S1C,S1D c2
class S2A,S2B,S2C c5
class S3A c6
class S4A,S4B,S4C c8
class S5A,S6A c3
class MA1,MA2,MA3,MA4 c9
class ATT1,ATT2,ATT3 c7
class C1,C2,C3,C4,C5 c1
```

---

## 9. 图例与说明

| 图表编号 | 名称 | 视角 | 说明 |
|----------|------|------|------|
| 1 | 系统总体架构图 | 分层视图 | 展示客户端、接入层、Agent 编排（含记忆召回/MCP 热重载）、子代理、工具、RAG、记忆、LLM、安全、存储等全部层级 |
| 2 | Agent 状态机流程图 | LangGraph 视角 | 展示 StateGraph 节点流转（双记忆召回 → ReAct → HITL → 工具循环）、interrupt/Command 恢复机制 |
| 3 | 多代理协作架构图 | Agent 协作视角 | 展示主代理与 3 个静态子代理 + 动态子代理的调用关系和共享状态 |
| 4 | RAG 检索流水线图 | 检索视角 | 展示 LLM 检索词生成 + 向量/BM25 双路 + RRF 融合 + Cross-Encoder 重排 + 密级/P2 双闸门 |
| 5 | HITL 交互时序图 | 交互视角 | 展示 generate_section 确认/修改/拒绝的完整时序与检查点持久化 |
| 6 | 部署架构图 | 部署视角 | 展示内网单卡服务器上的服务、端口、模型与存储，及与 UM/DR/SPA 的关系 |
| 7 | 完整请求处理数据流图 | 端到端视角 | 展示从用户输入（含双记忆召回、密级上下文）到文档输出（L1 预检/L2 送审）的完整数据流转 |
| 8 | Agent 状态快照结构图 | 数据视角 | 展示 AgentState 的步骤字段、多代理字段、附件模板映射与 SQLite 持久化机制 |

> **渲染说明**：以上 Mermaid 图表可在 GitHub、VS Code（Mermaid 插件）、Typora、Notion 等支持 Mermaid 的编辑器中直接渲染。也可使用 [mermaid.live](https://mermaid.live) 在线预览。
