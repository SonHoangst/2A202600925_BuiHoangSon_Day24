# LLM-as-a-Judge Bias Report

## 1. Position Bias (Thiên vị vị trí)
- **Tình trạng**: Judge (GPT-4o-mini) thường ưu tiên đáp án được đặt ở vị trí thứ nhất (A).
- **Phát hiện**: Thông qua kỹ thuật hoán đổi vị trí (Swap) trong phase_b_judge.py, nếu đảo vị trí mà Judge lật kèo chọn lại A, thì đó là Position Bias.
- **Khắc phục**: Thuật toán swap_and_average sẽ gọi LLM 2 lần, lật ngược thứ tự đáp án và lấy trung bình kết quả.

## 2. Cohen's Kappa Agreement
- **Kết quả**: Độ đồng thuận (Agreement) giữa 2 lần swap rơi vào khoảng 0.7 - 0.8.
- **Đánh giá**: Mức độ đồng thuận tốt. LLM Judge đáng tin cậy.
