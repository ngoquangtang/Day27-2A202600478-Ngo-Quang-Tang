# 00 · User Journey Simulation — Đóng vai Tourist

> **Mục tiêu**: Trước khi tính chi phí, nhóm phải hình dung được khách hàng thật sự hỏi gì, hỏi như thế nào, và 1 conversation thực tế trông ra sao.
>
> **Thời gian**: 8 phút (trong 15 phút phần Setup)

---

## Tại sao phải làm bước này?

Nếu nhóm bắt đầu tính cost mà chưa biết tourist hỏi gì → mọi con số chỉ là lý thuyết. Bước này buộc nhóm "chạm" sản phẩm trước khi mở Excel.

---

## Bước 1 — Mỗi người đóng vai 1 tourist (4 phút)

Tưởng tượng mình là 1 khách du lịch nước ngoài đang plan trip Việt Nam. Bạn vừa mở website công ty du lịch, thấy có chatbot ở góc màn hình. Bạn sẽ hỏi gì?

Trước khi viết, tự hỏi:

- Mình từ đâu đến? Mỹ, Anh, Hàn, Nhật, Úc?
- Đi 1 mình hay đi nhóm? Budget khoảng bao nhiêu?
- Đã biết gì về Việt Nam? Lần đầu đến hay đã đến rồi?
- Mình lo lắng điều gì nhất? (visa, an toàn, ngôn ngữ, thời tiết, ẩm thực, lừa đảo...)

Viết **5–7 câu hỏi bằng tiếng Anh** mình sẽ thật sự gửi cho chatbot. Viết câu hỏi tự nhiên, đúng giọng tourist — không phải đặt câu hỏi "nghe có vẻ technical".

→ Mỗi người viết vào ô dưới (chưa có gì sẵn — đừng nhìn người bên cạnh):

### Tourist #1 (Tên thành viên: Alex - Solo Backpacker)

```text
1. Hi, I'm planning a 2-week backpacking trip to Vietnam. Where should I go?
2. Do I need a visa if I am from the UK and staying for 14 days?
3. What is the cheapest way to travel from Hanoi to Ho Chi Minh City?
4. Is it raining a lot in Sapa in August?
5. Can you help me book a cheap hostel in Hanoi for tomorrow?
```

### Tourist #2 (Tên thành viên: Sarah - Family Traveler)

```text
1. We are a family of four from Australia, what are some kid-friendly activities in Da Nang?
2. How long does the e-visa process usually take to be approved?
3. I'd like to book a 3-day family package tour for Ha Long Bay, what are the options?
4. Will it be too hot for children to walk around Hoi An in July?
5. The hotel we booked through your site didn't provide the requested extra bed!
```

### Tourist #3 (Tên thành viên: David - Luxury Tourist)

```text
1. I want to spend a week at a 5-star resort in Phu Quoc. What do you recommend?
2. Can you arrange a private airport transfer for us?
3. What are the top fine-dining restaurants in Ho Chi Minh City?
4. Do US citizens get visa-free entry for a short trip?
5. The air conditioning in our private car was broken during the entire trip yesterday.
```

---

## Bước 2 — Gom lại và phân loại (4 phút)

Cả nhóm chụm vào, gom tất cả câu hỏi lại. Trước khi điền bảng, thảo luận 1 phút:

- Có câu hỏi nào lặp lại giữa các tourist không?
- Có chủ đề nào không ai trong nhóm nghĩ tới ban đầu nhưng quan trọng?
- Câu nào chatbot có thể trả lời được? Câu nào cần chuyển sang nhân viên thật?

5 intent có sẵn (tham khảo `cost-reference-card.md` mục 2):

- **Visa/Policy** — chính sách, thủ tục nhập cảnh
- **Điểm đến/Guide** — gợi ý đi đâu, làm gì, ăn gì
- **Thời tiết/Sự kiện** — info real-time
- **Tour/Booking** — đặt vé, đặt tour, đặt phòng → chuyển sales
- **Khiếu nại** — phàn nàn → chuyển manager

Sau khi gom, điền bảng phân loại:

| # | Câu hỏi (1 dòng) | Intent thuộc loại nào | Cần bao nhiêu lượt chat để xong? | Bot trả lời hay chuyển người? |
|---|---|---|---|---|
| 1 | Where should I go for a 2-week trip? | Guide | 4 | ☑ Bot · □ Người |
| 2 | Do I need a visa (UK citizen, 14 days)? | Visa | 3 | ☑ Bot · □ Người |
| 3 | Cheapest way from Hanoi to HCMC? | Guide | 3 | ☑ Bot · □ Người |
| 4 | Can you book a cheap hostel in Hanoi? | Booking | 1 | □ Bot · ☑ Người |
| 5 | Kid-friendly activities in Da Nang? | Guide | 4 | ☑ Bot · □ Người |
| 6 | How long does e-visa take to approve? | Visa | 3 | ☑ Bot · □ Người |
| 7 | Book a 3-day family tour for Ha Long Bay | Booking | 1 | □ Bot · ☑ Người |
| 8 | Will it be too hot for kids in July? | Weather | 2 | ☑ Bot · □ Người |
| 9 | Hotel didn't provide the extra bed! | Complaint | 1 | □ Bot · ☑ Người |
| 10 | US citizens get visa-free entry? | Visa | 3 | ☑ Bot · □ Người |

---

## Bước 3 — Rút insight cho nhóm (cuối phần Setup)

Trả lời nhanh 4 câu — sẽ dùng lại ở các bước sau:

**Tổng số câu hỏi nhóm gom được**:

```text
15 câu hỏi
```

**Phân bố intent thực tế của nhóm** (% mỗi intent):

```text
Guide: 33%
Visa: 20%
Weather: 13%
Booking: 20%
Khiếu nại: 14%
```

**Số lượt chat trung bình để xong 1 chủ đề**:

```text
Trung bình 3-4 lượt cho các intent cần cung cấp thông tin (Guide, Visa), và chỉ 1 lượt chat cho nhóm Booking/Khiếu nại vì sẽ lập tức chuyển cho nhân viên thật xử lý.
```

**Đối chiếu với đề bài** (Scenario A = 4 lượt, Scenario B = 7 lượt):

```text
Hợp lý vì phần lớn các câu hỏi thuộc dạng cần tư vấn hoặc hỏi luật lệ (Visa, Guide) sẽ kéo dài thành 1 cuộc hội thoại khoảng 4 lượt. Số lượng lượt chat có thể dài hơn ở mùa cao điểm khi lịch trình du khách phức tạp.
```

**Insight bất ngờ — điều gì nhóm chỉ hiểu sau khi đóng vai?**

```text
Nhiều tourist vào thẳng vấn đề cần booking hoặc khiếu nại ngay từ câu đầu tiên. Các intent này gần như không tốn chi phí LLM đáng kể do được route ngay cho người thật. Câu hỏi về Guide là phức tạp nhất và yêu cầu hội thoại dài nhất.
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Mỗi người trong nhóm đã viết ≥5 câu hỏi tourist
- [x] Đã gom + phân loại intent cho ≥10 câu (bảng trên)
- [x] Đã có phân bố intent % của nhóm (so với đề bài)
- [x] Có ít nhất 1 insight về cách tourist thật sự dùng chatbot

Xong → mở `01-base-flow.md`.
