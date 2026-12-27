**Bảng so sánh tổng hợp (Key-fact Accuracy, %)**

| Mô hình | n | Key-fact (%) | CI 95% | Trễ TB (s) | Trễ trung vị (s) | Token sinh TB | Bị cắt |
|---|---|---|---|---|---|---|---|
| M3: Qwen2.5-7B + RAG | 71 |  57.0 | [47.4; 66.2] | 4.00 | 4.06 | 63 | 0 |
| M4: QLoRA SFT | 71 |  25.5 | [18.0; 33.8] | 3.81 | 3.31 | 77 | 0 |
| M5: RAFT + RAG | 71 |  47.4 | [37.3; 57.2] | 8.95 | 8.91 | 162 | 0 |

**Key-fact (%) theo loại câu hỏi**

| Loại câu hỏi | n | M3: Qwen2.5-7B + RAG | M4: QLoRA SFT | M5: RAFT + RAG | M5 - M3 |
|---|---|---|---|---|---|
| so_lieu | 11 |  82.6 |  50.8 |  81.1 | -1.5 |
| factoid | 12 |  50.0 |  37.5 |  54.2 | +4.2 |
| multi-hop | 13 |  45.5 |   9.6 |  53.2 | +7.7 |
| false-premise | 15 |  36.7 |  45.0 |  48.9 | +12.2 |
| oos | 15 |  60.0 |   0.0 |  26.7 | -33.3 |
| OOS | 5 | 100.0 |   0.0 |   0.0 | -100.0 |

**Key-fact (%) theo lĩnh vực**

| Lĩnh vực | n | M3: Qwen2.5-7B + RAG | M4: QLoRA SFT | M5: RAFT + RAG |
|---|---|---|---|---|
| dia_gioi_hanh_chinh | 17 |  47.1 |  26.5 |  52.9 |
| du_lich | 14 |  66.1 |  39.3 |  57.1 |
| lich_su | 35 |  52.1 |  23.1 |  47.6 |
| oos | 5 | 100.0 |   0.0 |   0.0 |

**Key-fact (%) theo kết quả truy hồi**

| Nhóm câu hỏi | n | M3: Qwen2.5-7B + RAG | M5: RAFT + RAG |
|---|---|---|---|
| Đoạn vàng nằm trong Top-3 | 25 |  62.3 |  57.3 |
| Đoạn vàng KHÔNG trong Top-3 | 41 |  48.6 |  47.2 |
| Câu OOS (không có đoạn vàng) | 5 | 100.0 |   0.0 |

_Lưu ý: 'oos' (chữ thường, đáp án là câu từ chối, key_facts yếu) chấm bằng khớp chuỗi không công bằng; cần LLM-Judge. 'OOS' (chữ hoa) là câu ngoài chủ đề, n nhỏ._