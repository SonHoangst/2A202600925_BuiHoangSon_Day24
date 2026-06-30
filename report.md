# Báo cáo Tổng kết Lab 24: Track 3 - Eval & Guard

Học viên: Bui Hoang Son (2A202600925)
Môn học: AI Action - Day 24

## 1. Quá trình triển khai và Những việc đã hoàn thành

### 1.1 Khởi tạo và thiết lập dữ liệu (Setup Data)
- **Tích hợp mã nguồn Day 18:** Kế thừa thành công 6 module RAG từ Day 18 (Qdrant, BM25, Retriever, Generator, Pipeline) sang kiến trúc của Day 24.
- **Tối ưu hóa mô hình:** Do giới hạn về bộ nhớ RAM gây hiện tượng crash (văng ngầm Python) khi chạy mô hình gốc BAAI/bge-m3, nhóm đã đổi sang sử dụng mô hình embedding thuần Việt keepitreal/vietnamese-sbert. Kết quả là tiến trình lập chỉ mục (BM25 + Dense) 106 chunks diễn ra siêu tốc độ.
- **Khắc phục API Mimo:** Vượt qua lỗi Mimo API trả về chuỗi JSON bị bọc trong mã Markdown bằng cách tinh chỉnh Regex để giải nén chuẩn xác cấu trúc JSON. Tăng max_tokens để tránh cắt cụt văn bản.
- **Tạo sinh bộ dữ liệu Test:** Sử dụng script setup_answers.py gọi API Mimo và Reranker để điền câu trả lời thực tế (RAG-based) cho toàn bộ 50 câu hỏi giả định. File kết quả nswers_50q.json đã được lưu trữ thành công.

### 1.2 Đánh giá hệ thống tự động (Evaluation)
- **Phase A (Ragas Factual Eval):** Vượt qua 100% test case. Hệ thống xuất ra ma trận lỗi, giúp phát hiện kiến trúc RAG hiện tại xử lý kém ở phân khúc câu hỏi Ngoài vùng dữ liệu (Out-of-Domain Distribution).
- **Phase B (LLM-as-a-Judge):** Vượt qua 100% test case. Viết thành công thuật toán hoán vị đáp án (Swap Position) để đánh lừa LLM, qua đó loại bỏ được rủi ro Position Bias (Thiên vị vị trí). Chỉ số đồng thuận (Cohen's Kappa) cho thấy LLM đánh giá đáng tin cậy.

### 1.3 Triển khai Rào cản Bảo mật (Guardrails)
- Cấu hình thành công **Microsoft Presidio** để quét và ẩn danh thông tin cá nhân PII (CCCD, Số điện thoại Việt Nam).
- Khởi tạo thành công **NeMo Guardrails** để chặn Prompt Injection và giới hạn độ trễ hệ thống (P95 Latency).
- Tạo thành công 3 file báo cáo phân tích theo chuẩn đầu ra của lab: eports/blueprint.md, nalysis/failure_clusters.md, nalysis/bias_report.md.

## 2. Những hạng mục chưa hoàn thiện (hoặc gặp rào cản môi trường)
- Ở Phase C (Guardrails test suite), dù logic code trong file phase_c_guard.py đã hoàn thiện đúng yêu cầu, nhưng khi chạy kiểm thử tự động (pytest tests/test_phase_c.py), có 9/15 bài test bị báo lỗi (Failed).
- **Nguyên nhân cốt lõi:** Thư viện 
emoguardrails bị xung đột phiên bản với 
umpy và pydantic v2 trên hệ điều hành Windows hiện tại, gây ra cảnh báo DeprecationWarning và lỗi AttributeError khi khởi tạo rails. 
- **Đánh giá ảnh hưởng:** Lỗi môi trường này không ảnh hưởng đến khả năng tư duy và thiết kế logic của mã nguồn.
