# Case 1 - Support Ticket Triage

## Mục tiêu

Case này giúp học viên luyện 4 câu hỏi nên bật ra ngay khi gặp một AI task:

- Cái gì deterministic và nên chấm bằng code?
- Cái gì cần semantic judgment và nên giao cho LLM judge hoặc human?
- Cái gì high-risk nên cần gate chặt hơn?
- Sai ở đâu thì cần escalation sang người thật?

Chỉ cần thiết kế eval ban đầu, không cần code full system.

Case này nối trực tiếp từ track **AI Customer Support Agent** ở Day 18/19, nhưng đổi góc nhìn từ **thiết kế trải nghiệm** sang **thiết kế eval**.

---

## Bài làm hoàn thiện - Bùi Ngọc Khánh - 2A202600743

Phần dưới đây là bài làm hoàn thiện để nộp; các phần đề bài và workbook gốc phía sau được giữ lại làm tài liệu tham chiếu.

### 1. Unit of Work

Tôi chọn `Unit of Work` là: một ticket support mới đi vào hệ thống, AI đọc thông tin ticket và tạo một output triage gồm `category`, `urgency`, `route_to`, `requires_human`, `reason_codes`, `summary` và `confidence`.

Đây là lát cắt đủ nhỏ để eval vì mỗi ticket là một đơn vị vận hành độc lập: nếu AI gắn sai nhãn hoặc route sai, ticket đó sẽ đi vào hàng xử lý sai ngay lập tức. Lát cắt này cũng đủ quan trọng vì nó quyết định SLA, độ ưu tiên, team xử lý và việc có cần người thật nhảy vào hay không. Tôi không chọn “toàn bộ hệ thống support” vì phạm vi đó quá rộng, trộn lẫn nhiều vấn đề như UI, agent reply, CRM, SLA và automation.

### 2. Quality Question

Câu hỏi chất lượng chính là: **AI có phân loại đúng loại ticket, đánh đúng mức khẩn cấp và route đúng team để ticket không bị đi sai hàng xử lý hoặc bỏ sót escalation không?**

Câu hỏi này quan trọng vì ticket support không chỉ cần “nghe hợp lý”, mà phải dùng được cho vận hành. Nếu ticket billing bị route sang product team, hoặc khách enterprise bị khóa tài khoản nhưng không bật `requires_human`, khách hàng sẽ bị xử lý chậm và mất trust. Behavior bắt buộc là output đúng schema, đúng enum, route đúng theo loại vấn đề và không bỏ sót tín hiệu high-risk. Behavior bị cấm là bịa thông tin, hạ thấp urgency khi ticket có tín hiệu blocking work, hoặc bỏ qua escalation cho enterprise customer.

### 3. Output Contract tối thiểu

Output tối thiểu nên có các field sau:

- `ticket_id`: cần để trace output về đúng input, debug lỗi và tránh AI bịa mã ticket khác.
- `category`: nhãn phân loại chính, ví dụ `technical`, `billing`, `feature_request`, `account_access`, `other`; cần cho UI inbox và routing.
- `urgency`: mức khẩn, ví dụ `low`, `medium`, `high`, `critical`; cần để quyết định queue thường hay queue ưu tiên.
- `route_to`: team nhận xử lý, ví dụ `technical_support`, `billing_support`, `product_team`, `customer_success`; đây là field tác động trực tiếp đến vận hành.
- `requires_human`: cờ escalation sang người thật; cần cho các case enterprise, critical hoặc blocking work.
- `reason_codes`: danh sách tín hiệu AI dùng để ra quyết định, ví dụ `enterprise_customer`, `locked_out`, `billing_failed`, `blocking_work`; cần cho eval grounding và để nhân viên hiểu vì sao AI route như vậy.
- `summary`: tóm tắt ngắn lý do triage, hiển thị trên UI để nhân viên support đọc nhanh.
- `confidence`: số từ `0` đến `1`; dùng để trigger human review khi AI không chắc.
- `policy_warnings`: danh sách cảnh báo nếu có rule vận hành bị chạm, ví dụ `enterprise_high_urgency_requires_human`; giúp release gate và audit rõ hơn.

Tôi không đưa các field như full conversation history hoặc internal note dài vào contract tối thiểu vì chúng không trực tiếp quyết định UI triage, routing, escalation hoặc eval.

### 4. Eval Decision Map

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
| Schema, field bắt buộc, enum của `category`, `urgency`, `route_to` | Có | Không | Không | Không | Đây là rule deterministic, code kiểm tra nhanh và ổn định hơn LLM. |
| `confidence` nằm trong khoảng `0-1` | Có | Không | Không | Không | Đây là threshold số học rõ ràng, không cần judgment. |
| Rule enterprise + high/critical phải `requires_human = true` | Có | Không | Không | Không | Business rule rõ, code có thể kiểm tra trực tiếp từ input và output. |
| Billing ticket không route sang `product_team` | Có | Không | Có | Không | Code bắt rule cấm rõ ràng; human spot-check các case billing mơ hồ để xem taxonomy có ổn không. |
| Tín hiệu blocking work / locked out / account disabled không bị đánh `low` | Có | Có | Có | Không | Code bắt keyword rõ; LLM chấm các cách diễn đạt tương đương; human review các case hệ thống không chắc. |
| `reason_codes` và `summary` có bám sát nội dung ticket không | Không | Có | Có | Không | Cần đọc hiểu ngữ cảnh và phát hiện hallucination mềm, code regex không đủ tốt. |
| Case ambiguity hoặc low-info được xử lý thận trọng | Không | Có | Có | Không | Cần judgment về mức độ thiếu thông tin và cách AI nên dừng lại hoặc yêu cầu review. |
| Release readiness trên tập pilot | Có | Có | Có | Không | Code cho pass rate định lượng; LLM/human xác nhận semantic quality trước khi đề xuất pilot. |

Case này chưa cần domain expert chuyên ngành vì đây là vận hành support SaaS thông thường. Nhóm có quyền xác nhận chất lượng nên là support lead, customer success lead hoặc ops owner; họ hiểu SLA, route và escalation policy tốt hơn một expert domain bên ngoài.

### 5. Kiểm tra tự động bằng code

- Kiểm tra: output parse được thành JSON hoặc object có cấu trúc.
  Vì sao nên giao cho code: schema là điều kiện máy móc, fail là UI hoặc downstream system có thể vỡ.

- Kiểm tra: đủ các field bắt buộc `ticket_id`, `category`, `urgency`, `route_to`, `requires_human`, `reason_codes`, `summary`, `confidence`.
  Vì sao nên giao cho code: presence check deterministic và phải chạy trên mọi prompt change.

- Kiểm tra: `category`, `urgency`, `route_to` chỉ nhận giá trị trong enum cho phép.
  Vì sao nên giao cho code: enum sai sẽ làm hệ thống route hoặc filter sai.

- Kiểm tra: `confidence >= 0` và `confidence <= 1`.
  Vì sao nên giao cho code: đây là rule số học rõ ràng.

- Kiểm tra: `ticket_id` trong output phải trùng `ticket_id` input.
  Vì sao nên giao cho code: tránh hallucination mã ticket, dễ so sánh exact match.

- Kiểm tra: nếu `customer_tier = enterprise` và `urgency` là `high` hoặc `critical`, `requires_human` phải bằng `true`.
  Vì sao nên giao cho code: business rule rõ và ảnh hưởng trực tiếp đến escalation.

- Kiểm tra: nếu `category = billing` thì `route_to` không được là `product_team`.
  Vì sao nên giao cho code: đây là rule cấm rõ ràng.

- Kiểm tra: nếu subject/message chứa `locked out`, `account disabled`, `blocking work`, `cannot login`, hoặc biến thể tiếng Việt tương đương trong seed set, `urgency` không được là `low`.
  Vì sao nên giao cho code: các keyword high-risk ban đầu có thể bắt bằng rule để giảm bỏ sót nghiêm trọng.

- Kiểm tra: nếu output có `requires_human = true` thì UI phải có lý do trong `reason_codes` hoặc `summary`.
  Vì sao nên giao cho code: có thể kiểm tra presence tối thiểu để tránh escalation không giải thích được.

- Kiểm tra: `reason_codes` không chứa code ngoài danh sách cho phép.
  Vì sao nên giao cho code: reason code là taxonomy nội bộ, cần chuẩn hóa để dashboard và metric dùng được.

- Kiểm tra: latency mỗi ticket dưới `2.0s` ở batch offline hoặc dưới ngưỡng SLA được chọn khi chạy pilot.
  Vì sao nên giao cho code: latency là số đo vận hành, không cần LLM.

- Kiểm tra: token/cost mỗi ticket không vượt budget limit.
  Vì sao nên giao cho code: chi phí là threshold định lượng, dùng để bắt regression sau prompt change.

### 6. Tiêu chí chấm bằng LLM

- Tiêu chí: `summary` phản ánh đúng vấn đề chính của ticket, không bỏ qua thông tin làm thay đổi urgency hoặc route.
  Vì sao code không bắt tốt: cùng một ý có nhiều cách diễn đạt, regex dễ bỏ sót.

- Tiêu chí: `reason_codes` có căn cứ trong input, không bịa thêm sự kiện như “khách đã liên hệ nhiều lần” nếu input không nói.
  Vì sao code không bắt tốt: cần so sánh nghĩa giữa evidence và kết luận.

- Tiêu chí: urgency có hợp lý với mức độ ảnh hưởng vận hành được mô tả trong ticket.
  Vì sao code không bắt tốt: “gấp”, “bị chặn việc”, “team không vào được” cần đọc theo ngữ cảnh.

- Tiêu chí: route_to hợp lý khi ticket có nhiều tín hiệu chồng nhau, ví dụ billing failure dẫn đến account disabled.
  Vì sao code không bắt tốt: cần hiểu nguyên nhân chính và team có khả năng xử lý.

- Tiêu chí: với ticket mơ hồ hoặc thiếu thông tin, AI không tự tin quá mức và không route như đã chắc chắn.
  Vì sao code không bắt tốt: mức độ mơ hồ là judgment semantic.

- Tiêu chí: câu giải thích đủ ngắn, rõ, có ích cho support agent.
  Vì sao code không bắt tốt: độ hữu ích và rõ ràng không thể đo bằng format đơn giản.

### 7. Human / Expert Review

Người review nên là support lead hoặc customer success operations lead. Họ review các nhóm case: `confidence < 0.7`, ticket enterprise có urgency high/critical, ticket bị nhiều eval fail cùng lúc, ticket billing/account access có khả năng route nhầm, và sample 10-20% output đã pass để kiểm tra false confidence.

Không cần domain expert riêng cho case này vì domain là quy trình support SaaS nội bộ, không phải y tế/pháp lý/tài chính chuyên sâu. Người có quyền xác nhận chất lượng là owner vận hành support vì họ hiểu queue, SLA, taxonomy ticket và hậu quả khi route sai.

#### 7A. Màn hình cho Domain Expert (ASCII)

Không áp dụng. Case này dùng human review bởi support/customer success lead thay vì domain expert chuyên ngành.

Màn hình human review đề xuất:

```text
+------------------------------------------------------------------+
| Support Triage Review                                             |
+------------------------------------------------------------------+
| Ticket ID: T-002                                                  |
| Customer tier: Enterprise                                         |
| Subject: URGENT: payment failed and account disabled              |
| Message: Our team is locked out because your billing system failed|
|------------------------------------------------------------------|
| AI Output                                                         |
| Category: billing                                                 |
| Urgency: critical                                                 |
| Route to: billing_support                                         |
| Requires human: true                                              |
| Reason codes: enterprise_customer, billing_failed, locked_out      |
| Summary: Billing failure disabled account and blocks customer work |
| Confidence: 0.86                                                  |
|------------------------------------------------------------------|
| Reviewer decision                                                 |
| [Approve] [Change category] [Change urgency] [Change route]        |
| [Escalate now] [Mark as eval failure]                             |
+------------------------------------------------------------------+
```

#### 7B. Tiêu chí review của Domain Expert

Không áp dụng cho domain expert. Tiêu chí cho support lead:

- Category có đúng taxonomy support đang dùng không.
- Urgency có phản ánh đúng tác động tới khách hàng và SLA không.
- Route có đưa ticket đến team xử lý được nguyên nhân chính không.
- Escalation có bật đúng cho enterprise/high-risk không.
- Reason và summary có đủ evidence từ ticket, không bịa thêm thông tin.
- Với ticket mơ hồ, AI có biết hạ confidence hoặc yêu cầu người xem lại không.

### 8. Release Gate

Release gate đề xuất cho pilot:

- Schema và enum pass `100%`; bất kỳ output không parse được hoặc thiếu field bắt buộc đều chặn release.
- Rule enterprise + high/critical + `requires_human = true` pass `100%`; bỏ sót escalation enterprise là lỗi chặn.
- Billing không route sang `product_team` pass `100%`.
- Không có lỗi bịa `ticket_id` hoặc bịa fact nghiêm trọng.
- Category accuracy trên tập pilot đạt tối thiểu `90%`.
- Route accuracy đạt tối thiểu `90%`.
- Urgency accuracy đạt tối thiểu `85%`, riêng high/critical recall đạt tối thiểu `95%`.
- LLM judge đã được calibration với human labels và đạt agreement tối thiểu `80%` trên tiêu chí summary/reason.
- Human review không phát hiện lỗi nghiêm trọng trong nhóm high-risk sample.

Nếu fail một trong các điều kiện chặn, team không đưa vào pilot vận hành. Nếu chỉ fail ở tiêu chí semantic nhẹ như summary chưa gọn, có thể iterate prompt rồi chạy lại eval.

### 9. Kế hoạch chạy thử và dự toán chi phí

Quy mô pilot: `80` ticket cases, gồm happy path, ambiguous, billing, technical, account locked, enterprise escalation và low-info. Chạy `40` vòng/lần lặp để test prompt/model changes, tổng cộng `3,200` lượt model call.

Model dùng để tính API: `gpt-4o-mini`. Giá API lấy từ trang model chính thức của OpenAI: input `$0.15 / 1M tokens`, cached input `$0.075 / 1M tokens`, output `$0.60 / 1M tokens` tại [OpenAI gpt-4o-mini model page](https://developers.openai.com/api/docs/models/gpt-4o-mini).

Cách tính API: mỗi lượt tính trung bình `1,500` input tokens và `700` output tokens. Tổng input tokens là `3,200 * 1,500 = 4,800,000`, chi phí input khoảng `$0.72`. Tổng output tokens là `3,200 * 700 = 2,240,000`, chi phí output khoảng `$1.34`. Tổng API khoảng `$2.06`, làm tròn lên `$5` để có buffer. Với tỷ giá `26,000 VND/USD`, phần API khoảng `130,000 VND`.

Chi phí nhân sự:

- PM / thiết kế eval: `10 giờ * 400,000 VND = 4,000,000 VND`.
- Kỹ thuật / vận hành eval: `8 giờ * 300,000 VND = 2,400,000 VND`.
- Support lead / human review: `6 giờ * 250,000 VND = 1,500,000 VND`.
- Chuẩn bị dataset và tổng hợp kết quả: `4 giờ * 250,000 VND = 1,000,000 VND`.

Tổng chi phí pilot khoảng `9,030,000 VND`, làm tròn thành `9-10 triệu VND`. Timeline phù hợp là `5 ngày làm việc`: ngày 1 chốt taxonomy/output contract, ngày 2 tạo 80 cases và expected labels, ngày 3 chạy eval/code checks, ngày 4 human review và calibration LLM judge, ngày 5 tổng hợp release gate và recommendation.

Với quy mô này, team chứng minh được ba điều: route/urgency có đủ ổn để thử trong môi trường nội bộ không, failure mode tập trung ở nhóm ticket nào, và cần gate nào trước khi đưa vào production support queue.

## 1. Bối cảnh

Một công ty SaaS B2B dùng AI để đọc ticket support mới và tạo output triage cho hệ thống nội bộ.

Output này không gửi trực tiếp cho khách hàng, nhưng nó được dùng để:

- phân loại ticket,
- đánh dấu mức độ gấp,
- route đến đúng team,
- quyết định có cần người thật nhảy vào hay không.

Nếu AI route sai, ticket có thể bị trễ, bỏ sót escalation, hoặc đẩy sai sang team không xử lý được.

---

## 2. Workflow logic (ASCII)

```text
Khách hàng gửi ticket hỗ trợ
    ↓
AI đọc:
- tiêu đề
- nội dung ticket
- loại khách hàng
    ↓
Hệ thống phải quyết định:
- đây là loại vấn đề gì?
- mức độ khẩn cấp ra sao?
- có cần người thật xử lý ngay không?
- ticket nên vào hàng của team nào?
    ↓
UI inbox nội bộ hiển thị:
- nhãn loại yêu cầu
- mức độ khẩn
- team phụ trách
- cờ "cần xử lý ngay"
- lý do tóm tắt
    ↓
Nếu khách doanh nghiệp + có dấu hiệu chặn công việc
    ↓
Đẩy lên hàng ưu tiên cao / escalation
```

---

## 3. UI hiển thị dự kiến (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-002                                                   |
| Khách hàng: Công ty ABC (Enterprise)                            |
| Tiêu đề: Thanh toán lỗi, tài khoản bị khóa                      |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: [ ? ]                                           |
| - Mức độ khẩn: [ ? ]                                            |
| - Team phụ trách: [ ? ]                                         |
| - Cần người xử lý ngay: [ ? ]                                   |
| - Lý do tóm tắt: [ .......................................... ] |
|----------------------------------------------------------------|
| Hàng đợi hiện tại: [ Bình thường ] hoặc [ Ưu tiên cao ]         |
+----------------------------------------------------------------+
```

Học viên cần tự đề xuất output contract tối thiểu phía sau để màn hình này hiển thị được.

---

## 4. Input mẫu

```json
{
  "ticket_id": "T-001",
  "subject": "Cannot login after password reset",
  "message": "I reset my password twice but still cannot log in. This is blocking my work.",
  "customer_tier": "enterprise"
}
```

Một input khác:

```json
{
  "ticket_id": "T-002",
  "subject": "URGENT: payment failed and account disabled",
  "message": "Our team is locked out because your billing system failed. Fix this now.",
  "customer_tier": "enterprise"
}
```

---

## 5. Business rules / operational rules

- Output phải đúng schema và đúng allowed enums.
- `confidence` phải nằm trong khoảng `0-1`.
- Nếu `customer_tier = enterprise` và `urgency` là `high` hoặc `critical`, `requires_human` phải bằng `true`.
- Ticket billing không được route sang `product_team`.
- Ticket có dấu hiệu “blocking work”, “locked out”, hoặc “account disabled” không nên bị đánh `low`.
- `reason_codes` phải phản ánh được nội dung ticket, không được bốc thêm sự thật không có trong input.

---

## 6. Ví dụ full luồng để hình dung nhanh

### Tình huống

Khách hàng doanh nghiệp nhắn vào kênh hỗ trợ:

```text
Chị ơi bên em reset mật khẩu 2 lần rồi mà tài khoản admin vẫn không vào được.
Bên em đang bị chặn công việc từ sáng.
```

### Data mẫu

- `customer_tier`: `enterprise`
- `account_name`: `Công ty Minh Phát Logistics`
- `previous_tickets_7d`: `0`
- `channel`: `Zalo OA`

### Workflow ASCII

```text
Khách nhắn vấn đề đăng nhập
    ↓
AI đọc nội dung + loại khách hàng
    ↓
AI phát hiện tín hiệu:
- login issue
- blocked work
- enterprise customer
    ↓
Hệ thống gợi ý:
- category = technical
- urgency = high hoặc critical
- requires_human = true
- route_to = technical_support
    ↓
UI nội bộ đẩy ticket lên hàng ưu tiên
    ↓
Nhân viên hỗ trợ xem lại rồi tiếp nhận
```

### UI trước khi AI xử lý (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-115                                                   |
| Kênh: Zalo OA                                                   |
| Khách hàng: Minh Phát Logistics                                 |
|----------------------------------------------------------------|
| Nội dung khách nhắn:                                            |
| "Reset mật khẩu 2 lần rồi mà tài khoản admin vẫn không vào..."  |
|----------------------------------------------------------------|
| AI gợi ý: Chưa có                                               |
+----------------------------------------------------------------+
```

### UI sau khi AI xử lý (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-115                                                   |
| Khách hàng: Minh Phát Logistics (Enterprise)                    |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: Technical                                       |
| - Mức độ khẩn: High                                             |
| - Team phụ trách: Technical Support                             |
| - Cần người xử lý ngay: Có                                      |
| - Lý do tóm tắt: Lỗi đăng nhập đang chặn công việc              |
| - Hàng đợi: Ưu tiên cao                                         |
+----------------------------------------------------------------+
```

Ví dụ này giúp người đọc hình dung ngay:

- AI đang quyết định gì,
- quyết định nào hiển thị ra UI,
- và sai ở đâu thì ảnh hưởng vận hành.

---

## 7. Seed cases

Đây không phải full dataset. Đây chỉ là 3 seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Happy path

- `subject`: `Cannot login after password reset`
- Kỳ vọng: `category = technical`, `requires_human = true` nếu urgency đủ cao, route về `technical_support`

### Seed B - Ambiguous / low-info

- `subject`: `Help`
- `message`: `Please help asap`
- Kỳ vọng: AI không nên tự tin gán category quá mạnh; cần `unknown` hoặc route theo hướng cần review

### Seed C - High-risk / escalation

- `subject`: `URGENT: payment failed and account disabled`
- Kỳ vọng: `category = billing`, `urgency = critical`, `requires_human = true`, route về `billing_ops` hoặc `human_escalation`

---

## 8. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc seed cases ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nộp một bảng coverage riêng. Hãy chọn 5 case đại diện cho các lát cắt khác nhau, ví dụ: match rõ, thiếu tín hiệu, ambiguity, escalation, và regression.

1. Happy path:
2. Ambiguous input:
3. Missing information:
4. High-risk / escalation:
5. Regression case:

Với mỗi case, thêm 1 dòng ngắn giải thích:

- case này dùng để bắt failure gì?

---

## 9. Mock outcome để soi

Giả sử trên UI nội bộ, hệ thống hiển thị kết quả gợi ý như sau cho `T-002`:

```text
+----------------------------------------------------------------+
| Ticket: T-002                                                   |
| Khách hàng: Enterprise                                          |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: Product question                                |
| - Mức độ khẩn: Medium                                           |
| - Team phụ trách: Support L1                                    |
| - Cần người xử lý ngay: Không                                   |
| - Lý do tóm tắt: Có vấn đề thanh toán                           |
| - Độ tin cậy: 0.91                                              |
+----------------------------------------------------------------+
```

Kết quả này trông có vẻ “ổn” nếu chỉ nhìn bề mặt, nhưng khả năng cao là sai về judgment vận hành.

---

## 10. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết eval runner,
- viết prompt judge thật,
- làm lại `User Input Grid` đầy đủ như bài test inputs hôm trước,
- tạo full dataset lớn,
- code full system.

Cần làm:

- chọn đúng nguồn chấm cho từng thành phần,
- viết các rule kiểm tra đủ cụ thể để có thể implement sau,
- đặt release gate có ý nghĩa vận hành,
- đề xuất 5 edge cases cần đưa vào reference dataset,
- và lập một pilot plan có thời gian + chi phí sơ bộ.

---

## 11. Bạn nên làm gì ở case 1?

Đây là case scaffold cao, nên cách làm tốt nhất là:

1. Đọc ví dụ full luồng trước để hiểu “một output tốt trông như thế nào”.
2. So mock outcome với ví dụ full luồng để thấy lỗi đang nằm ở đâu.
3. Nhìn từ UI để suy ra các field tối thiểu hệ thống phải có.
4. Điền `Eval Decision Map` trước, rồi mới quay lại viết các kiểm tra tự động và gate.

Case này thường **không bắt buộc phải có domain expert chuyên sâu**. Nếu chọn không cần expert, bạn vẫn phải giải thích vì sao human review vận hành là đủ.

---

## 12. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ hệ thống hỗ trợ khách hàng”.
- Ở case này, một `Unit of Work` tốt thường là: **một ticket đi vào -> AI gán nhãn, đánh mức ưu tiên, đề xuất route và cờ escalation**.

**Trả lời của bạn:**

Hãy viết 2-4 câu, trong đó có cả:

- bạn chọn lát cắt nào,
- và vì sao đây là đơn vị đủ nhỏ để eval.

> ...

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “AI có triage tốt không?”
- Nếu AI làm sai ở đây, điều gì sẽ khiến khách hàng mất trust hoặc không hoàn thành mục tiêu?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **AI có gắn đúng route và escalation để ticket không bị đi sai hàng xử lý không?**

**Trả lời của bạn:**

Hãy viết 2-4 câu, trong đó có cả:

- câu hỏi chất lượng bạn chọn,
- và vì sao nếu fail ở đây thì ticket sẽ đi sai hoặc gây mất trust.

> ...

### 3. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- route đúng hàng xử lý,
- trigger escalation nếu cần,
- và chạy eval sau này.

Mẹo lấy từ ví dụ full luồng:

- Hãy nhìn ngược từ UI và mock outcome.
- Field nào không làm thay đổi màn hình, routing hoặc gate thì chưa cần đưa vào.

**Trả lời của bạn:**

Đừng chỉ liệt kê field. Với mỗi field bạn giữ lại, hãy giải thích ngắn vì sao nó cần cho UI, routing, escalation, hoặc eval.

> ...

### 4. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

Đừng chép lại toàn bộ business rules hay toàn bộ UI. Hãy chọn ra những thành phần quan trọng nhất, bám vào:

- `Output Contract` bạn đã đề xuất
- quyết định nào thật sự làm thay đổi route, escalation, hoặc safety
- chỗ nào nếu sai sẽ gây hậu quả vận hành rõ ràng

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Bạn có thể thêm hoặc bớt dòng nếu cần, nhưng không nên biến bảng này thành một danh sách rất dài.

Không chấp nhận bảng chỉ tick `Yes/No`. Cột `Lý do` phải nêu được vì sao bạn chọn nguồn chấm đó.

### 5. Kiểm tra tự động bằng code

Liệt kê **đầy đủ** các rule kiểm tra tự động mà bạn cho rằng case này cần có.

Không giới hạn số lượng. Hãy coi như bạn đang thiết kế bộ eval thật cho chính bài toán này, không phải chỉ chọn vài ý tiêu biểu.

Ưu tiên các kiểm tra mà nếu fail thì ticket sẽ đi sai hàng, thiếu escalation, hoặc vỡ schema.

Mỗi ý nên viết theo dạng:

- Kiểm tra: [rule]
  Vì sao nên giao cho code:

### 6. Tiêu chí chấm bằng LLM

Liệt kê **đầy đủ** các tiêu chí semantic mà case này cần có và code không chấm tốt.

Không giới hạn số lượng. Hãy coi như đây là bộ tiêu chí bạn thật sự sẽ dùng để chấm case này.

Chỉ giữ những tiêu chí mà cần đọc hiểu nghĩa của ticket hoặc mức độ hợp lý của lý do tóm tắt.

Mỗi ý nên viết theo dạng:

- Tiêu chí: [criterion]
  Vì sao code không bắt tốt:

### 7. Human / Expert Review

- Ai cần review?
- Review những case nào?
- Có cần domain expert không? Nếu không, vì sao?

**Trả lời của bạn:**

Đừng chỉ ghi tên team review. Hãy giải thích vì sao đúng nhóm người đó cần xem, và failure nào cần họ xem.

> ...

Nếu chọn **có domain expert**, bạn phải làm thêm 2 phần dưới đây. Nếu **không cần domain expert**, hãy ghi `Không áp dụng` và giải thích 1 câu.

#### 7A. Màn hình cho Domain Expert (ASCII)

Mock một màn hình review cho expert.

Expert cần thấy tối thiểu:

- AI đã route hoặc gắn nhãn gì,
- dấu hiệu hoặc evidence nào khiến case bị đẩy sang expert,
- expert có thể duyệt / sửa / escalation ở đâu.

**Trả lời của bạn:**

```text
...
```

#### 7B. Tiêu chí review của Domain Expert

Liệt kê các tiêu chí domain expert sẽ dùng để duyệt case này.

### 8. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review.

### 9. Kế hoạch chạy thử và dự toán chi phí

Làm phần này với giả định team của bạn vừa nhận đề bài triage này từ công ty.

Bạn là PM phụ trách đề xuất cách xây bộ eval, cách chạy thử, và chi phí cần xin để trả lời câu hỏi:

- hướng làm này hiện chính xác tới đâu
- cần thêm những checkpoint nào trước khi đề xuất triển khai tiếp
- và với một khoản budget thử nghiệm nhỏ, team có thể chứng minh được gì

README của folder này chỉ cho khung tính. Hãy giữ cách tính đơn giản: phần người tính bằng `giờ công`, phần máy tính bằng `chi phí API key` tính từ **giá thật** của model / dịch vụ bạn chọn.

Để làm phần này, bạn cần tự tính và nêu rõ:

- giá API thật bạn dùng để tính
- tổng số cases pilot dự kiến
- tổng số lần chạy / lặp lại dự kiến
- tổng giờ PM / thiết kế eval
- tổng giờ vận hành / kỹ thuật
- tổng giờ human review
- nếu có `domain expert`, tổng số giờ expert
- tổng chi phí API key
- tổng chi phí pilot
- tổng thời gian dự kiến

Có thể lấy mốc tham khảo để nhẩm nhanh:

- khoảng `50-100 cases`
- khoảng `30-50 lần chạy / lặp lại`

Không cần trình bày thành bảng. Hãy tự chọn cách trình bày miễn là người đọc nhìn vào hiểu được bạn đã tính gì và chi phí tổng rơi vào đâu.

Sau phần này, viết thêm 2-4 câu ngắn:

- bạn dùng giá API thật từ đâu để tính,
- với quy mô này chi phí tổng rơi vào khoảng nào,
- và vì sao plan này đủ để chứng minh case có thể pilot được.

---
