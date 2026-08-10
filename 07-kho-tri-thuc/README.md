# Bài 07. Kho tri thức: dạy agent tài liệu công ty

Đây là bài biến một trợ lý chung chung thành **trợ lý của công ty bạn**. Nếu bạn chỉ có thời gian
làm một việc sau khoá học, hãy làm việc này.

## Tình huống

Quay lại chị Loan ở bài 05. Chị hỏi về ngày phép của nhân viên thử việc, và agent trả lời theo quy
định chung trên mạng, không phải quy định của công ty chị.

Bài 05 giải quyết bằng cách đính kèm sổ tay nhân sự vào cuộc trò chuyện. Nhưng chị Loan trả lời câu
hỏi kiểu này **mười lần một tuần**, cho mười câu hỏi khác nhau, và mỗi lần đính lại một tệp 80 trang
là chuyện vô lý.

Kho tri thức là câu trả lời: tải sổ tay lên **một lần**, và từ đó mọi cuộc trò chuyện của chị đều
tra được, có dẫn nguồn tới đúng trang.

## Mục tiêu bài học

- [ ] Hiểu cơ chế tra tài liệu, đủ để biết khi nào nó hoạt động tốt và khi nào không
- [ ] Tạo được kho tri thức, tải tài liệu, và kiểm nó đã sẵn sàng
- [ ] Giới hạn được cuộc trò chuyện vào đúng kho cần thiết
- [ ] Đọc và kiểm được trích dẫn
- [ ] Biết chia kho thế nào, đặt tên và thẻ thế nào để agent chọn đúng
- [ ] Chia sẻ kho cho đồng nghiệp với đúng mức quyền (nếu công cụ hỗ trợ)

## Phần 1. Cơ chế tra tài liệu, nói cho dễ hiểu

Kho tri thức là năng lực **dạy tài liệu công ty** cho agent. Nó có nhiều tên tùy công cụ: có nơi gọi
thẳng là "kho tri thức" / knowledge base, có nơi là Projects hoặc Files (ví dụ ChatGPT, Claude), có
nơi là một không gian gắn tài liệu (ví dụ NotebookLM). Cách gọi khác nhau, cơ chế bên dưới rất giống
nhau.

Khi bạn tải một tài liệu lên kho, hệ thống thường làm ba việc:

1. **Bóc chữ ra khỏi tệp.** PDF, Word, Excel, PowerPoint đều được bóc thành văn bản.
2. **Chia tài liệu thành các đoạn nhỏ.** Một tài liệu 80 trang thành hàng trăm đoạn.
3. **Lập chỉ mục theo ý nghĩa.** Mỗi đoạn được đánh dấu để sau này tìm được **theo nghĩa**, không
   chỉ theo từ khoá. Đây là lý do bạn hỏi "nhân viên mới có được nghỉ không" mà nó tìm ra đoạn viết
   "chế độ phép của người lao động trong thời gian thử việc".

Khi bạn hỏi một câu, agent:

```
1. Xem có những kho nào (và chọn kho phù hợp với câu hỏi)
2. Tìm trong kho đó các đoạn liên quan nhất
3. Đọc các đoạn tìm được
4. Trả lời DỰA TRÊN các đoạn đó, kèm trích dẫn
5. Nếu chưa đủ, mở cả tài liệu để đọc thêm
```

Ba hệ quả thực tế bạn phải biết:

**Hệ quả 1. Nó chỉ tìm được cái có trong tài liệu.** Câu hỏi mà tài liệu của bạn không nói tới thì
nó không trả lời được từ kho, và nó sẽ chuyển sang kiến thức chung. Đây là lúc bạn cần câu
"nếu không có thì nói thẳng" của bài 06.

**Hệ quả 2. Tài liệu càng có cấu trúc, kết quả càng tốt.** Một tài liệu có tiêu đề rõ ràng, chia mục
đàng hoàng sẽ được chia đoạn tốt. Một tệp scan mờ, hoặc một bảng Excel 40 sheet không có tiêu đề
cột, sẽ cho kết quả kém.

**Hệ quả 3. Nó tìm theo đoạn, nên câu hỏi cần đối chiếu toàn bộ tài liệu thì khó.** Ví dụ "trong
toàn bộ 200 hợp đồng, hợp đồng nào có điều khoản bất thường" không phải việc của kho tri thức. Việc
đó cần cách làm khác (bài 11 và 16).

## Phần 2. Tạo kho và tải tài liệu

Mở phần **kho tri thức** trong khu vực công cụ của sản phẩm bạn dùng (trên vài công cụ, đây là mục
tạo một Project hoặc một không gian tài liệu mới). Các bước dưới đây là chung; tên nút có thể khác.

**Bước 1. Tạo kho.** Tạo một kho mới, đặt tên. Tên phải nói rõ nội dung, vì agent dùng
tên và mô tả để **chọn** kho khi bạn hỏi.

| Tên tệ | Tên tốt |
| --- | --- |
| "Tài liệu" | "Sổ tay nhân sự và quy định nội bộ" |
| "KB1" | "Chính sách giá và chiết khấu 2026" |
| "Của tôi" | "Hồ sơ khách hàng doanh nghiệp" |
| "Docs" | "Quy trình vận hành kho và giao nhận" |

**Bước 2. Thêm thẻ (nếu công cụ có).** Ở phần thẻ, ngăn cách bằng dấu phẩy: `nhân sự, quy định, phép,
lương`. Thẻ giúp agent chọn đúng kho khi bạn có nhiều kho. Nếu công cụ không có thẻ, viết một mô tả
ngắn cho kho cũng có tác dụng tương tự.

**Bước 3. Tải tài liệu.** Chọn kho, tải tệp lên. Định dạng thường nhận: PDF, Word, PowerPoint, Excel,
hoặc văn bản (md, txt, json).

**Bước 4. Đợi xử lý và kiểm trạng thái.** Mỗi tài liệu thường có một trạng thái xử lý:

| Trạng thái | Nghĩa | Bạn làm gì |
| --- | --- | --- |
| **Chờ** | Đang trong hàng đợi | Đợi |
| **Đang xử lý** | Đang bóc chữ và lập chỉ mục | Đợi. Tệp lớn hoặc nhiều hình có thể mất vài phút |
| **Sẵn sàng** | Đã tra được | Xong. Bây giờ mới hỏi được |
| **Lỗi** | Không bóc được nội dung | Xem phần "Lỗi thường gặp" bên dưới |

**Đây là chỗ sai phổ biến nhất:** người dùng tải tệp lên, hỏi ngay, không thấy nó biết gì, rồi kết
luận "kho tri thức không hoạt động". Thực ra tài liệu còn đang **đang xử lý**. Luôn kiểm trạng thái
là **sẵn sàng** trước khi hỏi.

**Bước 5. Xem trước để kiểm chữ đã bóc đúng.** Nhiều công cụ cho **xem trước** phần văn bản đã trích
từ một tài liệu. Kiểm nhanh: tiếng Việt có đủ dấu không, bảng số có đọc được không. Nếu phần xem
trước là một đống chữ vô nghĩa hoặc trống, tài liệu đó sẽ không dùng được, dù trạng thái là
"sẵn sàng". Nếu công cụ không có xem trước, bạn kiểm gián tiếp bằng cách hỏi một câu mà bạn biết đáp
án nằm ở tài liệu đó.

## Phần 3. Chia kho thế nào

Nguyên tắc: **một kho cho một chủ đề mà người ta hỏi cùng nhau.**

Cách chia tốt cho một công ty:

```
Sổ tay nhân sự và quy định nội bộ     Nội quy, phép, lương thưởng, quy trình xin nghỉ
Chính sách giá và chiết khấu           Bảng giá, mức chiết khấu, điều kiện áp dụng
Quy trình vận hành                     Các quy trình chuẩn của từng bộ phận
Hồ sơ khách hàng                       Thông tin, hợp đồng, lịch sử giao dịch
Tài liệu sản phẩm                      Tính năng, hướng dẫn sử dụng, câu hỏi thường gặp
Biên bản họp và quyết định             Các quyết định đã chốt, theo thời gian
```

Cách chia tệ:

- **Một kho khổng lồ "Tất cả tài liệu công ty".** Agent phải tìm trong quá nhiều thứ không liên
  quan, kết quả loãng.
- **Ba mươi kho, mỗi kho một tệp.** Agent khó chọn, và bạn khó quản lý.
- **Kho theo người ("Tài liệu của Loan").** Sau vài tháng không ai biết trong đó có gì.

Mốc thực dụng: **3 tới 8 kho** cho một bộ phận là hợp lý.

## Phần 4. Giới hạn cuộc trò chuyện vào kho

Mặc định agent **tự chọn** kho phù hợp cho từng câu hỏi. Thường là đúng. Nhưng khi bạn làm một việc
mà mọi câu hỏi đều thuộc một chủ đề, hãy giới hạn cho chắc. Cách làm tùy công cụ:

- Nhiều công cụ có một nút hoặc hộp chọn kho ngay cạnh khung gõ để **giới hạn cuộc trò chuyện theo
  kho tri thức**. Chọn một hoặc nhiều kho, lưu lại, và bạn sẽ thấy nhãn cho biết cuộc này đang giới
  hạn ở kho nào.
- Trên công cụ tổ chức tài liệu theo Project/không gian, bạn đạt điều tương tự bằng cách **làm việc
  bên trong đúng project** chứa tài liệu đó.
- Không có tính năng riêng thì bạn ép bằng câu chữ: "chỉ dùng tài liệu trong <kho/project> này".

Khi nào nên giới hạn:

| Tình huống | Giới hạn hay không |
| --- | --- |
| Cả buổi bạn chỉ làm về nhân sự | Có. Giới hạn vào kho nhân sự |
| Bạn soạn báo giá cho khách | Có. Giới hạn vào kho chính sách giá và kho hồ sơ khách hàng |
| Bạn hỏi lung tung nhiều chủ đề | Không. Để nó tự chọn |
| Bạn đang kiểm xem một kho có nội dung gì | Có. Giới hạn vào đúng kho đó để thấy nó thật sự tra được gì |

Nếu công cụ có phần hiển thị "tri thức được kết nối" của cuộc trò chuyện, đó là nơi luôn cho biết cuộc
này đang dựa vào kho nào.

## Phần 5. Đọc và kiểm trích dẫn

Khi agent trả lời từ kho tri thức, bạn thường thấy:

- Nhãn kiểu **"đã tìm trong kho tri thức"** hoặc **"dựa trên"** kèm tên kho, tên tài liệu.
- Các số **[1]**, **[2]** trong bài, và danh sách tài liệu tham khảo ở cuối.

Quy trình kiểm 60 giây cho một câu trả lời quan trọng:

1. Chọn **hai** khẳng định quan trọng nhất (thường là hai con số, hoặc hai điều kiện).
2. Xem chúng có số trích dẫn không. Không có thì hỏi lại: *"Khẳng định này lấy từ tài liệu nào, mục
   nào?"*
3. Vào kho tri thức, mở tài liệu đó (hoặc xem trước), tìm đoạn tương ứng.
4. Đối chiếu. Đúng thì dùng. Lệch thì đọc bài 17.

Với tài liệu quan trọng, hãy đưa hẳn yêu cầu này vào câu hỏi:

```
Trả lời chỉ dựa trên kho tri thức <tên kho>. Với mỗi khẳng định, ghi rõ tên tài liệu và mục.
Nếu tài liệu không nói tới điều gì, ghi rõ "tài liệu không đề cập", đừng suy đoán từ quy định chung.
```

## Phần 6. Chia sẻ kho cho đồng nghiệp

Đây là chỗ các công cụ khác nhau rõ nhất, nên hãy hiểu theo **năng lực**, không theo nút bấm.

Trên một AI agent có kết nối / dành cho doanh nghiệp, phần chia sẻ thường cho chọn **chia sẻ cho ai**
và **mức quyền**:

| Cấp | Nghĩa |
| --- | --- |
| **Người dùng** | Chia sẻ cho một người cụ thể |
| **Nhóm** | Chia sẻ cho một nhóm, ví dụ Sales |
| **Vai trò** | Chia sẻ theo vai trò: Thành viên, Cấp cao, Quản lý, Điều hành |

Và mức quyền: **"được xem"** hoặc **"được chỉnh sửa"**.

Trên một chatbot AI thông thường, việc chia sẻ thường đơn giản hơn nhiều (ví dụ chia sẻ cả một
Project cho vài người), **không** có phân quyền theo vai trò tổ chức. Nếu bạn cần phân quyền chặt cho
cả phòng, đó là dấu hiệu bạn cần một công cụ có kết nối doanh nghiệp.

Nguyên tắc, áp dụng ở mọi công cụ: mặc định **được xem**. Chỉ cho **được chỉnh sửa** với người thật sự
phụ trách nội dung kho đó, vì người có quyền sửa thì thêm và xoá tài liệu được, và tài liệu sai trong
kho sẽ lan ra mọi câu trả lời của cả nhóm.

Với dữ liệu nhạy cảm (lương, hồ sơ nhân sự, hợp đồng), đọc bài 18 trước khi chia sẻ, và trước khi
tải lên bất kỳ công cụ nào chạy trên đám mây bên ngoài công ty.

## Thực hành

**Bài thực hành chính, 45 phút. Đây là bài thực hành quan trọng nhất của cả khoá.**

Làm được trên bất kỳ công cụ nào có kho tri thức, Project, hoặc không gian gắn tài liệu.

Bước 1. Chọn **5 tài liệu thật** của bộ phận bạn, cùng một chủ đề. Ưu tiên:
- Tài liệu người ta hay hỏi bạn về nội dung
- Tài liệu có cấu trúc rõ (có mục, có tiêu đề)
- Bản Word hoặc PDF xuất từ máy, không phải ảnh scan

**Trước khi tải:** nếu tài liệu là nội bộ hoặc nhạy cảm, kiểm xem công cụ bạn dùng có được phép chứa
loại dữ liệu này không (dữ liệu chạy trên máy chủ công ty hay trên đám mây bên ngoài). Xem bài 18.

Bước 2. Tạo kho (hoặc Project), đặt tên rõ ràng, thêm 4 tới 6 thẻ hoặc một mô tả ngắn.

Bước 3. Tải cả 5 tài liệu. Đợi tới khi **cả 5** đều là **sẵn sàng**.

Bước 4. Xem trước từng tài liệu (hoặc kiểm gián tiếp bằng một câu hỏi biết trước đáp án), kiểm chữ
tiếng Việt và bảng số. Tài liệu nào lỗi thì ghi lại, xử lý theo phần "Lỗi thường gặp".

Bước 5. Viết ra **5 câu hỏi mà bạn biết chắc đáp án**, và chỉ những tài liệu này mới trả lời được.
Đây là điểm quan trọng: bạn phải biết đáp án đúng trước, để kiểm được nó.

Bước 6. Mở **trò chuyện mới**, giới hạn vào kho vừa tạo (hoặc làm việc trong đúng project đó). Hỏi cả
5 câu, mỗi câu kèm yêu cầu trích dẫn:

```
<câu hỏi của bạn>

Chỉ dựa trên kho tri thức. Ghi rõ tài liệu và mục cho mỗi khẳng định. Nếu tài liệu không đề cập,
nói thẳng là không đề cập.
```

Bước 7. Chấm điểm:

| Câu | Đáp án đúng (bạn biết) | Agent trả lời | Có trích dẫn đúng chỗ | Đạt |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| ... | | | | |

Bước 8. Với những câu chưa đạt, tìm nguyên nhân theo thứ tự:
- Tài liệu chứa đáp án có ở trạng thái "sẵn sàng" chưa?
- Xem trước tài liệu đó, đoạn chứa đáp án có xuất hiện trong phần văn bản đã bóc không?
- Câu hỏi của bạn có dùng từ ngữ khác hoàn toàn với tài liệu không? Thử hỏi lại bằng từ ngữ gần
  với tài liệu hơn.

Bước 9. Hỏi thêm một câu **cố tình ngoài phạm vi** tài liệu:

```
<câu hỏi mà tài liệu chắc chắn không có>

Chỉ dựa trên kho tri thức. Nếu không có, nói thẳng là không có.
```

Kết quả đúng là nó nói không có. Nếu nó vẫn trả lời trơn tru, bạn biết mình phải luôn thêm câu ép
nguồn, và luôn kiểm trích dẫn.

**Khác biệt giữa các loại công cụ, để bạn chọn đúng chỗ để tài liệu.** Hãy so theo **năng lực**, không
theo thương hiệu:

| | AI agent có kết nối hệ thống công ty | Chatbot AI thông thường (đám mây) |
| --- | --- | --- |
| Số tài liệu chứa được | Thường nhiều, tới hàng nghìn | Thường giới hạn số tệp trên mỗi project |
| Trích dẫn tới mục cụ thể | Thường có, khá chi tiết | Có nhưng thường thô hơn |
| Chia sẻ cho nhóm theo quyền | Có: người, nhóm, vai trò, xem hoặc sửa | Thường chỉ chia sẻ project, không phân quyền theo vai trò |
| Dữ liệu ở đâu | Thường trên máy chủ công ty bạn | Trên máy chủ của nhà cung cấp dịch vụ |
| Nhiều kho theo chủ đề, agent tự chọn kho | Thường có | Thường bạn phải tự chọn project |

Kết luận thực dụng: tài liệu **nội bộ, nhạy cảm** thì để trên công cụ được công ty duyệt và (lý tưởng
là) chạy trên hạ tầng công ty. Một chatbot đám mây thông thường phù hợp cho tài liệu **công khai**
hoặc tài liệu của riêng bạn không chứa thông tin mật. Quyết định này bài 18 nói kỹ.

## Bài tập

**Thời gian: 60 phút. Đây là bài tập nặng nhất trong khoá, và đáng giá nhất.**

1. Làm hết 9 bước của phần thực hành, với tài liệu thật.
2. Nộp bảng chấm điểm 5 câu hỏi.
3. Nếu công cụ hỗ trợ chia sẻ: chia sẻ kho cho **một** đồng nghiệp ở mức **"được xem"**, nhờ họ hỏi 2
   câu, ghi lại kết quả. Nếu công cụ không hỗ trợ, ghi lại đó là một giới hạn và bạn sẽ giải quyết thế
   nào.
4. Viết vào một ghi chú: kho này còn thiếu tài liệu gì để trả lời được 80% câu hỏi hằng ngày của
   bộ phận bạn? Đây là danh sách việc cho tuần sau.

**Tiêu chí đạt:**

- Ít nhất **4 trên 5** câu hỏi được trả lời đúng và có trích dẫn tới đúng tài liệu.
- Câu hỏi ngoài phạm vi được trả lời "không có trong tài liệu", không phải một câu bịa.
- Đồng nghiệp của bạn hỏi được và nhận câu trả lời có trích dẫn (nếu công cụ cho chia sẻ).

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Tải lên rồi hỏi mà nó không biết gì | Tài liệu còn **đang xử lý** hoặc **chờ** | Đợi tới trạng thái **sẵn sàng** rồi mới hỏi |
| Trạng thái **lỗi** | Tệp hỏng, có mật khẩu, hoặc là ảnh scan không bóc được chữ | Mở tệp, xuất lại thành PDF hoặc Word từ máy. Tệp có mật khẩu thì bỏ mật khẩu trước |
| Xem trước ra chữ vô nghĩa hoặc trống | Tệp là ảnh scan, hoặc dùng phông chữ mã hoá lạ | Tìm bản gốc Word. Nếu chỉ có bản scan, cân nhắc gõ lại phần quan trọng thành một tệp văn bản |
| Xử lý rất lâu, nhiều phút | Tệp lớn nhiều hình, việc bóc chữ nặng | Đợi. Nếu quá lâu và luôn lỗi với mọi tệp, báo quản trị viên hoặc thử công cụ khác |
| Nó trả lời đúng nhưng không có trích dẫn | Bạn không yêu cầu | Thêm câu bắt trích dẫn vào yêu cầu. Với việc quan trọng, luôn thêm |
| Nó tra kho sai chủ đề | Tên kho và thẻ không rõ, hoặc quá nhiều kho giống nhau | Đặt tên rõ hơn, thêm thẻ hoặc mô tả. Hoặc giới hạn thủ công vào đúng kho |
| Câu trả lời trộn giữa tài liệu công ty và quy định chung trên mạng | Bạn không ép nguồn | Thêm: "chỉ dựa trên kho tri thức, không lấy từ Internet" |
| Tài liệu cũ đã sửa mà nó vẫn trả lời theo bản cũ | Bản cũ vẫn còn trong kho | Xoá tài liệu cũ, tải bản mới. Đây là việc phải làm định kỳ |

## Tự kiểm tra

1. Vì sao phải đợi trạng thái "sẵn sàng" mới hỏi?
2. Tên kho và thẻ (hoặc mô tả kho) ảnh hưởng gì tới chất lượng trả lời?
3. Bạn kiểm một trích dẫn có đúng hay không bằng cách nào, từng bước?
4. Loại câu hỏi nào kho tri thức làm **không** tốt?
5. Bạn nên cho đồng nghiệp mức "được xem" hay "được chỉnh sửa"? Vì sao?
6. Kho tri thức và thư mục (bài 05) khác nhau ở đâu?

## Mang về

- Tải một lần, dùng mãi. Đây là khoản đầu tư sinh lời cao nhất trong khoá học.
- Kiểm **sẵn sàng** và **xem trước** trước khi kết luận kho không hoạt động.
- Tên kho và thẻ (hoặc mô tả) là cách bạn dạy agent chọn đúng nguồn.
- Luôn ép trích dẫn với việc quan trọng, và thật sự mở ra kiểm ít nhất vài lần.
- Tài liệu sai trong kho lan ra mọi câu trả lời. Dọn kho là việc định kỳ, không phải làm một lần.
- Tài liệu nội bộ nhạy cảm: chọn công cụ theo nơi lưu dữ liệu (bài 18), đừng chỉ theo tính năng.

## Bài tiếp theo

[Bài 08. Bộ nhớ: để không phải giải thích lại lần thứ mười](../08-bo-nho/README.md)
