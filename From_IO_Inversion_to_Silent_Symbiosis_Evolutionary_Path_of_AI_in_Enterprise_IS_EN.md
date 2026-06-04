---
title: "From Input-Output Ratio Inversion to Silent Symbiosis: The Evolutionary Path of Intelligentization in Enterprise Information Systems"
author: "Zhan Shi"
---

# Abstract

Enterprise information systems (IS) carry the core business processes of organizations, yet a large number of standardized, repetitive operations still rely on manual labor, constituting significant efficiency and accuracy bottlenecks. The rise of general-purpose large language models (LLMs) has sparked imaginations of automation, but their high costs, uncontrollable hallucinations, and black-box nature make them difficult to embed safely into core enterprise processes that demand high determinism. This paper argues that the current dilemma stems from a fundamental cost structure mismatch: general-purpose AI, priced for open‑domain creative tasks, is being used to replace clearly defined, standardized operations, resulting in an “input-output ratio inversion.” To address this, through theoretical construction and logical deduction, we propose a theoretical framework composed of three cooperative components—Lightweight Task-Specific Models (LTSMs), a Deterministic Control Layer (DCL), and Human Confirmation Nodes (HCNs)—and build upon it a five‑stage evolutionary model (L0–L5) for the integration of AI into enterprise information systems. This framework offers enterprises a gradual, low-cost, highly controllable path to intelligentization (L1–L3) that does not rely on general-purpose LLMs, while also providing theoretical landmarks for long-term technological evolution (L4–L5). Our core claim is that the real challenge of enterprise AI today lies not in the size of model parameters, but in the ability to embed intelligence “quietly” deep into business processes while respecting existing operational logic.

**Keywords**: Enterprise Information Systems; Lightweight AI; Invisible Embedded AI; Hallucination Control; Human-in-the-Loop; Deterministic Control Layer; Five‑Stage Evolution Model; Input-Output Ratio

---

# Chapter 1 Introduction

## 1.1 Temptation and Frustration: The Polar Reality of General-Purpose LLMs in Enterprise Scenarios

General-purpose LLMs, represented by the GPT series, have demonstrated unprecedented natural language understanding and generation capabilities. Automatically drafting reports, understanding complex instructions, processing unstructured data—these demonstrations have made the vision of fully automated business processes driven by “a single sentence” seem within reach. Industry has placed high hopes on introducing this capability into enterprise information systems.

However, after moving from demonstrations to actual deployment, a deep sense of disappointment has spread. A 2024 Gartner survey shows that more than 30% of enterprise AI projects are shelved after proof of concept, not because the technology fails, but because “sustainable business value cannot be demonstrated.” In the domain of enterprise information systems, this contradiction is particularly acute: the more impressive LLMs are at open‑ended creative tasks, the more they appear clumsy and expensive for standardized, highly repetitive operations. Decision‑makers find themselves at an awkward crossroads: they are convinced that AI is the future, but the numbers do not add up—replacing a junior accountant’s standardized reconciliation work with an LLM incurs a higher marginal cost than using human labor. This is the real‑world starting point of this study: the input‑output ratio inversion.

## 1.2 Calculating the Cost: The Structural Roots of Input-Output Ratio Inversion

Take the example of monthly bank reconciliation in a medium‑sized manufacturing firm. The finance department needs to reconcile approximately 5,000 bank statements with the general ledger each month. A junior accountant spends about 40 hours on this task. If a general‑purpose LLM API were used to process each transaction (assuming a few hundred tokens per transaction and structured output), the monthly API cost could easily exceed 2,000 RMB. By contrast, the portion of a junior accountant’s monthly salary allocated to this task is likely less than half of that amount.

This calculation reveals an absurd fact: general‑purpose LLMs are priced for open‑domain, creative, high‑value tasks, but the standardized operations in enterprise information systems—with clear rules and already highly structured data—do not deserve such an expensive tool. This is not a technical problem; it is a fundamental mismatch of cost structures.

Worse still, even if an enterprise is willing to bear the cost, the two mainstream technical approaches have not effectively mitigated the risk of hallucinations. Approach 1: the “AI Assistant / Copilot” paradigm—purchasing AI assistant licenses for each user, but employees use them only for a tiny fraction of their standardized operations, with most of the time still following old habits. It is like buying a Ferrari that spends most of its time idling in a parking lot. Approach 2: the “AI Agent” paradigm—pursuing end‑to‑end automation, but each planning‑execution‑reflection loop consumes a large number of tokens, making the per‑task cost even higher, and the risk of hallucinations is amplified along critical business paths. You spend a lot of money and still have to hire people to monitor the outputs.

Neither approach solves the real problem: how to embed AI safely into standardized workflows with a cost structure that matches the value of the tasks, without relying on general‑purpose LLMs, and achieve structural control over hallucinations.

## 1.3 Research Questions

Based on the above analysis, this paper proposes three research questions:

(1) How can AI replace standardized, repetitive tasks in enterprise information systems without relying on general‑purpose LLMs, while driving marginal cost towards zero?

(2) How can AI hallucinations be systematically controlled at the architectural level to guarantee the eventual consistency of business processes?

(3) Is there a general theoretical paradigm that can describe the evolutionary stages of integration between enterprise information systems and AI?

## 1.4 Research Method and Approach

This study is a theory‑building research that does not involve empirical investigation or prototype system development. It follows the path of “concept definition → proposition formulation → framework design → logical deduction.” This paper aims to propose theoretical hypotheses and a conceptual framework; its value lies in providing analytical tools and testable propositions for subsequent empirical research. The business scenarios described are typical constructions based on industry consensus, and the cost estimates are reasonable extrapolations based on publicly available pricing.

## 1.5 Research Significance and Contributions

**Theoretical significance**: This paper introduces new concepts such as “Invisible Embedded AI,” “Lightweight Task‑Specific Model,” “Role‑Specific AI,” “Deterministic Control Layer,” and “Human Confirmation Node,” filling a gap in the existing literature on the integration of AI into information systems regarding a “lightweight, embedded” path. It also proposes a five‑stage evolution model that extends the explanatory power of Nolan’s stage theory into the intelligent era.

**Practical significance**: It provides enterprise CIOs and CTOs with a low‑cost, highly controllable, easy‑to‑implement roadmap for intelligentization. The core message is straightforward: transform the cost of AI substitution for a standardized task from a “monthly subscription fee for a general‑purpose LLM” into a “one‑time deployment, unlimited use infrastructure.”

**Innovations**:

1.  Starting from the economic phenomenon of “input‑output ratio inversion,” reveals the fundamental cost‑structure mismatch between general‑purpose LLMs and standardized enterprise tasks, providing an economic rationality basis for the “lightweight substitution” path.
2.  Proposes a paradigm shift from “general‑purpose LLMs” to “lightweight task‑specific models,” clearly delineating the task boundary between these models and RPA/traditional rule engines.
3.  Designs a dual hallucination control mechanism of “Deterministic Control Layer + Human Confirmation Nodes” that addresses the reliability of AI outputs at the architectural level rather than at the prompt level.
4.  Constructs a five‑stage evolution model (L0–L5) that acknowledges non‑linearity (stages can be skipped, run in parallel, or even regressed), providing a common theoretical coordinate for discussing the long‑term trend of AI integration into information systems.
5.  Explicitly positions the proposed framework as a “transitional period” solution in the long evolutionary landscape, avoiding both technological adventurism and wait‑and‑see paralysis.

## 1.6 Structure of the Paper

This paper consists of six chapters. Chapter 1 is the introduction. Chapter 2 reviews the literature and establishes the theoretical foundation. Chapter 3 constructs the theoretical framework. Chapter 4 provides a logical deduction of framework application using typical business scenarios. Chapter 5 discusses the implications. Chapter 6 concludes.

---

# Chapter 2 Literature Review and Theoretical Foundations

## 2.1 Core Characteristics and Limitations of Enterprise Information Systems

The design philosophy of enterprise information systems is rooted in deterministic logic: all business rules are encoded as predictable if‑then‑else conditions. Process standardization and role‑based access control constitute the institutional mapping of corporate governance. However, at the execution level, such systems still heavily rely on human labor. Order entry, three‑way matching, report generation—these tasks have fixed procedures but still require humans to click, verify, and input item by item. They represent the deepest efficiency bottlenecks at the system’s periphery, and errors caused by human fatigue are almost impossible to eradicate.

## 2.2 Existing Research and Practice on AI Integration into Information Systems

Recent practices such as SAP’s Business AI and Oracle’s AI Agentic applications mainly focus on scenarios like natural language querying, report summarization, and intelligent customer service. The AI assistant paradigm represented by Microsoft Copilot exists as an independent dialogue box or sidebar, with interaction that is disconnected from standard workflows, making deep integration difficult. The AI Agent paradigm pursues autonomous decision‑making but carries uncontrollable risks when reliable guardrails are absent. Small language models (SLMs) have attracted attention because of their low cost, low latency, and ease of on‑premises deployment, but existing research mostly focuses on model training techniques, lacking a systematic design framework that embeds them as components within information system architectures.

## 2.3 Gaps in Existing Paradigms

Existing approaches to hallucination control mostly rely on “better prompts” or “manual review,” lacking systemic hard constraints embedded in the process. A deeper problem is that current AI capabilities are organized by technical tasks rather than by enterprise job roles, leading to a disconnect between AI governance and enterprise management. Another seriously neglected dimension is the “input‑output ratio.” Scholars discuss technical feasibility, but practitioners are stuck with economic feasibility. This gap needs to be filled urgently.

## 2.4 Theoretical Foundations of This Study

Nolan’s six‑stage growth model of information systems provides methodological inspiration for the L0–L5 evolution model in this study. The Human‑in‑the‑Loop principle, which emphasizes retaining human oversight at critical decision points, serves as the theoretical origin of the “Human Confirmation Node.” The differing properties of deterministic systems versus probabilistic systems provide the theoretical foundation for the “Deterministic Control Layer.”

---

# Chapter 3 Theoretical Framework

## 3.1 Core Concept Definitions

**Concept 1: Invisible Embedded AI**  
Refers to a form of AI integration that runs in the background of an information system, without changing the user interface or operational habits. Users trigger tasks via existing buttons, and the AI silently processes them in the background, returning results for confirmation. “Invisible” eliminates learning costs and interaction friction; “embedded” ensures that AI capabilities are deeply integrated into existing business processes rather than existing as an independent module.

**Concept 2: Lightweight Task‑Specific Model (LTSM)**  
Refers to a small‑scale AI model that is trained or fine‑tuned for only a single, standardized task on limited domain data. Its core difference from general‑purpose LLMs is a strictly bounded capability scope. A key clarification: LTSMs are not for tasks that are fully deterministic—those should be handled by traditional RPA or deterministic scripts. The true value of an LTSM lies in tasks that are “fuzzy in rules but fixed in format.” For example, semantic matching of material descriptions (“stainless steel flange, DN50” vs “SS316L flange DN50”), or aligning invoice line items with order line items under descriptive variants. Such tasks have a small amount of unstructured variation that exceeds the expressive power of traditional rules, but because the format is fixed and the boundary is clear, they do not require the global knowledge of a large model. Operationally, the distinction can be made as follows: if the number of variant forms for a field in historical data exceeds a certain threshold but the core semantic anchors (material number, amount, date, etc.) are always present and extractable, the task is assigned to an LTSM; if there are very few variants or they are enumerable, the task is assigned to a deterministic rule engine.

**Concept 3: Role‑Specific AI**  
Refers to organizing AI capabilities by enterprise job roles rather than by technical tasks. A “Purchaser AI” integrates exactly the set of LTSMs that correspond to a purchaser’s responsibilities—order entry assistance, supplier reconciliation, delivery date alerts—neither overflowing nor missing. This organizational logic allows AI governance to map directly onto the enterprise’s existing permission system without building a separate framework.

**Concept 4: Deterministic Control Layer (DCL)**  
Refers to a validation middleware layer located between the AI model outputs and the business logic of the information system. Its core functions are twofold. On the input side: extract preset parameters from the system database to form structured inputs, eliminating the uncertainty introduced by free user input. On the output side: perform format validation, threshold validation, completeness validation, and consistency validation on AI results, then package the validated results as items to be confirmed and push them to Human Confirmation Nodes. All rules in this layer should be configurable, managed declaratively, and preferably read dynamically from the system’s master data dictionary—otherwise, it will become a new maintenance bottleneck as business rules change.

**Concept 5: Human Confirmation Node (HCN)**  
Refers to a manual confirmation step embedded at a key decision point in a business process. Results generated by AI, after passing the deterministic control layer, must receive explicit human approval at this node before they can be written to the database or trigger the next process action. The DCL can determine whether a “material number format is correct,” but it cannot determine whether “this material actually belongs to this order”—it is precisely this semantic and applicability judgment that constitutes the irreplaceable value of the HCN. It acts as the bridge between “machine validation” and “business judgment.”

## 3.2 Core Propositions

**Proposition 1: Inverse relationship between capability scope and hallucination rate**  
When performing a standardized task, the narrower the capability scope of the model, the lower the hallucination rate. Hallucinations are essentially “creative combinations” at the fuzzy boundaries of the model’s knowledge. A model with a narrow boundary has a closed knowledge domain, fixed input/output formats, and almost no room for combinatorial creativity. A lightweight model trained only to extract “material number” from purchase orders has its output space strictly limited to the finite set of material numbers in the system’s master data—it cannot “invent” a non‑existent material number.

**Proposition 2: Principle of separation of determinism and probability**  
The generative part of AI (handling unstructured tasks) should use probabilistic models, but the execution and validation parts must follow deterministic logic. Embedding a probabilistic model directly into a deterministic process is like inserting a rubber band into a precision gear train. Let AI be responsible for “suggestions” and “drafts,” and let deterministic code be responsible for “execution” and “validation” to safeguard the system’s reliability baseline.

**Proposition 3: Human‑in‑the‑loop as the last line of defense**  
Any AI output that may affect the business state of an enterprise must receive explicit approval from a Human Confirmation Node before entering the formal process. The DCL catches format and threshold errors; the HCN catches semantic and applicability errors—two guardrails, each with its own responsibilities.

**Proposition 4: Principle of progressive, minimally invasive substitution**  
AI should only replace sub‑tasks within enterprise information systems that are fully understood, fully standardizable, and low‑risk, leaving the rest of the process unchanged. Priority should be given to tasks with a high input‑output ratio and controllable risk. Enterprises cannot afford the risk of large‑scale restructuring of core processes—this constraint is not technical but organizational.

## 3.3 Framework Architecture

The framework consists of four logical layers:

- **User Interface Layer**: The traditional information system interface remains unchanged. Users trigger tasks via existing buttons and are unaware of the AI working behind.
- **Deterministic Control Layer (DCL)**: Extracts preset parameters to form structured inputs; performs format, threshold, completeness, and consistency validation on model outputs; generates confirmation items or rejections.
- **AI Model Layer**: Contains multiple LTSMs, each responsible for a single standardized task, executing silently in the background.
- **Traditional Business Process Layer**: After human confirmation, writes AI‑generated results into the system or triggers the next process.

The core logic of this architecture is that the traditional information system remains the deterministic skeleton of the process; the AI model layer acts as an “intelligent plugin” attached to the skeleton, enhancing efficiency at specific nodes without changing the overall logic or data flow.

## 3.4 Stage Evolution Model (L0–L5)

### 3.4.1 Stage Overview

| Stage | Name | Core Characteristics | AI Role | Control Mechanism | Human Role |
|:---|:---|:---|:---|:---|:---|
| L0 | Traditional | No AI, fully manual / rule-driven | None | Human + deterministic rules | Full‑process operator |
| L1 | Assistance | AI performs single‑point substitution of standardized tasks in the background | Silent executor | AI output requires human confirmation | Confirmer, exception handler |
| L2 | Collaboration | Multiple AI models collaborate to complete complex tasks | Silent executor + simple orchestration | Cross‑validation + human confirmation | Supervisor, final decision maker |
| L3 | Symbiosis | Deep integration of AI and traditional systems | Cognitive layer + reflex layer | Deterministic logic as final arbiter | Strategy setter, boundary definer |
| L4 | Dominance | AI largely replaces traditional functions | Process dominator, simplifier | AI executes autonomously, exceptions managed | Exception manager, goal setter |
| L5 | Ultimate | “One sentence to complete work” | Omni‑capable executor | Fully autonomous AI | Goal proposer, result approver |

### 3.4.2 L0–L3: From Traditional to Symbiosis

**L0 Traditional Stage**: No AI involvement; all operations are performed by humans via the system interface; system behavior is entirely determined by deterministic rules. Clerks enter orders line by line, finance staff manually reconcile bank statements—these are typical scenarios. Bottlenecks are efficiency and human error.

**L1 Assistance Stage**: AI acts as an invisible background assistant, performing single‑point substitution of standardized sub‑tasks. Outputs must be confirmed by humans before entering the next process. Example: user clicks “generate report,” a background lightweight model produces a draft, and the user confirms it before use. Three key design elements are present: the DCL extracts preset parameters on the input side and performs rule‑based validation on the output side, and the HCN serves as the final defensive line. L1 is the core contribution of this framework—enterprises can realize intelligentization without changing the main process of their information systems and at low cost.

**L2 Collaboration Stage**: Multiple lightweight models collaborate to complete a complex task chain, but the orchestration among models is still controlled by deterministic logic, and key human confirmation points are retained. Example: “generate quarterly sales report”—sequentially calls a data cleaning model, an analysis model, and a report generation model; each step’s output is validated, and the user confirms the entire report. The technical challenge lies in deterministic rules for task decomposition and model scheduling—chain hallucination propagation must be prevented.

**L3 Symbiosis Stage**: AI and traditional systems form a two‑way closed loop. AI is responsible for understanding fuzzy intentions and generating plans, constituting the “cognitive layer”; traditional systems are responsible for executing deterministic, error‑intolerant operations, constituting the “reflex layer.” Typical scenario: user gives a fuzzy command “help me process abnormal orders in East China region”; the system automatically parses the intent, decomposes the task, invokes models and processes, and generates processing suggestions for user confirmation. This is the theoretical ceiling under the current technological paradigm and requires mature model orchestration and rule management capabilities.

### 3.4.3 L4–L5: Moving Toward Dominance and the Ultimate

**L4 Dominance Stage**: AI capabilities have greatly strengthened; AI dominates most traditional information system functions; many processes are simplified or even restructured by AI; humans only manage exceptions. For example, AI automatically handles a complete closed loop of procurement, inventory, production, and sales, flagging only anomalies that require human intervention. Prerequisites include: the reliability of AI decision‑making has reached an acceptable level, and the enterprise culture has shifted from “process compliance” to “goal management + exception management.”

**L5 Ultimate Stage**: Omniscient, omnipotent large models are mature; humans only need to express goals in natural language; AI understands intent, decomposes tasks, schedules resources, executes operations, and delivers results. The traditional menu‑form‑button interface of information systems is eliminated, replaced by a minimalist intent input interface; the underlying data models and business rules of the information system are transformed into the “knowledge base” of the AI.

### 3.4.4 Non‑linearity and Parallelism of the Stages

This stage model is descriptive, not prescriptive. Enterprises do not have to go through each stage sequentially. An emerging e‑commerce firm might jump directly from L0 to some L2 capabilities (using SaaS‑based AI reconciliation) while keeping its core system at L0. A large bank might remain at L1–L2 for long periods due to compliance requirements and never enter L4. Different departments and different business processes may be at different stages simultaneously. Stage transitions depend on multiple constraints—technological maturity, organizational readiness, regulatory environment, and input‑output ratio—not solely on technology. This non‑linear, skippable, parallelizable nature distinguishes it from traditional linear stage theories.

## 3.5 Design Principles

- **Principle 1: Single responsibility**. Each lightweight model specializes in exactly one standardized task.
- **Principle 2: Human‑in‑the‑loop**. All AI outputs that may affect business state must go through human confirmation.
- **Principle 3: Determinism first**. If a deterministic rule can solve it, do not use AI. LTSMs are only for the middle ground of “fuzzy rules but fixed format.”
- **Principle 4: Minimal invasion**. AI introduction does not change existing processes or interfaces; it adds silent processing behind existing buttons.
- **Principle 5: Configurable control layer**. Validation rules in the DCL should be read dynamically from the system’s master data dictionary and managed declaratively to avoid hard coding.

## 3.6 Applicability Boundaries and Limitations

This framework is applicable when: the task has highly deterministic input/output formats; the task can be fully decomposed and standardized; error tolerance is low and strict consistency is required; the enterprise already has mature information system processes and permission systems. In terms of system types, it applies to management information systems that host core business processes and demand high output determinism—ERP, CRM, HCM, SCM, financial systems, etc. Consumer applications, creative tools, and open‑domain question‑answering are not covered.

An implicit premise is noted: this framework assumes that the enterprise already has a mature role‑permission system. For early‑stage organizations where job responsibilities are not yet clearly differentiated, it is recommended to first deploy lightweight models for specific task scenarios and then migrate to the role‑specific paradigm once the responsibility system matures.

This framework is not suitable for: tasks that require high creativity or open‑ended outcomes; tasks whose processes change frequently and cannot be standardized in advance; exploratory scenarios beyond the capability boundaries of AI.

The positioning of this framework (L1–L3) is that of a “transition period” while general‑purpose LLMs are not yet mature and enterprises need low‑cost, high‑control solutions. However, even if general‑purpose LLMs significantly reduce costs and control hallucinations in the next few years, the architectural ideas revealed by this framework—the DCL and HCN—will not become obsolete. When AI moves from unreliable to reliable but still not absolutely certain, such mechanisms remain essential in highly regulated scenarios (finance, healthcare, auditing). In other words, the **architectural legacy** of this framework will outlive its **model choices**. Of course, if one day large models truly achieve zero hallucination, omniscience, and extreme low cost, then the historical mission of this framework will be complete.

---

# Chapter 4 Framework Application Examples

> **Note**: This chapter provides only logical deduction, aiming to demonstrate the operational logic of the framework’s mechanisms through typical business processes. The following uses the three‑way matching in ERP as a detailed illustration, but the framework applies equally to standardized operations in CRM, HCM, SCM, financial systems, and other enterprise information systems.

## 4.1 Selection of Example Scenario

We choose the core step of the “procure‑to‑pay” process—three‑way matching—as a detailed illustration, supplemented by application overviews in finance, supply chain, sales, and human resources.

## 4.2 Detailed Deduction of Three‑Way Matching

**Task definition**: Finance personnel verify whether the material number, description, quantity, unit price, and amount on the purchase order (PO), goods receipt note (GRN), and supplier invoice are consistent.

**Traditional pain point**: Material descriptions often have variants across the three documents. The PO writes “SS316L flange DN50 PN16 standard GB/T9119,” while the supplier invoice writes “stainless steel flange, DN50, pressure PN16, material 316L.” Traditional deterministic rules cannot recognize such semantic equivalence; after a match failure, the records must be manually checked line by line—tedious and error‑prone.

**Positioning of AI substitution**: This is exactly the “fuzzy rules (description variants) but fixed format (structured fields)” middle ground, where LTSMs are appropriate. Note: simple numerical comparison of quantity and amount is a task for RPA, not AI.

**Assumptions**: This example assumes that the invoice has already been OCR‑processed and structured; uncertainty from OCR is outside the scope of this discussion.

**Framework execution flow**:

```
—— Step 1: Input extraction (DCL, from system database) ——
PO_material_description = "SS316L flange DN50 PN16 standard GB/T9119"
Invoice_material_description = "stainless steel flange, DN50, pressure PN16, material 316L"
PO_quantity = 10
Invoice_quantity = 10
PO_unit_price = 85.00
Invoice_unit_price = 85.00

—— Step 2: Numerical comparison (DCL, without AI) ——
if PO_quantity == Invoice_quantity and PO_unit_price == Invoice_unit_price:
    numerical_match_result = "Pass"
else:
    numerical_match_result = "Difference, reject to manual queue"
    // No point in calling the semantic model if numbers don't match

—— Step 3: Semantic matching (only if numerical pass, call LTSM) ——
AI_input = {PO_description: "SS316L flange...", Invoice_description: "stainless steel flange..."}
AI_output = {
    match_type: "semantic_match",
    confidence: 0.97,
    difference_note: "Material expression variant (SS316L→316L), standard info missing (GB/T9119), no material difference"
}

—— Step 4: DCL validation ——
if AI_output.confidence > 0.95 and AI_output.match_type in ["exact_match", "semantic_match"]:
    validation_result = "Auto pass, mark green, push to HCN"
elif AI_output.confidence > 0.80:
    validation_result = "Flag for human review, push to HCN with highlight"
else:
    validation_result = "Reject to manual matching queue"
    // If confidence is too low, do not proceed

—— Step 5: Human Confirmation Node ——
Display: green rows (can be confirmed with one click) + highlighted review rows (need to be examined item by item)
After finance personnel confirmation → generate draft payable voucher → enter traditional business process
```

**Mechanisms illustrated**: Input‑side control (data from system database, not free user input); determinism first (numerical comparison uses deterministic code; AI only handles semantic variants); output‑side control (confidence thresholds determine three routing options); human‑in‑the‑loop (confirmation node is the last barrier before data writing).

## 4.3 Application Overviews in Other Domains

- **Financial systems**: Bank reconciliation model matches statements with ledger entries; DCL validates matching rule consistency; finance personnel confirm pending items, then generate draft reconciliation statement. Invoice recognition and matching follow similarly.
- **Supply chain systems**: Inventory alert model periodically scans inventory levels against safety stock thresholds; DCL validates format and reasonableness; warehouse supervisor confirms and generates draft replenishment suggestions. Supplier delivery date comparison model automatically flags overdue orders.
- **Sales systems**: Credit limit check model queries customer credit status; when limit is exceeded, DCL directly intercepts and notifies supervisor for approval; quotation generation model automatically creates a draft for salesperson confirmation.
- **Human resources systems**: Attendance anomaly detection model flags abnormal clock‑in records; DCL validates rule consistency; HR supervisor confirms and generates exception handling forms. Payroll variance flagging model compares monthly salary changes and pushes items exceeding thresholds to HR for review.

> **Risk note**: The above applications are logical deductions based on typical business scenarios. In actual deployment, the degree of data standardization, complexity of legacy system interfaces, and industry compliance requirements vary significantly; implementation difficulty and effectiveness need case‑by‑case assessment.

## 4.4 Summary of Hallucination Control Mechanisms

- **Input‑side control**: AI inputs come from system background preset parameters, eliminating uncertainty from free user input.
- **Output‑side control**: Format, threshold, and completeness validation determine output routing (auto pass / manual review / direct reject).
- **Human confirmation**: All outputs that pass validation still require explicit human approval to become effective.
- **Task boundary control**: Clearly distinguish between “deterministic rule tasks” (to RPA), “fuzzy‑rules‑but‑fixed‑format tasks” (to lightweight AI), and “open‑domain tasks” (outside this framework), preventing AI from overstepping.

## 4.5 Chain Hallucination Prevention in L2 Multi‑Model Collaboration

When entering the L2 collaboration stage with multiple models processed sequentially, a “transactional validation and rollback” mechanism is added. Each step’s AI output must undergo not only format validation but also consistency checks of key state variables. Example of a three‑model chain: data cleaning → analytical modeling → report generation.

```
—— Step N‑1: Data cleaning model ——
Input: original dataset (record count = R)
AI_cleaning output: cleaned dataset (record count = R_clean)
DCL validation:
    if R_clean <= R and critical_field_completeness_rate > threshold:
        pass, go to step N
    else:
        reject to Human Confirmation Node_N‑1
        // If cleaning increases row count, something is clearly wrong

—— Step N: Analysis model ——
Input: cleaned dataset (record count = R_clean)
AI_analysis output: analysis conclusion {conclusion_id: C001, referenced_record_ids: [ID1, ID2, ...]}
DCL validation:
    format validation: conclusion structure is complete
    consistency validation: all referenced record IDs ⊆ the set of record IDs in the cleaned dataset
    if validation passes:
        pass, go to step N+1
    else:
        roll back the entire chain to Human Confirmation Node_N‑1
        // Referenced a record ID that does not exist → model is fabricating data

—— Step N+1: Report generation model ——
Input: analysis conclusion {C001}
AI_report output: report draft
DCL validation: format validation + critical field non‑empty validation
Pass → push to final Human Confirmation Node
Fail → roll back to Human Confirmation Node_N
```

The core of this mechanism is: before each step’s output is fed into the next step, it must pass state consistency checks tailored to the task characteristics. If any step fails, the entire chain rolls back to the previous Human Confirmation Node, preventing the blind propagation of chain hallucinations.

---

# Chapter 5 Discussion

## 5.1 Comparison with Existing Paradigms

| Dimension | AI Assistant / Copilot | AI Agent | Traditional RPA | Our Framework |
|:---|:---|:---|:---|:---|
| Suitable tasks | Open‑domain conversation | Complex multi‑step autonomous execution | Fully deterministic rules | Fuzzy‑rules‑but‑fixed‑format tasks |
| Integration depth | Shallow (separate interface) | Medium‑deep | Medium (process‑embedded) | Medium (embedded plug‑in) |
| Hallucination control | Relies on prompting | Relies on guardrails (uncertain) | None (deterministic) | Architectural‑level dual control |
| Per‑task marginal cost | High (per‑token) | Very high (multi‑round calls) | Very low | Very low (after local deployment) |
| Changes to existing systems | Small | Medium | Small | Minimal |
| Human role | Active invoker | Supervisor | Process designer | Confirmer / last line of defense |

## 5.2 Theoretical Contributions

The theoretical contributions of this paper can be summarized in four points.

First, it introduces five new concepts—“Invisible Embedded AI,” “Lightweight Task‑Specific Model,” “Role‑Specific AI,” “Deterministic Control Layer,” and “Human Confirmation Node”—providing a more precise conceptual toolbox for research on the integration of AI into enterprise information systems.

Second, it proposes four core propositions, revealing the inverse relationship between capability scope and hallucination rate, the necessity of separating determinism from probability, the role of human‑in‑the‑loop as the last line of defense, and the logic of progressive, minimally invasive substitution.

Third, it constructs a five‑stage evolution model (L0–L5), explicitly acknowledging its non‑linear, skippable, and parallelizable nature, extending the explanatory power of Nolan’s stage theory into the intelligent era.

Fourth, it introduces the “input‑output ratio” analysis into the theoretical framework for AI integration into enterprise information systems, addressing the gap in existing research that emphasizes technical feasibility but neglects economic feasibility—after all, enterprises do not care how dazzling the technology is; they care whether the numbers add up.

## 5.3 Practical Implications

- **For enterprise decision‑makers**: This framework provides a low‑cost, low‑risk roadmap for the intelligentization of information systems. The core economic proposition is simple: transform the cost of AI substitution for a standardized task from a “monthly subscription fee” into a “one‑time deployment, unlimited use infrastructure.” Enterprises can start with single‑point tasks at the L1 stage, picking those that are “fuzzy in rules but fixed in format” and have high frequency.

- **For information system vendors**: This framework suggests a product direction: add “silent AI plugin” capabilities rather than developing only independent AI assistants detached from the process. Embedding AI capabilities behind existing functional buttons is what enterprise customers truly need.

- **For AI technology providers**: This framework sends a clear signal: the real demand in enterprise scenarios is for lightweight, controllable, embedded AI, not general‑purpose omnipotence. This has implications for the productization direction of SLMs and other lightweight technologies.

## 5.4 Limitations and Future Work

The limitations of this study are evident: the theoretical framework has not yet been empirically validated in large‑scale real enterprise environments; the training and fine‑tuning strategies for LTSMs are not discussed in depth; the task routing and conflict resolution mechanisms for multi‑model collaboration need further refinement; the non‑linear properties of the stage model need to be validated through cross‑industry case studies.

Future work can proceed in several directions: conduct case studies in real enterprise environments to collect firsthand data on efficiency and accuracy improvements; explore efficient customization methods for lightweight models—especially using large models to generate synthetic data for training specialized small models; study dynamic management mechanisms for model capability boundaries, automatically falling back to manual processing when model uncertainty becomes too high; and, when general‑purpose LLMs truly achieve breakthroughs in cost and hallucination control, re‑evaluate the adaptive adjustment strategies of this framework.

---

# Chapter 6 Conclusion

This paper addresses the core problem of “how to achieve AI substitution for standardized tasks in enterprise information systems without relying on general‑purpose LLMs” by proposing a theoretical framework that coordinates Lightweight Task‑Specific Models, a Deterministic Control Layer, and Human Confirmation Nodes. Its economic rationality lies in correcting the cost‑structure mismatch between general‑purpose LLMs and standardized enterprise tasks; its technical rationality lies in systematically controlling AI hallucinations through three architectural‑level mechanisms; its managerial rationality lies in embedding AI into existing processes with minimal invasion, allowing enterprises to reap the benefits of intelligentization incrementally without restructuring core systems.

The main contributions include: defining five core concepts, formulating four core propositions, constructing a five‑stage evolution model (L0–L5) that acknowledges non‑linear evolution, and clarifying the boundaries of applicability.

Ultimately, this framework pursues a form of “dignified automation.” It does not attempt to replace humans. It attempts to free a person from tedious, error‑prone, cognitively draining tasks, while placing that person in the most important position in the whole system—the confirmer, the exception handler, the final decision‑maker. On this point, we have a fundamental disagreement with the “unmanned” AI automation narrative: in core systems that are responsible for the vital operations of an enterprise, human judgment should not be removed; rather, it should be given a more appropriate stage. This design philosophy—placing the human at the vertex of the process rather than outside it—may be more resilient to the test of time than any specific technological choice.

At a time when enterprise intelligentization is moving from “chasing technological wonders” back to “pragmatically solving real problems,” this framework provides a clear path from “input‑output ratio inversion” to “silent symbiosis.” It reminds us that the real challenge of AI empowering enterprises lies not in the size of model parameters, but in the ability to embed intelligence “quietly” deep into business processes while respecting existing operational logic. When the ultimate AI of the future arrives, this framework may have fulfilled its historical mission; but until then, it stands as a solid, replicable, and surpassable landmark on the evolutionary path of intelligentization in enterprise information systems.

---

# AI Tool Use Statement

During the writing of this paper, the author used an AI assistance tool (DeepSeek) for language polishing and expression optimization. All AI‑generated content was reviewed by the author and used only for non‑core parts of the expression improvement. The author bears full responsibility for the authenticity, completeness, and scientific validity of all viewpoints, data, and conclusions in this paper. No AI tools were used to generate core viewpoints, research conclusions, or falsify data.

Statement made.

---

# References

Nolan, R. L. (1973). Managing the computer resource: A stage hypothesis. Communications of the ACM, 16(7), 399-405.

Nolan, R. L. (1979). Managing the crises in data processing. Harvard Business Review, 57(2), 115-126.

King, J. L., & Kraemer, K. L. (1984). Evolution and organizational information systems: An assessment of Nolan’s stage model. Communications of the ACM, 27(5), 466-475.

Kahneman, D. (2011). Thinking, fast and slow. Farrar, Straus and Giroux.

Norman, D. A., & Shallice, T. (1986). Attention to action: Willed and automatic control of behavior. In R. J. Davidson, G. E. Schwartz, & D. Shapiro (Eds.), Consciousness and self-regulation: Advances in research and theory (Vol. 4, pp. 1-18). Plenum Press.

Patias, I. (2025). Parallels in evolution: From siloed ISs to integrated AI. In Proceedings of the BISEC Conference 2025.

Dehghani, M. (2026). From AI integration to AI native: Decoding the core path of enterprise intelligent transformation. developer.baidu.com.

Tencent Cloud. (2026). The AI rebirth of traditional software: System restructuring and intelligent upgrading in the era of large models (2026 Practice Guide). cloud.tencent.cn.

Deloitte. (2026). How ERP is evolving in the agentic AI era. Deloitte Insights.

Dean, N. (2026). Schema‑driven governance: Forcing AI to speak your ERP’s language. DocuPipe AI Blog.

Cisco Research. (n.d.). PolygraphLLM: Open‑source hallucination detection & factuality evaluation toolkit for LLMs. research.cisco.com.

Bergeron, L., Buhnila, I., François, J., & State, R. (2025). HalluGuard: Evidence‑grounded small reasoning models to mitigate hallucinations in retrieval‑augmented generation. arXiv preprint arXiv:2510.00880.

Zhao, Y., & Zhang, Y. (2026). HalluClean: A unified framework to combat hallucinations in LLMs. Proceedings of the AAAI Conference on Artificial Intelligence, 40(42), 36092-36100. arXiv:2511.08916.

Shim, J., Kim, D. W., Kim, S., Kim, S., Lee, M., Cha, J., & Choi, H. (2026). POaaS: Minimal‑edit prompt optimization as a service to lift accuracy and cut hallucinations on on‑device sLLMs. In Proceedings of the Ninth Fact Extraction and VERification Workshop (FEVER) (pp. 13-27). Association for Computational Linguistics.
```
