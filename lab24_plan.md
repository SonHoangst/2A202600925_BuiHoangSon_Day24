# Hướng Dẫn & Kế Hoạch Thực Hiện Lab 24: Production Eval + Guardrail Stack

## 1. Tổng quan bài Lab
- **Mục tiêu:** Xây dựng một **complete eval + guardrail stack** (lớp đánh giá và bảo vệ hoàn chỉnh) cho hệ thống RAG pipeline đã xây dựng ở Day 18. Bài lab giúp đưa RAG từ trạng thái "chạy được" sang "đáng tin cậy trong môi trường production".
- **Thời gian dự kiến:** 90 phút cho 3 phases chính + 15 phút setup ban đầu.
- **Điểm số:** 100 điểm cơ bản + 10 điểm bonus.

## 2. Các kiến thức học được
- **Đánh giá RAG trong Production (RAGAS):** Cách sử dụng RAGAS để đánh giá câu trả lời trên nhiều khía cạnh (Factual, Multi-hop, Adversarial) để tìm ra điểm yếu của hệ thống.
- **LLM-as-Judge:** Sử dụng LLM làm giám khảo đánh giá câu trả lời, xử lý các thiên vị (position bias, verbosity bias) và đo độ đồng thuận với con người (Cohen's Kappa).
- **Guardrails (Lớp bảo vệ):** Sử dụng Presidio để bảo vệ thông tin cá nhân (PII) và NeMo Guardrails để chặn các luồng hội thoại độc hại (Jailbreak, Off-topic, Prompt Injection).
- **CI/CD Blueprint:** Thiết lập các tiêu chuẩn chất lượng và độ trễ (latency) trước khi đưa pipeline lên môi trường thực tế.

## 3. Chi tiết các phần (Phases)
Bài lab gồm phần Setup và 3 Phase chính. 

### Setup (Làm trước khi tính giờ)
- Copy code `src/` từ Day 18 sang.
- Cài đặt môi trường, khởi động Qdrant (Docker).
- Chạy `python setup_answers.py` để sinh ra bộ `answers_50q.json` (bộ 50 câu trả lời dùng làm đầu vào cho bài lab).

### Phase A: RAGAS Production Eval (30 phút)
- **File làm việc:** `src/phase_a_ragas.py`
- **Nội dung:** Chạy đánh giá RAGAS trên 50 câu hỏi chia làm 3 loại (Factual, Multi-hop, Adversarial).
- **Các hàm cần hoàn thiện:**
  - `group_by_distribution()`: Phân loại câu hỏi.
  - `run_ragas_50q()`: Chạy đánh giá RAGAS.
  - `bottom_10()`: Tìm 10 câu trả lời tệ nhất.
  - `cluster_analysis()`: Phân tích nhóm lỗi phổ biến nhất.

### Phase B: LLM-as-Judge (30 phút)
- **File làm việc:** `src/phase_b_judge.py`
- **Nội dung:** Dùng LLM chấm điểm so sánh 2 câu trả lời A/B, kiểm tra độ đồng thuận.
- **Các hàm cần hoàn thiện:**
  - `pairwise_judge()`: LLM chấm điểm A vs B.
  - `swap_and_average()`: Hoán đổi vị trí A/B để kiểm tra thiên vị (position bias).
  - `cohen_kappa()`: Tính toán độ đồng thuận giữa LLM và con người.
  - `bias_report()`: Báo cáo thiên vị vị trí và thiên vị độ dài.

### Phase C: NeMo Guardrails (30 phút)
- **File làm việc:** `src/phase_c_guard.py`
- **Nội dung:** Xây dựng lớp bảo vệ trước và sau pipeline RAG.
- **Các hàm cần hoàn thiện:**
  - `pii_scan()`: Dùng Presidio chặn PII (CCCD, SĐT).
  - `check_input_rail()`: Dùng NeMo chặn câu hỏi sai chủ đề, tấn công.
  - `run_adversarial_suite()`: Chạy test với 20 câu hỏi tấn công.
  - `check_output_rail()`: Kiểm tra câu trả lời đầu ra.
  - `measure_p95_latency()`: Đo độ trễ của hệ thống bảo vệ.
- Điền báo cáo `reports/blueprint.md` cho CI/CD.

## 4. Tiêu chí đánh giá & Điểm số
- **Phase A:** 30 điểm
- **Phase B:** 35 điểm
- **Phase C (bao gồm Blueprint):** 35 điểm
- **Bonus (+10 điểm):** Hệ thống nhận diện tốt các bẫy (Adversarial score < Factual score), LLM chấm điểm chuẩn (Cohen Kappa > 0.6), Guardrail chặn được >90% tấn công (18/20).
- **Trừ điểm:** Để lại `# TODO` trong code, chạy test fail, không điền file report.

## 5. Kế hoạch thực hiện chi tiết (Action Plan)

### Bước 1: Chuẩn bị & Setup (15 phút)
1. Tải và copy toàn bộ code Day 18 (các file `m1_chunking.py` đến `pipeline.py`) vào thư mục `src/`.
2. Mở terminal, chạy `docker compose up -d` để khởi động Qdrant.
3. Chạy `pip install -r requirements.txt` và `python -m spacy download en_core_web_lg`.
4. Copy file `.env.example` thành `.env`, điền `OPENAI_API_KEY`.
5. Chạy `python setup_answers.py` và đợi (5-10 phút) để file `answers_50q.json` được tạo.

### Bước 2: Thực hiện Phase A (30 phút)
1. Mở file `src/phase_a_ragas.py`.
2. Code hàm `group_by_distribution` nhóm 50 câu hỏi theo field `distribution`.
3. Code hàm `run_ragas_50q` gọi hàm đánh giá `evaluate_ragas` từ code Day 18.
4. Code `bottom_10` để sắp xếp điểm và tìm ra các câu tệ nhất.
5. Code `cluster_analysis` lập ma trận phân tích lỗi.
6. Chạy `pytest tests/test_phase_a.py -v` để kiểm tra. Ghi nhận kết quả vào file `analysis/failure_clusters.md`.

### Bước 3: Thực hiện Phase B (30 phút)
1. Mở file `src/phase_b_judge.py`.
2. Viết prompt cho LLM trong `pairwise_judge` để so sánh và trả về JSON chuẩn.
3. Hoàn thành logic đổi chiều A-B trong `swap_and_average` để loại bỏ bias.
4. Áp dụng công thức tính `cohen_kappa` từ mảng label của LLM và con người.
5. Code hàm `bias_report` thống kê các chỉ số bias.
6. Chạy `pytest tests/test_phase_b.py -v` để kiểm tra. Điền phân tích vào `analysis/bias_report.md`.

### Bước 4: Thực hiện Phase C (30 phút)
1. Mở file `src/phase_c_guard.py`.
2. Dùng Presidio trong `pii_scan` để bóc tách thông tin cá nhân.
3. Gọi NeMo Guardrails trong `check_input_rail` và `check_output_rail`.
4. Lắp ráp logic trong `run_adversarial_suite` để test bộ câu hỏi độc hại.
5. Code hàm `measure_p95_latency` để đo đạc thời gian chạy (P50, P95, P99).
6. Chạy `pytest tests/test_phase_c.py -v`.
7. Hoàn thiện việc điền các chỉ số vào file `reports/blueprint.md`.

### Bước 5: Kiểm tra cuối cùng (Trươc khi nộp)
- Chạy lệnh `python check_lab.py`. 
- Đảm bảo terminal báo "✓ Sẵn sàng nộp bài!".
- Git add, commit và push code lên repository.

## 6. Lưu ý quan trọng
- Tuyệt đối không xóa bất kỳ file nào có sẵn trong thư mục.
- Kiểm tra kỹ việc xóa tất cả các comment `# TODO` trong code trước khi nộp.
- Xử lý bất đồng bộ (async/await) đúng cách trong Phase C với NeMo Guardrails.
