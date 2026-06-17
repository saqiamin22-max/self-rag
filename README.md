# Enterprise Adaptive Self-RAG with Multi-Stage Verification & Dynamic Web Fallback

A production-grade, fully state-driven **Agentic Self-RAG (Self-Reflective Retrieval-Augmented Generation)** pipeline orchestrated using **LangGraph** and **OpenAI (`gpt-4o-mini`)**, featuring an autonomous internet fallback layer via **Tavily Search**.

Unlike traditional linear RAG systems, this architecture functions as an advanced cognitive state machine. It handles multi-stage decision routing, query reformulation, hallucination filtering (`IsSUP`), factual utility assessment (`IsUSE`), and an automated fallback loop to live web search when internal enterprise knowledge bases are missing or stale.

---

## 🏗️ System Evolution & Roadmap (Step-by-Step)

The project captures the progressive scaling of an enterprise RAG architecture across a modular pipeline lifecycle:

1. **`self_rag_step1.ipynb` (Intent Routing):** Implemented dynamic intent routing using structured LLM schemas to choose between direct generation (`generate_direct`) or vector indexing (`retrieve`).
2. **`self_rag_step2.ipynb` (Topic Isolation):** Introduced an active relevance node (`is_relevant`) to inspect document chunks individually, pruning background noise.
3. **`self_rag_step3.ipynb` (Context Grounding):** Enforced strict contextual prompt isolation parameters, preventing the model from utilizing un-injected knowledge.
4. **`self_rag_step4.ipynb` (Hallucination Guardrails):** Engineered the `IsSUP` (Is Supported) node, classifying generation compliance into `fully_supported`, `partially_supported`, or `no_support`.
5. **`self_rag_step5.ipynb` (Iterative Revision Loop):** Attached an automated state loop with retry backoffs (`MAX_RETRIES = 10`) that uses a strict quote-only prompt to correct partially supported answers.
6. **`self_rag_step6.ipynb` (Utility Mapping):** Integrated the `IsUSE` validation layer to double-check whether a contextually grounded response actually fulfills the user's core intent.
7. **`self_rag_step7.ipynb` (Query Reformulation Engine):** Added an autonomous query rewrite module (`rewrite_question`) that cleans low-signal user inputs into search-optimized keywords when answers are deemed `not_useful`.
8. **`self_rag_web.ipynb` (Dynamic Web Fallback Hub):** Completed the agentic loop by attaching **Tavily Search**. If local PDFs lack information, it queries the internet and feeds the live web snippets *back* into the relevance filters for safe generation.

---

## 📊 Complete Graph Flow Topology

The multi-node graph topology dynamically handles state transitions, query rewriting, and feedback loops as shown below:

