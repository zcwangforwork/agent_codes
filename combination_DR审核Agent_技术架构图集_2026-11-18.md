# 体系文件审核 Agent（DR）技术架构图

> 本文档通过多视角的 Mermaid 图表，详细描述审核 Agent（`documents_review_local_model/backend`，FastAPI :8012）的技术架构、Supervisor 多 Agent 状态机、Send API 并行协作、RAG 检索流水线、HITL 检查点交互流程与部署拓扑。
> **基线**：dev 分支 `70e52eb`（2026-11-17）代码级核查 ｜ 2026-11-18 绘制

---

## 1. 系统总体架构图（分层视图）

```mermaid
graph TB
    subgraph CLIENT["客户端层 - 两个入口"]
        B1["SPA「AI 文档审核」视图<br/>agent-review.js 构建移植<br/>审核独立窗口 · 会话恢复"]
        B2["DP「L2 AI 预审」入口<br/>agent-chat.js 端口探测<br/>8012→8013→8014 直连<br/>_mapAuditType 七档映射"]
    end

    subgraph GATEWAY["接入层 - FastAPI :8012（回退 :8013/:8014）· 35 端点"]
        R1["审核 API<br/>/api/audit/upload (audit_type Form)<br/>/api/audit/stream (SSE)<br/>/api/audit/session 会话管理"]
        R2["自由对话模式<br/>无文档直接问答<br/>法规问题"]
        R3["review_auth<br/>JWT HS256 全端点验签<br/>与 UM 共享密钥"]
    end

    subgraph ORCH["多 Agent 编排层 - Supervisor StateGraph"]
        A1["Send API fan-out<br/>_dispatch_chapters<br/>每章一个 Send(packet)"]
        A2["reducer 汇集<br/>chapter_results<br/>Annotated operator.add"]
        A3["3 个 interrupt 检查点<br/>分章确认/结果确认/完成确认<br/>Command 恢复"]
        A4["re-audit 循环<br/>定点重审 ≤ MAX_RE_AUDIT_CYCLES<br/>chat 对话环"]
        A5["双拓扑<br/>一次性审核 / 对话循环<br/>conversation_mode 切换"]
    end

    subgraph SUBAGENT["子 Agent 层 - multi_agent/agents.py"]
        S1["analyze_structure<br/>结构分析<br/>章节归属切分"]
        S2["audit_chapter ×N<br/>章节审核<br/>章内小节并发"]
        S3["synthesize_report<br/>综合报告<br/>跨节交叉验证"]
        S4["dedupe_chapters<br/>结果去重"]
        S5["re_audit_clear<br/>定点重审清理"]
        S6["chat_response<br/>summarize_conversation<br/>自由对话/摘要"]
    end

    subgraph STRATEGY["审核策略层"]
        G1["AUDIT_STRATEGIST<br/>逐节完整度评分 1-5<br/>quick(4-5)/standard(2-3)/deep(1)"]
        G2["关注标准路由<br/>ISO 14971 / ISO 13485<br/>IEC 62304 / MDR / GMP"]
    end

    subgraph VALIDATOR["客观校验层"]
        V1["clause_citation_validator<br/>正则提取标准号+条款号<br/>与检索片段白名单比对<br/>未命中标 ⚠ 待核实"]
    end

    subgraph RAG["RAG 检索层"]
        RG1["rag_retriever<br/>医疗法规知识库<br/>小节级知识检索"]
        RG2["附件最高优先<br/>送审文档自带附件<br/>参数/条款优先采用"]
        RG3["Reranker<br/>bge-reranker<br/>Cross-Encoder 重排"]
    end

    subgraph LLM["LLM 层 - 本地化共用"]
        L1["vLLM :8101<br/>Qwen3.5-122B-A10B Int4<br/>与 DP 三系统共用"]
    end

    subgraph PARSE["文档解析层"]
        P1["doc_processor<br/>outline/sections 切分<br/>2/4 级层级 + breadcrumb"]
        P2["SegmentState<br/>segment_size=4000<br/>长文档分段管理"]
        P3["MinerU 视觉解析<br/>扫描件 PDF"]
    end

    subgraph STORE["存储层"]
        DB1[("SQLite checkpoints<br/>审核状态落库<br/>from_seq 增量重放恢复")]
        DB2[("ChromaDB<br/>医疗法规向量库")]
        DB3["temp/ 上传临时文件<br/>Word 报告导出"]
    end

    subgraph LINK["跨系统联动层"]
        K1["um_sync 双库反哺<br/>UM 文档 ↔ 审核知识库"]
        K2["报告卡片回流<br/>L2 预审结果嵌入 DP 对话"]
    end

    CLIENT --> GATEWAY
    GATEWAY --> ORCH
    ORCH --> SUBAGENT
    ORCH --> STRATEGY
    SUBAGENT --> RAG
    SUBAGENT --> VALIDATOR
    SUBAGENT --> LLM
    GATEWAY --> PARSE
    RAG --> DB2
    ORCH --> DB1
    PARSE --> DB3
    LINK --> RAG

    style ORCH fill:#F0F9FF,stroke:#38BDF8
    style SUBAGENT fill:#FFF7ED,stroke:#FB923C
    style VALIDATOR fill:#FEF2F2,stroke:#F87171
    style RAG fill:#F0FDF4,stroke:#4ADE80
    style STRATEGY fill:#F5F3FF,stroke:#A78BFA
    style LINK fill:#F1F5F9,stroke:#94A3B8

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
class B1,B2 c2
class R1 c1
class R2 c3
class R3 c12
class A1 c1
class A2 c9
class A3 c7
class A4 c8
class A5 c3
class S1 c3
class S2 c8
class S3 c9
class S4 c4
class S5 c10
class S6 c3
class G1,G2 c8
class V1 c12
class RG1 c5
class RG2 c6
class RG3 c11
class L1 c11
class P1 c4
class P2,P3,K1,K2 c3
class DB1,DB2,DB3 st
style ORCH fill:#EEF2FF,stroke:#818CF8
style SUBAGENT fill:#FFF7ED,stroke:#FB923C
style VALIDATOR fill:#FEF2F2,stroke:#F87171
style RAG fill:#F0FDF4,stroke:#4ADE80
style STRATEGY fill:#FFF7ED,stroke:#FB923C
style LINK fill:#F1F5F9,stroke:#94A3B8
```

---

## 2. Agent 状态机流程图（Supervisor StateGraph · 对话循环拓扑）

```mermaid
stateDiagram-v2
    [*] --> analyze_structure: START 上传文档

    state analyze_structure: 结构分析 Agent
    note right of analyze_structure
        doc_processor 解析
        outline + sections (2/4 级)
        生成 chapter_structure
        章节归属 + subsection_indices
    end note

    analyze_structure --> checkpoint_structure

    state checkpoint_structure: 分章确认检查点
    note right of checkpoint_structure
        interrupt() 暂停
        意图分类:
        approve / adjust /
        supplement / skip
    end note

    checkpoint_structure --> dispatch: 确认后

    state dispatch <<choice>>
    note right of dispatch
        _dispatch_chapters
        每章一个 Send(packet)
        无可审章节 → 直达 synthesize
    end note

    dispatch --> audit_chapter: Send() fan-out ×N

    state audit_chapter: 章节审核 Agent (并行 ×N)
    note right of audit_chapter
        收到 ChapterAuditPacket 作为完整输入
        章内小节 Semaphore 并发 (默认 3)
        每小节: 检索法规 → LLM 对照审核
        → 严重度四级 + 证据锚定
        → 条款引用客观校验
        返回 {"chapter_results": [结果]}
        reducer operator.add 自动汇集
    end note

    audit_chapter --> dedupe_chapters
    dedupe_chapters: 结果去重合并
    dedupe_chapters --> checkpoint_post_audit

    state checkpoint_post_audit: 审核结果确认检查点
    note right of checkpoint_post_audit
        interrupt() 暂停
        意图分类:
        regenerate(定点重审) /
        synthesize(继续综合)
    end note

    checkpoint_post_audit --> re_audit_clear: re_audit
    state re_audit_clear: 定点重审清理
    note right of re_audit_clear
        换标准 / 聚焦整改验证
        补充上下文注入 / 跳过节
        循环上限 MAX_RE_AUDIT_CYCLES
    end note
    re_audit_clear --> dispatch: 重新 Send 派发 ×M

    checkpoint_post_audit --> synthesize_report: synthesize

    state synthesize_report: 综合报告 Agent
    note right of synthesize_report
        章节间交叉验证
        跨节矛盾 / 一致性 / 共性问题
        汇总 + 章节摘要 → final_report
    end note

    synthesize_report --> checkpoint_post_completion

    state checkpoint_post_completion: 报告完成检查点
    note right of checkpoint_post_completion
        interrupt() 暂停
        chat(自由问答) /
        summarize(长对话摘要) /
        end(导出结束)
    end note

    checkpoint_post_completion --> chat_response: chat
    state chat_response: 自由对话
    summarize_conversation: 长对话摘要压缩
    checkpoint_post_completion --> summarize_conversation: summarize
    summarize_conversation --> chat_response
    chat_response --> checkpoint_post_completion: 对话环

    checkpoint_post_completion --> [*]: end · Word 报告导出

    note left of audit_chapter
        一次性拓扑(conversation_mode=false):
        analyze_structure → dispatch
        → audit_chapter ×N
        → synthesize_report → END
        (无检查点, 单遍完成)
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
class analyze_structure c3
class checkpoint_structure,checkpoint_post_audit,checkpoint_post_completion,dispatch c7
class audit_chapter c1
class dedupe_chapters c4
class re_audit_clear c8
class synthesize_report c9
class chat_response,summarize_conversation c10
```

---

## 3. 多代理协作架构图

```mermaid
graph LR
    USER["用户<br/>SPA 审核视图 / DP L2 预审"]

    subgraph SUPER["Supervisor - 全局编排"]
        SU1["build_supervisor_graph<br/>StateGraph(MultiAgentState)<br/>Send API 派发"]
        SU2["检查点意图路由<br/>interrupt + Command<br/>re-audit / chat 环"]
    end

    subgraph PACKET["Send 派发单元"]
        PK1["ChapterAuditPacket<br/>chapter_idx / chapter_title<br/>subsections[] / doc_type"]
    end

    subgraph SUB_1["结构分析 Agent"]
        A1["analyze_structure<br/>章节归属切分"]
        A2["输入: outline + sections"]
        A3["输出: chapter_structure<br/>+ outline_summary"]
        A1 --> A2 --> A3
    end

    subgraph SUB_2["章节审核 Agent ×N 并行"]
        B1["audit_chapter<br/>闭包绑定 LLM + retriever"]
        B2["输入: Send packet<br/>章内小节 Semaphore(3)"]
        B3["输出: subsection_results<br/>+ chapter_summary<br/>严重度四色统计"]
        B1 --> B2 --> B3
    end

    subgraph SUB_3["综合报告 Agent"]
        C1["synthesize_report"]
        C2["输入: chapter_results ×N<br/>交叉验证 contradictions"]
        C3["输出: final_report<br/>Word 导出"]
        C1 --> C2 --> C3
    end

    subgraph INNER["章节审核内部流水"]
        I1["_retrieve_section_knowledge<br/>小节级 RAG 检索"]
        I2["_audit_one_subsection<br/>LLM 对照法规逐条比对"]
        I3["clause_citation_validator<br/>条款引用白名单校验"]
        I1 --> I2 --> I3
    end

    subgraph STATE["共享状态 - MultiAgentState"]
        ST1["chapter_structure<br/>章节归属"]
        ST2["chapter_results<br/>Annotated operator.add<br/>并行写无锁汇集"]
        ST3["subsection_results<br/>展平逐小节结果"]
        ST4["contradictions<br/>跨节矛盾"]
        ST5["re_audit_chapters /<br/>skip_chapters /<br/>revision_requests"]
        ST6["messages<br/>add_messages"]
    end

    USER -->|"POST /audit/upload"| SU1
    SU1 -->|"结构分析"| A1
    SU1 -->|"每章 Send(packet)"| PK1
    PK1 --> B1
    B1 --- INNER
    B3 -->|"reducer 汇集"| ST2
    ST2 -->|"读取"| C2
    A3 -->|"写入"| ST1
    C3 --> ST6

    style SUPER fill:#F0F9FF,stroke:#38BDF8
    style SUB_1 fill:#FFF7ED,stroke:#FB923C
    style SUB_2 fill:#F0FDF4,stroke:#4ADE80
    style SUB_3 fill:#F5F3FF,stroke:#A78BFA
    style PACKET fill:#FFF1F2,stroke:#FB7185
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
class SU1 c1
class SU2 c7
class PK1 c9
class A1,A2,A3 c3
class B1,B2,B3 c8
class C1,C2,C3 c9
class I1 c5
class I2 c11
class I3 c12
class ST1,ST6 c3
class ST2,ST3 c9
class ST4 c12
class ST5 c7
```

---

## 4. RAG 检索流水线图

```mermaid
graph TB
    QUERY["查询来源<br/>_retrieve_section_knowledge(小节标题 + doc_type)<br/>自由对话问题"]

    subgraph PREPROCESS["查询构建"]
        PP1["小节标题 + breadcrumb<br/>+ doc_type 领域限定"]
        PP2["七档 audit_type 路由<br/>risk_management / design_dev /<br/>software_compliance / registration /<br/>production_quality / system_construction / general"]
        PP1 --> PP2
    end

    subgraph VECTOR["向量检索路径"]
        V1["Embedder<br/>qwen3-embedding:4b<br/>2560 维"]
        V2["ChromaDB<br/>医疗法规库<br/>余弦相似度"]
        V3["密级过滤<br/>与 DP 同源 SEC 体系"]
        V1 --> V2 --> V3
    end

    subgraph BM25["BM25 检索路径"]
        B1["BM25Okapi<br/>中文分词"]
        B2["法规标准号<br/>精确匹配增强"]
        B1 --> B2
    end

    subgraph FUSION["混合融合"]
        F1["多路结果合并<br/>来源去重"]
        F2["附件优先标注<br/>送审文档自带材料<br/>最高优先级"]
        F1 --> F2
    end

    subgraph RERANK["重排序层"]
        RR1["bge-reranker<br/>Cross-Encoder"]
        RR2["相关性二次排序<br/>截断 top_k"]
        RR1 --> RR2
    end

    subgraph OUTPUT["检索输出 - 双消费方"]
        O1["section_knowledge<br/>注入审核 System Prompt<br/>作为比对基准"]
        O2["条款白名单<br/>供 clause_citation_validator<br/>客观校验引用合法性"]
        O1 --> O2
    end

    subgraph SOURCE["数据源"]
        SRC1[("医疗法规标准库<br/>ISO/GB/YY/NMPA 全文<br/>chunk 化")]
        SRC2[("um_sync 同步库<br/>UM 体系文档反哺")]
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
    SRC2 --> F1

    style RERANK fill:#FFF7ED,stroke:#FB923C
    style FUSION fill:#F0FDF4,stroke:#4ADE80
    style OUTPUT fill:#FEF2F2,stroke:#F87171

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
class PP2 c8
class V1,V2,V3 c5
class B1,B2 c6
class F1 c5
class F2 c7
class RR1,RR2 c11
class O1 c5
class O2 c12
class SRC1,SRC2 st
style PREPROCESS fill:#ECFEFF,stroke:#22D3EE
style VECTOR fill:#F0FDF4,stroke:#4ADE80
style BM25 fill:#F7FEE7,stroke:#A3E635
style FUSION fill:#F0FDF4,stroke:#4ADE80
style RERANK fill:#F5F3FF,stroke:#A78BFA
style OUTPUT fill:#FEF2F2,stroke:#F87171
```

---

## 5. HITL 检查点交互时序图

```mermaid
sequenceDiagram
    actor U as 用户
    participant F as 前端 agent-review.js
    participant A as DR Engine (FastAPI)
    participant G as Supervisor Graph
    participant AC as audit_chapter ×N
    participant S as Checkpointer (SQLite)

    U->>F: 上传文档 + 选择审核类型(七档)
    F->>A: POST /api/audit/upload (JWT)

    Note over A: 文档解析 + 初始化
    A->>A: doc_processor 解析 outline/sections
    A->>G: make_multi_agent_initial_state<br/>(document_type=audit_type)
    G->>S: 编译图 (checkpointer)

    G-->>F: SSE: 结构分析完成<br/>章节清单 + 小节数统计

    Note over G: checkpoint_structure interrupt
    G->>S: 保存暂停检查点
    G-->>F: SSE: 分章确认请求
    F-->>U: 章节确认界面 [确认/调整/跳过]

    alt 用户确认 (approve)
        U->>F: 确认章节划分
        F->>A: POST resume {intent: approve}
        A->>G: Command(resume)
    end
    alt 用户调整 (adjust / skip)
        U->>F: 增删章节 / 跳过部分
        F->>A: POST resume {intent: adjust, ...}
        A->>G: Command(resume=修订结构)
    end

    Note over G,AC: Send() fan-out ×N 章并行
    G->>AC: 每章一个 ChapterAuditPacket
    loop 每章内小节 (Semaphore 限流)
        AC->>AC: 小节知识检索 (RAG)
        AC->>AC: LLM 对照法规审核
        AC->>AC: 严重度分级 + 证据锚定
        AC->>AC: 条款引用客观校验 (⚠ 待核实)
        AC-->>F: SSE: 审核进度事件
    end
    AC->>G: chapter_results (reducer 汇集)
    G->>G: dedupe_chapters 去重

    Note over G: checkpoint_post_audit interrupt
    G->>S: 保存暂停检查点
    G-->>F: SSE: 审核结果 + 确认请求
    F-->>U: 结果看板 [继续综合/定点重审]

    alt 定点重审 (regenerate)
        U->>F: 选择章节 + 换标准/聚焦整改
        F->>A: POST resume {intent: regenerate, chapters, standard}
        A->>G: re_audit_clear → 重新 Send 派发
        Note over G: 循环 ≤ MAX_RE_AUDIT_CYCLES
    end
    alt 继续综合 (synthesize)
        U->>F: 确认继续
        F->>A: POST resume {intent: synthesize}
        A->>G: synthesize_report
        G->>G: 跨节交叉验证 + 汇总
    end

    Note over G: checkpoint_post_completion interrupt
    G-->>F: SSE: 报告完成
    F-->>U: [导出 Word] [继续对话] [结束]

    alt 继续对话 (chat)
        U->>F: 追问审核结论
        F->>A: POST 对话消息
        A->>G: chat_response (长对话自动 summarize)
        G-->>F: SSE: 对话回复 → 回到完成确认
    end
    alt 导出结束 (end)
        U->>F: 点击导出
        F->>A: GET Word 报告下载
        F-->>U: 审核报告 .docx
    end

    Note over A,S: 审核状态全程落库<br/>刷新/断线后 from_seq 增量重放恢复<br/>DP L2 预审走同一链路(检查点自动确认)
```

---

## 6. 部署架构图

```mermaid
graph TB
    subgraph SERVER["企业内网服务器 ly@192.168.1.250 · RTX PRO 6000 96GB"]
        subgraph APP["DR FastAPI :8012（回退 :8013/:8014）"]
            AP1["uvicorn ASGI<br/>backend/run.py<br/>conda env_01"]
            AP2["35 端点<br/>upload / stream / session<br/>Word 导出"]
        end

        subgraph VLLM["vLLM :8101 主模型（三系统共用）"]
            VL1["Qwen3.5-122B-A10B<br/>GPTQ-Int4 · 65536 窗口"]
        end

        subgraph RERANK_SVC["Reranker"]
            RR1["bge-reranker<br/>显存自适应"]
        end

        subgraph STORE["本地存储"]
            ST1[("SQLite checkpoints<br/>审核会话状态<br/>from_seq 恢复")]
            ST2[("ChromaDB<br/>医疗法规向量库")]
            ST3["temp/ 上传临时文件<br/>Word 报告产物"]
        end

        subgraph SIBLING["同机兄弟服务"]
            SB1["DP 写作 Agent :8003/8004"]
            SB2["UM Spring Boot :8080"]
        end
    end

    subgraph FE["前端服务 :3000"]
        FE1["SPA agent-review.js<br/>「AI 文档审核」视图"]
        FE2["DP agent-chat.js<br/>L2 AI 预审入口"]
    end

    USER["用户浏览器<br/>http://192.168.1.250:3000"]

    USER -->|"HTTP/SSE + JWT"| FE1
    FE1 -->|"API 调用(端口探测)"| AP1
    FE2 -.->|"L2 预审 _mapAuditType<br/>事件驱动轮询"| AP1
    AP1 -->|"OpenAI 兼容"| VL1
    AP1 -->|"重排"| RR1
    AP1 --> ST1
    AP1 --> ST2
    AP1 --> ST3
    AP1 -.->|"um_sync 双库反哺"| SB2

    style SERVER fill:#ECFEFF,stroke:#22D3EE
    style VLLM fill:#F0FDF4,stroke:#4ADE80
    style FE fill:#F5F3FF,stroke:#A78BFA
    style SIBLING fill:#FFF7ED,stroke:#FB923C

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
class USER,FE1,FE2 c2
class AP1,AP2 c1
class VL1,RR1 c11
class ST1,ST2,ST3 st
class SB1,SB2 c8
```

---

## 7. 完整请求处理数据流图

```mermaid
graph TB
    START(["用户上传 .docx/.pdf + 选择审核类型"])

    STEP1["1. POST /api/audit/upload<br/>review_auth JWT 验签<br/>audit_type ∈ 七档(非法回退 general)"]
    STEP2["2. 流式写入临时文件<br/>避免全量加载内存"]
    STEP3["3. doc_processor 解析<br/>outline + sections 切分<br/>2/4 级层级 + breadcrumb"]
    STEP4["4. SegmentState 创建<br/>session_id / document_text /<br/>audit_type / segment_size=4000"]
    STEP5["5. make_multi_agent_initial_state<br/>document_type=audit_type<br/>驱动领域审核档提示词"]
    STEP6["6. compile_supervisor_graph<br/>build + compile(checkpointer)<br/>conversation_mode 拓扑选择"]
    STEP7["7. astream_events 流式执行<br/>SSE 推送进度 → 前端"]

    STEP8["8. analyze_structure<br/>章节归属 chapter_structure<br/>章节清单 SSE 透出"]
    STEP9{"checkpoint_structure<br/>分章确认 interrupt"}
    STEP_PAUSE1["等待用户<br/>approve / adjust / skip"]
    STEP10["10. _dispatch_chapters<br/>每章 Send(ChapterAuditPacket)<br/>fan-out ×N 并行"]

    STEP11["11. audit_chapter ×N<br/>章内小节 Semaphore(3) 并发"]
    STEP11A["11a. 小节知识检索<br/>_retrieve_section_knowledge<br/>RAG + 附件最高优先"]
    STEP11B["11b. LLM 对照审核<br/>_audit_one_subsection<br/>逐条比对法规"]
    STEP11C["11c. 严重度分级<br/>critical/major/minor/suggestion<br/>+ 证据锚定 ≤50 字摘录"]
    STEP11D["11d. 条款引用校验<br/>正则提取 vs 白名单<br/>未命中 ⚠ 待核实"]

    STEP12["12. reducer 汇集<br/>chapter_results operator.add<br/>并行写无锁合并"]
    STEP13["13. dedupe_chapters 去重"]
    STEP14{"checkpoint_post_audit<br/>结果确认 interrupt"}
    STEP_RE["re_audit_clear<br/>换标准/聚焦整改/补充上下文<br/>→ 回到 Step 10 (≤上限)"]
    STEP15["15. synthesize_report<br/>交叉验证 contradictions<br/>汇总 + 章节摘要"]

    STEP16{"checkpoint_post_completion<br/>完成确认 interrupt"}
    STEP_CHAT["chat_response 对话环<br/>长对话 summarize 压缩"]
    STEP17["17. final_report → Word 导出<br/>严重度统计 + 章节明细"]
    STEP_END(["END · 下载 .docx<br/>会话状态落库 from_seq 可恢复"])

    START --> STEP1 --> STEP2 --> STEP3 --> STEP4 --> STEP5 --> STEP6 --> STEP7
    STEP7 --> STEP8 --> STEP9
    STEP9 -->|"暂停"| STEP_PAUSE1 --> STEP10
    STEP9 -->|"auto(DP L2)"| STEP10
    STEP10 --> STEP11 --> STEP11A --> STEP11B --> STEP11C --> STEP11D --> STEP12
    STEP12 --> STEP13 --> STEP14
    STEP14 -->|"regenerate"| STEP_RE --> STEP10
    STEP14 -->|"synthesize"| STEP15 --> STEP16
    STEP16 -->|"chat"| STEP_CHAT --> STEP16
    STEP16 -->|"end"| STEP17 --> STEP_END

    style STEP9 fill:#FFF7ED,stroke:#FB923C
    style STEP14 fill:#FFF7ED,stroke:#FB923C
    style STEP16 fill:#FFF7ED,stroke:#FB923C
    style STEP12 fill:#F0FDF4,stroke:#4ADE80
    style STEP_END fill:#F0F9FF,stroke:#38BDF8
    style STEP11D fill:#FEF2F2,stroke:#F87171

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
class STEP1 c12
class STEP2,STEP3,STEP13,STEP17 c4
class STEP4,STEP7,STEP8 c3
class STEP5 c8
class STEP6 c1
class STEP_PAUSE1,STEP_RE c7
class STEP10 c9
class STEP11 c1
class STEP11A c5
class STEP11B c11
class STEP11C c7
class STEP15 c9
class STEP_CHAT c10
```

---

## 8. Agent 状态快照结构图

```mermaid
graph LR
    subgraph STATE["MultiAgentState - TypedDict (multi_agent/state.py)"]
        M["messages<br/>add_messages 累加<br/>SSE 流式透出"]

        subgraph IN["输入: 文档信息"]
            IN1["document_text"]
            IN2["document_type<br/>七档 audit_type"]
            IN3["outline / sections"]
        end

        subgraph ANA["结构分析产出"]
            AN1["outline_summary<br/>章节统计/树文本"]
            AN2["chapter_structure<br/>chapter_idx/title/<br/>subsection_indices"]
        end

        subgraph AUD["章节审核产出 · 并行写"]
            AUD1["chapter_results<br/>Annotated operator.add<br/>reducer 自动汇集"]
        end

        subgraph SYN["综合产出"]
            SYN1["subsection_results<br/>展平逐小节"]
            SYN2["contradictions<br/>跨节矛盾"]
            SYN3["final_report"]
        end

        subgraph LOOP["对话循环控制"]
            L1["re_audit_chapters<br/>需重审章节"]
            L2["skip_chapters<br/>跳过章节"]
            L3["revision_requests<br/>修订请求(含 standard_override)"]
            L4["re_audit_cycle_count<br/>≤ MAX_RE_AUDIT_CYCLES"]
        end

        subgraph CHAT["对话模式扩展"]
            C1["conversation_mode<br/>current_stage"]
            C2["user_feedback<br/>pending_checkpoint"]
            C3["summary<br/>长对话摘要"]
            C4["awaiting_input"]
        end

        subgraph PKT["Send 派发包 - ChapterAuditPacket"]
            P1["chapter_idx / title<br/>subsections[]<br/>subsection_indices[]<br/>doc_type / knowledge_context"]
        end
    end

    PERSIST[("Checkpointer SQLite<br/>审核状态落库<br/>HITL 暂停恢复<br/>from_seq 增量重放")]

    STATE -.->|"自动检查点"| PERSIST
    PERSIST -.->|"恢复/断线续审"| STATE

    style IN fill:#F0F9FF,stroke:#38BDF8
    style ANA fill:#F0FDF4,stroke:#4ADE80
    style AUD fill:#FFF7ED,stroke:#FB923C
    style SYN fill:#F5F3FF,stroke:#A78BFA
    style LOOP fill:#F1F5F9,stroke:#94A3B8
    style PKT fill:#FFF1F2,stroke:#FB7185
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
class IN1,IN3 c2
class IN2 c8
class AN1,AN2 c3
class AUD1 c8
class SYN1,SYN3 c9
class SYN2 c12
class L1,L2,L3,L4 c7
class C1,C2,C3,C4 c10
class P1 c9
```

---

## 9. 图例与说明

| 图表编号 | 名称 | 视角 | 说明 |
|----------|------|------|------|
| 1 | 系统总体架构图 | 分层视图 | 展示双入口（SPA 视图 + DP L2 直连）、接入层、Supervisor 编排、子 Agent、策略、校验、RAG、存储与跨系统联动 |
| 2 | Agent 状态机流程图 | LangGraph 视角 | 展示对话循环拓扑的节点流转、3 个 interrupt 检查点、re-audit 循环与 chat 环；注记一次性拓扑差异 |
| 3 | 多代理协作架构图 | Agent 协作视角 | 展示 Supervisor 经 Send(ChapterAuditPacket) fan-out 章节审核、reducer 无锁汇集与共享 MultiAgentState |
| 4 | RAG 检索流水线图 | 检索视角 | 展示小节级知识检索（七档路由）+ 双路召回 + 重排，及「比对基准 + 条款白名单」双消费方 |
| 5 | HITL 检查点交互时序图 | 交互视角 | 展示分章确认、结果确认（定点重审）、完成确认（对话/导出）三段检查点完整时序与断线恢复 |
| 6 | 部署架构图 | 部署视角 | 展示内网服务器共部署形态、共用 vLLM、与 DP/UM/SPA 的调用与联动关系 |
| 7 | 完整请求处理数据流图 | 端到端视角 | 展示从上传解析、七档初始化、Send 并行审核（检索→比对→分级→校验）到 Word 导出的完整流转 |
| 8 | Agent 状态快照结构图 | 数据视角 | 展示 MultiAgentState 全字段分组（含 re-audit/chat 扩展）、ChapterAuditPacket 与检查点持久化 |

> **渲染说明**：以上 Mermaid 图表可在 GitHub、VS Code（Mermaid 插件）、Typora、Notion 等支持 Mermaid 的编辑器中直接渲染。也可使用 [mermaid.live](https://mermaid.live) 在线预览。
