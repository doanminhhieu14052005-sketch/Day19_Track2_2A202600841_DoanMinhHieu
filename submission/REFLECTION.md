# Reflection — Lab 19

**Tên:** _<Họ Tên — ĐIỀN VÀO>_
**Cohort:** _<A20-K1 / A20-K2 — ĐIỀN VÀO>_
**Path đã chạy:** lite

---

## Câu hỏi (≤ 200 chữ)

> Trên golden set 50 queries, mode nào thắng ở loại query nào (`exact` /
> `paraphrase` / `mixed`), và tại sao? Khi nào bạn **không** dùng hybrid
> (i.e. khi nào pure BM25 hoặc pure vector là lựa chọn đúng)?

Tổng thể Precision@10: **Hybrid 78.6% > BM25 77.8% > Vector 73.2%** — RRF thắng sít sao.

Theo loại query:
- **exact (n=15):** BM25 và Hybrid hòa ở 96.7%, Vector kém hơn (88.7%). Query trùng từ khóa nên BM25 đã đủ; embedding chỉ thêm nhiễu.
- **mixed (n=20):** Hybrid thắng tuyệt đối **100%** (Vector 98.5%, BM25 97.0%). Query vừa có từ khóa vừa cần hiểu ngữ nghĩa, nên RRF gộp cả hai tín hiệu cho kết quả tốt nhất.
- **paraphrase (n=15):** Bất ngờ — BM25 33.3% > Hybrid 32.0% > Vector 24.0%, cả ba đều thấp. Trên corpus tiếng Việt nhỏ này, embedding model chưa tách tốt câu diễn giải lại, nên Vector yếu và còn kéo Hybrid xuống dưới BM25 thuần.

**Khi nào KHÔNG dùng hybrid:**
1. **Exact / tra cứu theo ID, từ khóa cố định:** BM25 thuần đủ tốt và rẻ hơn nhiều (P99 ~3ms so với Hybrid ~12.6ms) — không cần overhead embedding.
2. **Khi embedding model yếu trên domain** (như paraphrase tiếng Việt ở đây): Hybrid không cải thiện mà còn giảm precision. Nên dùng BM25 thuần hoặc fine-tune embedding trước khi thêm nhánh vector.

---

## Điều ngạc nhiên nhất khi làm lab này

Vector lại **thua cả BM25** ở nhóm `paraphrase` (24.0% vs 33.3%) — trái với kỳ vọng. Lý do là embedding model dùng sẵn chưa đủ mạnh trên tiếng Việt domain hẹp, cho thấy hybrid không phải "luôn thắng" mà phụ thuộc chất lượng từng nhánh.

---

## Bonus challenge

- [ ] Đã làm bonus (xem `bonus/`)
- [ ] Pair work với: _<tên đồng đội nếu có>_
