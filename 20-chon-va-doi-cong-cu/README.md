# Bài 20. Chọn và chuyển giữa các công cụ AI

Trong thực tế bạn sẽ dùng nhiều hơn một công cụ AI. Một bên là **AI agent có kết nối vào hệ thống công
ty** (đọc được email, tài liệu nội bộ, bảng nhiệm vụ của bạn). Bên kia là **chatbot AI công cộng trên
đám mây** — tài khoản cá nhân bạn tự mở trên ChatGPT, Claude, Gemini, Copilot… Bài này dạy bạn chọn
đúng công cụ cho đúng việc, và chuyển qua lại mà không mắc kẹt.

Bạn sẽ có những lúc không vào được agent của công ty: đi công tác, làm ở nhà mà chưa nối VPN, dùng
điện thoại cá nhân, hoặc đang làm một việc riêng không liên quan công ty. Khi đó một chatbot công cộng
là đủ cho nhiều việc.

Bài này **không** phải để so sánh xem cái nào hơn. Hai loại công cụ giải hai nhóm việc khác nhau, và
người dùng giỏi dùng cả hai đúng chỗ.

## Tình huống

Anh Nam đi công tác ba ngày, chỉ có điện thoại và mạng khách sạn, không vào được agent của công ty.
Anh cần: soạn ba email theo sau khách, chuẩn bị dàn ý cho buổi họp sáng mai, và viết lại một đoạn
thuyết minh cho dễ hiểu hơn.

Cả ba việc đó một chatbot công cộng làm được tốt, vì chúng chủ yếu là **câu chữ**.

Cái anh **không** làm được trên chatbot công cộng: kiểm hộp thư công việc, tra chính sách giá của công
ty, cập nhật bảng nhiệm vụ. Ba việc đó anh để tới khi về, vì chúng cần dữ liệu và kết nối nội bộ.

Người dùng giỏi là người biết ngay việc nào thuộc nhóm nào, không mất thời gian thử.

## Mục tiêu bài học

- [ ] Nói ngay được việc nào làm trên chatbot công cộng, việc nào cần agent có kết nối
- [ ] Thiết lập tài khoản chatbot của bạn cho đúng: hồ sơ cá nhân, bộ nhớ, dự án
- [ ] Chuyển được một kỹ năng từ agent công ty sang một chatbot công cộng
- [ ] Biết các tính năng chatbot hữu ích cho dân văn phòng
- [ ] Áp dụng đúng giới hạn bảo mật của bài 18

## Phần 1. Bảng phân việc

Đây là bảng bạn cần nhớ. Câu hỏi để phân loại: **việc này có cần dữ liệu hoặc kết nối của công ty
không?**

| Việc | Chatbot công cộng làm được không |
| --- | --- |
| Viết, sửa, rút gọn, đổi giọng một đoạn văn bạn dán vào | Được, rất tốt |
| Soạn mẫu email, mẫu thông báo, mẫu biên bản | Được |
| Dịch, kiểm chính tả, sửa cách diễn đạt | Được |
| Lên dàn ý cho một bài trình bày, một cuộc họp | Được |
| Giải thích một khái niệm, học một chủ đề mới | Được |
| Tra thông tin công khai, quy định pháp luật | Được, nhưng phải kiểm nguồn (bài 17) |
| Phân tích một tệp dữ liệu **không** có thông tin nội bộ | Được |
| Thiết kế cấu trúc bảng, thiết kế quy trình | Được, rất hữu ích |
| Phản biện lập luận của bạn | Được, rất hữu ích |
| Kiểm hộp thư, tin nhắn của bạn | **Không** (cần agent có kết nối) |
| Tra tài liệu nội bộ công ty | **Không** (cần agent có kết nối) |
| Cập nhật bảng nhiệm vụ, hệ quản lý công việc | **Không** (cần agent có kết nối) |
| Gửi email hay tin nhắn thay bạn | **Không** (cần agent có kết nối) |
| Phân tích số liệu thật của công ty | **Không**, vì lý do bảo mật (bài 18) |
| Ghi vào ghi chú và bảng dùng chung của nhóm | **Không** (cần agent có kết nối) |
| Chia sẻ kỹ năng cho cả phòng theo vai trò | **Không** (cần agent có kết nối) |

Quy tắc một dòng: **cần dữ liệu hoặc kết nối của công ty thì dùng agent có kết nối; chỉ cần câu chữ và
suy nghĩ thì một chatbot công cộng cũng xong.**

## Phần 2. Thiết lập tài khoản chatbot cho đúng

Ba việc, làm một lần, 10 phút. Tên mục khác nhau tùy công cụ, nhưng ý tưởng thì giống nhau.

**1. Hồ sơ cá nhân / hướng dẫn cho trả lời.**

Đây là bản tương ứng của **hồ sơ cá nhân** ở bài 08. Trên ChatGPT nó là *Custom instructions*, trên
Claude là hồ sơ/preferences, trên Gemini là *Saved info*. Thường có hai phần:

Phần "công cụ nên biết gì về bạn": dán phần vai trò và cách bạn làm việc từ hồ sơ của bạn, **đã bỏ hết
tên khách hàng thật, tên đồng nghiệp, và số liệu nội bộ**. Ví dụ:

```
Tôi là trưởng phòng kinh doanh của một công ty phần mềm bán cho doanh nghiệp sản xuất vừa. Tôi quản
6 nhân viên. Việc lặp lại của tôi: báo cáo bán hàng hằng tuần, soạn báo giá, viết thư theo sau khách
sau demo, chuẩn bị hồ sơ trước buổi gặp khách.
```

Phần "công cụ nên trả lời thế nào": dán phần sở thích trình bày.

```
Trả lời ngắn, đi thẳng vào việc, kết thúc bằng một bước tiếp theo cụ thể. Không dùng từ hoa mỹ, không
mở đầu vòng vo. Không dùng dấu gạch ngang dài. Nếu tôi sai thì nói thẳng là tôi sai và chỉ ra vì sao.
Nếu bạn không có dữ liệu cho một phần nào thì ghi rõ "không có dữ liệu", đừng suy đoán. Viết tiếng
Việt đủ dấu.
```

Để ý: hai câu cuối là hai câu chống sai quan trọng nhất của bài 17. Đưa vào đây thì bạn không phải gõ
lại nữa.

**2. Bộ nhớ.**

Nhiều chatbot có bộ nhớ (Memory của ChatGPT/Gemini, phần bộ nhớ của Claude). Bật hoặc tắt tuỳ bạn. Nếu
bật, vào phần quản lý bộ nhớ định kỳ để xoá những gì sai hoặc không nên có ở đó (bài 18).

**3. Kiểm soát dữ liệu.**

Tìm tuỳ chọn về việc nội dung của bạn có được dùng để cải thiện mô hình hay không. Với người dùng công
việc, thường nên tắt.

## Phần 3. Chuyển một kỹ năng sang chatbot công cộng

Bạn đã viết một kỹ năng ở bài 09. Hầu hết chatbot công cộng đều có một dạng "không gian đóng gói" để
mang kỹ năng đó sang — dưới các tên khác nhau:

- **Projects** (ChatGPT, Claude): gom hướng dẫn và tệp theo một loại việc.
- **Custom GPTs** (ChatGPT) / **Gems** (Gemini): đóng gói một loại việc thành một trợ lý riêng, chia
  sẻ được (thường cần gói trả phí).

Cách làm chung:

1. Tạo một Project (hoặc Custom GPT / Gem), đặt tên đúng loại việc.
2. Dán nội dung kỹ năng (SKILL.md) của bạn vào phần hướng dẫn.
3. Tải các bản mẫu vào, **nếu** bản mẫu không chứa dữ liệu nội bộ. Nếu chứa, hãy làm một bản mẫu đã
   xoá hết dữ liệu thật, chỉ giữ cấu trúc.
4. Mỗi lần cần việc đó, mở đúng Project/GPT/Gem và gõ một câu ngắn.

Khác biệt phải chấp nhận so với một agent có kết nối trong công ty:

| | Agent có kết nối (công ty) | Chatbot công cộng |
| --- | --- | --- |
| Agent tự chọn kỹ năng đúng việc | Có, dựa trên mô tả kỹ năng | **Không.** Bạn phải tự mở đúng Project/GPT/Gem |
| Kỹ năng được cải tiến và có xét duyệt | Có | Không, bạn tự sửa |
| Lịch sử phiên bản, khôi phục | Thường có | Thường không |
| Phát cho nhóm theo vai trò và quyền | Có | Chỉ chia sẻ liên kết |

Dòng đầu là khác biệt thực tế nhất: trên chatbot công cộng bạn phải nhớ mở đúng chỗ. Nên đừng tạo 20
Project. Ba tới năm cái cho các việc bạn làm nhiều nhất là đủ.

## Phần 4. Các tính năng chatbot hữu ích cho dân văn phòng

Tên gọi khác nhau tùy công cụ; đây là các loại tính năng đáng biết:

| Loại tính năng | Dùng để | Lưu ý |
| --- | --- | --- |
| **Dự án / không gian đóng gói** (Projects, Custom GPTs, Gems) | Gom cuộc trò chuyện và tệp theo một việc | Bản tương ứng gần nhất của "thư mục" và "kỹ năng" |
| **Trình soạn thảo tại chỗ** (Canvas của ChatGPT, Artifacts của Claude) | Sửa một văn bản dài ngay trong cửa sổ, từng đoạn | Tiện cho việc viết và sửa nhiều lượt |
| **Tác vụ định kỳ** (Tasks/Scheduled tasks ở một số công cụ) | Việc chạy định kỳ, nhắc việc | Không đọc được dữ liệu nội bộ của bạn |
| **Giọng nói** | Trò chuyện bằng giọng nói | Hữu ích khi đi đường, ghi nhanh ý tưởng |
| **Phân tích tệp** | Đọc Excel, PDF, tạo biểu đồ | Chỉ với tệp không chứa dữ liệu nội bộ |
| **Nghiên cứu sâu** | Tra một chủ đề nhiều nguồn, có báo cáo dài | Vẫn phải kiểm nguồn theo bài 17 |

Hai nhóm đáng dùng nhất cho người đi làm, theo kinh nghiệm: **dự án / không gian đóng gói** (để không
phải dán lại bối cảnh) và **trình soạn thảo tại chỗ** (để sửa văn bản dài mà không mất phần đã hài
lòng).

## Phần 5. Ba việc chatbot công cộng làm tốt hơn, thật lòng

Để công bằng, có những chỗ bạn nên chủ động chọn một chatbot công cộng — và hay nhất là chọn một công
cụ **khác** với agent bạn dùng hằng ngày:

**1. Người phản biện độc lập.** Vì nó không biết gì về công ty bạn, nó không bị ảnh hưởng bởi bộ nhớ
và kỹ năng của bạn. Đây chính là điều bạn cần khi muốn một góc nhìn ngoài:

```
Đây là lập luận của tôi (đã bỏ hết thông tin nhận dạng). Chỉ ra những chỗ nào không có bằng chứng,
những chỗ nào là suy đoán trình bày như dữ kiện, và ba câu hỏi khó nhất một người phản biện sẽ hỏi.
```

**2. Kiểm chéo một khẳng định.** Bài 17 kỹ thuật 5: hỏi cùng một câu ở hai công cụ khác nhau (ví dụ
agent của công ty và một chatbot công cộng độc lập). Hai bên cùng đáp án thì đáng tin hơn nhiều.

**3. Học một chủ đề mới từ số không.** Dạy và giải thích là chỗ nó rất mạnh, và việc này không cần dữ
liệu công ty:

```
Tôi không có nền tảng về <chủ đề>. Dạy tôi từ số không, theo 5 bước từ dễ tới khó, mỗi bước một ví dụ
thực tế trong công việc <vai trò của bạn>. Cuối mỗi bước, hỏi tôi một câu để kiểm tôi có hiểu không.
```

## Phần 6. Kỹ năng của bạn mang theo được sang mọi công cụ

Dù công ty bạn dùng ChatGPT, Gemini, Copilot, Claude, hay một agent nội bộ khác: **mọi thứ bạn học
trong khoá này vẫn đúng**. Những gì mang theo được:

- Công thức 5 thành phần của yêu cầu (bài 03)
- Cách giao việc, định nghĩa hoàn thành, mức tự chủ (bài 04)
- Nguyên tắc về ngữ cảnh, bộ nhớ, tài liệu (bài 05, 07, 08)
- Toàn bộ bài 17 về kiểm chứng
- Toàn bộ bài 18 về phân loại dữ liệu

Những gì đổi theo công cụ: tên các nút, và việc nó có nối vào hệ thống công ty bạn hay không. Đó là
hai thứ bạn tra trong tài liệu của công cụ đó, mất vài phút. Chính vì vậy, khi công ty đổi công cụ,
bạn không phải học lại từ đầu — bạn chỉ tra lại cách gọi tên.

## Thực hành

**Thực hành 1: thiết lập (10 phút).**
Làm cả ba việc ở Phần 2 trên một chatbot công cộng bạn dùng. Rồi kiểm bằng một yêu cầu thiếu bối cảnh:

```
Viết cho tôi một thư theo sau khách hàng sau buổi gặp.
```

Kết quả phải đã đúng vai trò và giọng của bạn, giống như phép thử ở bài 08.

**Thực hành 2: chuyển một kỹ năng (15 phút).**
Lấy kỹ năng bạn viết ở bài 09, tạo một Project (hoặc Custom GPT / Gem) từ nó. Giao đúng loại việc đó,
so kết quả với bản trên agent của công ty. Ghi ra ba khác biệt.

**Thực hành 3: kiểm chéo (10 phút).**
Chọn một khẳng định quan trọng trong một sản phẩm bạn đã làm ở các bài trước, loại **không chứa dữ
liệu nội bộ**. Hỏi lại trên một công cụ khác bằng câu trung tính. So hai đáp án.

**Thực hành 4: phản biện (10 phút).**
Lấy một lập luận hoặc đề xuất của bạn, **xoá hết tên riêng và số liệu nội bộ**, rồi nhờ một chatbot
công cộng phản biện theo câu ở Phần 5. Ghi lại: nó chỉ ra được điểm yếu nào mà bạn và agent của công
ty chưa thấy?

**Thực hành 5: phân việc trong một tuần (5 phút).**
Ghi ra 10 việc bạn làm tuần này, phân mỗi việc vào một trong ba nhóm:
- Chỉ làm được trên agent có kết nối
- Làm được ở cả hai
- Nên làm trên chatbot công cộng (ví dụ khi cần góc nhìn độc lập)

## Bài tập

**Thời gian: 45 phút.**

1. Làm cả 5 thực hành.
2. Nộp bảng phân việc ở Thực hành 5.
3. Nộp bảng so sánh của Thực hành 2:

   | | Trên agent có kết nối | Trên chatbot công cộng |
   | --- | --- | --- |
   | Số chữ tôi phải gõ | | |
   | Chất lượng kết quả (1 tới 5) | | |
   | Việc tôi phải làm thêm bằng tay | | |

4. Ghi lại kết quả kiểm chéo ở Thực hành 3: hai đáp án giống hay khác? Nếu khác, bạn tin cái nào và
   vì sao?
5. Viết ra **ba quy tắc riêng của bạn** về việc dùng chatbot công cộng ở công việc, dựa trên bài 18.

**Tiêu chí đạt:**

- Hồ sơ cá nhân trên chatbot công cộng đã điền và **không chứa** dữ liệu nội bộ.
- Một Project hoặc Custom GPT / Gem hoạt động, cho kết quả gần với bản trên agent của công ty.
- Bạn phân được 10 việc vào ba nhóm mà không phải suy nghĩ lâu.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Kết quả chatbot nhạt hơn agent của công ty | Chưa điền hồ sơ cá nhân, chưa có Project | Làm Phần 2 và Phần 3 |
| Nó không biết gì về công ty bạn | Đúng như thiết kế. Nó không có tài liệu nội bộ | Đừng hỏi nó chuyện nội bộ. Đó là việc của agent có kết nối |
| Bạn dán dữ liệu nội bộ vào theo phản xạ | Chưa thành thói quen phân loại | Bảng phân loại ở bài 18. Dán ở chỗ dễ thấy |
| Tiếng Việt trong tệp xuất ra bị mất dấu | Phông chữ của môi trường xử lý | Yêu cầu phông hỗ trợ tiếng Việt; hoặc nhãn tiếng Anh, nội dung tiếng Việt |
| Tạo 20 Project rồi không nhớ cái nào | Chia quá nhỏ | Giữ 3 tới 5 cái cho các việc bạn làm nhiều nhất |
| Nó luôn đồng ý với bạn | Dạng sai số 6 ở bài 17 | Đưa câu "nếu tôi sai thì nói thẳng" vào hồ sơ cá nhân |
| Bạn quên mất mình đang ở công cụ nào | Dùng song song hai bên | Việc có dữ liệu công ty thì mở agent có kết nối trước, thành thói quen |

## Tự kiểm tra

1. Câu hỏi một dòng để phân việc giữa hai loại công cụ là gì?
2. Bản tương ứng của "hồ sơ cá nhân" trên các chatbot công cộng nằm ở đâu, và bạn phải bỏ gì ra khỏi nó?
3. Bản tương ứng gần nhất của "kỹ năng" trên chatbot công cộng là gì, và thiếu điều gì so với agent có
   kết nối?
4. Ba việc một chatbot công cộng làm tốt hơn hoặc phù hợp hơn?
5. Nếu công ty bạn đổi sang một công cụ AI khác, những gì trong khoá này bạn mang theo được?

## Mang về

- Cần dữ liệu công ty thì dùng agent có kết nối. Chỉ cần câu chữ và suy nghĩ thì chatbot công cộng
  cũng xong.
- Điền hồ sơ cá nhân một lần, bỏ hết dữ liệu nội bộ ra khỏi nó.
- Một chatbot công cộng độc lập là người phản biện tốt, đúng vì nó không biết gì về công ty bạn.
- Kỹ năng viết yêu cầu và kỹ năng kiểm chứng mang theo được sang mọi công cụ. Đó là phần giá trị nhất
  bạn học được.

## Bài tiếp theo

[Bài 21. Đo hiệu quả và lan ra cả đội](../21-do-luong-va-nhan-rong/README.md)
