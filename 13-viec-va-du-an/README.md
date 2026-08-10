# Bài 13. Việc, bảng nhiệm vụ và quản lý dự án

Bài 12 cho bạn biết **có gì đang tới**. Bài này cho bạn biết **làm gì trước, làm gì sau**, và giữ mọi
việc ở một chỗ thay vì rải trên giấy nhớ, Excel, phần mềm quản lý công việc và trong đầu.

## Tình huống

Anh Hải quản lý 3 dự án nhỏ. Việc của anh nằm ở bốn nơi: một số trên trình quản lý công việc của
công ty, một số trong tin nhắn cấp trên nhờ, một số anh ghi trong sổ, và một số anh chỉ nhớ trong đầu.

Kết quả là mỗi sáng anh mất 20 phút để nhớ ra mình đang có gì, và mỗi tuần anh trượt một hạn vì nó
nằm ở nơi anh không nhìn tới.

Bài này gom cả bốn nơi về một bảng, và để agent đề xuất thứ tự làm mà **bạn vẫn giữ quyền quyết định**.

## Mục tiêu bài học

- [ ] Dùng một bảng nhiệm vụ: thêm việc, đặt hạn, đặt ưu tiên, lọc
- [ ] Kéo đầu việc từ trình quản lý công việc của công ty về bảng và đồng bộ trạng thái hai chiều
- [ ] Nhờ agent thêm và cập nhật việc bằng lời
- [ ] Dùng phần **đề xuất công việc cho hôm nay** và hiểu vì sao nó cần bạn đồng ý
- [ ] Nhận bản tin đầu ngày và biết cách điều chỉnh nó

## Phần 1. Một bảng nhiệm vụ duy nhất

Nhiều công cụ AI có kết nối kèm một **bảng nhiệm vụ** của riêng bạn. Nếu công cụ bạn dùng có, nó
thường chứa hai loại việc:

1. Việc bạn tự thêm vào.
2. Bản sao các đầu việc từ trình quản lý công việc của công ty (nếu bạn đã kết nối, ví dụ Jira,
   Asana, Trello…).

Nếu công cụ của bạn không có bảng riêng, xem "Lưu ý khi dùng chatbot AI thông thường" ở cuối phần
Thực hành; nguyên tắc "một danh sách duy nhất" vẫn giữ nguyên.

Cách dùng cơ bản (tên nút khác nhau tùy công cụ, nhưng thao tác giống nhau):

| Thao tác | Cách làm |
| --- | --- |
| Thêm việc | Gõ vào ô thêm việc rồi nhấn Enter |
| Bắt đầu làm | Đánh dấu **"Bắt đầu"** trên một việc |
| Dừng lại | Đánh dấu **"Dừng"** |
| Đặt hạn | Chọn ngày: **Hôm nay**, **Ngày mai**, **Tuần sau**, hoặc chọn ngày cụ thể |
| Đặt ưu tiên | Chọn mức: **Khẩn cấp**, **Cao**, **Trung bình**, **Không** |
| Xoá | Bấm **"Xoá"** |

Và các bộ lọc thường có: **Tất cả**, **Hôm nay**, **Ưu tiên cao**, **Quá hạn**.

Bộ lọc **"Quá hạn"** là bộ lọc bạn nên bấm mỗi sáng. Nó là chỗ những việc trượt hạn hiện ra, và nếu
bạn chỉ làm đúng một việc từ bài này, hãy làm việc đó.

## Phần 2. Nhờ agent quản lý việc bằng lời

Với công cụ đọc và sửa được bảng nhiệm vụ của bạn, bạn không cần bấm tay.

**Xem mình có gì:**
```
Tôi đang có những việc gì? Xếp theo mức gấp, và chỉ ra việc nào đã quá hạn.
```

**Thêm việc:**
```
Thêm vào bảng của tôi: soạn báo giá cho Đại Phát, hạn thứ Năm, ưu tiên cao.
```

**Cập nhật:**
```
Việc soạn báo giá Đại Phát đã xong. Cập nhật giúp tôi.
```

**Đổ một mớ việc vào bảng:**
```
Đây là các việc tôi ghi trong sổ tuần này:
- gọi lại cho Minh Long về hợp đồng
- làm báo cáo chi phí tháng 7, hạn 10/08
- họp với phòng kỹ thuật về lỗi giao diện
- rà lại danh sách khách chưa liên hệ 2 tháng

Đưa hết vào bảng nhiệm vụ của tôi, tự đặt hạn và ưu tiên hợp lý, rồi cho tôi xem lại để tôi sửa.
Trước khi thêm, kiểm xem việc nào đã có trong bảng để đừng tạo trùng.
```

Câu cuối rất hữu ích: agent luôn nên kiểm bảng trước khi thêm, nhưng nói rõ thì chắc hơn.

**Kết hợp với hộp thư (bài 12):**
```
Kiểm email và tin nhắn 24 giờ qua. Những gì cần tôi làm thì đưa vào bảng nhiệm vụ, kèm hạn nếu người
ta có nêu hạn. Cho tôi xem danh sách trước khi thêm.
```

Đây là chỗ hai bài nối vào nhau, và là một trong những thói quen giá trị nhất bạn xây được trong khoá.

## Phần 3. Nối với trình quản lý công việc của công ty

Nếu bộ phận bạn dùng một trình quản lý công việc (Jira, Asana, Trello…), kết nối nó trong phần cài
đặt/tích hợp của công cụ AI. Sau đó:

**Kéo đầu việc của bạn về bảng:** bấm nút đồng bộ trong bảng nhiệm vụ. Các đầu việc được gán cho bạn
sẽ xuất hiện thành các việc trong bảng.

**Đổi trạng thái:** khi bạn bấm **"Bắt đầu"** hoặc đánh dấu xong một việc **liên kết với hệ thống
ngoài**, một công cụ tốt sẽ hỏi bạn chọn trạng thái. Nó ghi rõ: việc này liên kết với một đầu việc
bên ngoài, và dự án đó có quy trình riêng, nên hãy chọn đúng trạng thái bạn muốn.

Đây là thiết kế cẩn thận, và bạn nên hiểu tại sao: mỗi dự án có bộ trạng thái riêng
(*In Progress*, *In Review*, *Blocked*, *Done*, hoặc tên tiếng Việt do đội bạn tự đặt). Công cụ
không nên đoán thay bạn, vì đoán sai sẽ làm sai báo cáo của cả dự án.

**Nhờ agent làm việc với hệ thống đó bằng lời:**
```
Các đầu việc đang gán cho tôi có những gì? Cái nào quá hạn, cái nào đang bị chặn?
```
```
Chuyển đầu việc ABC-123 sang trạng thái đang làm, và ghi bình luận: đã trao đổi với phòng kỹ thuật,
chờ bản sửa lỗi.
```

Nếu chưa kết nối, một công cụ tốt sẽ nói rõ là chưa kết nối và chỉ bạn tới phần cài đặt/tích hợp.

Lưu ý về loại công cụ: khả năng đọc và **cập nhật ngược** vào trình quản lý công việc chỉ có ở **AI
agent có kết nối vào hệ thống công ty**. Một chatbot AI thông thường không làm được việc này; nó chỉ
giúp bạn sắp xếp danh sách việc bạn tự dán vào.

## Phần 4. "Công việc đề xuất cho hôm nay"

Nhiều công cụ có một khu vực **gợi ý công việc cho hôm nay** kèm một dòng nhắc kiểu:
*"Bảng công việc của bạn chỉ thay đổi khi bạn đồng ý."*

Câu đó là nguyên tắc quan trọng nhất của bài này. Agent **đề xuất**, bạn **duyệt**. Nó không tự dọn
bảng của bạn.

Mỗi đề xuất là một mục, ví dụ "đặt hạn cho việc X là hôm nay", "nâng ưu tiên việc Y", "việc Z không
còn cần thiết". Bạn có thể:

| Hành động | Làm gì |
| --- | --- |
| **"Đồng ý"** | Áp dụng một đề xuất |
| **"Đồng ý tất cả"** | Áp dụng hết |

Sau khi áp dụng, mục đó chuyển thành **"Đã áp dụng"**.

Cách dùng tốt: mỗi sáng đọc các đề xuất, đồng ý những cái đúng, bỏ qua những cái sai. Sau vài tuần
đề xuất sẽ sát hơn, vì agent học được cách bạn ưu tiên (qua bộ nhớ, bài 08).

Muốn nó đề xuất theo tiêu chí của bạn, hãy nói rõ một lần và cho vào bộ nhớ:

```
Nhớ giúp tôi cách tôi ưu tiên công việc: việc có khách hàng đang chờ luôn đứng trước việc nội bộ.
Việc của giám đốc giao đứng trước việc tôi tự nghĩ ra. Họp thì tôi chỉ nhận buổi chiều, sáng tôi để
làm việc tập trung.
```

## Phần 5. Bản tin đầu ngày

Một số công cụ gửi cho bạn một bản tin hằng ngày vào giờ cố định (ví dụ 9:00 và 14:00 theo giờ của
bạn). Đây là lý do bạn phải đặt đúng **Múi giờ** trong cài đặt tài khoản (bài 00).

Bản tin dựa trên hoạt động thật của bạn, và nên có tính liên tục: bản tin hôm nay nhắc lại những gì
hôm qua đã nêu, để bạn thấy việc nào vẫn còn treo.

Muốn điều chỉnh nội dung bản tin, cách đơn giản nhất là nói trong cuộc trò chuyện:

```
Trong bản tin buổi sáng, tôi muốn thấy đúng ba phần: việc quá hạn, việc có hạn hôm nay, và những
tin nhắn có người đang chờ tôi trả lời. Bỏ phần thống kê kỹ thuật, tôi không cần.
```

Nếu bạn muốn một bản tin theo lịch riêng (ví dụ 7:30 sáng thứ Hai tổng hợp cả tuần), đó là việc của
**tác vụ định kỳ**, học ở bài 15.

## Thực hành

**Thực hành 1: dọn bảng (10 phút).**

1. Mở bảng nhiệm vụ. Nếu trống, đổ vào tất cả việc bạn đang có trong đầu và trong sổ.
2. Bấm bộ lọc **"Quá hạn"**. Xử lý từng việc: làm ngay, đổi hạn, hoặc xoá. Không để việc quá hạn nằm
   đó.
3. Bấm **"Hôm nay"**. Nếu có hơn 5 việc, đó là dấu hiệu bạn đang tự lừa mình. Đẩy bớt sang ngày khác.

**Thực hành 2: đổ việc bằng lời (10 phút).**

Dùng câu "Đổ một mớ việc vào bảng" ở Phần 2 với các việc thật của bạn. Kiểm:
- Nó có tạo trùng với việc đã có không?
- Hạn và ưu tiên nó đặt có hợp lý không?

Sửa lại những chỗ sai, bằng lời:

```
Việc gọi Minh Long phải là ưu tiên khẩn cấp, hạn hôm nay, vì họ đang chờ từ tuần trước.
Việc rà danh sách khách thì bỏ hạn, để khi nào rảnh.
```

**Thực hành 3: nối trình quản lý công việc (10 phút, nếu bạn dùng một trình như vậy).**

1. Bấm nút đồng bộ với trình quản lý công việc.
2. Chọn một đầu việc, bấm **"Bắt đầu"**, và ở hộp chọn trạng thái, chọn đúng trạng thái của dự án bạn.
3. Mở hệ thống gốc, kiểm trạng thái đã đổi.

Bước 3 không được bỏ. Đây là kiểm chứng thật, và là quy tắc của cả khoá: chưa kiểm bằng hệ thống gốc
thì coi như chưa xong.

**Thực hành 4: kế hoạch hôm nay (10 phút).**

1. Mở khu vực **gợi ý công việc cho hôm nay**.
2. Đồng ý những đề xuất đúng, bỏ qua những đề xuất sai.
3. Với đề xuất bạn bỏ qua, nói cho nó biết vì sao:

```
Tôi bỏ qua đề xuất nâng ưu tiên việc <X> vì việc đó chờ phản hồi của bên thứ ba, tôi không làm gì
được. Nhớ giúp tôi: việc đang chờ người khác thì đừng nâng ưu tiên, hãy nhắc tôi đi hỏi thay vì làm.
```

Đây là cách bạn dạy nó ưu tiên giống bạn.

**Thực hành 5: nối hộp thư vào bảng (10 phút).**

Dùng câu kết hợp ở cuối Phần 2. Đối chiếu: nó có bỏ sót việc nào mà bạn thấy trong hộp thư không?

### Lưu ý khi dùng chatbot AI thông thường

Một chatbot AI thông thường không có bảng nhiệm vụ nối vào trình quản lý công việc và hộp thư của bạn.
Cách dùng thay thế:

1. **Danh sách việc trong một dự án/không gian lưu sẵn.** Nhiều công cụ cho tạo một không gian dự án
   (ví dụ Projects trên ChatGPT hay Claude, Gems của Gemini) để giữ một danh sách việc dưới dạng văn
   bản, cập nhật bằng cách dán vào.
2. **Tác vụ định kỳ** (có ở một số gói của nhiều công cụ): đặt được lời nhắc định kỳ, nhưng nó không
   đọc được trình quản lý công việc hay hộp thư của bạn.
3. **Vai trò thực tế của chatbot ở bài này là "người sắp xếp".** Bạn dán danh sách việc thô vào, nó
   giúp bạn xếp ưu tiên và chia nhỏ:

```
Đây là 12 việc tôi đang có, viết lộn xộn. Hãy: (1) gom thành nhóm theo chủ đề, (2) chỉ ra 3 việc nên
làm hôm nay và lý do, (3) chỉ ra việc nào thật ra đang chờ người khác nên tôi chỉ cần đi hỏi,
(4) chỉ ra việc nào có thể bỏ.
```

Câu (4) là câu ít người dùng và giá trị nhất. Việc nên bỏ thì bỏ, và bạn cần một người ngoài chỉ ra.

## Bài tập

**Thời gian: 45 phút.**

1. Làm các thực hành phù hợp với công cụ của bạn (thực hành 3 chỉ nếu bạn dùng trình quản lý công
   việc).
2. Bảng đối chiếu cho Thực hành 5:

   | Việc thật có trong hộp thư | Agent có đưa vào bảng | Ghi chú |
   | --- | --- | --- |

3. Viết ra **tiêu chí ưu tiên của bạn** (3 tới 5 dòng) và đưa vào bộ nhớ.
4. Điều chỉnh bản tin đầu ngày theo đúng ba phần bạn thật sự cần (nếu công cụ của bạn có bản tin).
5. Sáng hôm sau: mở bộ lọc **"Quá hạn"** trước khi làm bất cứ việc gì. Ghi lại có bao nhiêu việc.

**Tiêu chí đạt:**

- Danh sách việc chứa **tất cả** việc bạn đang có, không còn việc nằm ngoài danh sách.
- Bộ lọc "Quá hạn" trống, hoặc mọi việc trong đó đã được bạn xử lý có ý thức.
- Nếu dùng trình quản lý công việc: một trạng thái bạn đổi từ công cụ AI đã hiện đúng trong hệ thống
  gốc.
- Tiêu chí ưu tiên của bạn đã nằm trong bộ nhớ.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Bảng tạo việc trùng | Agent thêm mà chưa kiểm bảng | Thêm câu "kiểm xem việc nào đã có trước khi thêm" |
| Đầu việc từ hệ thống ngoài không hiện | Chưa kết nối, hoặc chưa bấm đồng bộ | Kết nối trong phần cài đặt/tích hợp, rồi đồng bộ |
| Đổi trạng thái ở công cụ AI mà hệ thống gốc không đổi | Bạn chọn trạng thái không tồn tại trong quy trình của dự án đó | Ở hộp chọn trạng thái, chọn trong danh sách thật của dự án |
| Đề xuất "công việc hôm nay" không sát | Nó chưa biết cách bạn ưu tiên | Nói rõ tiêu chí và đưa vào bộ nhớ. Giải thích khi bạn bỏ qua một đề xuất |
| Bảng đầy 30 việc, không dùng nổi | Bạn đổ hết vào mà không đặt hạn | Chỉ việc có hạn trong tuần này thì để hạn. Còn lại bỏ hạn, để trong nhóm "khi nào rảnh" |
| Bản tin tới sai giờ | Múi giờ sai | Cài đặt → Tài khoản → Múi giờ |
| Bản tin quá dài, bạn không đọc | Nội dung mặc định không khớp nhu cầu bạn | Nói rõ ba phần bạn muốn, bỏ phần bạn không cần |
| Việc bạn nhờ agent cập nhật mà bảng không đổi | Nó nói xong nhưng bạn chưa xem lại bảng | Mở bảng nhiệm vụ kiểm. Nếu chưa đổi, nói lại kèm tên việc chính xác |

## Tự kiểm tra

1. Bảng nhiệm vụ chứa hai loại việc nào?
2. Vì sao công cụ hỏi bạn chọn trạng thái ở hệ thống ngoài thay vì tự chọn?
3. Câu nào trên khu vực đề xuất cho biết ai là người quyết định cuối cùng?
4. Bạn dạy agent ưu tiên giống bạn bằng cách nào?
5. Bộ lọc nào bạn nên bấm đầu tiên mỗi sáng, và vì sao?
6. Việc đọc và cập nhật ngược trình quản lý công việc cần loại công cụ nào?

## Mang về

- Một danh sách duy nhất. Việc nằm ngoài danh sách là việc sẽ bị trượt.
- Bấm **"Quá hạn"** mỗi sáng. Đây là thói quen đơn giản nhất và hiệu quả nhất của bài này.
- Agent đề xuất, bạn duyệt. Bảng của bạn chỉ thay đổi khi bạn đồng ý.
- Nói ra tiêu chí ưu tiên của bạn và cho vào bộ nhớ, thay vì mong nó tự hiểu.
- Đổi trạng thái ở hệ thống ngoài thì mở hệ thống gốc kiểm. Chưa kiểm là chưa xong.

## Bài tiếp theo

[Bài 14. Không gian: ghi chú và cơ sở dữ liệu dùng chung](../14-khong-gian-lam-viec/README.md)
