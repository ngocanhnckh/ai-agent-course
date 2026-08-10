# Bài 12. Email và tin nhắn

Người đi làm mất trung bình một tới hai giờ mỗi ngày cho hộp thư và các nhóm chat. Bài này cắt phần
lớn thời gian đó, và quan trọng hơn là **không để bạn bỏ lỡ** thứ cần xử lý.

Bài này cũng là bài rủi ro nhất trong khoá, vì đây là chỗ agent gửi thứ gì đó **ra ngoài, dưới tên
bạn**. Đọc kỹ Phần 4.

## Tình huống

8 giờ sáng thứ Hai. Chị Vân mở máy: 47 email chưa đọc, 3 nhóm chat với 200 tin nhắn cuối tuần,
và một mớ tin nhắn từ khách. Chị mất 50 phút để biết mình cần làm gì hôm nay, và vẫn bỏ sót một
email quan trọng nằm ở trang thứ ba.

Sau bài này, chị gõ một câu và nhận về: 4 việc cần chị xử lý hôm nay, 2 việc có thể để tuần sau, và
1 việc đã quá hạn. Kèm nguồn cho từng cái để chị mở ra kiểm.

## Mục tiêu bài học

- [ ] Hiểu điều kiện để agent đọc và gửi được email, tin nhắn thay bạn
- [ ] Đọc hộp thư và tin nhắn bằng một câu
- [ ] Hiểu rõ khác biệt giữa gửi **thay bạn** và gửi **danh nghĩa bot**
- [ ] Áp dụng được 5 quy tắc an toàn khi để agent gửi thứ gì ra ngoài
- [ ] Biết dùng trang tổng quan để xử lý hộp tin và thư ở một chỗ

## Phần 1. Điều kiện để agent đọc được hộp thư của bạn

Trước khi làm gì, cần phân biệt hai loại công cụ AI, vì bài này chúng khác nhau rất rõ:

- **AI agent có kết nối vào hệ thống công ty** (email, trình nhắn tin, trình quản lý công việc). Sau
  khi bạn hoặc phòng IT cấp quyền, nó đọc thẳng hộp thư và tin nhắn của bạn, và gửi được thay bạn.
- **Chatbot AI thông thường (đám mây)**: không tự nối vào hộp thư của bạn. Bạn phải copy nội dung vào,
  nó soạn giúp, rồi bạn copy về gửi. Một số công cụ cho cài thêm tiện ích/kết nối bên thứ ba để đọc
  email, nhưng đó là việc phải tự dựng.

Với công cụ có kết nối, các kênh trao đổi phổ biến gồm:

| Kênh | Cách kết nối (tùy công cụ) | Agent làm được gì |
| --- | --- | --- |
| **Email** (Gmail, Outlook…) | Đăng nhập tài khoản, cấp quyền | Đọc hộp thư, tìm thư, đọc một thư, gửi thư |
| **Trình nhắn tin** (Slack, Mattermost, Teams…) | Kết nối tài khoản của bạn | Đọc hộp tin, đọc một kênh, gửi tin trong kênh, gửi tin riêng |
| **Ứng dụng nhắn tin cá nhân** (ví dụ Zalo) | Thường quét mã QR bằng ứng dụng trên điện thoại | Xem tin gần đây, danh sách bạn bè và nhóm, tìm người, gửi tin |
| **Trình quản lý công việc** (Jira, Asana, Trello…) | Kết nối tài khoản | Đọc và cập nhật đầu việc (bài 13) |

Nơi bật/tắt các kết nối này thường nằm trong phần cài đặt hoặc khu vực tích hợp của công cụ; tên gọi
khác nhau tùy sản phẩm. Ngoài ra, một số công cụ AI của công ty chỉ dùng được trong mạng nội bộ hoặc
cần VPN, hãy hỏi phòng IT nếu bạn không truy cập được.

Hai điều quan trọng dù bạn dùng công cụ nào:

**1. Chưa kết nối thì agent không đọc được, và nó nên nói thẳng.** Nếu bạn nhờ kiểm email mà chưa
kết nối, một agent tốt sẽ nói rõ là chưa kết nối, không bịa ra một bản tóm tắt. Đây là hành vi
**đúng**, và là lý do bạn nên tin nó khi nó nói làm được.

**2. Bạn có thể có nhiều tài khoản cùng một kênh.** Hai tài khoản nhắn tin, hai email, một tài khoản
cá nhân và một tài khoản công việc. Mặc định nó dùng tài khoản **mặc định** của bạn. Muốn chỉ định
thì nói rõ:

```
Kiểm tin nhắn trên tài khoản công việc của tôi.
```
```
Xem email cá nhân của tôi có thư mới nào không.
```

### Một giới hạn hay gặp với ứng dụng nhắn tin cá nhân

Một số ứng dụng nhắn tin (ví dụ Zalo) chỉ cho agent thấy **tin nhắn nhận được từ lúc bạn kết nối**;
chúng không cho lấy lại lịch sử trò chuyện cũ. Nên nếu bạn vừa kết nối và hỏi "tuần trước khách nói
gì", agent sẽ nói thẳng là không có dữ liệu, và điều đó đúng. Đây là giới hạn của nền tảng, không
phải lỗi của agent.

## Phần 2. Đọc: một câu thay cho 50 phút

Phần này áp dụng cho công cụ đã kết nối được hộp thư. Với chatbot thường, bạn dán nội dung vào rồi
dùng cùng cách diễn đạt. Các câu bạn nên thuộc lòng:

**Tổng quan đầu ngày:**
```
Kiểm email và tin nhắn của tôi từ chiều qua tới giờ. Cho tôi biết: việc nào cần tôi xử lý hôm nay,
việc nào để được, việc nào đã quá hạn. Mỗi mục ghi rõ ai gửi, ở kênh nào, và tại sao bạn xếp nó vào
nhóm đó. Nếu không truy cập được kênh nào, nói thẳng cho tôi biết.
```

**Bắt kịp sau khi nghỉ:**
```
Tôi vừa nghỉ 3 ngày. Tổng hợp những gì đã diễn ra trong email và các kênh chat của tôi. Chia theo
chủ đề, không chia theo kênh. Với mỗi chủ đề: chuyện gì đã xảy ra, đã ai quyết gì chưa, và tôi cần
làm gì.
```

**Tìm một chuyện cụ thể:**
```
Tìm trong email và tin nhắn của tôi mọi trao đổi về <chủ đề hoặc tên khách> trong 30 ngày qua.
Dựng lại diễn biến theo thời gian, và nói rõ hiện đang chờ ai làm gì.
```

**Kiểm một việc bạn đang lo:**
```
Tôi có gửi báo giá cho Minh Long tuần trước. Kiểm xem họ đã trả lời chưa, và nếu có thì họ nói gì.
```

Ba mẹo làm các câu trên hiệu quả hơn:

1. **Luôn thêm "nếu không truy cập được thì nói thẳng".** Đây là câu quan trọng nhất của bài 06,
   và nó cần thiết nhất ở đúng bài này.
2. **Yêu cầu nguồn.** "Mỗi mục ghi rõ ai gửi, ở kênh nào" để bạn mở ra kiểm được.
3. **Nêu tiêu chí phân loại của bạn.** Nếu bạn không nói, nó dùng tiêu chí của nó. Ví dụ:
   *"Với tôi, việc gấp là việc có khách hàng đang chờ hoặc có mốc thời gian trong 48 giờ."*

## Phần 3. Xử lý hộp tin và thư ở một chỗ

Nhiều công cụ AI có kết nối kèm một **trang tổng quan** gom hoạt động mới nhất từ các kênh bạn đã nối,
để bạn không phải chuyển qua lại giữa 4 ứng dụng. Tên gọi và cách bố trí khác nhau tùy sản phẩm,
nhưng ý tưởng chung giống nhau:

- **Một chỗ xem hộp tin tổng hợp**: tóm tắt hoạt động mới nhất trên các công cụ đã kết nối. Với mỗi
  mục, thường có sẵn vài hành động nhanh, đại loại như:

  | Hành động | Làm gì |
  | --- | --- |
  | **Trò chuyện về mục này** | Mở một cuộc trò chuyện về đúng mục đó, agent đã có sẵn ngữ cảnh |
  | **Trả lời** | Soạn trả lời cho mục đó |
  | **Tạo việc** | Đưa mục đó vào bảng nhiệm vụ của bạn (bài 13) |

- **Một chỗ xem thư**: các email từ tài khoản đã kết nối, xử lý ngay trong ứng dụng.

Điểm hay: bạn xử lý nhiều kênh ở một nơi. Điểm cần lưu ý: đây là bản tóm tắt, **không thay thế** hộp
thư gốc. Với việc quan trọng, mở nguồn gốc để kiểm.

## Phần 4. Gửi: phần rủi ro nhất, đọc kỹ

Agent có kết nối gửi được email và tin nhắn. Có **hai danh nghĩa** hoàn toàn khác nhau, và bạn phải
hiểu rõ.

| | Danh nghĩa bot | Thay bạn (on behalf) |
| --- | --- | --- |
| Người nhận thấy ai gửi | Trợ lý (bot) | **Bạn** |
| Khi nào dùng | Thông báo tự động, bản tin, nhắc việc | Trả lời khách, trao đổi công việc thật |
| Cách yêu cầu | Mặc định với tác vụ định kỳ | Nói rõ **"thay tôi"** hoặc **"nhân danh tôi"** |
| Rủi ro | Thấp. Ai cũng biết là máy gửi | **Cao.** Người nhận tưởng bạn viết |

Câu ví dụ:

```
Gửi tin nhắn vào kênh #kehoach thông báo cuộc họp dời sang 15:00 chiều mai.
```
Thường gửi với **danh nghĩa bot**.

```
Nhắn thay tôi cho anh Quang: hỏi anh ấy đã xem bản đề xuất chưa.
```
Có chữ **"thay tôi"** nên gửi **dưới tên bạn**.

### Năm quy tắc an toàn khi gửi

**Quy tắc 1. Mặc định là soạn nháp, không gửi.** Đưa câu này thành phản xạ:

```
Soạn nháp và đưa tôi xem. Tuyệt đối không gửi cho ai. Tôi sẽ nói khi nào được gửi.
```

**Quy tắc 2. Kiểm người nhận bằng mắt, mọi lần.** Trước khi đồng ý gửi, đọc lại đúng tên người nhận,
đúng kênh. Gửi sai người là lỗi không thu hồi được. Với tin nhắn, agent phải tra danh sách bạn bè
hoặc nhóm để tìm đúng người, và bước đó có thể chọn sai người trùng tên.

**Quy tắc 3. Nội dung nhạy cảm thì tự bạn gửi.** Thư liên quan tiền, hợp đồng, kỷ luật, từ chối,
xin lỗi khách lớn: để agent soạn, bạn copy và tự gửi từ hộp thư của bạn. Chậm hơn 30 giây, an toàn
hơn nhiều.

**Quy tắc 4. Một lần gửi, một lần xác nhận.** Đừng nói "gửi hết các thư này". Xác nhận từng cái.

**Quy tắc 5. Chỉ lên mức tự động sau khi đã chạy tay nhiều lần.** Đây là mức 5 của bài 04. Một loại
tin nhắn chỉ được gửi tự động sau khi bạn đã soạn tay ít nhất năm lần và không phải sửa gì.

### Câu yêu cầu mẫu cho việc trả lời an toàn

```
Đọc email mới nhất của <người gửi>. Soạn cho tôi bản trả lời:
- Trả lời đúng những câu họ hỏi, theo đúng thứ tự họ hỏi
- Nếu có câu tôi cần cung cấp thông tin mà bạn không biết, để [cần tôi bổ sung] chứ không tự đoán
- Giọng <giọng bạn muốn>, dưới 150 từ
Tuyệt đối không gửi. Đưa tôi xem trước, và ghi rõ bạn định gửi tới địa chỉ nào.
```

Câu **"ghi rõ bạn định gửi tới địa chỉ nào"** là chốt an toàn cuối. Nó buộc agent nói ra người nhận
để bạn kiểm, trước khi có bất cứ thứ gì được gửi.

## Thực hành

**Thực hành 1: kiểm điều kiện (5 phút).**

Nếu công cụ của bạn có kết nối hộp thư, mở phần cài đặt/tích hợp và ghi ra kênh nào **"Đã kết nối"**.
Rồi kiểm bằng agent:

```
Những kênh trao đổi nào tôi đã kết nối và bạn đọc được? Liệt kê rõ, và nói luôn kênh nào tôi chưa
kết nối.
```

Nếu bạn dùng chatbot thường không nối được hộp thư, ghi lại điều đó: bạn sẽ làm phần đọc bằng cách
dán nội dung vào.

**Thực hành 2: tổng quan đầu ngày (10 phút).**

Dùng câu "Tổng quan đầu ngày" ở Phần 2, nhưng thêm tiêu chí của riêng bạn:

```
Kiểm email và tin nhắn của tôi trong 24 giờ qua. Phân loại theo tiêu chí của tôi:
- GẤP: có khách hàng đang chờ, hoặc có mốc thời gian trong 48 giờ
- CẦN LÀM: việc của tôi nhưng chưa gấp
- BIẾT ĐỂ BIẾT: không cần tôi làm gì
Mỗi mục ghi ai gửi, kênh nào, và một câu vì sao xếp vào nhóm đó.
Nếu không truy cập được kênh nào, nói thẳng.
```

Sau đó **mở hộp thư thật** và đối chiếu. Đây là bước không được bỏ trong lần đầu: bạn cần biết nó bỏ
sót cái gì, và bỏ sót theo kiểu nào. (Với chatbot thường, hãy dán vào một mẻ email và tin nhắn đã
gỡ thông tin nhạy cảm rồi yêu cầu phân loại tương tự.)

**Thực hành 3: soạn nháp, không gửi (10 phút).**

Chọn một email thật cần trả lời. Dùng câu yêu cầu mẫu ở Phần 4. Kiểm ba việc:
- Nó có trả lời đúng các câu người ta hỏi không?
- Có chỗ nào nó tự đoán thông tin thay vì để [cần tôi bổ sung] không?
- Nó có ghi rõ định gửi tới địa chỉ nào không?

Rồi **tự bạn** copy và gửi từ hộp thư của bạn.

**Thực hành 4: gửi thật, việc rủi ro thấp (10 phút, nếu công cụ gửi được thay bạn).**

Chọn một việc thật sự vô hại: nhắn cho chính bạn, hoặc nhắn vào một kênh thử nghiệm.

```
Nhắn thay tôi cho chính tôi trên <kênh>: "Đây là tin nhắn thử từ trợ lý, xin bỏ qua."
Trước khi gửi, cho tôi biết bạn sẽ gửi tới đúng ai.
```

Xác nhận, để nó gửi, rồi mở ứng dụng gốc kiểm tin nhắn đã tới và **hiện tên ai là người gửi**. Bạn
cần thấy tận mắt sự khác biệt giữa hai danh nghĩa. Nếu công cụ của bạn không gửi được thay bạn, bỏ
qua thực hành này và ghi nhớ giới hạn đó.

**Thực hành 5: dùng trang tổng quan (5 phút, nếu công cụ có).**

Mở trang tổng quan, vào phần hộp tin. Chọn một mục, bấm **"Tạo việc"**. Kiểm nó đã vào bảng nhiệm vụ
(bài 13).

### Lưu ý riêng khi dùng chatbot AI thông thường

Nếu bạn dùng chatbot đám mây không nối vào hộp thư, cách làm là: **bạn copy nội dung email vào, nó
soạn trả lời, bạn copy về gửi.** Vẫn tiết kiệm thời gian viết, nhưng bạn làm phần vận chuyển.

Cảnh báo bảo mật quan trọng: copy nội dung email công việc vào một công cụ AI ngoài công ty là **đưa
nội dung đó ra ngoài**. Với email nội bộ, email có thông tin khách hàng, hay email có số liệu, đừng
làm. Đọc bài 18.

Cách dùng an toàn: dùng công cụ đó cho phần **câu chữ** mà bạn đã bỏ hết thông tin nhận dạng. Ví dụ:
*"Viết cho tôi một thư từ chối yêu cầu giảm giá, giọng lịch sự nhưng dứt khoát, dưới 120 từ"*, rồi
bạn tự điền tên và số vào.

## Bài tập

**Thời gian: 45 phút.**

1. Làm các thực hành ở trên phù hợp với công cụ của bạn.
2. Với Thực hành 2, đối chiếu hộp thư thật và điền bảng:

   | | Số mục agent nêu | Số mục thật có | Bỏ sót | Nêu thừa |
   | --- | --- | --- | --- | --- |
   | GẤP | | | | |
   | CẦN LÀM | | | | |
   | BIẾT ĐỂ BIẾT | | | | |

3. Viết ra **tiêu chí phân loại của riêng bạn** (thế nào là gấp với bạn), và đưa nó vào **bộ nhớ**
   (bài 08) để không phải gõ lại mỗi ngày.
4. Viết một **kỹ năng** tên "Tổng quan hộp thư đầu ngày" chứa câu yêu cầu và tiêu chí phân loại của
   bạn.
5. Viết ra 5 quy tắc an toàn khi gửi, bằng lời của bạn, và dán ở chỗ bạn thấy được.

**Tiêu chí đạt:**

- Agent nêu đúng ít nhất 80% các mục GẤP thật có trong hộp thư của bạn.
- Bạn đã gửi một tin nhắn thử ở cả hai danh nghĩa và thấy được khác biệt trên ứng dụng gốc (nếu công
  cụ của bạn gửi được thay bạn).
- Bạn có một kỹ năng dùng mỗi sáng, chỉ cần gõ một câu ngắn.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| "Tôi không truy cập được email của bạn" | Chưa kết nối, quyền đã hết hạn, hoặc công cụ vốn không nối được hộp thư | Kết nối lại trong phần cài đặt/tích hợp. Nếu là chatbot thường thì đây là giới hạn, không phải lỗi |
| Nó kiểm sai tài khoản | Bạn có nhiều tài khoản cùng kênh | Nói rõ tài khoản nào, hoặc đặt lại tài khoản mặc định |
| Ứng dụng nhắn tin báo không có tin nhắn nào | Chỉ có dữ liệu từ lúc bạn kết nối | Đúng như thiết kế của nền tảng. Không có cách lấy lại lịch sử cũ |
| Nó bỏ sót một email quan trọng | Tiêu chí phân loại của nó khác của bạn | Nêu rõ tiêu chí của bạn, và đưa vào bộ nhớ |
| Nó gửi trong khi bạn chỉ muốn nháp | Bạn không nói rõ | Luôn thêm "tuyệt đối không gửi, đưa tôi xem trước" |
| Gửi tới sai người trùng tên | Bước tra danh sách chọn sai | Luôn bắt nó ghi rõ người nhận trước khi gửi, và kiểm bằng mắt |
| Người nhận không biết ai gửi | Gửi bằng danh nghĩa bot cho việc cần danh nghĩa bạn | Thêm "thay tôi" hoặc "nhân danh tôi" |
| Bản tóm tắt hộp tin không khớp hộp thư gốc | Đây là bản tóm tắt, có độ trễ | Với việc quan trọng, mở nguồn gốc kiểm |

## Tự kiểm tra

1. Khác biệt giữa gửi danh nghĩa bot và gửi thay bạn? Cho ví dụ mỗi loại.
2. Câu nào bạn phải thêm để chắc chắn agent không gửi gì?
3. Vì sao một số ứng dụng nhắn tin không cho xem tin nhắn trước lúc kết nối?
4. Loại nội dung nào bạn nên tự gửi, không để agent gửi?
5. Bạn kiểm bản tóm tắt hộp thư có bỏ sót gì bằng cách nào?
6. Vì sao copy email công việc vào một công cụ AI ngoài công ty là việc cần cân nhắc?

## Mang về

- Một câu buổi sáng thay cho 50 phút đọc hộp thư. Nhưng phải nêu tiêu chí phân loại của bạn.
- Luôn thêm "nếu không truy cập được thì nói thẳng". Đây là chốt chống bịa quan trọng nhất.
- "Thay tôi" nghĩa là người nhận thấy tên bạn. Hiểu rõ trước khi dùng.
- Mặc định là soạn nháp. Việc gửi phải do bạn xác nhận từng lần.
- Nội dung nhạy cảm: agent soạn, bạn gửi. Và cân nhắc bảo mật trước khi đưa nội dung ra công cụ ngoài.

## Bài tiếp theo

[Bài 13. Việc, bảng nhiệm vụ và quản lý dự án](../13-viec-va-du-an/README.md)
