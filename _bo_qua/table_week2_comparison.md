**Bảng so sánh tổng hợp (Key-fact Accuracy, %)**

| Mô hình | n | Key-fact (%) | CI 95% | Trễ TB (s) | Trễ trung vị (s) | Token sinh TB | Bị cắt |
|---|---|---|---|---|---|---|---|
| M3: Qwen2.5-7B + RAG | 71 |  57.0 | [47.4; 66.2] | 4.30 | 4.24 | 63 | 0 |
| M4: QLoRA SFT | 71 |  25.9 | [18.5; 33.9] | 3.95 | 3.61 | 77 | 0 |
| M5: RAFT + RAG | 71 |  52.5 | [42.1; 62.0] | 9.61 | 10.04 | 170 | 0 |

**Key-fact (%) theo loại câu hỏi**

| Loại câu hỏi | n | M3: Qwen2.5-7B + RAG | M4: QLoRA SFT | M5: RAFT + RAG | M5 - M3 |
|---|---|---|---|---|---|
| so_lieu | 11 |  82.6 |  52.3 |  88.6 | +6.1 |
| factoid | 12 |  50.0 |  37.5 |  54.2 | +4.2 |
| multi-hop | 13 |  45.5 |  10.9 |  47.4 | +1.9 |
| false-premise | 15 |  36.7 |  45.0 |  52.2 | +15.6 |
| oos | 15 |  60.0 |   0.0 |  46.7 | -13.3 |
| OOS | 5 | 100.0 |   0.0 |   0.0 | -100.0 |

**Key-fact (%) theo lĩnh vực**

| Lĩnh vực | n | M3: Qwen2.5-7B + RAG | M4: QLoRA SFT | M5: RAFT + RAG |
|---|---|---|---|---|
| dia_gioi_hanh_chinh | 17 |  47.1 |  26.5 |  47.1 |
| du_lich | 14 |  66.1 |  36.9 |  61.3 |
| lich_su | 35 |  52.1 |  25.0 |  59.0 |
| oos | 5 | 100.0 |   0.0 |   0.0 |

**Key-fact (%) theo kết quả truy hồi**

| Nhóm câu hỏi | n | M3: Qwen2.5-7B + RAG | M5: RAFT + RAG |
|---|---|---|---|
| Đoạn vàng nằm trong Top-3 | 25 |  62.3 |  60.3 |
| Đoạn vàng KHÔNG trong Top-3 | 41 |  48.6 |  54.1 |
| Câu OOS (không có đoạn vàng) | 5 | 100.0 |   0.0 |

_Lưu ý: 'oos' (chữ thường, đáp án là câu từ chối, key_facts yếu) chấm bằng khớp chuỗi không công bằng; cần LLM-Judge. 'OOS' (chữ hoa) là câu ngoài chủ đề, n nhỏ._