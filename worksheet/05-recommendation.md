# 05 · Recommendation + Justification — Kết luận & Chuẩn bị Present

> **Mục tiêu**: Chọn 1 config (hoặc combo) nhóm recommend deploy, viết justification ngắn gọn, và chuẩn bị 5 phút present.
>
> **Thời gian**: 10 phút (cuối phần Final) — Pens down lúc 12:00

---

## Bảng số ai cũng tính được. PM giỏi phải **recommend** và **justify**.

Đây là phần quan trọng nhất — phần phân biệt nhóm chỉ làm xong với nhóm thực sự hiểu sản phẩm.

---

## 4 câu hỏi nhóm phải trả lời

Mỗi câu trả lời 2–4 câu. Không lan man, không clichés. Mỗi câu phải justify được bằng số trong bảng so sánh.

### Câu 1 — Recommend config nào?

Trước khi viết, thảo luận 1 phút:

- Recommend 1 config duy nhất chạy quanh năm? Hay 2 configs khác nhau cho mùa thấp / mùa cao?
- Có nên recommend "Smart Mix model theo intent" thay vì pick 1 config cố định không?
- Nếu sếp nói "chỉ deploy 1 config thôi" — chọn cái nào?

```text
Nhóm đề xuất sử dụng cấu hình Smart Mix chạy quanh năm. Lý do là vì nó cân bằng tốt nhất giữa tiết kiệm chi phí và giữ chất lượng trả lời. Chi phí chỉ bằng khoảng 2% so với thuê người thật, trong khi các tính năng Web Search chọn lọc vẫn được đảm bảo cho Visa và Weather.
```

### Câu 2 — So với human baseline $0.50/conv → tiết kiệm bao nhiêu? Có đắt hơn human ở chỗ nào không?

```text
Tiết kiệm 98.26% ở Scenario A và 97.8% ở Scenario B so với human baseline. Tổng tiết kiệm có thể lên tới hơn $17,000/tháng vào mùa cao điểm. Đổi lại, chatbot không có kỹ năng chốt sale xuất sắc như con người, do đó tỷ lệ chuyển đổi booking vẫn phải nhờ đến sales agent trực tiếp.
```

### Câu 3 — Khi nào nên upgrade / downgrade config?

Trước khi viết, tự hỏi:

- Volume bao nhiêu thì cost AI scale lớn hơn benefit?
- Quality complaint rate bao nhiêu thì biết Budget Bot không đủ?
- Có signal nào báo nên chuyển sang Premium? (mùa cao điểm bắt đầu? customer feedback?)

```text
Nên nâng cấp lên Premium Concierge vào đỉnh điểm mùa cao điểm (khi doanh thu rất lớn và chi phí $2,486/tháng cho AI là con số rất nhỏ), nhằm mang lại trải nghiệm tư vấn 5 sao hoàn hảo nhất. Nên hạ xuống Budget Bot nếu biên lợi nhuận bị siết mạnh hoặc khi các luật về Visa hoàn toàn không có cập nhật mới trong năm.
```

### Câu 4 — Rủi ro lớn nhất của config được chọn?

Trước khi viết, tự hỏi:

- Rủi ro về quality? (visa info outdated? language mismatch?)
- Rủi ro về cost? (provider tăng giá? volume spike?)
- Rủi ro về business? (khách bị bot trả lời sai → bad review → mất khách?)
- Có mitigation plan không?

```text
Rủi ro chính là nền tảng GPT-4o-mini bị lỗi hệ thống từ phía OpenAI hoặc tăng giá API đột ngột. Kế hoạch dự phòng: lập tức chuyển sang dùng DeepSeek V4 Flash cho các intent cơ bản. Rủi ro phụ: khách hàng hỏi quá 5 lượt sẽ bị quên mất thông tin ngân sách ban đầu. Kế hoạch dự phòng: prompt model chủ động tổng kết thông tin trước lượt 5.
```

---

## Final answer — Recommendation in 1 paragraph

Tổng hợp 4 câu trên thành 1 paragraph 5–7 câu — đây là phần nhóm sẽ đọc / chiếu khi present.

```text
Nhóm chúng tôi đề xuất triển khai cấu hình Smart Mix (sử dụng GPT-4o-mini với Web Search bật cho nhóm intent Visa/Weather và giữ lịch sử 5 lượt). Phương án này giúp tiết kiệm tới 98% chi phí so với nhân sự con người (tiết kiệm hơn $17,000/tháng vào mùa cao điểm) trong khi vẫn đảm bảo độ chính xác dữ liệu thực tế cho những câu hỏi nhạy cảm như chính sách nhập cảnh và thời tiết. AI sẽ đóng vai trò tiền phương chăm sóc khách hàng 24/7 bằng nhiều ngôn ngữ và ngay lập tức nhường lại các lượt chốt sale/khiếu nại cho nhân sự thật (chi phí LLM = $0). Cấu hình này có thể dễ dàng nâng cấp lên Premium Concierge (Claude Sonnet 4.6) vào các tháng cao điểm nếu chỉ số ROI của công ty cho phép, hoặc hạ về Budget Bot (DeepSeek) nếu cần siết chặt ngân sách.
```

---

## Chuẩn bị Present (5 phút)

Chia 5 phút thành 5 nhịp. 1 người trong nhóm chính phụ trách 1 nhịp. Người còn lại trả lời Q&A.

### Nhịp 0:00 – 0:30 — Base flow + 3 knobs đã chọn

Ai trình bày: __________

Nói gì:

```text
Xin chào mọi người, flow cơ bản của nhóm sẽ phân loại 5 intents. Chúng tôi tùy chỉnh 3 knobs là Model Tier, Web Search và History để tạo ra 3 cấu hình.
```

### Nhịp 0:30 – 1:00 — Config overview

Ai trình bày: __________

Nói gì (đọc nhanh tên + knobs 3 configs):

```text
1. Budget Bot siêu rẻ, tắt web, nhớ 3 lượt. 
2. Smart Mix giá vừa phải, bật web chọn lọc, nhớ 5 lượt. 
3. Premium Concierge dùng Claude đắt tiền, bật mọi thứ.
```

### Nhịp 1:00 – 2:00 — Cost comparison

Ai trình bày: __________

Nói gì (chiếu bảng so sánh, highlight rẻ nhất / đắt nhất):

```text
Dựa trên bảng tính, Budget Bot rẻ nhất chỉ $53/tháng mùa cao điểm. Đắt nhất là Premium lên tới gần $2,500. Tất cả đều rẻ hơn con người từ 7 đến 400 lần!
```

### Nhịp 2:00 – 3:00 — Key insight

Ai trình bày: __________

Nói gì (knob nào ảnh hưởng cost nhiều nhất + tại sao):

```text
Yếu tố "đốt tiền" khủng khiếp nhất là việc thay đổi Model (từ Cheap sang Strong tăng chi phí gấp 6 lần) và bật Web Search bừa bãi.
```

### Nhịp 3:00 – 4:30 — Recommendation + justification

Ai trình bày: __________ (thường là người mạnh nhất trong nhóm)

Nói gì (đọc paragraph "Final answer" ở trên):

```text
Nhóm chúng tôi đề xuất triển khai cấu hình Smart Mix (sử dụng GPT-4o-mini với Web Search bật cho nhóm intent Visa/Weather và giữ lịch sử 5 lượt). Phương án này giúp tiết kiệm tới 98% chi phí so với nhân sự con người (tiết kiệm hơn $17,000/tháng vào mùa cao điểm) trong khi vẫn đảm bảo độ chính xác dữ liệu thực tế cho những câu hỏi nhạy cảm như chính sách nhập cảnh và thời tiết. AI sẽ đóng vai trò tiền phương chăm sóc khách hàng 24/7 bằng nhiều ngôn ngữ và ngay lập tức nhường lại các lượt chốt sale/khiếu nại cho nhân sự thật (chi phí LLM = $0). Cấu hình này có thể dễ dàng nâng cấp lên Premium Concierge (Claude Sonnet 4.6) vào các tháng cao điểm nếu chỉ số ROI của công ty cho phép, hoặc hạ về Budget Bot (DeepSeek) nếu cần siết chặt ngân sách.
```

### Nhịp 4:30 – 5:00 — Hardest question prep

Ai trình bày: __________

Nhóm dự đoán câu hỏi khó nhất sẽ bị hỏi là gì?

```text
Tại sao không dùng Budget Bot để tiết kiệm hẳn 100%? Tiết kiệm được mấy chục đô nhưng lại đánh đổi rủi ro khách hàng phàn nàn?
```

Câu trả lời sẵn:

```text
Nếu tắt Web Search hoàn toàn, thông tin Visa bị sai sẽ gây hậu quả vô cùng tồi tệ cho chuyến đi của khách quốc tế. Việc này làm ảnh hưởng nghiêm trọng đến uy tín thương hiệu của đại lý, gây thiệt hại doanh thu booking lớn hơn rất nhiều so với vài chục đô tiền API Web Search.
```

---

## Q&A — 2 phút sau khi present xong

Sẵn sàng cho 1 câu từ class + 1 câu từ instructor. Không cần lo lắng — nếu chưa biết câu trả lời, nói "đây là điểm nhóm chưa nghĩ đến — sẽ tính lại sau buổi".

**3 câu instructor thường hỏi**:

1. *"Knob nào ảnh hưởng cost nhiều nhất trong config của nhóm? Tại sao?"*
2. *"Nếu provider tăng giá API ×2 → config của nhóm còn sống được không?"*
3. *"So với nhóm X (vừa present trước) — tại sao nhóm bạn chọn khác?"*

Suy nghĩ trước câu trả lời ngắn:

```text
1. Model tier. Vì sự chênh lệch giá token giữa model Cheap và Premium lên tới 20-50 lần.
2. Vẫn sống sót cực tốt vì AI hiện tại đang rẻ hơn nhân sự thật tận 45 lần, nếu gấp đôi giá API lên thì vẫn rẻ hơn nhân sự thật khoảng 20 lần (tiết kiệm hơn 95%).
3. Nhóm mình chọn sự cân bằng sát với thực tế doanh nghiệp: không thể mù quáng tiết kiệm vài đô lẻ để rồi cung cấp thông tin sai lệch cho khách.
```

---

## Bảng kiểm cuối cùng — trước 12:00 Pens Down

- [x] Đã trả lời 4 câu PM (Recommend / Savings / Threshold / Risk)
- [x] Final answer paragraph viết gọn (5–7 câu)
- [x] Phân công 5 nhịp present cho mỗi thành viên
- [x] Có sẵn câu trả lời cho 3 câu Q&A dự đoán
- [x] Comparison table có sẵn để chiếu / chuyền tay khi present
- [x] Repo đã commit + push (sẽ nộp link sau buổi học)

---

## Sau buổi học

1. **Commit + push repo** với tất cả file đã điền.
2. **Dán link repo** vào Discord `#day27-evidence-boards` trước 23:59.
3. **Chuẩn bị cho D28**: peer review giữa các nhóm — sẽ bị hỏi câu chất vấn khó hơn instructor. Polish thêm bảng + recommendation tối nay.

*Hôm nay bạn chứng minh bằng số. Ngày mai bạn bảo vệ bằng logic.*
