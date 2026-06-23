# Phân Tích Chi Phí Xây Dựng Đồ Thị — GraphRAG Lab Day 19

## Học viên: Dương Thế Linh - 2A202600914

> **Môi trường:** Ollama local · Model: `llama3.1` (8B) · Backend: `langextract`  
> **Corpus:** 12 tài liệu `.txt` → 211 chunks (1,200 ký tự/chunk, overlap 150)

---

## 1. Tổng Quan Pipeline

```
Corpus (12 docs)
    └─► Chunking (211 chunks)
            └─► Entity & Relation Extraction  ← CHI PHÍ CAO NHẤT
                    └─► Graph Construction (NetworkX)
                            └─► Deduplication
```

---

## 2. Chi Phí Thời Gian (Time)

### Extraction (bước tốn thời gian nhất)

| Giai đoạn                           | Số lượng   | Thời gian thực tế    |
| ----------------------------------- | ---------- | -------------------- |
| Chunking 12 docs                    | 211 chunks | < 1 giây             |
| Demo extraction (1 chunk)           | 1 chunk    | ~52 giây             |
| Full extraction (15 chunks sampled) | 15 chunks  | **~17 phút 23 giây** |
| Thời gian trung bình / chunk        | —          | **~69.6 giây/chunk** |
| **Ước tính toàn bộ 211 chunks**     | 211 chunks | **~4.1 giờ**         |

> **Nguyên nhân chậm:** `llama3.1` (8B) chạy trên CPU, mỗi lần inference cần load + generate cho prompt dài (system prompt + few-shot examples + text chunk ≈ 2,000–3,000 tokens input).

### Phân bổ thời gian theo chunk (từ log thực)

| Chunk       | Thời gian   | Ghi chú                     |
| ----------- | ----------- | --------------------------- |
| Chunk 1     | 60 giây     | Lần đầu (model warm-up)     |
| Chunk 2     | 48 giây     | Model đã warm               |
| Chunk 3     | 120 giây    | Timeout → retry             |
| Chunk 4     | 31 giây     | Chunk ngắn (640 chars)      |
| Chunk 5–11  | 38–76 giây  | Ổn định                     |
| Chunk 13–14 | 91–120 giây | Chậm, gần timeout           |
| Chunk 15    | 17 giây     | Chunk cuối ngắn (288 chars) |

---

## 3. Chi Phí Token (Token Usage)

> ⚠️ Ollama không trả về token count qua API `/api/generate`. Các con số dưới đây là **ước tính** dựa trên độ dài prompt thực.

### Ước tính cho mỗi chunk (langextract backend)

| Thành phần prompt               | Ký tự  | Token ước tính  |
| ------------------------------- | ------ | --------------- |
| System prompt (LX_PROMPT)       | ~350   | ~90 tokens      |
| Few-shot examples (LX_EXAMPLES) | ~800   | ~200 tokens     |
| Text chunk (input)              | ~1,200 | ~300 tokens     |
| **Tổng Input / chunk**          | ~2,350 | **~590 tokens** |
| Output (triples JSON)           | ~500   | **~125 tokens** |
| **Tổng / chunk**                | —      | **~715 tokens** |

### Tổng toàn corpus

| Phạm vi                     | Số chunks | Token Input | Token Output | **Tổng Token** |
| --------------------------- | --------- | ----------- | ------------ | -------------- |
| Demo (15 chunks)            | 15        | ~8,850      | ~1,875       | **~10,725**    |
| Toàn bộ corpus (211 chunks) | 211       | ~124,490    | ~26,375      | **~150,865**   |

### Chi phí nếu dùng OpenAI (so sánh)

| Model                     | Input (per 1M tokens) | Output (per 1M tokens) | Tổng chi phí (211 chunks)     |
| ------------------------- | --------------------- | ---------------------- | ----------------------------- |
| `gpt-4o-mini`             | $0.15                 | $0.60                  | **~$0.035**                   |
| `gpt-4o`                  | $2.50                 | $10.00                 | **~$0.574**                   |
| `llama3.1` (Ollama local) | $0                    | $0                     | **$0** (chỉ điện + thời gian) |

---

## 4. Kết Quả Extraction

| Metric                            | Giá trị            |
| --------------------------------- | ------------------ |
| Chunks đã xử lý                   | 15 / 211           |
| Raw triples trích xuất            | **76 triples**     |
| Parse errors (skipped)            | 3 chunks           |
| Triples / chunk trung bình        | ~5.1 triples       |
| Ước tính nếu xử lý hết 211 chunks | **~1,076 triples** |

---

## 5. Chi Phí Graph Construction (sau Extraction)

| Bước                        | Thời gian | Token |
| --------------------------- | --------- | ----- |
| Deduplication (fuzzy merge) | < 1 giây  | 0     |
| NetworkX graph build        | < 1 giây  | 0     |
| Graph visualization (HTML)  | < 2 giây  | 0     |

> Graph construction bản thân **không tốn token** — toàn bộ chi phí nằm ở bước Extraction.

---

## 6. Bottleneck & Khuyến Nghị

| Vấn đề                        | Nguyên nhân                         | Giải pháp                                    |
| ----------------------------- | ----------------------------------- | -------------------------------------------- |
| ⏱️ Chậm (~70s/chunk)          | llama3.1 8B chạy CPU                | Dùng `llama3.2` (3B) — nhanh ~3×             |
| ⏱️ Timeout (120s)             | LangExtract hardcode timeout        | Pre-warm model trước khi chạy                |
| 💾 Token cao                  | Few-shot examples trong mỗi request | Dùng `prompt` backend (ít token hơn ~50%)    |
| ❌ Parse errors (3/15 chunks) | LLM không follow schema             | Thêm retry logic hoặc dùng structured output |

### So sánh 2 backend

|                   | `langextract`  | `prompt`   |
| ----------------- | -------------- | ---------- |
| Token/chunk       | ~715           | ~450       |
| Thời gian/chunk   | ~70s           | ~45s       |
| Chất lượng triple | Cao (few-shot) | Trung bình |
| Lỗi parse         | Có             | Ít hơn     |

---

## 7. Tóm Tắt

```
Chi phí xây dựng đồ thị (12 docs, 211 chunks, llama3.1):

  Thời gian ước tính : ~4.1 giờ (toàn bộ corpus)
                      ~17 phút  (15 chunks demo)
  Token ước tính     : ~150,865 tokens (toàn corpus)
  Chi phí tiền tệ   : $0 (Ollama local)
  Triples dự kiến    : ~1,076 triples → Knowledge Graph
```

> **Kết luận:** Với Ollama local, chi phí **tài chính = $0** nhưng chi phí **thời gian rất cao**. Đối với corpus lớn hơn hoặc cần tốc độ, nên cân nhắc dùng `gpt-4o-mini` (chi phí ~$0.035 cho toàn corpus, nhanh hơn ~50×).
