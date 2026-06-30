# System Blueprint

## 1. RAG Architecture
- **Chunking Strategy**: Hierarchical Chunking (2048/256) giúp bắt context lớn nhưng search chính xác.
- **Search Mechanism**: Hybrid Search (BM25 + BGE-M3 Dense)
- **Reranker**: BGE Reranker v2 M3
- **Vector DB**: Qdrant (Docker)

## 2. Guardrails (Phase C)
- **PII Detection**: Presidio (Microsoft) chặn rò rỉ dữ liệu cá nhân (SĐT, Email, CCCD).
- **Content Moderation**: NeMo Guardrails bảo vệ khỏi prompt injection và độc hại.

## 3. Evaluation (Phase A & B)
- **Phase A**: Sử dụng Ragas framework đo lường Factual Accuracy (Context Precision, Recall, Faithfulness).
- **Phase B**: LLM-as-a-Judge với cơ chế Hoán đổi vị trí (Swap) và Cohen's Kappa để loại bỏ Position Bias.
