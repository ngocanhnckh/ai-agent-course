# Bài 04. Giao việc thay vì hỏi

Bài 03 dạy bạn **viết** yêu cầu. Bài này dạy bạn **giao việc**, một chuyện khác hẳn.

Khác biệt: hỏi thì bạn nhận về thông tin và vẫn phải tự làm. Giao việc thì bạn nhận về **kết quả
đã xong**. Phần lớn người dùng AI mắc kẹt cả năm ở mức "hỏi", và đó là lý do họ chỉ tiết kiệm được
5 phút mỗi lần thay vì 50 phút.

## Tình huống

Anh Tuấn, quản lý dự án, mỗi thứ Hai mất 90 phút làm báo cáo tiến độ.

**Cách anh dùng AI trong tháng đầu:** hỏi "cấu trúc báo cáo tiến độ nên có gì", "cách viết phần
rủi ro thế nào", "tóm tắt giúp tôi đoạn này". Rồi anh tự ghép lại. Từ 90 phút xuống 70 phút.

**Cách anh dùng sau khi học giao việc:** một yêu cầu duy nhất, trong đó anh nói rõ: lấy dữ liệu ở
đâu, báo cáo gồm những phần nào, ai đọc, dài bao nhiêu, xuất ra tệp gì, chỗ nào phải hỏi anh trước.
Từ 90 phút xuống 15 phút, trong đó 12 phút là anh đọc và sửa.

Cùng một công cụ. Khác nhau ở chỗ anh chuyển từ **người làm có trợ lý tra cứu** sang
**người giao việc và duyệt kết quả**.

## Mục tiêu bài học

- [ ] Phân biệt "hỏi" và "giao việc", và nhận ra mình đang ở mức nào
- [ ] Viết được "định nghĩa hoàn thành" cho một việc
- [ ] Dùng được 5 mức tự chủ, và chọn đúng mức cho từng việc
- [ ] Đặt được chốt duyệt để agent không tự làm chuyện không nên tự làm
- [ ] Có một bản giao việc mẫu dùng cho việc thật hằng tuần của bạn

## Phần 1. Hỏi và giao việc

| | Hỏi | Giao việc |
| --- | --- | --- |
| Bạn nói | "Cách viết biên bản họp thế nào?" | "Viết biên bản cho cuộc họp trong tệp đính kèm" |
| Nhận về | Kiến thức | Sản phẩm |
| Sau đó bạn phải | Tự làm | Đọc và duyệt |
| Tiết kiệm | 5 tới 10 phút | 30 tới 80 phút |
| Đo được không | Khó | Được: trước bao nhiêu phút, sau bao nhiêu phút |

Cách nhận ra mình đang ở mức "hỏi": yêu cầu của bạn bắt đầu bằng những chữ này.

| Dấu hiệu bạn đang hỏi | Đổi thành giao việc |
| --- | --- |
| "Làm thế nào để..." | "Hãy làm... và giao cho tôi..." |
| "Cho tôi vài ý tưởng về..." | "Chọn ra 3 phương án tốt nhất cho..., mỗi phương án 1 câu ưu điểm 1 câu rủi ro, và nói rõ bạn khuyên cái nào" |
| "Bạn nghĩ gì về..." | "Đánh giá... theo 4 tiêu chí sau, cho điểm từng tiêu chí, và kết luận nên hay không nên" |
| "Giải thích cho tôi..." | Giữ nguyên. Có lúc bạn thật sự cần học, và đó là dùng đúng |
| "Tóm tắt đoạn này" | "Đọc tệp này, rút ra 5 điểm liên quan tới quyết định X, và soạn cho tôi bản ghi nhớ một trang" |

Lưu ý ở dòng thứ tư: **không phải mọi thứ đều nên giao việc.** Khi bạn cần hiểu để ra quyết định,
hỏi là đúng. Cái sai là hỏi trong khi bạn thật ra muốn kết quả.

## Phần 2. Định nghĩa hoàn thành

Đây là công cụ mạnh nhất của bài này. Trước khi giao việc, trả lời một câu:
**"Làm xong nghĩa là gì, kiểm bằng cách nào?"**

Nếu bạn không trả lời được, agent chắc chắn không trả lời được, và kết quả sẽ lệch.

Một định nghĩa hoàn thành tốt có 3 dòng:

```
Xong nghĩa là:
- Có đủ <những phần bắt buộc>
- Mọi con số đều <kiểm được từ nguồn nào>
- Tôi đọc xong <ai đọc> không phải hỏi lại câu nào
```

Ví dụ thật, cho báo cáo tiến độ của anh Tuấn:

```
Xong nghĩa là:
- Có đủ 4 phần: việc đã xong tuần này, việc đang chạy kèm phần trăm, rủi ro, việc cần cấp trên quyết
- Mỗi việc đều có mã issue trên trình quản lý công việc để tôi tra lại được
- Giám đốc đọc trên điện thoại trong 2 phút và không phải hỏi lại "cái này là gì"
```

Rồi bạn **dán nguyên phần đó vào yêu cầu**. Agent dùng nó để tự kiểm ở bước 4 của vòng làm việc
(xem bài 01), nên chất lượng tăng ngay mà bạn không phải nhắc lại.

## Phần 3. Năm mức tự chủ

Không phải việc nào cũng để agent làm hết. Chọn mức, và nói rõ mức đó trong yêu cầu.

| Mức | Agent được làm gì | Câu bạn viết trong yêu cầu | Dùng cho |
| --- | --- | --- | --- |
| **1. Chỉ đề xuất** | Nêu kế hoạch, không làm | "Nêu kế hoạch, đừng làm gì, đợi tôi duyệt" | Việc lớn, lần đầu, rủi ro cao |
| **2. Làm nháp** | Làm ra bản nháp, không gửi, không lưu vào đâu | "Soạn nháp và đưa tôi xem, đừng gửi cho ai" | Email, thư khách hàng, thông báo |
| **3. Làm và lưu** | Làm xong, ghi vào tệp hoặc ghi chú của bạn | "Làm xong thì lưu thành tệp Word trong thư mục dự án" | Báo cáo nội bộ, tài liệu làm việc |
| **4. Làm và cập nhật hệ thống** | Cập nhật trình quản lý công việc, ghi vào bảng dữ liệu | "Cập nhật trạng thái các nhiệm vụ tương ứng" | Việc lặp lại, đã tin, sai thì sửa được |
| **5. Làm và gửi ra ngoài** | Gửi email, gửi tin nhắn | "Gửi thẳng cho nhóm trong kênh #kehoach" | Chỉ khi đã chạy thử nhiều lần và rủi ro thấp |

Nguyên tắc nghề: **mức 5 phải được kiếm, không được cho.** Một việc chỉ lên mức 5 sau khi bạn đã
chạy nó ở mức 2 hoặc 3 ít nhất năm lần và không phải sửa gì đáng kể.

Lưu ý về mức 4 và 5: chúng chỉ áp dụng khi công cụ AI của bạn **có kết nối vào hệ thống công ty**
(email, trình quản lý công việc, kho tài liệu). Một chatbot AI thông thường trên đám mây không cập
nhật được nhiệm vụ hay gửi email thay bạn (trừ khi bạn cấu hình thêm công cụ bên thứ ba), nên với
loại đó bạn chỉ dùng tới mức 3. Điều này có mặt tốt: ít rủi ro hơn. Bài 06 và bài 18 nói kỹ về
chuyện kết nối và quyền.

Với những việc gửi ra ngoài, hãy nói rõ trong yêu cầu:

```
Tuyệt đối không gửi cho ai. Soạn xong đưa tôi xem trước. Tôi sẽ nói khi nào được gửi.
```

Nhiều agent mặc định đã cẩn thận với việc gửi đi, nhưng nói rõ vẫn tốt hơn. Bài 12 nói thêm về
chuyện gửi "thay tôi" và gửi "danh nghĩa bot".

## Phần 4. Bản giao việc mẫu

Đây là mẫu bạn nên có cho mỗi việc thật hằng tuần. Viết một lần, dùng mãi (và từ bài 09 thì đóng
thành kỹ năng).

```
VIỆC: <tên việc, ví dụ: Báo cáo tiến độ tuần dự án ABC>

BỐI CẢNH
Tôi là <vai trò>. Việc này gửi cho <ai>, họ quan tâm nhất <điều gì>.
Việc này làm <tần suất>.

NGUYÊN LIỆU
- <tệp / kho tri thức / bảng nhiệm vụ / dự án nào>
- <những gì tôi đưa thêm mỗi lần>

CÁC PHẦN BẮT BUỘC
1. <phần 1>
2. <phần 2>
3. <phần 3>

TIÊU CHUẨN
- Độ dài: <con số>
- Giọng: <mô tả cụ thể, hoặc "theo bản mẫu tôi dán dưới">
- Không được: <những gì tuyệt đối tránh>

XONG NGHĨA LÀ
- <điều kiện 1>
- <điều kiện 2>
- <điều kiện 3>

MỨC TỰ CHỦ
<một trong 5 mức, viết rõ>

GIAO NỘP
<chat / tệp Word / Excel / slide>, <ngôn ngữ>
```

Nghe dài, nhưng bạn viết một lần cho một việc lặp lại hằng tuần. Chi phí 10 phút, thu về vài giờ
mỗi tháng.

## Thực hành

**Thực hành, khoảng 30 phút.** Lấy việc thật của bạn, làm trên bất kỳ công cụ AI nào bạn dùng.

Bước 1. Viết định nghĩa hoàn thành **trước** khi mở ứng dụng. Trên giấy. Ba dòng.

Bước 2. Mở một **cuộc trò chuyện mới**, điền bản giao việc mẫu ở trên, chọn **mức 2 (làm nháp)**.

Bước 3. Trước khi nó làm, thêm một dòng cuối:

```
Trước khi bắt đầu, nêu lại cho tôi 3 điều: bạn hiểu việc này là gì, bạn sẽ lấy thông tin ở đâu,
và bạn dự định trả về cái gì. Nếu có chỗ nào tôi chưa nói rõ, hỏi tôi. Tôi xác nhận rồi bạn mới làm.
```

Bước 4. Đọc phần nó nêu lại. Đây là lúc bạn thấy được **nó hiểu việc như thế nào**, và sửa cực rẻ.
Nếu nó hiểu sai, bạn chỉ mất 30 giây để chỉnh, thay vì đọc một bản 3 trang sai hướng.

Bước 5. Cho nó làm. Khi có kết quả, đối chiếu với đúng ba dòng "xong nghĩa là" bạn viết ở Bước 1.
Chấm: đạt mấy trong ba điều kiện?

Bước 6. Nếu thiếu điều kiện nào, nói đúng điều kiện đó:

```
Điều kiện thứ hai chưa đạt: có 4 con số mà tôi không tra lại được từ nguồn nào.
Bổ sung nguồn cho từng con số. Giữ nguyên mọi thứ khác.
```

Bước 7. Ghi lại: việc này bạn tự làm mất bao nhiêu phút, và vừa rồi mất bao nhiêu phút. Ghi ra
giấy, bạn sẽ cần số này ở bài 21.

**Toàn bộ cách nghĩ của bài này dùng được trên mọi công cụ.** Vài khác biệt thực tế tuỳ công cụ:

1. **Mức tự chủ khả dụng.** Nếu công cụ của bạn là chatbot đám mây thông thường, mức 4 và 5 gần
   như không áp dụng (nó không cập nhật nhiệm vụ hay gửi email thay bạn), nên bạn dừng ở mức 3.
   Nếu là agent có kết nối hệ thống công ty, bạn dùng được cả 5 mức — càng phải cẩn thận với mức 4, 5.
2. **Nguyên liệu.** Với chatbot đám mây, không có sẵn bảng nhiệm vụ hay kho tri thức nội bộ; bạn
   tự tải tệp lên hoặc dán nội dung vào. Với agent có kết nối, bạn có thể trỏ thẳng vào nguồn nội bộ.
3. **Lưu bản giao việc mẫu để dùng lại.** Hầu hết công cụ có cách đóng gói một việc lặp lại: trên
   ChatGPT là Projects hoặc Custom GPT, trên Claude là Projects, trên Gemini là Gems, và nhiều
   công cụ nội bộ có mục kỹ năng/hồ sơ tương tự. Đặt bản giao việc mẫu vào phần hướng dẫn, tải tệp
   nền vào đó; mỗi tuần bạn chỉ cần mở nó ra và đưa dữ liệu mới.

Thử: tạo một chỗ chứa việc lặp lại (Project / Custom GPT / Gem, tuỳ công cụ) đặt đúng tên việc
thật của bạn, dán bản giao việc mẫu vào phần hướng dẫn, rồi giao việc chỉ bằng một câu ngắn. So với
lần bạn phải gõ lại cả yêu cầu từ đầu.

## Bài tập

**Thời gian: 45 phút.**

1. Chọn việc thật hằng tuần của bạn. Viết **bản giao việc mẫu** đầy đủ theo khung ở Phần 4.
2. Chạy nó ở **mức 2** trên công cụ của bạn. Ghi lại kết quả đạt mấy trong ba điều kiện "xong nghĩa là".
3. Sửa bản giao việc mẫu dựa trên chỗ thiếu, chạy lại lần hai.
4. Điền bảng đo:

   | | Tôi tự làm | Lần 1 (giao việc) | Lần 2 (sau khi sửa mẫu) |
   | --- | --- | --- | --- |
   | Thời gian (phút) | | | |
   | Số chỗ tôi phải sửa | | | |
   | Đạt mấy trong 3 điều kiện | | | |

5. Chọn một việc khác trong tuần của bạn và xác định nó nên ở **mức tự chủ nào**, kèm lý do một câu.

**Tiêu chí đạt:**

- Bạn có một bản giao việc mẫu viết ra, lưu lại, dùng lại được tuần sau.
- Lần 2 phải tốt hơn lần 1 ở ít nhất một điều kiện.
- Bạn có con số thời gian thật, không phải cảm giác.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| "Giao việc mà vẫn phải sửa hết" | Chưa có định nghĩa hoàn thành, nên nó không biết đích | Viết ba dòng "xong nghĩa là" và dán vào yêu cầu |
| Nó làm quá tay: bạn nhờ soạn nháp, nó gửi luôn | Bạn chưa nói mức tự chủ | Luôn viết rõ mức. Với việc gửi ra ngoài, viết "đừng gửi cho ai" |
| Nó hiểu sai việc, phát hiện khi đã làm xong hết | Không có bước nêu lại cách hiểu | Thêm bước 3 ở phần thực hành: bắt nó nêu lại cách hiểu trước khi làm |
| Bản giao việc mẫu dài, mỗi lần dán lại rất mệt | Bạn đang làm bằng tay việc mà kỹ năng làm hộ | Bài 09: đóng bản mẫu này thành một kỹ năng |
| Giao việc lớn, nó làm nửa vời rồi dừng | Việc quá lớn cho một lượt | Bài 16: chia thành các giai đoạn, hoặc để nó mở tác vụ chuyên sâu |
| Không đo được tiết kiệm bao nhiêu | Bạn không ghi số phút trước và sau | Ghi ngay từ hôm nay. Bài 21 cần số này |

## Tự kiểm tra

1. Ba dấu hiệu cho biết bạn đang "hỏi" thay vì "giao việc"?
2. Viết định nghĩa hoàn thành ba dòng cho một việc thật của bạn, ngay bây giờ.
3. Mức tự chủ nào cho việc "gửi thông báo nghỉ lễ cho toàn công ty"? Vì sao?
4. Vì sao phải bắt agent nêu lại cách hiểu trước khi làm việc lớn?
5. Việc gì trong công việc bạn thì "hỏi" mới đúng, và không nên chuyển thành giao việc?

## Mang về

- Hỏi thì nhận thông tin, giao việc thì nhận kết quả. Đo bằng phút để thấy khác biệt.
- Không viết được "xong nghĩa là gì" thì đừng giao. Agent không đoán được đích của bạn.
- Nói rõ mức tự chủ. Mức 5 (gửi ra ngoài) phải được kiếm sau nhiều lần chạy thử.
- Mức 4, 5 chỉ có với agent kết nối hệ thống công ty; chatbot đám mây thường dừng ở mức 3.
- Bắt nó nêu lại cách hiểu trước khi làm việc lớn. Đây là 30 giây đáng giá nhất.

## Bài tiếp theo

[Bài 05. Cho agent đủ ngữ cảnh: tệp, ảnh, thư mục](../05-ngu-canh-va-tep/README.md)
