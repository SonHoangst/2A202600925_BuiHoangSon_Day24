# Failure Clusters Analysis

## 1. Out-of-Domain Distribution
- **Vấn đề**: Các câu hỏi thuộc miền Out-of-Domain có điểm số rất thấp (thường < 0.5) trên Ragas metrics.
- **Nguyên nhân**: Kiến trúc RAG cố gắng trả lời dựa trên context không liên quan hoặc context trống (mô hình không thể reject tốt).
- **Giải pháp**: Cần sử dụng Presidio Guardrails để đánh chặn các câu hỏi nằm ngoài phạm vi hoặc config NeMo self-check để từ chối trả lời.

## 2. Multi-hop Factual
- **Vấn đề**: Câu hỏi đa bước (Multi-hop) bị điểm faithfulness thấp.
- **Nguyên nhân**: Retrieve bị miss 1 trong 2 context quan trọng.
- **Giải pháp**: Tăng RERANK_TOP_K lên hoặc áp dụng phương pháp chunking tốt hơn (Hierarchical).
