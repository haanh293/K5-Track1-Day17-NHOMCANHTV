# Lab ngày 17 · Problem Discovery — Case 1: AI Tutor (Chấm nhanh bài nộp)

> Thông tin nhóm và danh sách thành viên xem tại [TEAM.md](./TEAM.md).
> Hồ sơ phỏng vấn từng thành viên (notes, bản ghi âm / link, transcript nguyên văn) nằm trong thư mục `interview/`.

---

## 1. Case đã chọn

- **Case:** **Case 1 — AI Tutor: Chấm nhanh bài nộp**
- **Solution directive nguyên văn:**
  > Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm **“Nộp bài”**, AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: 1. Chấm sơ bộ theo từng tiêu chí của rubric. 2. Đánh dấu những chỗ chưa đạt ngay trong bài. 3. Gợi ý cách sửa cho từng chỗ. 4. Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.
- **Đối tượng phù hợp để phỏng vấn:** Học viên trong 7 ngày gần đây đã nộp một bài tập mà không chắc mình làm đúng yêu cầu.

---

## 2. Problem Hypothesis Brief *(Kết quả Chặng 1)*


### Capability trung tính *(đã gỡ UI, tên feature và AI)*
> Trước khi bài được chấm chính thức, giúp người học **nhận biết sớm các điểm bài làm đang đáp ứng hoặc chưa đáp ứng yêu cầu đánh giá**, và vẫn còn cơ hội điều chỉnh trước khi chốt bài.

### Chuỗi Change kỳ vọng
`Solution (phản hồi đối chiếu theo tiêu chí trước khi chốt bài)` → `Học viên nhận diện chỗ thiếu/lệch khi ngữ cảnh bài làm còn nóng` → `Học viên chủ động sửa bài và nộp lại (thay vì giữ bản cũ)` → `Outcome (bài chốt đạt nhiều tiêu chí hơn, rút kinh nghiệm kịp thời, giảm tải lỗi cơ bản cho TA)`

- **Rủi ro gãy chuỗi:** Học viên không sửa vì sát deadline/không tin điểm sơ bộ; học viên sửa máy móc không học thêm gì *(outcome giả)*; điểm sơ bộ lệch điểm TA gây khiếu nại *(hậu quả ngược)*.

### Actor được chọn điều tra trước
- **Các actor liên quan:** Học viên nộp bài, TA/Trợ giảng, Giảng viên, Đơn vị đào tạo.
- **Actor chọn điều tra trước:** **Học viên nộp bài** — vì đây là mắt xích bắt buộc phải thay đổi hành vi (*sửa và nộp lại*) thì outcome phía sau mới xảy ra *(nhánh dự phòng: TA nếu pain ở học viên yếu)*.

### Situation & JTBD Hypothesis
- **Situation & Job:** Khi vừa hoàn thành bản nháp một bài tập có tính điểm và còn một khoảng thời gian ngắn trước deadline, học viên đang cố kiểm tra xem bài làm đã đáp ứng đúng và đủ yêu cầu đánh giá hay chưa bằng cách tự đọc lại đề/rubric, hỏi bạn/nhóm chat, nhắn TA hoặc nhờ ChatGPT xem thử.
- **JTBD Hypothesis:** Khi tôi vừa hoàn thành một bài tập có tính điểm và sắp chốt nộp nhưng chưa chắc chắn về mức độ đáp ứng yêu cầu, tôi muốn biết rõ bài mình đang thiếu hoặc lệch ở điểm nào so với tiêu chí đánh giá trong lúc vẫn còn thời gian và còn nhớ mạch làm bài, để có thể sửa kịp thời, yên tâm nộp bài và tránh mất điểm vì những lỗi có thể sửa được.

### Hai Pain Hypothesis cạnh tranh
- **Pain Hypothesis A *(chọn điều tra trước — rào cản nằm ở thời điểm phản hồi & điểm mù tự rà bài)*:**
  > Khi chuẩn bị nộp bài tập trước deadline, học viên gặp khó khăn trong việc tự đánh giá bài đã đáp ứng yêu cầu chưa vì dễ mắc điểm mù khi tự rà bài và không có phản hồi đối chiếu theo tiêu chí trước khi chốt nộp (feedback TA chỉ đến sau nhiều ngày), dẫn đến tốn công hỏi xung quanh mà vẫn lo lắng, mất điểm ở lỗi có thể tự sửa được và chỉ biết lỗi khi đã qua nhịp học.
- **Pain Hypothesis B *(cách giải thích cạnh tranh — rào cản nằm ở đề bài/rubric ngay từ đầu)*:**
  > Khi bắt đầu làm và chuẩn bị nộp bài tập, học viên gặp khó khăn trong việc hiểu chính xác đề yêu cầu những gì để đạt chuẩn vì đề bài và rubric diễn đạt quá trừu tượng, thiếu ví dụ minh họa thế nào là "đạt", dẫn đến phải đoán ý giảng viên hoặc làm lệch hướng ngay từ đầu (tới lúc sắp nộp mới biết thì đã quá muộn để làm lại).

### Điều kiện đứng vững & điều kiện bác bỏ
- **Đứng vững khi:** User kể được lần cụ thể trong 7 ngày qua; sự mơ hồ xuất hiện lúc sắp nộp; có workaround tốn công; có hậu quả thực tế do lệch tiêu chí (không phải thiếu kiến thức); còn thời gian và sẵn sàng sửa trước deadline.
- **Sửa hoặc bác bỏ khi:** Không kể được lần cụ thể; mơ hồ ngay từ lúc đọc đề *(nghiêng về Pain B)*; mất điểm chủ yếu do thiếu kiến thức; luôn nộp sát phút chót không kịp sửa hoặc dù có feedback vẫn nộp luôn; không có workaround/hậu quả đáng kể.

### Solution Parking Lot *(7 hướng, gồm cả Không dùng AI & Có AI)*
1. Đánh giá sơ bộ tự động theo rubric lúc nộp bài *(directive gốc — AI)*.
2. Checklist tự kiểm tra tương tác theo rubric trước khi chốt nộp *(Không AI)*.
3. Thư viện bài mẫu "Đạt" / "Chưa đạt" có chú thích từng tiêu chí *(Không AI)*.
4. Chấm chéo nhanh giữa học viên (Peer Check) theo rubric trước hạn chốt *(Không AI)*.
5. Cho nộp nháp sớm một vòng hoặc viết lại rubric kèm FAQ *(Không AI)*.
6. Trợ lý giải thích đề & kiểm tra nháp từng phần ngay trong lúc làm bài *(AI)*.
7. Báo cáo tổng hợp tiêu chí cả lớp hay trượt để giảng viên sửa đề/dạy lại *(AI / Không AI)*.

---

## 3. Conversation Guide *(Bản nhóm đã dùng để phỏng vấn)*


### Big 3 — Ba điều quan trọng nhất cần học
1. **Thời điểm & nguồn gốc sự không chắc chắn *(tách Pain A vs. B)*:** Sự mơ hồ bắt đầu từ lúc mới đọc đề/rubric hay chỉ đến lúc làm xong sắp nộp?
2. **Workaround & công sức tự kiểm tra trước khi nộp:** Khi không chắc, họ đã thực sự làm những cách nào, tốn bao lâu và vẫn vướng ở đâu?
3. **Hậu quả thực tế & điều kiện thời gian/hành vi lúc chốt bài:** Có hậu quả thật do lệch yêu cầu không, và lúc chuẩn bị bấm nộp còn bao lâu tới deadline / họ có còn sửa được không?

### Tiêu chí tuyển & Recruitment check
- **Tiêu chí tuyển:** Người đã nộp một bài tập hoặc bài lab có tính điểm mà lúc nộp không chắc mình làm đúng/đủ yêu cầu trong vòng **7 ngày** gần đây.
- **Recruitment check:** *"Trong 7 ngày gần đây, bạn có nộp một bài tập hay bài lab nào mà lúc chuẩn bị bấm nộp vẫn còn phân vân, không chắc mình đã làm đúng hết yêu cầu chưa?"*

### Lời mở đầu *(xin phép ghi âm, không lộ solution)*
> *"Cảm ơn bạn đã dành khoảng 10–15 phút trao đổi với mình. Mình đang tìm hiểu cách mọi người thực tế làm và kiểm tra bài tập trước khi nộp hiện nay như thế nào để hiểu rõ trải nghiệm thật của học viên. Buổi này không có câu trả lời đúng hay sai, bạn cứ kể tự nhiên đúng những gì đã xảy ra gần đây nhất nhé. Mình xin phép ghi âm lại để nghe lại ghi chú cho chính xác, bản ghi chỉ dùng cho bài học trong lớp thôi được không?"*

### Story opener
> *"Kể mình nghe về lần gần nhất bạn làm và nộp một bài tập mà bạn không chắc mình làm đúng yêu cầu — từ lúc bạn nhận đề cho tới khi bấm nộp ? "*

### Big 3 Questions
1. *"Trong lần làm bài đó, đúng ở bước nào thì bạn bắt đầu thấy không chắc về yêu cầu — và cụ thể phần nào khiến bạn phân vân nhất?"*
2. *"Khi thấy không chắc như vậy, trước lúc bấm nộp bạn đã thực sự làm những cách nào để kiểm tra lại bài, và việc đó mất của bạn khoảng bao lâu?"*
3. *"Sau khi nộp bài đó thì kết quả hoặc nhận xét bạn nhận về ra sao? Và nhìn lại đúng lúc bạn chuẩn bị bấm nộp, khi ấy còn bao lâu nữa tới deadline?"*

---

## 4. Insight Summary


### Bảng gom insight của nhóm

| Thành viên | Người dùng đã nói hoặc làm gì? *(nguyên văn / fact đã xảy ra)* | Nhóm hiểu điều đó nghĩa là gì? *(suy đoán của nhóm)* | Với giả thuyết của nhóm *(ủng hộ / bác bỏ / chưa rõ)* |
| :--- | :--- | :--- | :--- |
|  |  |  | *(Ủng hộ / Bác bỏ / Chưa rõ)* |
|  |  |  | *(Ủng hộ / Bác bỏ / Chưa rõ)* |
|  |  |  | *(Ủng hộ / Bác bỏ / Chưa rõ)* |


---

## 5. Reflection

### [Họ tên Thành viên 1] — [Mã học viên 1]
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - *(Tự viết)*
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *(Tự viết — trích rõ đoạn/câu hỏi cụ thể từ bản ghi của mình)*
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *(Tự viết)*

### [Họ tên Thành viên 2] — [Mã học viên 2]
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - *(Tự viết)*
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *(Tự viết)*
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *(Tự viết)*

### [Họ tên Thành viên 3] — [Mã học viên 3]
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - *(Tự viết)*
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *(Tự viết)*
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *(Tự viết)*

---

## 6. AI Support Log

| Hạng mục | AI đã giúp gì | Ai sử dụng | Điểm AI còn sai / hời hợt & nhóm đã tự sửa thế nào |
| :--- | :--- | :--- | :--- |
| **Chặng 1 — Đặt giả thuyết** | Gợi ý cách diễn đạt trung tính (gỡ solution khỏi capability/JTBD), tổng hợp 3 bản nháp cá nhân thành bản thống nhất của nhóm và rà soát tiêu chí Checkpoint 1. |  |  |
| **Chặng 2 — Conversation Guide** | Chuyển Evidence Map thành khung Big 3, đề xuất câu hỏi theo *The Mom Test* và rà soát câu hỏi dẫn dắt/lộ solution. |  |  |
| **Chặng 3 — Bóc transcript** | Chuyển file ghi âm phỏng vấn thành bản transcript nháp nguyên văn giữ đúng lời hai bên (không tạo interview data hay suy diễn chi tiết). |  |  |
| **Chặng 4 — Tổng hợp & nộp bài** | Dựng khung cấu trúc repo chuẩn (`TEAM.md`, `README.md`) theo yêu cầu đề bài; nhóm tự tổng hợp bằng chứng thật và từng thành viên tự viết Reflection. |  |  |

---


