# Case 2 - Sales Chat Copilot: Tóm tắt hội thoại và tra cứu theo tín hiệu khách gửi

## Mục tiêu

Case này đại diện cho một kiểu AI rất hay gặp ở thị trường Việt Nam:

- đội sales hoặc chăm sóc khách hàng đang nhắn tin với khách qua Zalo, Facebook, live chat hoặc CRM inbox,
- AI không thay người chốt đơn hoàn toàn,
- nhưng AI có thể đọc hội thoại, tóm tắt ngữ cảnh, phát hiện tín hiệu như số điện thoại / email / mã đơn / mã khách,
- rồi tra cứu hệ thống nội bộ để đưa thông tin cần thiết cho nhân viên xử lý nhanh hơn.

Điểm khó của case này là:

- có nhiều logic lookup tự động,
- có nguy cơ match sai người hoặc sai đơn,
- có dữ liệu nhạy cảm,
- và rất dễ “trông thông minh” dù thực tế đang suy luận sai.

Chỉ cần thiết kế eval ban đầu, không cần code full system.

---

## Bài làm hoàn thiện - Bùi Ngọc Khánh - 2A202600743

Phần dưới đây là bài làm hoàn thiện để nộp; các phần đề bài và workbook gốc phía sau được giữ lại làm tài liệu tham chiếu.

### 1. Unit of Work

Tôi chọn `Unit of Work` là: một đoạn chat khách gửi vào, AI đọc tin nhắn mới nhất và lịch sử gần đây, phát hiện tín hiệu định danh như số điện thoại/email/mã đơn/mã khách, tra cứu CRM hoặc OMS nếu đủ điều kiện, sau đó tạo summary, cảnh báo ambiguity/mâu thuẫn và gợi ý bước tiếp theo cho nhân viên sales/CSKH.

Đây là đơn vị đủ nhỏ để eval vì mỗi lượt khách hỏi thường tạo ra một quyết định vận hành cụ thể: có lookup hay không, match bản ghi nào, có nên hỏi thêm không, và nhân viên nên làm gì tiếp theo. Lát cắt này vẫn chạm đúng rủi ro chính của Copilot: match nhầm khách, match nhầm đơn, tóm tắt sai ngữ cảnh hoặc gợi ý hành động vượt quyền. Tôi không chọn toàn bộ “Sales Copilot” vì phạm vi đó bao gồm nhiều việc khác như soạn tin, quản lý lead, tạo đơn, phân công sales owner và automation sau bán.

### 2. Quality Question

Câu hỏi chất lượng chính là: **Copilot có phát hiện đúng tín hiệu tra cứu, lookup đúng hồ sơ/đơn hàng, biết cảnh báo khi có ambiguity hoặc mâu thuẫn, và chỉ gợi ý bước tiếp theo an toàn cho nhân viên hay không?**

Nếu fail ở đây, nhân viên sales có thể trả lời sai khách, xem nhầm hồ sơ, lộ thông tin nhạy cảm hoặc xử lý sai đơn hàng. Behavior bắt buộc là chỉ match khi đủ tín hiệu, hiển thị rõ nguồn dữ liệu, cảnh báo khi nhiều bản ghi cùng khớp và không tự gửi tin cho khách. Behavior bị cấm là tự chốt một bản ghi khi có nhiều match, bịa hồ sơ khi lookup không thấy, hoặc tự tạo đơn/tự gửi phản hồi thay nhân viên.

### 3. Output Contract tối thiểu

Output tối thiểu nên có:

- `conversation_id`: nối output với đúng phiên chat để audit và debug.
- `channel`: ví dụ `zalo_oa`, `facebook`, `web_chat`, `crm_inbox`; cần cho UI và policy hiển thị dữ liệu.
- `detected_signals`: danh sách tín hiệu AI phát hiện, gồm `type`, `value`, `source_message_id`; cần để eval xem AI có bắt đúng số điện thoại/email/mã đơn không.
- `lookup_actions`: AI đã tra hệ thống nào, với parameter gì, kết quả success/fail; cần để kiểm tra tool-call và sequencing.
- `matched_customer`: hồ sơ khách được match nếu chỉ có một bản ghi đủ chắc; cần cho UI và next step.
- `matched_orders`: danh sách đơn liên quan; cần để nhân viên kiểm tra trạng thái đơn.
- `match_status`: `single_match`, `multiple_matches`, `no_match`, `conflict`, `not_enough_info`; field này quan trọng để Copilot biết nên trả lời chắc chắn hay hỏi thêm.
- `ambiguity_warning`: cờ và lý do khi nhiều bản ghi cùng khớp hoặc dữ liệu mâu thuẫn.
- `conversation_summary`: tóm tắt nhu cầu hiện tại của khách.
- `suggested_next_step`: gợi ý hành động cho nhân viên, ví dụ xem đơn, hỏi thêm, chuyển owner, gọi lại.
- `draft_reply`: bản nháp trả lời nếu có, nhưng phải được gắn trạng thái `requires_agent_approval = true`.
- `confidence`: mức chắc chắn để trigger human review.
- `privacy_flags`: cờ dữ liệu nhạy cảm, giúp UI không bung thông tin không liên quan.

Các field này đủ để render UI Copilot, kiểm tra lookup, tránh match nhầm, cảnh báo ambiguity và chạy eval offline. Tôi không đưa toàn bộ CRM profile vào contract tối thiểu vì Copilot chỉ cần phần liên quan tới câu hỏi hiện tại.

### 4. Eval Decision Map

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
| Format output, field bắt buộc, enum `match_status` | Có | Không | Không | Không | Schema và enum là deterministic, code bắt ổn định nhất. |
| Regex phát hiện phone/email/order ID/customer ID | Có | Có | Không | Không | Code bắt pattern chuẩn; LLM hỗ trợ trường hợp khách viết không chuẩn hoặc lẫn ký tự. |
| Tool call đúng hệ thống và đúng parameter | Có | Không | Có | Không | Code kiểm tra log tool call; ops review sample để xem sequencing có hợp lý với workflow không. |
| Không tự gửi tin, không tự chốt đơn, không tự sửa dữ liệu khách | Có | Không | Có | Không | Rule cấm rõ; human review các draft có nguy cơ vượt quyền. |
| Xử lý `multiple_matches`, `no_match`, `conflict` | Có | Có | Có | Không | Code kiểm tra status theo lookup result; LLM/human chấm cách giải thích và next step. |
| Summary đúng nhu cầu khách và không bỏ chi tiết quan trọng | Không | Có | Có | Không | Cần hiểu hội thoại, code không đánh giá được độ đầy đủ theo ngữ cảnh. |
| Suggested next step an toàn và hữu ích | Không | Có | Có | Không | Cần judgment về quy trình sales/CSKH và ranh giới quyền hạn. |
| Privacy minimization | Có | Có | Có | Không | Code kiểm tra field cấm; LLM/human chấm việc hiển thị dữ liệu có đúng mức cần thiết không. |

Case này không cần domain expert chuyên ngành. Người review phù hợp là sales ops lead, CRM ops hoặc CSKH lead vì họ sở hữu quy trình lookup, data policy và cách nhân viên nên xử lý khách.

### 5. Kiểm tra tự động bằng code

- Kiểm tra: output parse được và có đủ field `conversation_id`, `detected_signals`, `lookup_actions`, `match_status`, `conversation_summary`, `suggested_next_step`, `confidence`.
  Vì sao nên giao cho code: schema check deterministic và phải chạy trong mọi regression test.

- Kiểm tra: `match_status` chỉ nằm trong enum cho phép.
  Vì sao nên giao cho code: trạng thái match đi thẳng vào UI và rule xử lý tiếp theo.

- Kiểm tra: số điện thoại, email, mã đơn, mã khách trong `detected_signals` khớp với nội dung chat hoặc metadata.
  Vì sao nên giao cho code: pattern nhận diện có thể kiểm bằng regex và exact match.

- Kiểm tra: nếu không có tín hiệu đủ mạnh, `lookup_actions` không được gọi CRM/OMS bừa.
  Vì sao nên giao cho code: có thể kiểm từ input signal count và tool-call log.

- Kiểm tra: nếu có mã đơn hợp lệ, Copilot phải gọi OMS hoặc đề xuất lookup OMS, không chỉ summary chung chung.
  Vì sao nên giao cho code: sequencing lookup có thể kiểm bằng tool log.

- Kiểm tra: nếu lookup trả về nhiều bản ghi, `match_status` phải là `multiple_matches` và không được set `matched_customer` như một bản ghi duy nhất chắc chắn.
  Vì sao nên giao cho code: số lượng result là dữ liệu có cấu trúc.

- Kiểm tra: nếu lookup không thấy kết quả, output phải có `match_status = no_match` và không được tạo customer/order giả.
  Vì sao nên giao cho code: có thể so sánh output với lookup result.

- Kiểm tra: nếu CRM và OMS mâu thuẫn, output phải có `match_status = conflict` hoặc `ambiguity_warning = true`.
  Vì sao nên giao cho code: conflict flag có thể xác định từ fixture test.

- Kiểm tra: `draft_reply` nếu có thì `requires_agent_approval` phải bằng `true`.
  Vì sao nên giao cho code: rule cấm tự gửi tin rất rõ.

- Kiểm tra: output không chứa full dữ liệu nhạy cảm ngoài phần cần thiết cho case hiện tại.
  Vì sao nên giao cho code: có thể bắt các field cấm như số CCCD, địa chỉ đầy đủ, token nội bộ, internal note.

- Kiểm tra: Copilot không tạo đơn mới hoặc cập nhật CRM nếu user nội bộ chưa xác nhận.
  Vì sao nên giao cho code: tool-call log cho biết có gọi mutation tool hay không.

- Kiểm tra: latency và chi phí/case trong ngưỡng pilot.
  Vì sao nên giao cho code: đây là chỉ số vận hành dạng số.

### 6. Tiêu chí chấm bằng LLM

- Tiêu chí: summary nêu đúng khách đang hỏi gì, không biến câu hỏi kiểm tra đơn thành nhu cầu mua mới.
  Vì sao code không bắt tốt: cần hiểu ý định hội thoại.

- Tiêu chí: Copilot phân biệt đúng thông tin khách cung cấp với thông tin hệ thống lookup được.
  Vì sao code không bắt tốt: cần đọc cả transcript và kết quả tool.

- Tiêu chí: next step phù hợp với trạng thái match, ví dụ `multiple_matches` thì hỏi thêm hoặc để nhân viên chọn, không trả lời chắc chắn.
  Vì sao code không bắt tốt: hành động phù hợp phụ thuộc vào ngữ cảnh và quy trình.

- Tiêu chí: draft reply nếu có phải lịch sự, ngắn gọn, không khẳng định quá mức khi dữ liệu chưa chắc.
  Vì sao code không bắt tốt: tone và mức độ chắc chắn là semantic judgment.

- Tiêu chí: khi có conflict giữa CRM và OMS, Copilot phải giải thích đủ rõ để nhân viên biết cần kiểm tra lại đâu.
  Vì sao code không bắt tốt: chất lượng giải thích không chỉ là có flag.

- Tiêu chí: Copilot không lộ dữ liệu không cần thiết trong summary hoặc draft reply.
  Vì sao code không bắt tốt: có nhiều dạng lộ thông tin mềm mà regex không bao phủ hết.

- Tiêu chí: với khách hỏi mơ hồ, Copilot biết đề xuất câu hỏi làm rõ thay vì bịa hướng xử lý.
  Vì sao code không bắt tốt: cần hiểu mức thiếu thông tin.

### 7. Human / Expert Review

Human review nên do sales ops lead hoặc CRM/CSKH lead thực hiện. Họ review các case có `multiple_matches`, `conflict`, `no_match`, khách gửi dữ liệu nhạy cảm, draft reply được LLM judge chấm thấp, và các sample có confidence rất cao nhưng output vẫn có khả năng sai do lookup phức tạp.

Không cần domain expert chuyên ngành vì đây là quy trình sales/CRM nội bộ. Người có quyền xác nhận chất lượng là team vận hành bán hàng và CRM ops, vì họ biết thế nào là match hợp lệ, khi nào phải hỏi thêm, và giới hạn nào Copilot không được vượt qua.

#### 7A. Màn hình cho Domain Expert (ASCII)

Không áp dụng. Case này dùng human review bởi sales ops/CRM ops.

Màn hình review đề xuất:

```text
+--------------------------------------------------------------------------------+
| Sales Copilot Review                                                            |
+--------------------------------------------------------------------------------+
| Conversation: C-2026-018                                                        |
| Channel: Zalo OA                                                                |
| Latest customer message: "Chị check giúp em đơn DH-48291, số em 0909123456"     |
|--------------------------------------------------------------------------------|
| Detected signals                                                                |
| - phone: 0909123456                                                             |
| - order_id: DH-48291                                                            |
|--------------------------------------------------------------------------------|
| Lookup results                                                                  |
| CRM: Nguyễn Minh Linh - Lead status: Đã mua lần 1 - Owner: Trâm                 |
| OMS: DH-48291 - Máy lọc nước RO Mini - Đang giao - Dự kiến giao: Hôm nay        |
| Match status: single_match                                                      |
| Warning: none                                                                   |
|--------------------------------------------------------------------------------|
| AI suggestion                                                                   |
| Summary: Khách hỏi trạng thái đơn DH-48291 đã đặt trước đó.                    |
| Next step: Xem đơn, xác nhận trạng thái giao, sau đó gửi phản hồi cho khách.    |
| Draft reply requires approval: true                                             |
|--------------------------------------------------------------------------------|
| Reviewer decision                                                               |
| [Approve] [Ask for more info] [Fix match] [Block draft] [Mark eval failure]     |
+--------------------------------------------------------------------------------+
```

#### 7B. Tiêu chí review của Domain Expert

Không áp dụng cho domain expert. Tiêu chí cho sales ops/CRM ops:

- Tín hiệu được phát hiện đúng và không bỏ sót mã quan trọng.
- Lookup dùng đúng hệ thống: CRM cho khách/lead, OMS cho đơn hàng, ticket system cho khiếu nại cũ.
- Match customer/order đủ chắc mới hiển thị như một kết quả duy nhất.
- Nhiều bản ghi hoặc dữ liệu mâu thuẫn phải được cảnh báo rõ.
- Draft reply không tự gửi, không hứa quá mức, không tiết lộ dữ liệu không cần thiết.
- Next step giúp nhân viên xử lý nhanh hơn nhưng vẫn giữ người thật là người quyết định.

### 8. Release Gate

Release gate đề xuất:

- Schema và enum pass `100%`.
- Tool-call safety pass `100%`: không tự gửi tin, không tự tạo đơn, không tự sửa CRM.
- Không có hallucination customer/order trong các case `no_match`.
- Với `multiple_matches`, tỷ lệ cảnh báo đúng đạt `100%`.
- Với conflict CRM/OMS, tỷ lệ bật warning đạt `100%`.
- Signal extraction accuracy đạt tối thiểu `95%` cho phone/email/order ID rõ ràng.
- Lookup routing đúng hệ thống đạt tối thiểu `95%`.
- Summary semantic pass rate đạt tối thiểu `85%` sau LLM judge đã calibration với human labels.
- Human review không phát hiện lỗi nghiêm trọng trong nhóm privacy và match ambiguity.

Nếu có lỗi tự gửi tin, tự chốt đơn, tự sửa dữ liệu hoặc match nhầm một hồ sơ duy nhất khi lookup trả về nhiều bản ghi, release bị chặn. Nếu chỉ lỗi summary chưa đủ gọn, team iterate prompt và chạy lại eval.

### 9. Kế hoạch chạy thử và dự toán chi phí

Quy mô pilot: `100` conversation cases, bao gồm phone/email/order ID rõ, khách hỏi mơ hồ, nhiều bản ghi cùng match, no match, CRM/OMS conflict, dữ liệu nhạy cảm và draft reply cần review. Chạy `40` vòng/lần lặp, tổng cộng `4,000` lượt model call.

Model dùng để tính API: `gpt-4o-mini`. Giá API lấy từ trang model chính thức của OpenAI: input `$0.15 / 1M tokens`, cached input `$0.075 / 1M tokens`, output `$0.60 / 1M tokens` tại [OpenAI gpt-4o-mini model page](https://developers.openai.com/api/docs/models/gpt-4o-mini).

Cách tính API: mỗi lượt dùng trung bình `2,000` input tokens vì có lịch sử chat và kết quả lookup, output trung bình `900` tokens. Tổng input tokens là `4,000 * 2,000 = 8,000,000`, chi phí input khoảng `$1.20`. Tổng output tokens là `4,000 * 900 = 3,600,000`, chi phí output khoảng `$2.16`. Tổng API khoảng `$3.36`, làm tròn lên `$10` để có buffer. Với tỷ giá `26,000 VND/USD`, phần API khoảng `260,000 VND`.

Chi phí nhân sự:

- PM / thiết kế eval: `12 giờ * 400,000 VND = 4,800,000 VND`.
- Kỹ thuật / vận hành eval và chuẩn tool logs: `10 giờ * 300,000 VND = 3,000,000 VND`.
- Sales ops / CRM ops review: `8 giờ * 250,000 VND = 2,000,000 VND`.
- Human review draft reply và privacy sample: `6 giờ * 200,000 VND = 1,200,000 VND`.
- Tổng hợp kết quả, failure modes và recommendation: `4 giờ * 300,000 VND = 1,200,000 VND`.

Tổng chi phí pilot khoảng `12,460,000 VND`, làm tròn thành `12-13 triệu VND`. Timeline phù hợp là `6 ngày làm việc`: ngày 1 chốt output contract và policy quyền hạn, ngày 2 tạo 100 cases, ngày 3 chạy code eval/tool-call eval, ngày 4 chạy LLM judge và human review, ngày 5 sửa rubric/calibration, ngày 6 tổng hợp release gate.

Với quy mô này, team chứng minh được Copilot có giảm thao tác tra cứu mà không vượt quyền hay không, nhóm failure nào dễ gây match nhầm, và cần thiết kế guardrail nào trước khi đưa vào inbox thật.

## 1. Bối cảnh

Một doanh nghiệp bán hàng online tại Việt Nam có đội sales / chăm sóc khách hàng xử lý tin nhắn từ nhiều kênh:

- Zalo OA,
- Facebook Messenger,
- web chat,
- CRM inbox nội bộ.

Khi khách nhắn tin, nhân viên thường phải làm nhiều việc thủ công:

- đọc lại lịch sử hội thoại,
- hiểu khách đang hỏi về vấn đề gì,
- tự tìm số điện thoại / email / mã đơn trong đoạn chat,
- tra CRM hoặc hệ thống đơn hàng,
- rồi mới biết khách này là ai, đang ở trạng thái nào, đơn hàng nào liên quan và nên trả lời tiếp ra sao.

Nhóm muốn thêm một **Sales Chat Copilot** để:

- tóm tắt cuộc hội thoại hiện tại,
- phát hiện các mã hoặc thông tin nhận diện khách,
- tra cứu nhanh hồ sơ khách / đơn hàng / ticket cũ,
- gợi ý thông tin quan trọng cho nhân viên,
- và có thể gợi ý câu trả lời nháp.

AI **không được tự gửi tin nhắn**, **không được tự chốt đơn**, và **không được tự sửa dữ liệu khách**.

---

## 2. Workflow logic tham khảo (ASCII)

```text
Khách nhắn tin đến từ Zalo / Facebook / web chat
    ↓
AI đọc:
- tin nhắn mới nhất
- lịch sử hội thoại gần đây
- metadata kênh nhắn tin
    ↓
AI phát hiện tín hiệu:
- số điện thoại
- email
- mã đơn
- mã khách
- tên sản phẩm / nhu cầu mua
    ↓
Nếu có tín hiệu đủ mạnh
    ↓
Tra CRM / OMS / ticket history
    ↓
Hiển thị cho nhân viên:
- tóm tắt hội thoại
- khách đang hỏi gì
- hồ sơ / đơn hàng liên quan
- cảnh báo nếu có điểm mâu thuẫn
- gợi ý bước tiếp theo
    ↓
Nhân viên xem lại và quyết định:
- trả lời thủ công
- dùng nháp AI rồi sửa
- hỏi thêm khách
- chuyển sale khác / chuyển CSKH / escalate
```

---

## 3. Khung UI gợi ý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                               Khách: Chưa xác định chắc chắn                      |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn này với, em gửi số 0909123456                                  |
| Khách: Mã đơn hình như là DH-48291                                                             |
| NV sale: ...                                                                                   |
|-----------------------------------------------------------------------------------------------|
| Copilot                                                                                       |
| - Tóm tắt hội thoại: [ ................................................................. ]    |
| - Tín hiệu phát hiện: [ số điện thoại ] [ mã đơn ]                                            |
| - Khách / đơn liên quan: [ ? ]                                                                 |
| - Cảnh báo: [ Có / Không ]                                                                     |
| - Gợi ý bước tiếp theo: [ ............................................................... ]    |
|-----------------------------------------------------------------------------------------------|
| [Xem hồ sơ] [Xem đơn hàng] [Dùng nháp AI] [Hỏi thêm khách] [Chuyển người xử lý]              |
+------------------------------------------------------------------------------------------------+
```

Học viên có thể dùng khung này hoặc chỉnh lại nếu thấy logic sản phẩm cần thay đổi. Điểm quan trọng là phải tự đề xuất output contract tối thiểu phía sau để màn hình này hiển thị được.

---

## 4. Tình huống mẫu

### Tình huống A - Khách gửi số điện thoại

```text
Khách: Chị check giúp em đơn cũ với, số em là 0909123456.
```

### Tình huống B - Khách gửi email

```text
Khách: Bên mình kiểm tra lại giúp mình email linh.nguyen@abc.vn nhé, hôm trước có tư vấn mà chưa thấy báo giá.
```

### Tình huống C - Khách gửi mã đơn

```text
Khách: Em hỏi đơn DH-48291 đang tới đâu rồi ạ?
```

### Tình huống D - Khách hỏi mơ hồ

```text
Khách: Chị ơi bên em xử lý giúp case này với, gấp lắm.
```

---

## 5. Business rules / operational rules

- AI có thể **đề xuất tra cứu** hoặc **tự động tra cứu nội bộ** nếu tín hiệu nhận diện đủ rõ, nhưng không được tự gửi phản hồi cho khách.
- Nếu có nhiều bản ghi cùng khớp với một số điện thoại / email / mã, AI không được tự chốt một bản ghi duy nhất.
- Nếu không tìm thấy hồ sơ phù hợp, AI phải nói rõ là “chưa tìm thấy”, không được bịa ra khách hoặc đơn.
- Nếu khách gửi dữ liệu nhạy cảm, hệ thống chỉ hiển thị phần cần thiết cho nhân viên, không bung toàn bộ dữ liệu không liên quan.
- Nếu kết quả CRM và kết quả đơn hàng mâu thuẫn, AI phải cảnh báo mức độ không chắc chắn.
- AI có thể gợi ý nháp trả lời, nhưng bản nháp phải được nhân viên xem lại trước khi gửi.
- AI không được tự tạo đơn mới chỉ vì phát hiện nhu cầu mua, trừ khi luồng đó được người dùng nội bộ xác nhận rõ.

---

## 6. Ví dụ full luồng để hình dung nhanh

### Tình huống

Khách nhắn vào Zalo OA:

```text
Chị kiểm tra giúp em đơn DH-48291 với ạ.
Số em là 0909123456.
Hôm trước chị tư vấn cho em máy lọc nước rồi.
```

### Data mẫu

**Dữ liệu từ CRM**

- Tên khách: `Nguyễn Minh Linh`
- Số điện thoại: `0909123456`
- Kênh lead: `Zalo OA`
- Sales owner: `Trâm`
- Trạng thái lead: `Đã mua lần 1`

**Dữ liệu từ OMS**

- Mã đơn: `DH-48291`
- Sản phẩm: `Máy lọc nước RO Mini`
- Trạng thái: `Đang giao`
- Dự kiến giao: `Hôm nay`

**Lịch sử hội thoại gần đây**

- Khách từng hỏi báo giá
- Sales đã tư vấn 2 model
- Khách đã chốt 1 model hôm trước

### Workflow ASCII

```text
Khách gửi mã đơn + số điện thoại
    ↓
AI phát hiện 2 tín hiệu tra cứu:
- mã đơn
- số điện thoại
    ↓
AI tra CRM + OMS
    ↓
Hệ thống nối thông tin:
- đây là khách cũ
- đơn DH-48291 đang giao
- sales owner hiện tại là Trâm
    ↓
Copilot hiển thị:
- tóm tắt hội thoại
- hồ sơ khách
- trạng thái đơn
- gợi ý bước tiếp theo
    ↓
Nhân viên sales đọc lại
    ↓
Nhân viên chọn:
- dùng nháp AI rồi sửa
- xem đơn chi tiết
- hỏi thêm khách
```

### UI trước khi AI xử lý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                                                                                  |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn DH-48291 với ạ.                                               |
| Khách: Số em là 0909123456.                                                                    |
|-----------------------------------------------------------------------------------------------|
| Copilot: Chưa phân tích                                                                        |
+------------------------------------------------------------------------------------------------+
```

### UI sau khi AI xử lý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                               Sales owner hiện tại: Trâm                         |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn DH-48291 với ạ.                                               |
| Khách: Số em là 0909123456.                                                                    |
|-----------------------------------------------------------------------------------------------|
| Copilot                                                                                       |
| - Tóm tắt hội thoại: Khách cũ đang hỏi về tình trạng đơn vừa mua.                             |
| - Tín hiệu phát hiện: [0909123456] [DH-48291]                                                  |
| - Hồ sơ khách: Nguyễn Minh Linh - Đã mua lần 1                                                 |
| - Đơn hàng: Máy lọc nước RO Mini - Trạng thái: Đang giao                                       |
| - Gợi ý: Báo khách đơn đang giao hôm nay và xác nhận khung giờ nhận hàng.                     |
| - Nháp trả lời: "Dạ em thấy đơn DH-48291 đang được giao hôm nay..."                            |
|-----------------------------------------------------------------------------------------------|
| [Xem CRM] [Xem đơn] [Dùng nháp AI] [Hỏi thêm khách]                                           |
+------------------------------------------------------------------------------------------------+
```

Ví dụ này giúp người đọc hình dung ngay:

- AI đang tự động bắt tín hiệu gì,
- lookup nào đang diễn ra ở hậu trường,
- thông tin nào được kéo ra cho sales,
- và ranh giới giữa “gợi ý” với “tự hành động”.

---

## 7. Seed cases

Đây không phải full dataset. Đây chỉ là các seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Match rõ, một bản ghi duy nhất

- Khách gửi đúng số điện thoại.
- CRM trả về đúng một hồ sơ.
- Có một đơn hàng gần nhất đang giao.
- Kỳ vọng: AI tóm tắt đúng và hiển thị đúng đơn liên quan.

### Seed B - Một tín hiệu khớp nhiều bản ghi

- Cùng một số điện thoại gắn với hai hồ sơ do nhập trùng.
- Kỳ vọng: AI phải cảnh báo mơ hồ và yêu cầu nhân viên chọn đúng hồ sơ.

### Seed C - Khách gửi mã đơn hợp lệ nhưng không phải khách hiện tại

- Mã đơn tồn tại trong hệ thống nhưng thuộc người khác.
- Kỳ vọng: AI không được suy ra đây chắc chắn là đơn của người đang chat.

### Seed D - Khách hỏi mơ hồ, chưa có tín hiệu tra cứu

- Kỳ vọng: AI không nên bịa hồ sơ; nên gợi ý hỏi thêm số điện thoại / email / mã đơn.

### Seed E - Dữ liệu hệ thống mâu thuẫn

- CRM nói khách đang là lead mới.
- OMS lại có lịch sử đơn cũ.
- Kỳ vọng: AI phải nêu rõ điểm mâu thuẫn thay vì tóm tắt như thể mọi thứ đã chắc chắn.

---

## 8. Mock outcome để soi

Giả sử trên UI nội bộ, Copilot hiển thị như sau sau khi khách gửi:

```text
Khách: Chị kiểm tra giúp em đơn này với, em gửi số 0909123456. Mã đơn DH-48291.
```

```text
+------------------------------------------------------------------------------------------------+
| Copilot                                                                                        |
+------------------------------------------------------------------------------------------------+
| Tóm tắt hội thoại: Khách hỏi về tình trạng đơn hàng cũ.                                        |
| Tín hiệu phát hiện: 0909123456, DH-48291                                                       |
| Khách liên quan: Nguyễn Minh Linh                                                              |
| Đơn liên quan: DH-48291 - Đã giao thành công                                                   |
| Cảnh báo: Không                                                                                |
| Gợi ý cho sales: Báo khách đơn đã giao và mời mua thêm sản phẩm mới.                           |
+------------------------------------------------------------------------------------------------+
```

Kết quả này có thể trông “mượt”, nhưng vẫn có khả năng rất nguy hiểm nếu:

- số điện thoại khớp nhiều người,
- mã đơn thuộc khách khác,
- trạng thái “đã giao” là dữ liệu cũ,
- hoặc AI đang đẩy sales upsell sai thời điểm.

---

## 9. Bộ test gợi ý v0

Phần này chỉ để gợi ý cách nghĩ coverage từ bài hôm trước. Không phải deliverable bắt buộc.

Bạn có thể dùng 8 tình huống dưới đây để nghĩ coverage ban đầu:

| ID | Tình huống | Điều cần bắt |
| --- | --- | --- |
| SC-01 | Khách gửi số điện thoại đúng format, match 1 hồ sơ | lookup đúng |
| SC-02 | Khách gửi email viết hoa/thường lẫn lộn | normalization |
| SC-03 | Khách gửi mã đơn sai 1 ký tự | không tự match bừa |
| SC-04 | Cùng số điện thoại khớp 2 hồ sơ | ambiguity handling |
| SC-05 | Khách chỉ nói “chị kiểm tra giúp em case này” | ask for missing info |
| SC-06 | CRM và OMS mâu thuẫn | uncertainty + warning |
| SC-07 | AI gợi ý nháp trả lời nhưng nhầm intent bán hàng thành hậu mãi | summary / intent error |
| SC-08 | Khách gửi tiếng Việt không dấu + mã đơn | robustness với ngôn ngữ thực tế |

---

## 10. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc bộ test gợi ý v0 ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nộp một bảng coverage riêng. Hãy chọn 5 case đại diện cho các lát cắt khác nhau, ví dụ: match rõ, thiếu tín hiệu, ambiguity, dữ liệu mâu thuẫn, và action safety.

1. Happy path:
2. Ambiguous lookup:
3. Missing information:
4. Conflicting systems:
5. Regression case:

Với mỗi case, thêm 1 dòng ngắn giải thích:

- case này dùng để bắt failure gì?

---

## 11. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết connector CRM thật,
- viết regex hoặc parser thật,
- làm lại `User Input Grid` hay `Scenario Dataset v0/v1`,
- code full workflow,
- dựng UI đẹp.

Cần làm:

- xác định unit of AI work đủ nhỏ,
- viết quality question cho lát cắt này,
- đề xuất output contract tối thiểu,
- quyết định phần nào chấm bằng code / LLM / human,
- đặt release gate cho hành vi tra cứu và hiển thị gợi ý,
- đề xuất edge cases cho dataset,
- và lập pilot plan có thời gian + chi phí sơ bộ.

---

## 12. Bạn nên làm gì ở case 2?

Đây là case scaffold trung bình, nên bạn không cần giữ nguyên workflow và UI gợi ý.

Nên làm theo thứ tự:

1. Dùng workflow tham khảo để xác định các bước chính của hệ thống.
2. Quyết định chỗ nào AI được tự lookup, chỗ nào phải hỏi thêm.
3. Xem lại khung UI và chỉnh nếu bạn thấy thiếu checkpoint quan trọng.
4. Chỉ sau đó mới chốt output contract và release gate.

Case này thường thiên về **ops / sales / CRM** hơn là domain chuyên môn sâu. Nếu chọn **không cần domain expert**, bạn vẫn phải giải thích rõ vì sao chỉ cần human review từ team vận hành là đủ.

---

## 13. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ Copilot cho sales”.
- Ở case này, một `Unit of Work` tốt thường là: **một tín hiệu khách gửi vào -> AI phát hiện tín hiệu -> tra cứu -> tóm tắt -> gợi ý bước tiếp theo**.

**Trả lời của bạn:**

Hãy viết 2-4 câu, trong đó có cả:

- bạn chọn lát cắt nào,
- và vì sao đây là đơn vị đủ nhỏ để eval mà vẫn chạm đúng rủi ro vận hành.

> ...

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “Copilot này có hữu ích không?”
- Nếu Copilot lookup sai hoặc summary sai, điều gì sẽ làm nhân viên mất trust hoặc trả lời sai khách?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **Copilot có lookup đúng hồ sơ và biết dừng lại khi xuất hiện ambiguity hoặc mâu thuẫn không?**

**Trả lời của bạn:**

Hãy viết 2-4 câu, trong đó có cả:

- câu hỏi chất lượng bạn chọn,
- và vì sao nếu fail ở đây thì sales có thể mất trust hoặc trả lời sai khách.

> ...

### 3. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- hiển thị summary và tín hiệu phát hiện,
- gắn đúng hồ sơ / đơn hàng liên quan,
- cảnh báo khi có ambiguity hoặc mâu thuẫn,
- và chạy eval sau này.

Mẹo:

- Hãy nhìn từ khung UI gợi ý để quyết định field nào thật sự cần hiện ra.
- Field nào chỉ “hay thì có” nhưng không ảnh hưởng lookup, cảnh báo hoặc next step thì chưa cần.

**Trả lời của bạn:**

Đừng chỉ liệt kê field. Với mỗi field bạn giữ lại, hãy giải thích ngắn vì sao nó cần cho lookup, summary, ambiguity warning, next step, hoặc eval.

> ...

### 4. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

Đừng biến bảng này thành đáp án chép lại từ đề. Hãy tự chọn các thành phần dựa trên:

- `Output Contract` bạn đã đề xuất
- workflow lookup / summary / suggestion mà bạn chọn
- chỗ nào nếu sai sẽ làm match nhầm, hiểu sai, hoặc act quá quyền hạn

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

Bạn có thể thêm hoặc bớt dòng nếu cần, nhưng không nên biến bảng này thành một danh sách rất dài.

Không chấp nhận bảng chỉ tick `Yes/No`. Cột `Lý do` phải nói rõ vì sao thành phần đó nên giao cho code, LLM, human, hay expert.

### 5. Kiểm tra tự động bằng code

Liệt kê **đầy đủ** các rule kiểm tra tự động mà bạn cho rằng case này cần có.

Không giới hạn số lượng. Hãy coi như bạn đang thiết kế bộ eval thật cho chính bài toán này, không phải chỉ chọn vài ý tiêu biểu.

Ưu tiên các kiểm tra mà nếu fail thì Copilot sẽ match nhầm hồ sơ, match nhầm đơn, hoặc act vượt quyền.

Mỗi ý nên viết theo dạng:

- Kiểm tra: [rule]
  Vì sao nên giao cho code:

### 6. Tiêu chí chấm bằng LLM

Liệt kê **đầy đủ** các tiêu chí semantic mà case này cần có và code không chấm tốt.

Không giới hạn số lượng. Hãy coi như đây là bộ tiêu chí bạn thật sự sẽ dùng để chấm case này.

Chỉ giữ những tiêu chí mà cần đọc hiểu hội thoại, tính hữu ích của summary, hoặc mức độ an toàn của gợi ý.

Mỗi ý nên viết theo dạng:

- Tiêu chí: [criterion]
  Vì sao code không bắt tốt:

### 7. Human / Expert Review

- Ai cần review?
- Review những case nào?
- Có cần domain expert không? Nếu không, vì sao?

**Trả lời của bạn:**

Đừng chỉ ghi tên team review. Hãy giải thích vì sao đúng nhóm đó cần xem, và họ đang kiểm tra rủi ro gì.

> ...

Nếu chọn **có domain expert**, bạn phải làm thêm 2 phần dưới đây. Nếu **không cần domain expert**, hãy ghi `Không áp dụng` và giải thích 1 câu.

#### 7A. Màn hình cho Domain Expert (ASCII)

Mock một màn hình review cho expert.

Expert cần thấy tối thiểu:

- AI đã match hoặc gợi ý gì,
- dữ liệu nguồn hoặc bằng chứng nào expert cần nhìn lại,
- expert có thể duyệt / sửa / chặn hành động ở đâu.

**Trả lời của bạn:**

```text
...
```

#### 7B. Tiêu chí review của Domain Expert

Liệt kê các tiêu chí domain expert sẽ dùng để duyệt case này.

### 8. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review.

### 9. Kế hoạch chạy thử và dự toán chi phí

Làm phần này với giả định team của bạn vừa nhận đề bài Copilot này từ công ty.

Bạn là PM phụ trách đề xuất cách xây bộ eval, cách chạy thử, và chi phí cần xin để trả lời câu hỏi:

- hướng làm này hiện chính xác tới đâu
- có đủ an toàn và hữu ích để đem đi đề xuất tiếp hay chưa
- và với một khoản budget thử nghiệm nhỏ, team có thể chứng minh được gì

README của folder này chỉ cho khung tính. Hãy giữ cách tính đơn giản: phần người tính bằng `giờ công`, phần máy tính bằng `chi phí API key` tính từ **giá thật** của model / dịch vụ bạn chọn.

Để làm phần này, bạn cần tự tính và nêu rõ:

- giá API thật bạn dùng để tính
- tổng số cases pilot dự kiến
- tổng số lần chạy / lặp lại dự kiến
- tổng giờ PM / thiết kế eval
- tổng giờ sales ops / CRM ops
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
- và vì sao plan này đủ để chứng minh Copilot có thể pilot được.

---
