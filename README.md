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

### Big 3 Questions *(Phân công mỗi thành viên phụ trách 1 câu)*
1. **Nguyễn Hà Anh (`2A202603605`):** *"Trong lần làm bài đó, đúng ở bước nào thì bạn bắt đầu thấy không chắc về yêu cầu — và cụ thể phần nào khiến bạn phân vân nhất?"*
2. **Lê Xuân Hạ (`2A202603571`):** *"Khi thấy không chắc như vậy, trước lúc bấm nộp bạn đã thực sự làm những cách nào để kiểm tra lại bài, và việc đó mất của bạn khoảng bao lâu?"*
3. **Phan Văn Cường (`2A202603669`):** *"Sau khi nộp bài đó thì kết quả hoặc nhận xét bạn nhận về ra sao? Và nhìn lại đúng lúc bạn chuẩn bị bấm nộp, khi ấy còn bao lâu nữa tới deadline?"*

---

## 4. Insight Summary


### Bảng gom insight của nhóm

| Thành viên | Người dùng đã nói hoặc làm gì? *(nguyên văn / fact đã xảy ra)* | Nhóm hiểu điều đó nghĩa là gì? *(suy đoán của nhóm)* | Với giả thuyết của nhóm *(ủng hộ / bác bỏ / chưa rõ)* |
| :--- | :--- | :--- | :--- |
| **Nguyễn Hà Anh** (`2A202603605`)<br>*Phụ trách Câu 1 · Phỏng vấn `2A202603927`* | • *"Mình bắt đầu thấy không chắc đúng ở các bước đóng gói bài để nộp, cụ thể là lúc mình quay lại đối chiếu bài của mình vừa làm với phần yêu cầu đầu ra của đề."*<br>• *"Có hai điều khiến mình phân vân: thứ nhất đó chính là định dạng nộp bài — ... không rõ yêu cầu nên tách thành nhiều file riêng hay gộp vào README, và đặt tên file nhánh như vậy đã đúng hay chưa. Thứ hai đó chính là độ sâu của nội dung — ... đề yêu cầu giải thích nhưng không có ví dụ mẫu hay tiêu chí chấm cụ thể, cho nên là mình không biết viết như thế nào cho đủ ý và mình có lo đó sẽ bị đánh giá là sơ sài."* | Thời điểm phân vân rơi vào lúc đóng gói/đối chiếu trước khi nộp *(gần bối cảnh Pain A)*, nhưng nguyên nhân gốc người dùng nêu lại là **thiếu ví dụ mẫu, thiếu tiêu chí chấm cụ thể và chưa rõ quy cách nộp file** *(nghiêng mạnh về giả thuyết cạnh tranh Pain B — chất lượng đề/rubric đầu vào)*. | **Chưa rõ** *(ủng hộ bối cảnh sắp nộp của Pain A, nhưng nguyên nhân lại ủng hộ giả thuyết cạnh tranh Pain B)* |
| **Lê Xuân Hạ** (`2A202603571`)<br>*Phụ trách Câu 2 · Phỏng vấn `2A202603378`* | • Trước khi nộp bài lab (cách 1 ngày), user làm lần lượt 3 việc: đọc lại đề tự đối chiếu (~5 phút) → tìm kiếm & lướt tin nhắn trên Discord lớp (~10 phút) → hỏi bạn trong nhóm, so cấu trúc bài lab trước và chỉnh sửa (~10 phút).<br>• *"Sau đó mình vẫn chưa yên tâm hẳn nên mình nhắn hỏi một bạn trong nhóm, so lại với cấu trúc bài lab trước để xem mọi người đang làm theo hướng nào."*<br>• *"Tổng cộng riêng khâu kiểm tra và chỉnh sửa trước khi nộp thì mình mất khoảng 25 phút."* | Nỗi phân vân trước khi nộp đủ đáng kể để tạo ra một **workaround leo thang nhiều bước (~25 phút)** và thực sự có hành vi chỉnh sửa bài trước khi nộp. Đáng chú ý, điểm tham chiếu cuối cùng để yên tâm không phải rubric, TA hay AI mà là **hướng làm của bạn bè và bài lab cũ** (cho thấy đề chưa đủ rõ để tự kiểm chứng). | **Ủng hộ một phần Pain A** *(workaround >15 phút, có sửa bài)* **nhưng chưa tách khỏi Pain B** *(phải dò hướng làm của người khác vì đọc kỹ đề vẫn chưa yên tâm)* |
| **Phan Văn Cường** (`2A202603669`)<br>*Phụ trách Câu 3 · Phỏng vấn `2A202603415`* | • *"Lúc mình bấm nộp xong là khoảng tầm 11 rưỡi, tức là chỉ còn tầm khoảng 30 phút nữa là tới deadline. Thật ra lúc đó là vẫn chưa hoàn thành 100% đâu, chỉ là sát giờ nên phải nộp chốt thôi."*<br>• *"Còn lúc mà mình nộp xong ấy, thì bài lại không có feedback. Thế là mình lại phải rất là thấp thỏm khi mà nghĩ là làm xong rồi mà bấm nộp rồi, không biết mình có làm lệch đề hay là sót một tiêu chí nhỏ nào không."* | Cảm giác bất an (*"thấp thỏm"*) do không có phản hồi xem bài có lệch đề hay sót tiêu chí nhỏ nào không là có thật. Tuy nhiên, việc bấm nộp khi **chưa hoàn thành 100%** và chỉ còn ~30 phút tới deadline cảnh báo rủi ro gãy chuỗi hành vi: nếu phản hồi chỉ đến đúng lúc bấm nộp, người học có thể không đủ thời gian để sửa và nộp lại. | **Chưa rõ / Cảnh báo rủi ro với Pain A** *(ủng hộ nỗi lo thiếu phản hồi, nhưng làm yếu điều kiện "còn thời gian để sửa và nộp lại")* |

### Insight Summary của nhóm

1. **Insight 1 — Phân vân xuất hiện lúc đóng gói nộp bài, nhưng nguyên nhân bám chặt vào độ rõ của đề/rubric và bài mẫu:** Người học bị kẹt ở khâu đối chiếu bài làm với yêu cầu đầu ra (định dạng nộp file và độ sâu nội dung) vì thiếu tiêu chí chấm cụ thể và ví dụ mẫu, dẫn đến phải dò theo hướng làm của người khác thay vì tự tin đối chiếu với đề.
   - *Bằng chứng nguyên văn:* *"Đề yêu cầu giải thích nhưng không có ví dụ mẫu hay tiêu chí chấm cụ thể, cho nên là mình không biết viết như thế nào cho đủ ý và mình có lo đó sẽ bị đánh giá là sơ sài."* (`2A202603927`) · *"Sau đó mình vẫn chưa yên tâm hẳn nên mình nhắn hỏi một bạn trong nhóm, so lại với cấu trúc bài lab trước để xem mọi người đang làm theo hướng nào."* (`2A202603378`).
2. **Insight 2 — Workaround tự kiểm tra trước khi nộp tốn công sức rõ rệt và dựa vào bạn bè/Discord thay vì hỏi TA hay dùng AI:** Trước khi chốt nộp, người học chủ động dành nhiều bước đối chiếu thủ công và chỉnh sửa thêm khoảng 25 phút, nhưng không nhắc tới việc hỏi TA hay dán bài vào ChatGPT.
   - *Bằng chứng nguyên văn:* *"Tổng cộng riêng khâu kiểm tra và chỉnh sửa trước khi nộp thì mình mất khoảng 25 phút."* (`2A202603378`).
3. **Insight 3 — Thiếu phản hồi sau khi nộp gây tâm lý "thấp thỏm", nhưng nộp sát giờ khi chưa xong 100% là rủi ro lớn cho hành vi "sửa và nộp lại":** Nhu cầu biết bài có lệch đề/sót tiêu chí hay không là có thật, song nếu người học chỉ bấm nộp khi gần hết giờ và bài chưa hoàn thiện, phản hồi ở đúng thời điểm bấm nộp có thể đã quá muộn để họ sửa.
   - *Bằng chứng nguyên văn:* *"Lúc mình bấm nộp xong là khoảng tầm 11 rưỡi, tức là chỉ còn tầm khoảng 30 phút nữa là tới deadline. Thật ra lúc đó là vẫn chưa hoàn thành 100% đâu, chỉ là sát giờ nên phải nộp chốt thôi."* · *"Còn lúc mà mình nộp xong ấy, thì bài lại không có feedback. Thế là mình lại phải rất là thấp thỏm..."* (`2A202603415`).

- **Đối chiếu giả thuyết của nhóm:** **Chưa đủ bằng chứng** — **Lý do:** Dữ liệu từ 3 cuộc phỏng vấn cho thấy tín hiệu đan xen giữa **Pain A** *(phân vân lúc đóng gói nộp bài, workaround ~25 phút, tâm lý thấp thỏm khi không có feedback)* và **Pain B** *(thiếu tiêu chí chấm cụ thể, thiếu ví dụ mẫu, phải dò hướng làm của bạn)*, đồng thời làm lộ rủi ro nộp sát deadline khi chưa xong 100%; bên cạnh đó, do nhóm phân công mỗi thành viên khai thác 1 câu trong Big 3 trên 1 người tham gia riêng nên hiện mới ghi nhận tín hiệu rời ở từng mắt xích, chưa kiểm chứng trọn vẹn cả chuỗi *thời điểm phân vân → workaround → hậu quả điểm số thật* trên cùng một người dùng.
- **Ẩn số còn lại *(cần hỏi thêm ở fieldwork và thử nghiệm ở ngày 18–19)*:**
  - **Hậu quả thực tế sau khi chấm:** Chưa có bằng chứng về việc người học thực sự bị trừ điểm hoặc bị TA nhận xét lệch tiêu chí *(mới ghi nhận nỗi lo "sợ sơ sài" và "thấp thỏm")*.
  - **Tách dứt điểm Pain A vs. Pain B:** Nếu đề bài đã có rubric rõ ràng + ví dụ mẫu đạt/chưa đạt ngay từ đầu *(giải pháp không AI)*, nhu cầu rà soát lại lúc bấm nộp còn lớn không?
  - **Hành vi sửa bài khi sát hạn:** Khi chỉ còn ≤30 phút trước deadline, người học có thực sự chịu đọc phản hồi và sửa rồi nộp lại hay vẫn bấm giữ bản cũ cho kịp giờ?
  - **Hành vi dùng AI/TA hiện tại:** Vì sao ở vòng phỏng vấn này chưa ai nhắc đến việc nhờ ChatGPT hay hỏi TA trước khi nộp?

---

## 5. Reflection


### Nguyễn Hà Anh — `2A202603605`
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - Thái đúng là chỉ bắt đầu phân vân ở bước đóng gói bài để nộp *(gần Pain A)*, nhưng nguyên nhân lại nằm ở quy cách nộp file/`README` chưa rõ và thiếu ví dụ mẫu/tiêu chí chấm *(nghiêng mạnh về Pain B)*; ngoài ra đây mới là *"buổi lab đầu tiên"* nên chưa chắc pain lặp lại như nhau ở các buổi sau.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - Đoạn hỏi *"đúng ở bước nào thì bạn bắt đầu thấy không chắc..."* giúp bạn kể rõ bối cảnh buổi lab đầu tiên và 2 điểm phân vân cụ thể. Tuy nhiên mình gộp Story opener với Câu 1, thiếu Recruitment check trong bản ghi, nói nhầm *"phân vân"* thành *"phân tâm"*, và dừng ngay bằng `"Ok…"` nên bỏ lỡ hoàn toàn nhánh follow-up về cách xử lý sau nỗi lo *"bị đánh giá là sơ sài"*.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - **Hỏi ai:** Học viên từ buổi lab thứ 2–3 trở đi *(đã quen quy cách nộp)* và đã có điểm/nhận xét từ TA. **Hỏi gì:** Tách riêng Recruitment check → Story opener, rồi hỏi nối tiếp cách họ tự xử lý khi phân vân và bài đó có bị trừ điểm đúng chỗ từng lo hay không.

### Lê Xuân Hạ — `2A202603571`
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - Trường thực sự mất ~25 phút qua 3 bước kiểm tra (đọc lại đề → tìm trên Discord → hỏi bạn, so bài lab cũ) và có sửa bài trước khi nộp *(ủng hộ một phần Pain A)*. Điều bất ngờ là bạn không hề dùng ChatGPT hay hỏi TA mà dựa vào *"mọi người đang làm theo hướng nào"*, cho thấy đọc kỹ đề vẫn chưa đủ yên tâm *(chưa tách khỏi Pain B)*.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - Câu Recruitment check và câu hỏi về các việc làm trước khi nộp giúp bạn neo vào bài lab cách 1 ngày và kể rõ 3 bước kèm thời lượng. Tuy nhiên mình gộp Story opener với Câu 2 *(và hỏi gộp "cách nào" với "bao lâu")* khiến bạn bỏ qua mạch từ lúc nhận đề, các mốc 5–10–10 phút mới là ước lượng, và mình kết thúc ngay sau 1 lượt nên bỏ lỡ phần đề gây vướng, chỗ đã sửa và lý do không hỏi TA/AI.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - **Hỏi ai:** Mở rộng sang học viên tự làm độc lập *(không có nhóm hỏi ngay)* hoặc có từng dùng AI/nhắn TA, và hỏi trọn cả 3 chặng trên cùng một người. **Hỏi gì:** Tách riêng Story opener, rồi đào sâu cụ thể gạch đầu dòng nào gây phân vân, đã sửa phần nào sau khi hỏi bạn và kết quả chấm ra sao.

### Phan Văn Cường — `2A202603669`
1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - Nỗi lo *"rất là thấp thỏm"* vì nộp xong không có feedback là có thật, nhưng Dương bấm nộp lúc `11:30` *(còn ~30 phút)* khi bài *"vẫn chưa hoàn thành 100%"* vì sát giờ — làm lộ rõ rủi ro gãy chuỗi hành vi của Pain A: nếu phản hồi chỉ đến đúng lúc bấm nộp thì người học có thể không kịp sửa và nộp lại.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - Câu hỏi mở về kết quả sau khi nộp giúp bạn nêu rõ bối cảnh nộp sát deadline, trạng thái bài chưa xong và tâm lý thấp thỏm. Tuy nhiên mình bỏ qua cả Recruitment check lẫn Story opener, lại đọc lặp vế hỏi deadline dù bạn vừa trả lời ngay trước đó *(khiến bạn thốt lên "Ơ chết rồi…" rồi dừng bản ghi)*, đồng thời bỏ lỡ việc hỏi kết quả TA chấm thật sau đó và lý do bài chưa xong 100%.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - **Hỏi ai:** Học viên đã nhận lại điểm/nhận xét của TA *(gồm cả nhóm nộp sát giờ ≤30 phút và nhóm nộp sớm hơn)* để đối chiếu hành vi sửa bài. **Hỏi gì:** Đi đúng trình tự Recruitment check → Story opener, nghe kỹ câu trả lời trước khi hỏi tiếp, và đào sâu kết quả chấm thực tế của TA cũng như khả năng kịp sửa nếu được góp ý sát hạn.

---

## 6. AI Support Log

| Hạng mục | AI đã giúp gì | Ai sử dụng | Điểm AI còn sai / hời hợt & nhóm đã tự sửa thế nào |
| :--- | :--- | :--- | :--- |
| **Chặng 1 — Đặt giả thuyết** | Gợi ý cách diễn đạt trung tính (gỡ solution khỏi capability/JTBD), tổng hợp 3 bản nháp cá nhân thành bản thống nhất của nhóm và rà soát tiêu chí Checkpoint 1. | Nguyễn Hà Anh (`2A202603605`), Lê Xuân Hạ (`2A202603571`), Phan Văn Cường (`2A202603669`) | Một số ví dụ bối cảnh và giả định ban đầu AI viết còn chung chung; nhóm đã tự đối chiếu từ 3 bản nháp riêng, loại bỏ cụm từ hơi sát solution trong câu JTBD của bản nháp 3 và bổ sung thêm nhánh rủi ro điểm AI lệch TA, outcome giả và nhánh dự phòng TA.  |
| **Chặng 2 — Conversation Guide** | Chuyển Evidence Map thành khung Big 3, đề xuất câu hỏi theo *The Mom Test* và rà soát câu hỏi dẫn dắt/lộ solution. | Nguyễn Hà Anh (`2A202603605`), Lê Xuân Hạ (`2A202603571`), Phan Văn Cường (`2A202603669`) | Một số câu hỏi ban đầu hơi dài và gộp 2 ý trong cùng 1 câu (ví dụ Câu 2 gộp "cách nào" và "bao lâu", Câu 3 gộp "kết quả" và "còn bao lâu tới deadline"); khi thực hành nhóm tự rút gọn lời thoại cho tự nhiên hơn *(và ghi nhận hạn chế hỏi gộp này để tự sửa cho vòng sau)*. |
| **Chặng 3 — Bóc transcript & cấu trúc notes** | Bóc transcript nguyên văn từ file ghi âm và sắp xếp facts có sẵn trong transcript vào khung bảng Interview Record (không tạo dữ liệu giả, không bịa quote, không suy diễn chi tiết ngoài bản ghi). | Nguyễn Hà Anh (`2A202603605`), Lê Xuân Hạ (`2A202603571`), Phan Văn Cường (`2A202603669`) | AI chỉ bóc được đúng những gì xuất hiện trong bản ghi và đôi chỗ cần kiểm tra lại cách ngắt câu/từ nói ngập ngừng; các thành viên tự nghe lại bản ghi để đối chiếu nguyên văn, điền mã người tham gia và tự phân biệt phần diễn giải "tín hiệu so với giả thuyết" với facts. |
| **Chặng 4 — Tổng hợp & nộp bài** | Dựng khung repo chuẩn (`TEAM.md`, `README.md`), hỗ trợ tổng hợp bảng Insight Summary từ 3 bản notes & transcript thật của nhóm và kiểm tra theo 4 Gate đánh giá. | Nguyễn Hà Anh (`2A202603605`) | Nhóm tự đối chiếu lại toàn bộ exact quote trong bảng Insight với transcript gốc, tự kiểm tra nhận định "Chưa đủ bằng chứng" và từng thành viên tự nghe lại bản ghi để viết phần Reflection ở Mục 5. |

---



