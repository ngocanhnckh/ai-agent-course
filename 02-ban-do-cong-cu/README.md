# Bài 02. Bản đồ một công cụ AI agent

Người mới thường chỉ dùng một khu vực (khung chat) và bỏ qua tất cả những khu vực còn lại, rồi kết
luận "công cụ này cũng thường". Thật ra hầu hết công cụ AI agent đều có chung một bộ khối chức năng
— chỉ khác nhau ở cách sắp xếp và cách gọi tên. Bài này đi hết bản đồ chung đó, và quan trọng hơn:
nói rõ **khi nào cần mở khu vực nào**.

## Tình huống

Chị Hạnh, kế toán trưởng, dùng một trợ lý AI được ba tuần. Ngày nào chị cũng dán lại cùng một đoạn
giải thích quy trình duyệt chi của công ty vào đầu mỗi cuộc trò chuyện, vì "nó cứ quên". Chị không
biết là công cụ có **bộ nhớ**, có **kho tri thức**, và có **kỹ năng** — ba thứ đều dùng để giải
quyết đúng vấn đề đó, một lần cho mãi mãi.

Đây là bài học chống lại chuyện đó.

## Mục tiêu bài học

- [ ] Biết các khối chức năng chung của một công cụ AI agent dùng để làm gì
- [ ] Dùng được bảng "cần gì thì mở đâu" để không đi lạc
- [ ] Hiểu bộ chọn mô hình và chọn đúng cho việc của bạn
- [ ] Kiểm được xem công cụ của bạn đã kết nối những hệ thống nào

## Toàn cảnh: các khối chức năng chung

Tên và vị trí khác nhau giữa các công cụ, nhưng gần như công cụ AI agent nào cũng có những khối
sau. Đừng học thuộc menu của một sản phẩm; hãy nhớ *các khối này để làm gì*, rồi tìm chúng trên
công cụ của bạn.

```
KHỐI CHỨC NĂNG CHUNG
├── Khung trò chuyện       Nơi giao việc. 80% thời gian ở đây
├── Trang tổng quan        Tổng quan việc, tin, thư, thống kê (nếu công cụ có)
├── Kho tri thức           Tài liệu công ty để agent tra và dẫn nguồn
├── Bộ nhớ                 Những gì agent nhớ về bạn
├── Kỹ năng                Cách làm việc, đóng gói để dùng lại
├── Tệp / Dự án            Thư mục và tệp của không gian làm việc
├── Lịch tác vụ            Việc tự chạy định kỳ (nếu công cụ có)
├── Không gian làm việc    Ghi chú và bảng dữ liệu dùng chung (nếu công cụ có)
├── Chế độ học             Cho agent học từ nguồn của bạn (thường ở agent có kết nối)
├── Tích hợp               Kết nối email, hệ thống công việc, trình nhắn tin
└── Cài đặt / Hồ sơ        Tài khoản, mô hình, bảo mật, hồ sơ cá nhân
```

Một số khối (kho tri thức, kỹ năng, chế độ học, tích hợp sâu vào hệ thống công ty) chỉ đầy đủ ở
những **AI agent có kết nối / bản doanh nghiệp**. Một chatbot đám mây thông thường có thể chỉ có
khung chat, bộ nhớ, và một dạng "dự án/tệp" đơn giản. Không sao — bạn học khái niệm, rồi áp vào
đúng công cụ mình có.

## Khối 1. Khung trò chuyện

Đây là bàn làm việc chính. Trên công cụ nào cũng có mấy chỗ đáng biết (tên tùy công cụ):

| Chỗ | Hay nằm ở đâu | Làm gì |
| --- | --- | --- |
| Ô nhập yêu cầu | Dưới cùng | Nơi bạn giao việc |
| **Đính kèm** | Cạnh ô nhập | Đưa tệp cho agent đọc: PDF, Word, Excel, ảnh (bài 05) |
| **Chọn kho tri thức / nguồn** | Cạnh ô nhập (nếu có) | Giới hạn cuộc trò chuyện này vào một kho tài liệu cụ thể (bài 07) |
| **Gắn vào dự án / thư mục** | Cạnh ô nhập (nếu có) | Gắn cuộc trò chuyện vào một dự án, để nhiều cuộc trò chuyện chung tệp (bài 05) |
| **Bộ chọn mô hình** | Cạnh ô nhập | Chọn "bộ não". Xem phần dưới |

Và những thứ xuất hiện trong lúc agent làm việc:

- **Xem lại các bước / nguồn**: nhiều agent cho mở ra nhật ký các bước và nguồn nó đã dùng. Đây là
  chỗ bạn kiểm nó. Học ở bài 06.
- **Sản phẩm / tệp kết quả**: nơi chứa các tệp agent tạo ra, xem trước, tải về, hoặc chia sẻ. Mỗi
  công cụ gọi một tên (ví dụ Canvas trên ChatGPT, Artifacts trên Claude). Học ở bài 10.
- **Câu hỏi làm rõ**: khi agent thiếu thông tin, nó hỏi lại bạn (một số công cụ kèm nút chọn sẵn,
  số khác thì bạn gõ trả lời) thay vì bịa.

**Quy tắc quan trọng: một việc, một cuộc trò chuyện.** Đừng dùng cuộc trò chuyện về báo cáo quý 3
để hỏi tiếp chuyện tuyển dụng. Agent sẽ mang ngữ cảnh cũ sang và làm lệch kết quả. Mở **cuộc trò
chuyện mới**.

## Khối 2. Trang tổng quan

Một số công cụ (nhất là agent có kết nối hệ thống công ty) có một trang tổng quan để mở buổi sáng,
trước khi mở email. Nội dung thường gặp:

| Phần | Nội dung | Dùng khi |
| --- | --- | --- |
| **Tổng quan / đề xuất** | Gợi ý "việc nên làm hôm nay", có ô chat nhanh | Đầu ngày: hỏi "hôm nay tôi có gì", duyệt kế hoạch |
| **Nhiệm vụ** | Bảng việc của bạn, gồm việc bạn tự thêm và việc lấy về từ hệ thống công việc | Theo dõi việc đang làm (bài 13) |
| **Hộp tin** | Tóm tắt hoạt động mới trên các công cụ đã kết nối | Xem mình bỏ lỡ gì mà không phải mở nhiều ứng dụng (bài 12) |
| **Thư** | Email đã kết nối | Xử lý email (bài 12) |
| **Thống kê** | Số phiên, tin nhắn, mức sử dụng | Đo mình dùng nhiều tới đâu (bài 21) |

Với việc nặng, một số trang tổng quan **tự mở một cuộc trò chuyện riêng** để làm việc chuyên sâu
rồi báo lại. Đây là chỗ khác với khung chat thường, và bài 16 nói kỹ. Nếu công cụ của bạn không có
trang tổng quan, bạn vẫn làm được mọi thứ trực tiếp trong khung trò chuyện.

## Khối 3. Kho tri thức

Nơi bạn tải tài liệu công ty lên để agent tra cứu và **dẫn nguồn**. Bạn tạo nhiều kho, mỗi kho một
chủ đề: "Sổ tay nhân sự", "Chính sách giá", "Hồ sơ khách hàng". Trên các công cụ khác nhau, khối
này có nhiều dạng: Projects/Files trên ChatGPT, Projects trên Claude, tài liệu trên NotebookLM, hay
một khu "kho tri thức" riêng trên agent doanh nghiệp.

Mở khối này khi: agent trả lời sai hoặc chung chung về chuyện nội bộ công ty. Chi tiết ở bài 07.

## Khối 4. Kỹ năng

Thư viện các **cách làm việc**. Một kỹ năng là một bản hướng dẫn đóng gói sẵn: "biên bản họp của
công ty mình gồm những phần này, viết theo giọng này, luôn kèm mục việc cần làm". Tương đương ở các
công cụ khác: Custom GPTs hay Projects (ChatGPT), Projects (Claude), Gems (Gemini), hoặc chỉ là một
đoạn prompt lưu sẵn.

Nhiều công cụ có chỗ để lưu, sửa, và duyệt các thay đổi được đề xuất cho một kỹ năng. Chi tiết ở
bài 09.

## Khối 5. Bộ nhớ

Những gì agent nhớ về bạn giữa các cuộc trò chuyện. Cách trình bày tùy công cụ: có công cụ hiển thị
dạng danh sách, mỗi dòng một điều nó nhớ, kèm nút **"Quên"**; có công cụ vẽ thành đồ thị liên kết.
Người mới nên dùng dạng danh sách cho dễ. Tính năng này có tên khác nhau nhưng cùng bản chất
(Memory của ChatGPT/Gemini, bộ nhớ của Claude…). Chi tiết ở bài 08.

## Khối 6. Tệp / Dự án

Duyệt thư mục và tệp trong không gian làm việc. Mỗi **thư mục / dự án** là một vùng làm việc bền
vững: agent đọc và ghi tệp trong đó, và nhiều cuộc trò chuyện gắn cùng dự án sẽ chung tệp.

Mở khối này khi bạn cần tìm lại tệp agent đã tạo hôm trước, hoặc tải tệp lên trước khi bắt đầu.
Chi tiết ở bài 05.

## Khối 7. Lịch tác vụ

Danh sách các **tác vụ định kỳ**: "mỗi sáng thứ Hai 8:30 tổng hợp tin ngành và gửi cho tôi". Ở
nhiều công cụ, bạn tạo chúng bằng cách **nói trong trò chuyện**, rồi vào khu quản lý để sửa, tạm
dừng, chạy thử, hoặc xoá. Tính năng này (Tasks / Scheduled tasks) có ở một số công cụ, chưa có ở
số khác.

Nút quan trọng nhất trong khu vực này thường là **"Chạy ngay"**. Dùng nó để kiểm xem tác vụ có
thật sự chạy, thay vì đợi tới thứ Hai mới biết là nó không chạy. Chi tiết ở bài 15.

## Khối 8. Không gian làm việc

Một số công cụ có khu vực kiểu ghi chú + bảng dữ liệu (giống Notion), nơi bạn **và** agent cùng sửa:

| Thứ | Là gì |
| --- | --- |
| **Sổ ghi chú** | Trang văn bản, có trang con và liên kết giữa các trang |
| **Bảng dữ liệu** | Bảng có kiểu cột thật: Văn bản, Số, Ngày, Lựa chọn, Liên kết, Quan hệ, Công thức |
| **Dự án và thực thể** | Gom ghi chú theo dự án; ghi lại người và tổ chức liên quan |
| **Sơ đồ** | Xem toàn bộ không gian dưới dạng sơ đồ liên kết |

Khác với kho tri thức thế nào: kho tri thức là tài liệu **để tra**, không gian là nội dung **cùng
nhau xây và cập nhật**. Không phải công cụ nào cũng có khối này. Chi tiết ở bài 14.

## Khối 9. Chế độ học

Một số AI agent có kết nối cho phép bạn chọn nguồn (một kênh chat của trình nhắn tin, một dự án
trong hệ thống công việc, tài liệu tải lên, trang web), chọn ai học (bạn hoặc nhóm của bạn), và
bấm **"Bắt đầu học"**. Agent đọc hết, rồi ghi vào bộ nhớ, tạo ghi chú được sắp xếp, và đề xuất kỹ
năng mới. Có thể đặt **lịch học** để nó tự học lại định kỳ.

Ở một chatbot thông thường không có tính năng này — bạn phải tự tóm tắt và dán nguồn vào thủ công.
Chi tiết ở bài 19.

## Khối 10. Quản trị (nếu bạn có quyền)

Ở các agent doanh nghiệp thường có khu vực dành cho quản trị viên và trưởng bộ phận:

- **Phát kỹ năng và phân quyền**: phát một kỹ năng tới đúng vai trò và nhóm, đặt mức quyền (chỉ
  dùng, dùng và đề xuất sửa, toàn quyền sửa).
- **Sơ đồ tổ chức và quyền truy cập**: nhóm, vai trò, ma trận quyền.

Nếu bạn là nhân viên thường, bạn thường vẫn xem được nhưng không sửa. Chi tiết ở bài 18 và 21.

## Cài đặt và hồ sơ

Phần Cài đặt của mỗi công cụ khác nhau, nhưng những chỗ đáng nhớ:

| Chỗ | Bạn cần vào khi |
| --- | --- |
| **Tài khoản** | Đổi tên, ngôn ngữ, múi giờ, và **hồ sơ cá nhân** (rất quan trọng, bài 08 — tương đương *Custom instructions* của ChatGPT, hồ sơ/preferences của Claude, *Saved info* của Gemini). Nhiều công cụ có công tắc tự động ghi chú |
| **Tích hợp / Kết nối** | Kết nối email (Gmail, Outlook…), hệ thống công việc (Jira, Asana, Trello…), trình nhắn tin (Slack, Mattermost, Teams…). Kiểm ở đây trước khi phàn nàn "nó không đọc được email của tôi" |
| **Mô hình** | Xem bạn được dùng những mô hình nào |
| **Bảo mật & dữ liệu** | Xem dữ liệu được xử lý ở đâu, có dùng để huấn luyện mô hình không, nhật ký kiểm toán |
| **Bộ nhớ** | Danh sách những gì agent nhớ về bạn, có nút "Quên" |
| **Mức sử dụng** | Lượng bạn đã dùng theo mô hình, theo thời gian |

## Bộ chọn mô hình: chọn cái nào

Nhiều công cụ cho bạn chọn giữa **một mô hình nhanh** và **một mô hình mạnh (thông minh) hơn**.
Ví dụ trung lập: các mức GPT của ChatGPT, các mức Claude, hay Gemini Flash so với Pro. Nguyên tắc
chung không phụ thuộc thương hiệu:

| Loại mô hình | Chọn khi | Đánh đổi |
| --- | --- | --- |
| **Tự động / mặc định** (nếu công cụ có) | Gần như mọi việc; công cụ tự chọn giúp bạn | Không có; đây là lựa chọn an toàn nhất |
| **Mô hình mạnh hơn** | Tài liệu dài có bố cục, nghiên cứu sâu, kết quả phải chỉn chu | Chậm hơn, đôi khi tốn hạn mức hơn |
| **Mô hình nhanh** | Trò chuyện, tra cứu nhanh, việc hằng ngày | Kém sâu hơn với việc phức tạp |

Nếu một mô hình bị khóa hoặc ghi "không dùng được": thường là gói của bạn chưa mở, hoặc (với công
cụ công ty) quản trị viên chưa bật. Cứ dùng mặc định và nhờ mở sau.

Lời khuyên thực dụng: **để mặc định và quên bộ chọn này đi.** Chỉ chuyển sang mô hình mạnh hơn khi
bạn thấy một tài liệu quan trọng ra kết quả chưa đủ chất.

## Bảng tra: cần gì thì mở đâu

Dán bảng này lên chỗ dễ thấy trong tuần đầu. Cột phải là *loại khối chức năng*, không phải tên nút
của riêng công cụ nào — bạn tự ánh xạ sang tên trên công cụ mình.

| Bạn muốn | Mở khối |
| --- | --- |
| Giao một việc mới | Cuộc trò chuyện mới |
| Biết hôm nay có gì | Trang tổng quan (nếu công cụ có) |
| Agent trả lời sai chuyện nội bộ công ty | Kho tri thức (tải tài liệu lên) |
| Phải giải thích lại vai trò của mình mỗi ngày | Hồ sơ cá nhân, và Bộ nhớ |
| Muốn nó luôn làm theo cách của công ty mình | Kỹ năng |
| Nó không đọc được email hoặc hệ thống công việc của bạn | Cài đặt → Tích hợp |
| Tìm lại tệp hôm qua nó tạo | Tệp / Dự án, hoặc khu "sản phẩm/tệp kết quả" trong cuộc trò chuyện cũ |
| Muốn việc gì tự chạy mỗi tuần | Lịch tác vụ (nếu công cụ có) |
| Cần một bảng theo dõi thay cho Excel rời | Không gian làm việc → Bảng dữ liệu (nếu công cụ có) |
| Muốn agent hiểu cả lịch sử một kênh chat | Chế độ học (nếu công cụ có), hoặc tự dán nội dung vào |
| Muốn chia sẻ cách làm của mình cho đồng nghiệp | Kỹ năng, rồi khu phát kỹ năng / phân quyền |
| Xem mình dùng nhiều tới đâu | Cài đặt → Mức sử dụng, hoặc trang thống kê |

## Thực hành

**Bài tập đi bộ, 15 phút.** Mở lần lượt từng khối trên công cụ của bạn, không cần làm gì, chỉ ghi
lại. Nếu công cụ của bạn thiếu một khối nào đó, ghi "không có" — đó cũng là thông tin quý:

1. **Tích hợp / Kết nối**: công cụ của bạn đã kết nối những gì? Cái nào ghi "Đã kết nối", cái nào
   chưa? Ghi ra giấy. Đây là thông tin quan trọng nhất của cả bài: nó cho biết agent của bạn hiện
   **làm được** những gì.
2. **Mô hình**: bạn được chọn giữa những mô hình nào?
3. **Kho tri thức / Dự án**: đã có kho hoặc dự án nào chưa? Ai tạo?
4. **Kỹ năng**: có kỹ năng/Project/GPT dựng sẵn nào không? Đọc tên vài cái, đoán chúng làm gì.
5. **Bộ nhớ**: nó đã nhớ gì về bạn? Nếu trống, bình thường, bạn mới dùng.
6. **Lịch tác vụ**: công cụ có tính năng này không? Có tác vụ định kỳ nào chưa?

Rồi hỏi chính agent một câu để nó tự khai:

```
Liệt kê giúp tôi: những hệ thống nào tôi đã kết nối, những kho tri thức nào tôi truy cập được,
và những kỹ năng nào đang bật cho tôi. Trình bày thành 3 danh sách ngắn.
```

So kết quả nó nói với những gì bạn vừa ghi. Nếu lệch, tin phần bạn tự xem trong Cài đặt hơn.

## Bài tập

**Thời gian: 30 phút.**

1. Làm hết "Bài tập đi bộ" 6 mục ở trên, ghi kết quả ra giấy hoặc một ghi chú.
2. Điền bảng sau cho chính bạn:

   | Câu hỏi | Trả lời của bạn |
   | --- | --- |
   | Công cụ của tôi đã kết nối hệ thống nào | |
   | Tôi được chọn giữa những mô hình nào | |
   | Đã có kho tri thức / dự án nào tôi truy cập được | |
   | Ba khối tôi sẽ dùng nhiều nhất | |
   | Một khối công cụ của tôi không có, hoặc tôi chưa hiểu để làm gì | |

3. Dùng bảng tra "cần gì thì mở đâu", tra thử **ba** nhu cầu thật của bạn tuần này, và ghi ra bạn
   sẽ mở khối nào (rồi tìm nó trên công cụ của mình).

**Tiêu chí đạt:** bạn trả lời được câu "hiện tại agent của tôi đọc được những hệ thống nào" mà
không cần mở lại ứng dụng.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| "Nó bảo không đọc được email của tôi" | Chưa kết nối email ở Cài đặt → Tích hợp, hoặc công cụ không có tính năng này | Kết nối nếu có; agent nói thẳng là chưa có quyền chứ không bịa, đó là hành vi đúng |
| Cuộc trò chuyện càng dài càng lệch hướng | Nhồi nhiều việc khác nhau vào một cuộc trò chuyện | Một việc, một cuộc trò chuyện |
| Không tìm thấy kho tri thức, bộ nhớ, kỹ năng | Chúng nằm trong menu chức năng / trang tổng quan, không ở màn hình chat chính | Tìm biểu tượng menu hoặc trang cài đặt của công cụ |
| Bản tin hằng ngày tới sai giờ | Múi giờ trong Cài đặt sai | Đặt lại `Asia/Ho_Chi_Minh` |
| Vào khu phát kỹ năng / phân quyền thì bị chặn | Bạn không phải quản trị viên | Bình thường. Nhờ quản trị viên nếu cần phát kỹ năng cho nhóm |

## Tự kiểm tra

1. Kho tri thức và không gian làm việc khác nhau ở đâu?
2. Bộ nhớ và kỹ năng khác nhau ở đâu? (gợi ý: dữ kiện và quy trình)
3. Bạn kiểm "agent hiện đọc được hệ thống nào của tôi" ở đâu?
4. Bạn tạo một tác vụ định kỳ bằng cách nào, và quản lý nó ở đâu?
5. Khi nào bạn nên chuyển bộ chọn mô hình khỏi mặc định?

## Mang về

- 80% thời gian ở khung trò chuyện, nhưng 80% chất lượng đến từ những khối khác: kho tri thức,
  bộ nhớ, kỹ năng.
- Một việc, một cuộc trò chuyện.
- **Cài đặt → Tích hợp** là chỗ đầu tiên phải kiểm khi agent "không làm được" việc gì.
- Đừng học thuộc menu của một sản phẩm; nhớ các khối chức năng để làm gì, rồi tìm chúng trên công
  cụ của bạn.

## Bài tiếp theo

[Bài 03. Cách ra yêu cầu cho ra kết quả dùng được](../03-cach-ra-yeu-cau/README.md)
