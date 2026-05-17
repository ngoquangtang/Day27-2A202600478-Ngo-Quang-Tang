# 04 · Comparison Table — Bảng so sánh đầy đủ

> **Mục tiêu**: Tổng hợp tất cả số đã tính ở `03-cost-calculation.md` thành 1 bảng so sánh duy nhất — đây là artifact chính nhóm sẽ present.
>
> **Thời gian**: 10 phút (đầu phần Final)

---

## Vì sao có bảng so sánh?

Khi sếp hỏi "Nên deploy config nào?", bạn cần đặt lên bàn **1 bảng** thay vì đọc 3 báo cáo riêng. Bảng so sánh đầy đủ cho phép so sánh thẳng từng dòng, dễ nhìn ra tradeoff.

---

## Bảng chính

Điền số đã tính. Số nào chưa có → quay lại `03-cost-calculation.md` tính cho xong.

| | Config 1 | Config 2 | Config 3 | (Config 4) |
|---|---|---|---|---|
| **Tên** | Budget Bot | Smart Mix | Premium Concierge | N/A |
| **① Model** | DeepSeek V4 Flash | GPT-4o-mini | Claude Sonnet 4.6 | |
| **② Web search** | OFF | ON selective | ON broad | |
| **③ History** | Last 3 | Last 5 | Full | |
| **Intent classifier** | Keyword | LLM | LLM | |
| **Cost / conv (Scenario A — 4 turns)** | $0.0012 | $0.0087 | $0.0570 | |
| **Cost / conv (Scenario B — 7 turns)** | $0.0015 | $0.0109 | $0.0691 | |
| **Monthly A** (300 conv/day × 30) | $11.05 | $78.05 | $513.17 | |
| **Monthly B** (1,200 conv/day × 30) | $53.31 | $391.57 | $2,486.36 | |
| **vs human $4,500/mo (A)** | rẻ 407× | rẻ 57× | rẻ 8.7× | |
| **vs human $18,000/mo (B)** | rẻ 337× | rẻ 45× | rẻ 7.2× | |
| **Savings % (A)** | 99.75% | 98.26% | 88.6% | |
| **Savings % (B)** | 99.7% | 97.8% | 86.2% | |
| **Quality estimate** | Low | Med | High | |
| **Speed estimate** | High | Med | Low | |
| **Điểm yếu chính** | Có thể sai thông tin | Quên ở lượt >5 | Rất đắt và chậm | |
| **Best for** (khi nào nên dùng) | Mùa thấp điểm, FAQ | Hầu hết trường hợp | Khách VIP | |

---

## Quan sát nhanh từ bảng

Trước khi sang file recommendation, trả lời 4 câu — đây là material để present:

### Câu 1 — Config rẻ nhất là gì? Đắt nhất là gì?

```text
Rẻ nhất: Budget Bot — monthly B = $53.31
Đắt nhất: Premium Concierge — monthly B = $2,486.36
Chênh: 46.6× lần
```

### Câu 2 — Knob nào ảnh hưởng cost nhiều nhất?

So sánh các config khác nhau ở knob nào, chênh bao nhiêu. Thường: model tier > history > web search.

```text
Đổi từ model cheap (GPT-4o-mini) sang strong (Claude Sonnet 4.6) làm chi phí tăng vọt lên gấp 6-7 lần (khoảng $2000). Thứ hai là Web Search, việc gọi web $0.005/lượt thực tế lại đắt hơn nhiều so với tiền token model giá rẻ (chỉ tầm $0.0005/lượt).
```

### Câu 3 — Tại sao Scenario B không đắt ×4 lần Scenario A?

Volume Scenario B = ×4 lần Scenario A. Turns dài hơn (7 vs 4 = ×1.75). Mong đợi monthly B ≈ A × 7. Thực tế có thể thấp hơn vì sao?

Trước khi viết, nghĩ: intent mix Scenario B có gì khác? Booking + Complaint = $0 LLM ở scenario B là bao nhiêu %?

```text
Vì ở Scenario B (mùa cao điểm), tỷ lệ intent Booking và Complaint tăng vọt lên tới 45% (so với 15% ở Scenario A). Những intent này được route thẳng sang nhân viên bán hàng/quản lý ngay từ lượt đầu nên gần như không tốn chi phí LLM, làm giảm chi phí trung bình một cuộc hội thoại.
```

### Câu 4 — Có config nào AI đắt hơn human không?

So sánh monthly từng config với human baseline ($4,500 cho A, $18,000 cho B). Nếu AI rẻ hơn → savings %. Nếu đắt hơn → cần justify.

```text
Tất cả các cấu hình đều rẻ hơn so với nhân viên thật. Ngay cả Premium Concierge, cấu hình "đốt tiền" nhất, vẫn giúp tiết kiệm tới 86.2% so với human (Rẻ hơn 7.2 lần). AI lại có lợi thế hoạt động 24/7 và phục vụ được đa ngôn ngữ, không bị quá tải.
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [ ] Bảng đầy đủ — không còn ô trống
- [ ] Đã có 4 câu trả lời cho 4 quan sát ở trên
- [ ] Nhóm đồng thuận về số trong bảng (đã sanity check)

Xong → mở `05-recommendation.md` để viết recommendation cuối + chuẩn bị present.
