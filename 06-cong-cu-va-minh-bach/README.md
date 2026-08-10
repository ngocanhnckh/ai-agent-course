# Bài 06. Agent dùng công cụ, và cách bạn kiểm tra nó

Đây là bài làm bạn từ "người dùng tin tưởng mù quáng" thành "người dùng kiểm được".

AI agent làm việc bằng **công cụ**: nó tra web, đọc tệp, mở hộp thư, tra kho tri thức, tạo tệp. Bạn
không phải chọn công cụ, nhưng bạn **phải biết nó đã dùng cái gì**, nếu không bạn không có cách nào
biết một con số là thật hay là nó đoán.

## Tình huống

Bạn nhờ: *"Cho tôi biết tình hình dự án Minh Long tuần này."*

Agent trả về một bản tóm tắt rất mạch lạc, có tiến độ, có rủi ro, có tên người. Nghe hoàn toàn hợp lý.

Câu hỏi duy nhất bạn cần đặt: **nó lấy những thông tin đó ở đâu?**

Có ba khả năng:
1. Nó đã đọc dữ liệu công việc và tin nhắn thật của bạn. Bản tóm tắt đáng tin.
2. Nó đọc được một phần, phần còn lại nó suy diễn. Nửa đáng tin.
3. Nó không truy cập được gì và viết ra một bản nghe hợp lý. Vô giá trị, và nguy hiểm vì bạn sẽ tin.

Bài này dạy bạn phân biệt ba trường hợp đó trong 20 giây, trên bất kỳ công cụ AI nào.

## Mục tiêu bài học

- [ ] Biết agent có những nhóm công cụ nào
- [ ] Đọc được phần **xem lại các bước** (nhật ký hành động) mà nhiều công cụ đều có
- [ ] Dịch được các dòng trạng thái thân thiện sang "nó đang thật sự làm gì"
- [ ] Ép được agent dùng đúng nguồn bạn muốn
- [ ] Biết dừng agent giữa lúc nó đi sai hướng

## Phần 1. Các nhóm công cụ

Bạn không cần nhớ tên kỹ thuật. Chỉ cần biết có những nhóm này, để bạn biết mình **được phép nhờ gì**.
Một điểm quan trọng ngay từ đầu: **năng lực của agent phụ thuộc vào việc nó được kết nối tới đâu.** Một
chatbot AI thông thường (loại trên đám mây, dùng qua trình duyệt) thường chỉ có web và xử lý tệp bạn
đính kèm. Một AI agent **có kết nối vào hệ thống công ty** (email, trình quản lý công việc, kho tài
liệu) làm được nhiều hơn hẳn.

| Nhóm | Agent làm được gì | Điều kiện |
| --- | --- | --- |
| **Web** | Tìm trên mạng, đọc nội dung một trang cụ thể | Hầu hết công cụ đều có |
| **Tệp** | Đọc, viết, sửa tệp trong thư mục làm việc; tìm tệp | Có ở công cụ cho làm việc với tệp |
| **Kho tri thức** | Xem có những kho nào, tìm trong kho, mở cả tài liệu | Cần đã tạo kho (bài 07) |
| **Bảng nhiệm vụ** | Xem việc của bạn, thêm việc, đổi trạng thái, hạn, ưu tiên | Cần công cụ có phần quản lý việc |
| **Email** | Đọc hộp thư, tìm thư, đọc một thư; gửi thư | Cần kết nối email (Gmail, Outlook…) |
| **Tin nhắn** | Đọc hộp tin, đọc một kênh, gửi tin nhắn hoặc tin riêng | Cần kết nối trình nhắn tin (Slack, Mattermost, Teams…) |
| **Công việc, dự án** | Đọc và cập nhật đầu việc trong trình quản lý dự án | Cần kết nối trình quản lý công việc (Jira, Asana, Trello…) |
| **Ghi chú và bảng** | Tạo, sửa trang ghi chú và cơ sở dữ liệu trong không gian làm việc | Cần công cụ có phần không gian làm việc |
| **Lịch tác vụ** | Đặt lời nhắc và tác vụ định kỳ | Cần công cụ có phần lịch tác vụ |
| **Bộ nhớ** | Nhớ lại điều đã biết về bạn, ghi thêm | Cần công cụ có bộ nhớ |
| **Tài liệu và đa phương tiện** | Tạo Word, Excel, slide, PDF, website, hình ảnh, giọng đọc | Tùy công cụ |
| **Trợ lý phụ** | Giao việc cho trợ lý chuyên: làm slide, phân tích số liệu, dựng biểu đồ | Tùy công cụ |
| **Hỏi bạn** | Dừng lại đặt câu hỏi kèm nút chọn khi thiếu thông tin | Nhiều công cụ có |

Cột "Điều kiện" là chỗ quan trọng. Nếu công cụ của bạn chưa được kết nối email thì agent **không** đọc
được hộp thư của bạn, và một agent tốt sẽ nói thẳng chuyện đó chứ không bịa. Chỗ kiểm là phần cài đặt
**kết nối / tích hợp** của công cụ (tên gọi tùy sản phẩm).

## Phần 2. Đọc dòng trạng thái

Trong lúc agent làm việc, nhiều công cụ hiện các dòng trạng thái ngắn cho biết nó đang làm gì. Chúng cố
tình không hiện tên kỹ thuật. Chữ hiển thị mỗi công cụ mỗi khác, nhưng ý nghĩa gần như nhau. Đây là bảng
dịch từ *loại việc* sang *nó đang thật sự làm gì*:

| Loại việc bạn thấy báo | Nó đang thật sự làm gì | Ý nghĩa với bạn |
| --- | --- | --- |
| Đang tìm hiểu / tìm kiếm | Tìm trên web | Thông tin sẽ từ Internet, không phải nội bộ |
| Đang đọc | Đọc một trang web hoặc một tệp | Có nguồn cụ thể, kiểm được |
| Đang xem kho tri thức | Tìm trong kho tri thức | Tốt nhất: nguồn là tài liệu công ty bạn |
| Đang đọc từ kho tri thức | Mở cả một tài liệu trong kho | Nó cần nhiều hơn một đoạn trích |
| Đang liệt kê các kho | Liệt kê các kho để chọn kho phù hợp | Nó đang định hướng, chưa tra |
| Đang xem lại tin nhắn | Đọc trình nhắn tin đã kết nối | Dữ liệu thật từ chat của bạn |
| Đang xem email | Đọc email đã kết nối | Dữ liệu thật từ hộp thư |
| Đang kiểm tra công việc / dự án | Đọc đầu việc trong trình quản lý dự án | Dữ liệu thật từ dự án |
| Đang xem ghi chú | Đọc hoặc ghi trong không gian làm việc | Nó đang dùng ghi chú, bảng của bạn |
| Đang lưu vào kho tri thức | Ghi tài liệu vào kho | Nó đang **thay đổi** dữ liệu, để ý |
| Đang đặt lời nhắc | Tạo tác vụ định kỳ | Nó đang **tạo** một thứ chạy sau này, để ý |
| Đang nhớ lại thông tin | Tra bộ nhớ về bạn | Nó đang cá nhân hoá câu trả lời |
| Đang chuẩn bị tài liệu | Dựng tệp Word, PDF, slide | Sắp có một tệp kết quả |
| Đang tạo nội dung đa phương tiện | Tạo hình ảnh hoặc giọng đọc | |
| Đang chạy một đoạn mã | Tính toán, xử lý dữ liệu bằng lệnh | Thường là để tính đúng thay vì đoán |
| Đang mở một cuộc trò chuyện phụ | Mở tác vụ chuyên sâu riêng | Việc nặng, xem bài 16 |
| Đang hỏi bạn một chút | Nó thiếu thông tin và sắp hỏi | Bạn sắp thấy thẻ câu hỏi có nút chọn |
| Đang dùng một kỹ năng | Áp dụng một kỹ năng đã lưu | Xem bài 09 |
| Đang xử lý | Việc chung không phân loại | Mở nhật ký chi tiết nếu bạn cần biết rõ |

Hai loại việc bạn phải đặc biệt để ý, vì chúng **thay đổi** dữ liệu chứ không chỉ đọc: "đang lưu vào kho
tri thức" và "đang đặt lời nhắc". Nếu bạn không nhờ mà thấy chúng xuất hiện, hãy kiểm lại xem nó đã tạo
cái gì.

## Phần 3. Nhật ký "xem lại các bước"

Nhiều công cụ AI cho bạn mở một phần **xem lại các bước** (có nơi gọi là nhật ký hành động, "chi tiết",
"quá trình làm việc", hoặc phần liệt kê nguồn). Đây là công cụ kiểm tra quan trọng nhất mà bạn có. Nếu
công cụ bạn dùng không có nhật ký từng bước, bạn thay bằng danh sách nguồn/trích dẫn của nó, cộng với
việc hỏi thẳng "bạn đã dùng nguồn nào cho câu trả lời này?".

Ba câu hỏi bạn trả lời bằng nhật ký này:

**Câu 1. Nó có thật sự tra cứu không, hay chỉ tự viết?**
Nhật ký trống hoặc chỉ có "đang xử lý" nghĩa là nó chủ yếu tự viết từ kiến thức chung. Với câu hỏi
về nội bộ công ty, đây là dấu hiệu đỏ.

**Câu 2. Nó tra ở đâu?**
Nếu bạn hỏi về chính sách công ty mà nhật ký chỉ có "đang tìm hiểu" (web), nghĩa là nó đang lấy quy
định chung trên mạng, không phải quy định của công ty bạn. Đây chính là chuyện đã xảy ra với chị
Loan ở bài 05.

**Câu 3. Nó có làm gì mà bạn không nhờ không?**
Ví dụ bạn nhờ soạn nháp mà nhật ký cho thấy nó đã gửi, hoặc đã tạo một tác vụ định kỳ. Hiếm, nhưng
đây là cách bạn phát hiện.

Ngoài nhật ký, câu trả lời còn có hai dấu hiệu nguồn:

- **"Dựa trên"** hoặc **"Đã tìm trong kho tri thức"** (hoặc chữ tương tự): cho biết nó đã dùng tài liệu
  nào của bạn.
- **Số trích dẫn kiểu [1], [2]** kèm danh sách tài liệu tham khảo ở cuối: nói rõ câu nào lấy từ
  nguồn nào. Đây là thứ bạn nên **luôn** yêu cầu với báo cáo có số liệu.

## Phần 4. Ép agent dùng đúng nguồn

Agent tự chọn công cụ, và nó chọn khá tốt. Nhưng khi bạn cần chắc chắn, hãy nói rõ. Các câu mẫu này
dùng được trên mọi công cụ AI:

**Bắt dùng tài liệu nội bộ, không lấy trên mạng:**
```
Chỉ trả lời dựa trên kho tri thức <tên kho>. Nếu trong đó không có thông tin, hãy nói thẳng là
không có, đừng lấy từ Internet và đừng suy đoán.
```

**Bắt dùng web và ghi rõ nguồn:**
```
Tra trên mạng, và với mỗi thông tin ghi rõ tên trang và đường dẫn. Ưu tiên nguồn chính thức
(cơ quan nhà nước, trang chủ của tổ chức) hơn báo và blog.
```

**Bắt dùng dữ liệu thật của bạn:**
```
Đọc hộp thư và tin nhắn thật của tôi trong 7 ngày qua. Nếu không truy cập được, nói thẳng cho tôi
biết, đừng viết một bản tóm tắt suy đoán.
```

Câu **"nếu không truy cập được thì nói thẳng"** là câu quan trọng nhất trong cả bài 06. Nó chặn
đúng trường hợp tệ nhất: agent không có dữ liệu nhưng vẫn viết ra một bản nghe hợp lý. Và nó hiệu quả
trên mọi công cụ, kết nối hay không.

**Bắt ghi trích dẫn:**
```
Mọi con số và mọi khẳng định về chính sách đều phải có trích dẫn nguồn ngay tại chỗ, và liệt kê
danh sách nguồn ở cuối.
```

## Phần 5. Dừng agent giữa đường

Khi bạn thấy nó đi sai hướng, đừng ngồi chờ hết. Cách làm cụ thể tùy công cụ, nhưng nguyên tắc chung:

| Tình huống | Bạn làm gì |
| --- | --- |
| Nó đang làm và bạn thấy sai hướng | Gõ ngay một tin nhắn chỉnh hướng. Nhiều công cụ nhận tin của bạn ngay giữa lúc nó đang chạy; công cụ khác có nút **Dừng** để ngắt rồi ra lại yêu cầu |
| Bạn đã gửi tin nhắn nhưng chưa tới lượt xử lý | Hủy tin đó (nút bỏ khỏi hàng đợi / dừng), nếu công cụ có |
| Nó đã tạo ra thứ bạn không muốn (tệp, tác vụ định kỳ) | Vào khu vực tương ứng (phần tệp, phần lịch tác vụ) và xoá |
| Nó lặp lại vòng vo, không tiến triển | Mở **trò chuyện mới** với bản chuyển giao (bài 05), thường nhanh hơn là cố cứu |

## Thực hành

**Thực hành 1: đọc nhật ký của ba loại việc (15 phút).**

Chạy ba yêu cầu sau trên công cụ AI bạn đang dùng. Với mỗi cái, mở phần **xem lại các bước** (hoặc phần
nguồn/trích dẫn nếu công cụ không có nhật ký từng bước) rồi ghi ra nó đã dùng công cụ gì.

```
1. Giải thích ngắn gọn thế nào là hợp đồng khoán việc.
```
Dự đoán: nhật ký gần như trống. Nó trả lời từ kiến thức chung. Với câu hỏi kiến thức phổ thông thì
điều đó ổn.

```
2. Tra giúp tôi mức lương tối thiểu vùng đang áp dụng ở Việt Nam, kèm nguồn chính thức và ngày
hiệu lực.
```
Dự đoán: thấy dấu hiệu tìm web và đọc trang. Kiểm xem nguồn nó dẫn có phải trang chính thức.

```
3. Kiểm hộp thư và tin nhắn của tôi trong 3 ngày qua, cho tôi biết có gì cần xử lý.
Nếu bạn không truy cập được nguồn nào, nói thẳng cho tôi biết nguồn đó.
```
Dự đoán: nếu công cụ của bạn có kết nối email và tin nhắn, bạn thấy nó đọc hộp thư và trình nhắn tin.
Nếu công cụ không có kết nối đó (ví dụ một chatbot thông thường), nó nói thẳng là không truy cập được.
**Cả hai đều là kết quả đúng.** Cái sai duy nhất là nó viết một bản tóm tắt trong khi không có dữ liệu.

**Thực hành 2: thử nghiệm ép nguồn (10 phút).**

Chọn một câu hỏi về nội bộ công ty bạn (chính sách, quy trình, con số). Hỏi hai lần:

Lần 1, hỏi thường:
```
<câu hỏi của bạn>
```

Lần 2, trong **trò chuyện mới**, ép nguồn:
```
<câu hỏi của bạn>

Chỉ dựa trên tài liệu nội bộ của công ty tôi trong kho tri thức. Nếu không có, nói thẳng là không
có. Không lấy từ Internet, không suy đoán từ quy định chung.
```

So hai câu trả lời. Nếu bạn chưa có kho tri thức tài liệu nội bộ, lần 2 sẽ trả lời "không có thông tin",
và **đó là câu trả lời đúng và hữu ích hơn** lần 1. Bài 07 sẽ lấp chỗ trống đó.

**Thực hành 3: bắt trích dẫn (5 phút).**

```
Tóm tắt 5 điểm chính về <chủ đề liên quan công việc bạn>, mỗi điểm ghi trích dẫn nguồn ngay tại
chỗ theo dạng [1], [2], và liệt kê danh sách nguồn đầy đủ ở cuối.
```

Mở một trong các nguồn nó dẫn, kiểm xem nội dung có đúng như nó viết. Làm việc này ít nhất một lần
trong đời, để bạn biết mức độ tin cậy thực tế.

**Lưu ý về sự khác biệt giữa các công cụ.** Một chatbot AI thông thường thường **ít công cụ nội bộ**:
không có kho tri thức công ty, không có trình quản lý công việc, không có hộp thư của bạn (trừ khi được
cấu hình thêm). Nên với câu hỏi nội bộ, câu trả lời của nó gần như **luôn** là suy đoán, và nhật ký của
nó cũng ít chi tiết hơn (bạn thấy được nó có tìm web hay không và các liên kết nguồn, nhưng không phải
lúc nào cũng có nhật ký từng bước). Cách bù cho cả hai loại là như nhau: dùng đúng câu ép nguồn ở Phần
4. Câu "nếu không có thông tin thì nói thẳng, đừng suy đoán" nên thành thói quen của bạn.

Về nơi xem tệp kết quả: khi agent tạo tài liệu, các công cụ đặt nó ở một khu vực riêng với tên khác nhau
(ví dụ ChatGPT gọi là *Canvas*, Claude gọi là *Artifacts*, một số công cụ để trong một tab "sản phẩm /
tệp kết quả"). Cứ tìm khu vực chứa tệp là ra.

## Bài tập

**Thời gian: 30 phút.**

1. Chạy ba yêu cầu của Thực hành 1, ghi bảng:

   | Yêu cầu | Công cụ nó đã dùng (từ nhật ký) | Tôi có tin kết quả không | Vì sao |
   | --- | --- | --- | --- |

2. Làm Thực hành 2, ghi lại khác biệt giữa hai câu trả lời bằng 2 câu.
3. Làm Thực hành 3, và **thật sự mở** một nguồn nó dẫn để kiểm. Ghi: đúng, sai một phần, hay không
   tìm thấy nội dung đó trong nguồn.
4. Vào phần cài đặt kết nối / tích hợp của công cụ bạn dùng, ghi ra danh sách công cụ agent của bạn
   **hiện** dùng được, và một công cụ bạn muốn được kết nối, kèm lý do bằng một câu (để bạn có việc đi
   xin quản trị viên). Nếu công cụ bạn dùng không có phần kết nối, ghi lại điều đó như một giới hạn của
   loại công cụ này.

**Tiêu chí đạt:**

- Bạn mở được nhật ký (hoặc danh sách nguồn) và nói được agent đã dùng công cụ gì cho từng yêu cầu.
- Bạn có **một** ví dụ thật, của chính bạn, về việc câu trả lời nghe hợp lý nhưng nguồn không đủ
  vững. Đây là ví dụ bạn sẽ dùng để nhớ suốt cả năm.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Nó nói "tôi không truy cập được email của bạn" | Công cụ chưa kết nối email, hoặc là loại không hỗ trợ | Kết nối ở phần tích hợp (nếu công cụ có). Đây là hành vi **đúng**, nói thẳng tốt hơn bịa |
| Nó tra web trong khi bạn muốn tài liệu nội bộ | Chưa có kho tri thức, hoặc bạn không nói rõ | Tạo kho (bài 07), và ép nguồn theo mẫu ở Phần 4 |
| Nhật ký trống mà câu trả lời rất chi tiết | Nó viết từ kiến thức chung | Với câu hỏi nội bộ hoặc số liệu, đừng dùng kết quả này. Ép nguồn rồi hỏi lại |
| Trích dẫn có nhưng mở ra không thấy nội dung đó | Nguồn không khớp với khẳng định | Yêu cầu nó dẫn lại chính xác, hoặc bỏ khẳng định đó. Xem bài 17 |
| Nó tự tạo tác vụ định kỳ mà bạn không nhờ | Cách bạn diễn đạt nghe như một yêu cầu định kỳ | Vào phần lịch tác vụ xoá. Nói rõ "chỉ làm một lần bây giờ" |
| Nó đang làm sai hướng, bạn phải chờ hết | Bạn chưa biết là mình can thiệp được | Gõ tin nhắn chỉnh hướng ngay, hoặc dừng/hủy khỏi hàng đợi |

## Tự kiểm tra

1. Bạn kiểm "agent có thật sự tra cứu hay chỉ tự viết" bằng cách nào?
2. Dòng "đang tìm hiểu" nghĩa là nguồn ở đâu? Điều đó có phù hợp cho câu hỏi về chính sách nội bộ không?
3. Hai loại việc nào cho biết agent đang **thay đổi** dữ liệu, không chỉ đọc?
4. Viết câu ép nguồn để agent không được suy đoán khi thiếu dữ liệu.
5. Agent đang chạy sai hướng. Bạn có mấy cách can thiệp?

## Mang về

- Câu hỏi quan trọng nhất về mọi câu trả lời: **nó lấy thông tin này ở đâu?**
- Phần **xem lại các bước** (hoặc danh sách nguồn) là công cụ kiểm tra mạnh nhất bạn có. Dùng nó cho
  mọi việc quan trọng.
- Thêm câu "nếu không truy cập được thì nói thẳng, đừng suy đoán" vào các yêu cầu về dữ liệu thật.
- Năng lực của agent phụ thuộc vào việc nó được kết nối tới đâu. Kiểm phần kết nối / tích hợp trước
  khi kết luận nó kém.

## Bài tiếp theo

[Bài 07. Kho tri thức: dạy agent tài liệu công ty](../07-kho-tri-thuc/README.md)
