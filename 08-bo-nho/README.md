# Bài 08. Bộ nhớ: để không phải giải thích lại lần thứ mười

Bài 07 dạy agent **tài liệu** của công ty. Bài này dạy nó **về bạn**: bạn là ai, làm gì, thích được
trả lời thế nào, những ai và những thứ gì quan trọng trong công việc của bạn.

Chi phí: 20 phút, một lần. Lợi ích: mọi câu trả lời từ giờ về sau đều sát hơn, và bạn không phải mở
đầu mỗi cuộc trò chuyện bằng ba đoạn tự giới thiệu.

## Tình huống

Anh Bình làm trưởng phòng kinh doanh. Mỗi lần nhờ agent viết gì, anh đều phải gõ mở đầu:

*"Tôi là trưởng phòng kinh doanh của một công ty phần mềm bán cho doanh nghiệp vừa. Khách chính của
tôi là các công ty sản xuất. Tôi thích văn ngắn, đi thẳng vào việc, kết thúc bằng một bước tiếp theo
cụ thể. Đừng dùng từ hoa mỹ..."*

Bốn dòng đó, anh gõ khoảng 15 lần một tuần. Khoảng 40 phút mỗi tuần chỉ để tự giới thiệu.

Bộ nhớ tồn tại để anh gõ nó **một lần**.

## Mục tiêu bài học

- [ ] Phân biệt rõ ba chỗ chứa thông tin: ngữ cảnh, bộ nhớ, kho tri thức
- [ ] Viết được **hồ sơ cá nhân** tốt cho chính bạn
- [ ] Thêm, xem và xoá được từng mục bộ nhớ
- [ ] Biết cái gì nên cho nhớ, cái gì tuyệt đối không
- [ ] Biết dọn bộ nhớ định kỳ, vì bộ nhớ sai còn tệ hơn không có bộ nhớ

## Phần 1. Ba chỗ chứa thông tin, đừng nhầm

Đây là bảng bạn nên nhớ suốt khoá học:

| | Ngữ cảnh | Bộ nhớ | Kho tri thức |
| --- | --- | --- | --- |
| Chứa gì | Tệp và trao đổi của **cuộc trò chuyện này** | Dữ kiện **về bạn và cách bạn làm việc** | **Tài liệu** của công ty |
| Sống bao lâu | Hết cuộc trò chuyện là hết | Lâu dài, qua mọi cuộc trò chuyện | Lâu dài |
| Kích thước phù hợp | Vài tệp | Vài chục dòng | Hàng nghìn trang |
| Ví dụ | "Đây là báo cáo tháng 7, làm giúp tôi bản tóm tắt" | "Tôi là trưởng phòng kinh doanh, thích văn ngắn" | Sổ tay nhân sự 80 trang |
| Học ở bài | 05 | Bài này | 07 |

Cách phân biệt nhanh: nếu bạn thấy mình gõ cùng một câu ở nhiều cuộc trò chuyện khác nhau, câu đó
thuộc **bộ nhớ**. Nếu đó là một tài liệu, nó thuộc **kho tri thức**.

Còn một chỗ thứ tư: **kỹ năng** (bài 09), chứa *cách làm* một loại việc. Phân biệt:
bộ nhớ chứa **dữ kiện**, kỹ năng chứa **quy trình**.

Gần như mọi công cụ AI hiện nay đều có hai thứ tương ứng với phần này: một chỗ để bạn khai báo **hồ sơ
cá nhân** (bạn tự viết, cố định), và một **bộ nhớ** mà agent tự ghi trong lúc làm việc. Tên gọi khác
nhau tùy sản phẩm, nhưng bạn nên dùng cả hai.

## Phần 2. "Hồ sơ cá nhân": việc đáng làm nhất trong 10 phút

Trong phần cài đặt cá nhân của công cụ, tìm ô để bạn tự mô tả mình. Ô này có nhiều tên: trên ChatGPT
là *Custom instructions*, trên Claude là phần hồ sơ / preferences, trên Gemini là *Saved info*… Dù tên
gì, mục đích giống nhau: cho agent biết vai trò, cách bạn làm việc và điều bạn quan tâm, để nó điều
chỉnh mọi câu trả lời.

Đây là nơi bạn viết bốn dòng của anh Bình, một lần.

### Cấu trúc một hồ sơ cá nhân tốt

Bốn phần, mỗi phần 2 tới 4 câu:

```
1. TÔI LÀM GÌ
Vai trò, bộ phận, công ty làm về gì, tôi phụ trách những gì.

2. TÔI LÀM VIỆC VỚI AI VÀ VỀ CÁI GÌ
Khách hàng hoặc đối tượng chính, các dự án đang chạy, những người tôi hay báo cáo hoặc phối hợp.

3. TÔI MUỐN ĐƯỢC TRẢ LỜI THẾ NÀO
Độ dài, giọng văn, cấu trúc, ngôn ngữ, những gì tôi không thích.

4. TÔI QUAN TÂM NHẤT ĐIỀU GÌ
Vài việc lặp lại quan trọng nhất, và tiêu chí đánh giá của tôi.
```

### Ví dụ đầy đủ

```
Tôi là trưởng phòng kinh doanh của một công ty phần mềm quản lý sản xuất, khách hàng là các doanh
nghiệp sản xuất vừa ở miền Bắc và miền Nam. Tôi quản 6 nhân viên kinh doanh và trực tiếp phụ trách
5 khách hàng lớn nhất.

Tôi làm việc nhiều với phòng kỹ thuật (anh Quang) khi khách hỏi về triển khai, và báo cáo cho giám
đốc kinh doanh (chị Hà) mỗi thứ Sáu. Khách trọng điểm hiện nay: Minh Long, Đại Phát, Tân Việt.

Tôi thích câu trả lời ngắn, đi thẳng vào việc, kết thúc bằng một bước tiếp theo cụ thể. Không dùng
từ hoa mỹ, không mở đầu kiểu "trong bối cảnh hiện nay". Tài liệu gửi khách thì trang trọng, tin nhắn
nội bộ thì thoải mái. Tất cả bằng tiếng Việt, trừ tài liệu kỹ thuật gửi đối tác nước ngoài.

Việc lặp lại quan trọng nhất của tôi: báo cáo tình hình bán hàng thứ Sáu, soạn báo giá, viết thư
theo sau khách sau demo, chuẩn bị hồ sơ trước buổi gặp khách lớn. Tiêu chí của tôi cho một sản phẩm
đạt: đúng số, đúng tên người, và người đọc không phải hỏi lại câu nào.
```

Lưu lại. **Một lưu ý bảo mật ngay ở đây:** nếu công cụ bạn dùng là một dịch vụ đám mây bên ngoài công
ty, đừng đưa tên khách hàng thật, con số thật, hay thông tin nội bộ vào ô hồ sơ này. Viết bản hồ sơ ở
mức vai trò và sở thích trình bày, bỏ tên riêng. Chi tiết ở bài 18.

### Mẹo: nhờ chính agent viết hồ sơ cho bạn

Nếu bạn thấy khó viết, hãy nhờ nó phỏng vấn bạn:

```
Tôi cần viết phần hồ sơ cá nhân để bạn hiểu tôi và điều chỉnh mọi câu trả lời về sau. Hãy hỏi tôi
8 câu, mỗi câu một ý, để lấy đủ thông tin về: vai trò, người tôi làm việc cùng, cách tôi muốn được
trả lời, và các việc lặp lại quan trọng của tôi. Sau đó viết cho tôi một đoạn 4 phần, dưới 250 từ,
để tôi dán vào phần hồ sơ.
```

Nó sẽ hiện các câu hỏi (nhiều công cụ kèm nút chọn). Trả lời xong, copy đoạn nó viết, dán vào ô hồ sơ
cá nhân trong phần cài đặt, sửa lại cho đúng giọng bạn.

## Phần 3. Xem và dọn bộ nhớ

Ngoài hồ sơ bạn tự viết, agent còn có một **bộ nhớ** riêng: những dữ kiện nó tự ghi lại về bạn trong
lúc trò chuyện. Hầu hết công cụ cho bạn xem và sửa danh sách này.

### Danh sách bộ nhớ (dùng hằng ngày)

Trong phần cài đặt bộ nhớ, bạn thấy một danh sách: mỗi dòng một điều agent nhớ về bạn, kèm một nút
để xoá (tên nút tùy công cụ: "Quên", "Xóa", "Delete"…). Đây là chỗ người dùng thường xuyên nên dùng.

Ví dụ những dòng bạn sẽ thấy:

```
Chủ sở hữu Acme Corp; phụ trách Sales và Product.
Thích câu trả lời ngắn gọn, kết thúc bằng bước tiếp theo cụ thể.
Phân khúc chính là SaaS tầm trung; Acme là khách hàng trọng điểm.
Làm việc bằng cả tiếng Anh và tiếng Việt.
```

Nhiều công cụ còn có một ô để bạn **thêm một dữ kiện bằng tay** ("thêm điều bạn muốn trợ lý ghi
nhớ…"). Gõ vào đó và bấm thêm.

### Chế độ xem nâng cao (dùng khi cần dọn dẹp)

Một số công cụ cho xem bộ nhớ chi tiết hơn danh sách phẳng: gom nhóm theo chủ đề, cho tạo các ghi chú
riêng có tên (ví dụ một ghi chú "khách hàng trọng điểm"), hoặc cho thấy các ghi chú liên quan nhau.
Người mới không cần vào đây. Nhưng sau vài tháng, khi bộ nhớ đã nhiều, đây là chỗ bạn dọn cho gọn.
Nếu công cụ của bạn chỉ có danh sách phẳng thì cũng không sao — bạn dọn ngay trên danh sách đó.

## Phần 4. Bộ nhớ được ghi vào bằng ba cách

**Cách 1. Bạn nói thẳng trong lúc trò chuyện.**

```
Nhớ giúp tôi: từ nay mọi báo giá của tôi đều phải có dòng "giá chưa bao gồm VAT" ở cuối bảng.
```

**Cách 2. Agent tự học được trong lúc làm việc.** Bạn nói "tôi không thích cách mở đầu này", nó có
thể ghi lại thành một dữ kiện về sở thích của bạn.

Nhiều công cụ có một công tắc điều khiển việc này (kiểu **"tự động ghi nhớ"** / cho phép agent tự cập
nhật bộ nhớ):

| Trạng thái | Nghĩa |
| --- | --- |
| **Bật** | Agent chủ động ghi lại và cập nhật thông tin quan trọng mà không cần hỏi. Với thay đổi quan trọng mà nó chưa chắc, một số công cụ vẫn hỏi trước |
| **Tắt** | Agent chỉ ghi khi bạn bảo, hoặc hỏi trước khi tạo/đổi bất kỳ ghi chú nào |

Người mới nên **để tắt trong hai tuần đầu**, để bạn thấy rõ nó muốn ghi gì và học được cách nó nghĩ.
Sau đó bật lên nếu bạn thấy các đề xuất của nó hợp lý.

**Cách 3. Bạn thêm bằng tay** trong phần bộ nhớ, như mục Phần 3.

## Phần 5. Nên cho nhớ gì, không nên nhớ gì

### Nên cho nhớ

| Loại | Ví dụ |
| --- | --- |
| Vai trò và phạm vi công việc | "Tôi phụ trách 5 khách hàng lớn nhất, không phụ trách khách nhỏ" |
| Sở thích về đầu ra | "Bảng biểu luôn có cột chênh lệch so với kỳ trước" |
| Tên và vai trò người hay làm việc cùng | "Chị Hà là giám đốc kinh doanh, tôi báo cáo cho chị Hà thứ Sáu" |
| Quy ước cố định của bạn | "Mọi báo giá kết thúc bằng dòng giá chưa gồm VAT" |
| Từ ngữ chuyên môn nội bộ | "'CR' trong công ty tôi nghĩa là yêu cầu thay đổi, không phải conversion rate" |
| Điều bạn không muốn | "Không dùng từ 'khách hàng thân yêu' trong thư" |

### Không nên cho nhớ

| Loại | Vì sao | Làm gì thay thế |
| --- | --- | --- |
| Mật khẩu, mã OTP, khoá API | Không bao giờ đưa vào bất cứ chỗ nào trong hệ thống AI | Dùng phần mềm quản lý mật khẩu |
| Thông tin nhân sự của người khác (lương, đánh giá, sức khoẻ) | Đây là dữ liệu của người khác, bạn không có quyền lưu vào trợ lý của mình | Xem bài 18 |
| Số liệu sẽ đổi liên tục | "Doanh thu tháng này là 4,2 tỷ" tháng sau thành sai | Để trong tệp, kho tri thức, hoặc bảng dữ liệu |
| Tài liệu dài | Bộ nhớ không phải chỗ chứa văn bản dài | Kho tri thức (bài 07) |
| Quy trình nhiều bước | Bộ nhớ chứa dữ kiện, không chứa quy trình | Kỹ năng (bài 09) |
| Chuyện của một dự án cụ thể sắp kết thúc | Xong dự án là thành rác | Ghi chú trong không gian làm việc (bài 14), hoặc thư mục |

### Bộ nhớ sai còn tệ hơn không có bộ nhớ

Đây là điểm quan trọng nhất của bài. Một dòng bộ nhớ sai sẽ **âm thầm** làm lệch mọi câu trả lời về
sau, và bạn rất khó phát hiện vì bạn không thấy nó.

Ví dụ thật: dòng bộ nhớ ghi "khách trọng điểm là Minh Long". Sáu tháng sau bạn đã chuyển sang phụ
trách khách khác, nhưng dòng đó vẫn còn. Agent tiếp tục ưu tiên Minh Long trong mọi phân tích, và
bạn cứ thấy kết quả "hơi lệch" mà không hiểu vì sao.

Quy tắc: **mỗi tháng một lần, mở phần cài đặt bộ nhớ, đọc từ trên xuống, xoá những gì đã cũ.**
Mất 3 phút. Đặt lịch nhắc (bài 15) nếu bạn hay quên.

## Thực hành

**Thực hành, 30 phút.** Làm được trên bất kỳ công cụ AI nào có phần hồ sơ cá nhân và bộ nhớ.

Bước 1. Kiểm bộ nhớ hiện tại. Vào phần cài đặt bộ nhớ, đọc hết. Xoá những gì sai hoặc cũ. Nếu trống
thì bình thường, bạn còn mới.

Bước 2. Viết **hồ sơ cá nhân**. Dùng cấu trúc 4 phần ở Phần 2, hoặc dùng mẹo nhờ agent phỏng vấn. Lưu
lại. Nếu công cụ là dịch vụ đám mây bên ngoài, nhớ bỏ tên riêng và số liệu nội bộ trước khi lưu.

Bước 3. Kiểm thử bộ nhớ có tác dụng thật. Đây là bước quan trọng nhất.

Mở **trò chuyện mới** và gõ một yêu cầu **cố tình thiếu bối cảnh**:

```
Viết cho tôi một thư theo sau khách hàng sau buổi gặp.
```

Yêu cầu này không nói bạn là ai, khách nào, giọng gì. Nếu hồ sơ của bạn tốt, kết quả sẽ đã đúng
vai trò, đúng giọng, đúng độ dài bạn thích. So với lần bạn làm bài 03, khác biệt phải thấy rõ.

Bước 4. Thêm ba dữ kiện bằng cách nói thẳng:

```
Nhớ giúp tôi ba điều này:
1. <một quy ước cố định của bạn>
2. <một người bạn hay làm việc cùng, kèm vai trò>
3. <một điều bạn không muốn thấy trong kết quả>
```

Bước 5. Kiểm lại trong phần cài đặt bộ nhớ: ba dòng đó đã xuất hiện chưa? Nếu chưa, gõ trực tiếp vào
ô thêm dữ kiện bằng tay (nếu công cụ có).

Bước 6. Mở **trò chuyện mới** và kiểm một dữ kiện:

```
Trong báo giá của tôi có quy ước cố định nào không?
```

Nếu nó nhắc lại đúng, bộ nhớ đang hoạt động.

Bước 7. Kiểm công tắc **tự động ghi nhớ** trong cài đặt (nếu công cụ có). Đặt **tắt** cho hai tuần đầu.

**Dùng một lần cho nhiều công cụ.** Hồ sơ cá nhân bạn viết ở trên là tài sản mang đi được: bạn dán
cùng một nội dung vào ô tương ứng của bất kỳ công cụ nào bạn dùng (Custom instructions, hồ sơ /
preferences, Saved info…). Với những công cụ tách riêng hai ô "bạn muốn AI biết gì về bạn" và "bạn
muốn AI trả lời thế nào", hãy dán phần 1, 2, 4 vào ô đầu và phần 3 vào ô sau. Viết một lần, dùng cho
tất cả — nhớ áp dụng quy tắc bảo mật: bản dán vào công cụ đám mây bên ngoài phải là bản đã bỏ tên
riêng và số liệu nội bộ (bài 18).

## Bài tập

**Thời gian: 35 phút.**

1. Viết **hồ sơ cá nhân** đủ 4 phần, dưới 300 từ, lưu vào phần cài đặt của công cụ bạn dùng.
2. Làm phép thử ở Bước 3: một yêu cầu thiếu bối cảnh, trước và sau khi có hồ sơ. Ghi lại 3 khác
   biệt cụ thể.
3. Thêm 5 dữ kiện vào bộ nhớ, trong đó phải có: một quy ước cố định, một người bạn hay làm việc
   cùng, một từ chuyên môn nội bộ, một điều bạn không muốn.
4. Kiểm lại từng dữ kiện bằng một câu hỏi trong cuộc trò chuyện mới.
5. Nếu bạn dùng nhiều hơn một công cụ: dán hồ sơ (bản đã bỏ hết tên riêng và số liệu nội bộ) vào công
   cụ thứ hai, để thấy tài sản này mang đi được.
6. Đặt lời nhắc trên lịch của bạn: "dọn bộ nhớ trợ lý AI" mỗi tháng một lần.

**Tiêu chí đạt:**

- Một yêu cầu thiếu bối cảnh vẫn cho kết quả đúng vai trò và đúng giọng của bạn.
- Phần bộ nhớ có ít nhất 5 dòng, tất cả đều đúng và còn hiệu lực.
- Bạn nói được lý do vì sao 2 trong 5 dòng đó **không** nên nằm ở kho tri thức, và ngược lại.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Viết hồ sơ rồi mà câu trả lời không khác gì | Hồ sơ viết quá chung ("tôi làm văn phòng, thích trả lời tốt") | Viết cụ thể: con số, tên vai trò, tên người, giọng văn cụ thể |
| Nó nhớ sai một chuyện và cứ lặp lại | Có một dòng bộ nhớ sai | Vào cài đặt bộ nhớ, xoá dòng đó |
| Bộ nhớ đầy những thứ vụn vặt | Công tắc tự động ghi nhớ bật quá sớm | Tắt công tắc, dọn danh sách, bật lại sau |
| Nhờ nhớ mà nó không nhớ | Bạn nói lẫn trong một yêu cầu dài | Nói thành một tin nhắn riêng: "Nhớ giúp tôi: ..." |
| Bộ nhớ giữ số liệu cũ và làm lệch báo cáo | Bạn cho nhớ số liệu, vốn không nên nhớ | Xoá. Số liệu để trong tệp hoặc bảng dữ liệu |
| Nó cá nhân hoá quá đà, mất tính khách quan | Hồ sơ có quá nhiều ý kiến chủ quan | Giữ hồ sơ ở mức dữ kiện và sở thích trình bày, đừng viết quan điểm về người khác |

## Tự kiểm tra

1. Bốn phần của một hồ sơ cá nhân tốt là gì?
2. Bạn có câu "Mọi báo giá kết thúc bằng dòng giá chưa gồm VAT". Nó thuộc bộ nhớ, kho tri thức, hay
   kỹ năng? Vì sao?
3. Vì sao bộ nhớ sai còn tệ hơn không có bộ nhớ?
4. Ba loại thông tin tuyệt đối không đưa vào bộ nhớ?
5. Vì sao nên tắt tự động ghi nhớ trong hai tuần đầu?
6. Bao lâu bạn nên dọn bộ nhớ một lần, và làm ở đâu?

## Mang về

- Viết hồ sơ cá nhân một lần, tiết kiệm mỗi ngày. Đây là 10 phút sinh lời cao nhất trong khoá.
- Bộ nhớ chứa **dữ kiện về bạn**. Tài liệu thì vào kho tri thức, quy trình thì vào kỹ năng.
- Hồ sơ cá nhân mang đi được: viết một lần, dán vào mọi công cụ bạn dùng.
- Bộ nhớ sai làm lệch âm thầm. Dọn mỗi tháng một lần.
- Không bao giờ đưa mật khẩu, dữ liệu nhân sự của người khác, hay số liệu thay đổi liên tục vào bộ nhớ.
  Với công cụ đám mây bên ngoài, cũng đừng đưa tên riêng và số liệu nội bộ vào hồ sơ (bài 18).

## Bài tiếp theo

[Bài 09. Kỹ năng: đóng gói cách làm việc của bạn](../09-ky-nang/README.md)
