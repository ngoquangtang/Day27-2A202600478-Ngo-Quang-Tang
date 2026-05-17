# 02 · Configuration Design — Đặt tên + Chốt knobs cho ≥3 Configs

> **Mục tiêu**: Biến phác thảo ở `01-base-flow.md` thành ≥3 configurations chi tiết, mỗi config có tên + 3 knobs đã chốt + lý do chọn.
>
> **Thời gian**: 15 phút (đầu phần Main, trước khi tính cost)

---

## Tại sao đặt tên + viết lý do?

Khi present, nhóm sẽ nói "Config 1, Config 2, Config 3" → người nghe sẽ chán ngay. Đặt tên gợi mở (Budget Bot, Premium Concierge, Smart Mix...) giúp memorable + cho thấy nhóm hiểu rõ tradeoff. Viết lý do giúp nhóm tự kiểm tra: "Mình chọn config này vì lý do gì? Có justify được không?"

---

## Cách điền

Với mỗi config: đặt tên + chốt 3 knobs + viết 2–3 câu lý do chọn. Mỗi câu lý do phải gắn với 1 tình huống thực tế (volume thấp / khách hỏi visa nhiều / budget bị siết...).

Tham khảo bảng pricing chi tiết tại `cost-reference-card.md` mục **3. Decision Points**.

---

## Config 1

**Tên config** (gợi mở: "Budget Bot", "Bare Minimum", "Lean Mode", "Night Mode" — đặt tên có cá tính):

```text
Budget Bot
```

### 3 Knobs

**① Model tier**:

```text
Response model: DeepSeek V4 Flash → giá $0.14 / $0.28 per 1M tokens (input/output)
Classifier model: Keyword → giá $0 / $0 per 1M tokens (hoặc keyword = $0)
```

**② Web search**:

```text
☑ OFF
□ ON selective — bật cho intent: __________________
□ ON broad
```

**③ History management**:

```text
☑ Last 3
□ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

Trước khi viết, tự hỏi:

- Config này phục vụ tình huống nào tốt nhất? (mùa thấp điểm? night-time? volume cao đột biến?)
- Trade-off chính là gì? (Rẻ nhưng kém chất lượng? Đắt nhưng chính xác?)
- Khách hàng nào sẽ hài lòng nhất với config này? Khách nào sẽ thất vọng?

```text
Config này phục vụ mùa thấp điểm khi volume khách hàng thấp và ngân sách bị siết chặt. 
Trade-off chính là cắt giảm mọi API phụ (web search) và hạn chế bộ nhớ (Last 3) để có chi phí rẻ nhất có thể. Khách hàng hỏi thông tin cơ bản sẽ hài lòng, nhưng khách cần tư vấn sâu sẽ thấy phiền vì chatbot mau quên.
```

### Rủi ro lớn nhất của config này

```text
Visa info có thể outdated dẫn đến tư vấn sai luật nhập cảnh do Web Search bị tắt, và khách sẽ phải lặp lại thông tin nếu hội thoại dài hơn 3 lượt.
```

---

## Config 2

**Tên config**:

```text
Smart Mix
```

### 3 Knobs

**① Model tier**:

```text
Response model: GPT-4o-mini → giá $0.15 / $0.60 per 1M tokens
Classifier model: GPT-4o-mini → giá $0.15 / $0.60 per 1M tokens
```

**② Web search**:

```text
□ OFF
☑ ON selective — bật cho intent: Visa, Weather
□ ON broad
```

**③ History management**:

```text
□ Last 3
☑ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Đây là cấu hình cân bằng nhất, phù hợp làm mức cơ sở cho hầu hết mọi thời điểm. Bằng cách dùng GPT-4o-mini (giá rẻ) nhưng kết hợp bật Web Search có chọn lọc cho các lĩnh vực hay biến động (Visa, Thời tiết), chatbot vẫn đảm bảo tính chính xác cao mà không làm đội chi phí.
```

### Rủi ro lớn nhất của config này

```text
Vẫn có khả năng tràn bộ nhớ ngữ cảnh nếu một số phiên chat phức tạp kéo dài hơn 5 lượt, khiến bot quên các chi tiết ở những câu hỏi đầu tiên.
```

---

## Config 3

**Tên config**:

```text
Premium Concierge
```

### 3 Knobs

**① Model tier**:

```text
Response model: Claude Sonnet 4.6 → giá $3.00 / $15.00 per 1M tokens
Classifier model: GPT-4o-mini → giá $0.15 / $0.60 per 1M tokens
```

**② Web search**:

```text
□ OFF
□ ON selective — bật cho intent: __________________
☑ ON broad
```

**③ History management**:

```text
□ Last 3
□ Last 5
☑ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Được thiết kế cho phân khúc khách hàng cao cấp hoặc khách hàng có nhu cầu cá nhân hóa cao. Model Sonnet 4.6 kết hợp cùng Full History và Web Broad đảm bảo hiểu được các nhu cầu cực kỳ phức tạp và luôn cung cấp thông tin mới nhất như một trợ lý thật sự.
```

### Rủi ro lớn nhất của config này

```text
Chi phí đội lên vô cùng lớn khi volume chat tăng cao, đặc biệt do Sonnet đắt gấp nhiều lần và tính năng Full History làm lạm phát số lượng token đầu vào.
```

---

## Config 4 (optional — nếu thời gian dư)

Nhóm có thể thiết kế thêm config thứ 4 để có thêm điểm so sánh. Không bắt buộc.

**Tên config**:

```text
(điền tên vào đây)
```

### 3 Knobs

```text
Model: ___    Web: ___    History: ___
```

### Lý do

```text
(điền 1–2 câu)
```

---

## Bảng kiểm trước khi tính cost

- [x] ≥3 configs đã đặt tên (không chỉ "Config 1/2/3")
- [x] Mỗi config đã chốt rõ 3 knobs (không còn ô trống)
- [x] Mỗi config có ≥2 câu lý do
- [x] 3 configs đủ khác biệt — không phải chỉ đổi mỗi 1 knob nhỏ
- [x] Nhóm đồng thuận đây là 3 configs đáng so sánh

**Nếu 3 configs quá giống nhau** (chỉ đổi model, knobs khác giống hệt) → quay lại tweak. Mục đích là thấy tradeoff — configs giống nhau quá → không thấy tradeoff.

Xong → mở `03-cost-calculation.md` để bắt đầu tính cost.
