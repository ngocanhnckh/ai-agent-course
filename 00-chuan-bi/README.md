# Bài 00. Chuẩn bị và làm quen

Mục tiêu duy nhất của bài này: **30 phút sau, bạn đã gửi được yêu cầu đầu tiên và nhận về kết quả
dùng được.** Không lý thuyết.

## Tình huống

Bạn vừa có tài khoản một công cụ AI agent (có thể là ChatGPT, Claude, Gemini, Copilot, hoặc một
trợ lý AI nội bộ của công ty bạn). Bạn mở ra, thấy một khung chat, và... không biết gõ gì. Đa số
người dùng mới bỏ cuộc ở đúng chỗ này, không phải vì công cụ khó, mà vì không ai nói cho họ biết
nên bắt đầu từ đâu. Bài này nói.

## Mục tiêu bài học

Xong bài này bạn sẽ:

- [ ] Đăng nhập được vào công cụ AI bạn sẽ dùng
- [ ] Chỉnh giao diện và ngôn ngữ cho hợp với bạn
- [ ] Biết ba khu vực bạn sẽ dùng nhiều nhất: khung trò chuyện, trang tổng quan, và khu vực công cụ
- [ ] Gửi được ba yêu cầu đầu tiên và biết kết quả nào là "đạt"
- [ ] Phân biệt được một AI agent có kết nối hệ thống công ty với một chatbot AI thông thường

## Bước 1. Đăng nhập (5 phút)

Việc đăng nhập tùy vào công cụ bạn dùng:

1. **Nếu là công cụ AI của công ty bạn** (trợ lý nội bộ): mở trình duyệt, vào địa chỉ công cụ AI
   mà công ty cấp. Không biết địa chỉ thì hỏi quản trị viên hoặc phòng IT, đừng đoán. Có thể công
   ty dùng Email công việc và mật khẩu, hoặc đăng nhập qua Google/Microsoft. Nếu bạn được mời qua
   email, mở thư mời và bấm liên kết trong đó để tạo mật khẩu.
2. **Nếu là công cụ đám mây phổ biến** (ChatGPT, Claude, Gemini, Copilot…): vào trang chủ của công
   cụ, tạo tài khoản bằng email hoặc bằng Google/Microsoft, rồi đăng nhập.

Đăng nhập xong, bạn sẽ vào ngay màn hình trò chuyện.

**Không vào được?** Ba nguyên nhân theo thứ tự phổ biến: sai địa chỉ (thiếu `https://`), tài khoản
chưa được kích hoạt (hỏi quản trị viên), hoặc bạn đang ở ngoài mạng công ty mà công cụ chỉ dùng
được trong mạng nội bộ (một số công cụ AI của công ty cần VPN — thử lại khi đã kết nối VPN).

## Bước 2. Chỉnh ngôn ngữ và múi giờ (1 phút)

Hầu hết công cụ đều có phần **Cài đặt**, thường mở bằng cách bấm vào tên hoặc ảnh đại diện của bạn
(hay gặp ở góc trên bên phải hoặc góc dưới bên trái).

1. Tìm mục **Ngôn ngữ giao diện** và chọn **Tiếng Việt** nếu công cụ có hỗ trợ. Nếu không có, giao
   diện tiếng Anh cũng không sao — bạn vẫn gõ yêu cầu bằng tiếng Việt được.
2. Nếu có mục **Múi giờ**, đặt đúng múi giờ của bạn (Việt Nam là `Asia/Ho_Chi_Minh`). Việc này
   quan trọng hơn bạn tưởng: nó quyết định các bản tin hay tác vụ định kỳ được gửi vào lúc nào.
3. Lưu lại.

Từ giờ bạn cứ dùng đúng tên nút mà công cụ của bạn hiển thị. Tên nút giữa các công cụ có khác
nhau, nhưng ý nghĩa thì giống.

## Bước 3. Ba khu vực bạn sẽ dùng nhiều nhất (5 phút)

Dù là công cụ nào, giao diện thường xoay quanh ba nơi:

| Khu vực | Tên hay gặp | Dùng để |
| --- | --- | --- |
| Khung trò chuyện | "Trò chuyện", "Chat", "New chat" | Nơi bạn giao việc. 80% thời gian của bạn ở đây |
| Nút mở việc mới | "Trò chuyện mới", "New chat" | Bắt đầu một việc mới. Việc mới thì mở cuộc trò chuyện mới, đừng nhồi hết vào một chỗ |
| Trang tổng quan / khu vực công cụ | "Trang chủ", "Bảng điều khiển", menu chức năng | Cửa vào mọi thứ còn lại: kho tri thức, bộ nhớ, kỹ năng, tệp/dự án, lịch tác vụ, cài đặt |

Nhiều công cụ để các chức năng nâng cao (kho tri thức, bộ nhớ, kỹ năng, dự án, lịch tác vụ) sau
một biểu tượng menu hoặc một trang tổng quan. Mở khu vực đó một lần ngay bây giờ, đọc qua tên và
mô tả của từng thứ. Chưa cần hiểu. Bài 02 sẽ đi từng khu vực. Việc bạn cần làm bây giờ chỉ là
**biết chúng nằm ở đâu** trên công cụ của bạn.

## Bước 4. Ba yêu cầu đầu tiên (15 phút)

Vào khung trò chuyện. Ô nhập yêu cầu ở dưới (thường có gợi ý kiểu "Nhắn cho…" hoặc "Hỏi bất cứ
điều gì"). Gõ lần lượt ba yêu cầu sau và quan sát khác biệt.

### Yêu cầu 1: một câu hỏi thường

```
Biên bản họp của một công ty Việt Nam thường có những phần nào?
```

Nó trả lời ngay, không cần tra cứu gì. Đây là mức "chatbot". Hữu ích, nhưng chưa có gì đặc biệt.

### Yêu cầu 2: một việc cần tra cứu

```
Tìm giúp tôi 3 thay đổi mới nhất trong quy định về hoá đơn điện tử ở Việt Nam,
kèm nguồn cho từng cái.
```

Nếu công cụ của bạn có khả năng tra web, bạn sẽ thấy một dòng trạng thái kiểu "Đang tìm hiểu",
"Đang tìm kiếm" hoặc "Đang đọc". Đó là agent đang thật sự lên mạng. Khi có kết quả, tìm chỗ **xem
lại các bước** hoặc danh sách nguồn (nhiều agent cho xem lại những gì nó đã tra và trang nào nó đã
đọc — nút này mỗi công cụ đặt một tên, ví dụ "xem nguồn", "xem các bước", hay một biểu tượng nhỏ
dưới câu trả lời). Đây là điểm khác biệt đầu tiên: **bạn kiểm được nó**.

*Lưu ý:* một số chatbot bản miễn phí không tra web. Nếu công cụ của bạn không tra được, nó sẽ trả
lời bằng kiến thức cũ hoặc nói rõ là không truy cập mạng — cũng bình thường.

### Yêu cầu 3: một việc thật của bạn

Bây giờ đến việc thật. Lấy việc bạn đã chọn ở phần chuẩn bị của khoá học và gõ theo mẫu:

```
Tôi là <vai trò của bạn> ở <bộ phận>. Hằng tuần tôi phải <việc thật của bạn>.
Hãy hỏi tôi tối đa 5 câu để hiểu rõ việc này, rồi làm thử một bản nháp cho tôi xem.
```

Lưu ý cách viết này: bạn **cho phép nó hỏi lại**. Đây là mẹo quan trọng cho người mới. Tùy công
cụ, agent sẽ hiện các câu hỏi (một số công cụ kèm nút chọn sẵn để bạn bấm, số khác thì bạn gõ trả
lời). Cứ trả lời từng câu.

Bản nháp nó đưa ra sẽ chưa hoàn hảo. Không sao. Mục đích của bài 00 chỉ là để bạn thấy: **giao
việc bằng tiếng Việt bình thường là được, không cần cú pháp đặc biệt nào.**

## Bước 5. Ba nút bạn phải biết ngay từ đầu (4 phút)

Đưa chuột vào một câu trả lời của agent. Thường xuất hiện vài nút (tên tùy công cụ):

| Nút | Dùng khi |
| --- | --- |
| **Sao chép** | Lấy nội dung dán sang Word, email, chỗ khác |
| **Tạo lại** | Câu trả lời lệch hướng, muốn nó làm lại. Nhưng đọc lưu ý dưới đây trước |
| **Tải xuống / Xuất** | Lấy câu trả lời thành tệp. Nhiều công cụ cho xuất ra Word, PDF; tùy công cụ mà có sẵn hay bạn phải tự sao chép sang |
| **Lưu lại cách làm** | Câu trả lời quá tốt, muốn dùng lại cách làm này mãi. Khái niệm "kỹ năng" học ở bài 09 |

**Lưu ý về "Tạo lại":** người mới hay bấm "Tạo lại" liên tục và hy vọng lần sau nó khác. Thường
thì không khác nhiều. Cách đúng là **nói cho nó biết chỗ nào chưa được**:

```
Đoạn mở đầu quá dài. Bỏ hai câu đầu, vào thẳng vấn đề, và giữ toàn bài dưới 200 từ.
```

Nói chỗ sai luôn hiệu quả hơn bấm "Tạo lại".

## Thực hành

Làm ba yêu cầu ở Bước 4 trên chính công cụ bạn sẽ dùng hằng ngày. Ngoài ra, nếu bạn có sẵn cả một
công cụ AI của công ty **lẫn** một chatbot đám mây phổ biến, hãy thử gõ **Yêu cầu 2** trên cả hai
để tự thấy khác biệt cốt lõi — khác biệt này cả khoá sẽ nhắc lại:

| Năng lực | AI agent có kết nối hệ thống công ty | Chatbot AI thông thường (đám mây) |
| --- | --- | --- |
| Biết tài liệu nội bộ công ty | Có, khi bạn tải vào kho tri thức hoặc kết nối kho tài liệu | Không, trừ tệp bạn tự đính kèm từng lần |
| Đọc được email và tin nhắn của bạn | Có, khi được kết nối | Không |
| Cập nhật được công việc (Jira, Asana…), gửi tin nhắn thay bạn | Có, khi được kết nối | Không |
| Nơi dữ liệu được xử lý | Tùy cấu hình: có thể trên máy chủ công ty | Trên máy chủ của nhà cung cấp |
| Dùng được khi ở nhà, không có VPN | Tùy cấu hình công ty | Thường là luôn được |

Kết luận: **việc dính tới dữ liệu và hệ thống công ty thì cần một AI agent có kết nối; việc chung
chung, không có dữ liệu nội bộ, thì một chatbot thông thường cũng xong.** Bài 20 sẽ bàn kỹ chuyện
chọn và chuyển giữa các công cụ.

## Bài tập

**Thời gian: 20 phút. Làm trên việc thật của bạn.**

1. Đăng nhập, chỉnh ngôn ngữ và múi giờ, viết đúng tên bạn trong phần Cài đặt.
2. Mở khu vực công cụ (menu chức năng / trang tổng quan), ghi ra giấy **hai** khu vực bạn đoán
   mình sẽ dùng nhiều nhất và tại sao.
3. Gõ đủ ba yêu cầu ở Bước 4, trong đó yêu cầu 3 phải là việc thật của bạn.
4. Với kết quả của yêu cầu 3, gửi thêm **một** câu chỉnh sửa cụ thể (nói rõ chỗ chưa được, không
   bấm "Tạo lại").
5. Lấy câu trả lời ra khỏi khung chat một lần: xuất ra tệp Word/PDF nếu công cụ hỗ trợ, hoặc sao
   chép sang Word rồi mở tệp ra xem.

**Tiêu chí đạt:**

- Ngôn ngữ và múi giờ đã đặt đúng.
- Bạn có một tệp (Word hoặc PDF) từ kết quả của agent, mở lên đọc được, **tiếng Việt có đủ dấu**.
- Bạn nói được một câu: "Yêu cầu 2 khác yêu cầu 1 ở chỗ..." (gợi ý: một cái phải đi tra, một cái không).

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Gõ xong không thấy phản hồi gì | Mạng chập, hoặc phiên đăng nhập hết hạn | Tải lại trang. Nếu bị đưa về trang đăng nhập thì đăng nhập lại, cuộc trò chuyện cũ thường vẫn còn trong danh sách gần đây |
| Câu trả lời chung chung, không liên quan công ty | Bình thường ở bài 00. Agent chưa có tài liệu của bạn | Đúng như dự kiến. Bài 07 sẽ khắc phục |
| Tiếng Việt tải về bị mất dấu | Bạn mở tệp bằng phần mềm cũ không đọc UTF-8 | Mở bằng Word bản mới hoặc Google Docs. Nếu vẫn lỗi, xem bài 10 |
| Không thấy tùy chọn mô hình mạnh hơn / một số mô hình bị khóa | Gói tài khoản của bạn chưa mở tính năng đó | Cứ dùng mặc định. Việc chọn mô hình học ở bài 02; nếu là công cụ công ty thì nhờ quản trị viên bật |
| Gõ một yêu cầu dài, nó hiểu sai một nửa | Yêu cầu gộp quá nhiều việc | Bài 03 và 04 dạy cách chẻ ra. Tạm thời chia thành nhiều tin nhắn ngắn |

## Tự kiểm tra

1. Bạn đổi ngôn ngữ giao diện và múi giờ ở đâu trên công cụ của bạn?
2. Nút nào để bắt đầu một việc hoàn toàn mới, thay vì gõ tiếp vào cuộc trò chuyện cũ?
3. Bạn xem lại "agent đã tra ở đâu" bằng cách nào?
4. Khi câu trả lời chưa đạt, nên bấm "Tạo lại" hay nên nói rõ chỗ chưa được? Vì sao?
5. Kể một việc bạn **không** nên làm trên một chatbot thông thường mà cần một AI agent có kết nối hệ thống công ty.

## Mang về

- Giao việc bằng tiếng Việt bình thường là đủ. Không có cú pháp bí mật nào.
- Việc mới thì mở cuộc trò chuyện mới.
- Khi kết quả chưa đạt: nói chỗ chưa được, đừng bấm "Tạo lại".
- Cho phép agent hỏi lại bạn. Nó hỏi càng đúng, kết quả càng sát.

## Bài tiếp theo

[Bài 01. AI agent là gì, khác chatbot chỗ nào](../01-agent-la-gi/README.md)
