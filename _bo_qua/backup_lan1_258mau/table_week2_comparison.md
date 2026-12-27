**Bảng so sánh tổng hợp (Key-fact Accuracy, %)**

| Mô hình | n | Key-fact (%) | CI 95% | Trễ TB (s) | Trễ trung vị (s) | Token sinh TB | Bị cắt |
|---|---|---|---|---|---|---|---|
| M3: Qwen2.5-7B + RAG | 71 |  37.0 | [28.0; 46.3] | 4.24 | 4.19 | 63 | 0 |
| M4: QLoRA SFT | 71 |  15.2 | [8.2; 22.9] | 2.13 | 2.06 | 37 | 0 |
| M5: RAFT + RAG | 71 |  41.5 | [32.7; 50.7] | 9.27 | 9.13 | 153 | 0 |

**Key-fact (%) theo loại câu hỏi**

| Loại câu hỏi | n | M3: Qwen2.5-7B + RAG | M4: QLoRA SFT | M5: RAFT + RAG | M5 - M3 |
|---|---|---|---|---|---|
| so_lieu | 11 |  62.9 |  20.5 |  67.4 | +4.5 |
| factoid | 12 |  61.1 |  15.3 |  55.6 | -5.6 |
| multi-hop | 13 |  35.3 |   8.3 |  31.4 | -3.8 |
| false-premise | 15 |  26.7 |   2.2 |  26.7 | +0.0 |
| oos | 15 |  20.5 |   0.0 |  11.5 | -9.0 |
| OOS | 5 |   0.0 | 100.0 | 100.0 | +100.0 |

**Key-fact (%) theo lĩnh vực**

| Lĩnh vực | n | M3: Qwen2.5-7B + RAG | M4: QLoRA SFT | M5: RAFT + RAG |
|---|---|---|---|---|
| dia_gioi_hanh_chinh | 17 |  34.4 |   6.2 |  25.0 |
| du_lich | 14 |  35.1 |   6.5 |  36.3 |
| lich_su | 35 |  44.4 |  10.5 |  42.9 |
| oos | 5 |   0.0 | 100.0 | 100.0 |

**Key-fact (%) theo kết quả truy hồi**

| Nhóm câu hỏi | n | M3: Qwen2.5-7B + RAG | M5: RAFT + RAG |
|---|---|---|---|
| Đoạn vàng nằm trong Top-3 | 25 |  51.7 |  47.3 |
| Đoạn vàng KHÔNG trong Top-3 | 41 |  32.3 |  30.3 |
| Câu OOS (không có đoạn vàng) | 5 |   0.0 | 100.0 |

_Lưu ý: 'oos' (chữ thường, đáp án là câu từ chối, key_facts yếu) chấm bằng khớp chuỗi không công bằng; cần LLM-Judge. 'OOS' (chữ hoa) là câu ngoài chủ đề, n nhỏ._