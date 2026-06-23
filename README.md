# Phân Tích Chi Phí Xây Dựng Đồ Thị — GraphRAG Lab Day 19

## Học viên: Dương Thế Linh - 2A202600914

> **Môi trường:** API · Model: `gpt-4o-mini` · Backend: `langextract`  
> **Corpus:** 12 tài liệu `.txt` → 211 chunks (1,200 ký tự/chunk, overlap 150)

---

## 1. Chi Phí Thời Gian (Time)

Quá trình trích xuất thực thể và quan hệ (Entity & Relation Extraction) là bước tiêu tốn nhiều thời gian nhất trong pipeline. Tuy nhiên, việc chuyển từ Ollama local sang `gpt-4o-mini` đã rút ngắn thời gian đáng kể.

- **Thời gian xử lý toàn bộ (211 chunks):** **53 phút 13 giây**
- **Tốc độ trung bình:** **~15.14 giây / chunk**

*Lưu ý: Các bước tiếp theo như Deduplication và xây dựng NetworkX Graph diễn ra gần như tức thời (< 1 giây).*

---

## 2. Chi Phí Token (Token Usage) & Tiền Tệ

Ước tính tiêu thụ token cho backend `langextract` (sử dụng few-shot prompt dài):
- **Input / chunk:** ~590 tokens (System prompt + Few-shot examples + Text chunk)
- **Output / chunk:** ~125 tokens (Triples JSON)

**Tổng chi phí cho toàn bộ Corpus (211 chunks):**
- **Tổng Input Tokens:** ~124,490 tokens
- **Tổng Output Tokens:** ~26,375 tokens
- **Tổng số lượng Triple trích xuất được:** 1,054 raw triples
- **Tổng chi phí tiền tệ:** **~$0.035** (Tính theo giá $0.15/1M input và $0.60/1M output của `gpt-4o-mini`)

---

## 3. Kết Luận

So với việc chạy model LLM cục bộ trên CPU (như `llama3.1` 8B mất khoảng ~4.1 giờ cho cùng corpus), việc sử dụng `gpt-4o-mini` mang lại hiệu quả vượt trội:
1. **Nhanh hơn:** Xử lý xong toàn bộ 211 chunks trong chưa đầy 1 tiếng (tăng tốc độ gấp ~4.5 lần).
2. **Chi phí cực rẻ:** Chỉ tốn khoảng **$0.035** cho hàng nghìn thực thể và mối quan hệ được trích xuất.
3. **Chất lượng:** Ít bị lỗi parse schema hơn nhờ khả năng tuân thủ định dạng JSON tốt của họ model GPT-4.
