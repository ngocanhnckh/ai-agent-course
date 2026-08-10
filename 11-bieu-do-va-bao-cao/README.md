# Bài 11. Biểu đồ, sơ đồ và báo cáo có số

Một bảng số dài 40 dòng thì không ai đọc. Cùng dữ liệu đó vẽ thành một biểu đồ thì giám đốc hiểu
trong 5 giây. Bài này dạy bạn lấy được cả hai thứ: **hình để hiểu** và **số để tin**.

## Tình huống

Chị Trang phải trình bày tình hình chi phí 6 tháng cho ban giám đốc. Chị có một tệp Excel 300 dòng.

Cách cũ: chị ngồi 2 tiếng trong Excel, dựng 4 biểu đồ, copy sang PowerPoint, sửa màu, sửa nhãn, rồi
viết phần nhận xét.

Cách mới: chị đưa tệp cho agent, nói rõ cần trả lời 4 câu hỏi gì, và nhận về các biểu đồ kèm phần
nhận xét có số. Chị dành 2 tiếng đó để chuẩn bị trả lời chất vấn, việc mà chỉ chị làm được.

## Mục tiêu bài học

- [ ] Chọn đúng loại hình cho đúng câu hỏi
- [ ] Yêu cầu được sơ đồ quy trình, sơ đồ luồng, tiến độ, và các loại biểu đồ số
- [ ] Chuẩn bị dữ liệu đúng cách để agent phân tích được
- [ ] Kiểm số trên biểu đồ có khớp nguồn
- [ ] Viết được phần nhận xét có giá trị, không phải mô tả lại biểu đồ

## Phần 1. Hai loại hình khác nhau hoàn toàn

Đừng nhầm hai loại này, vì cách yêu cầu khác nhau.

**Loại 1: sơ đồ (vẽ từ mô tả).** Không cần dữ liệu. Bạn tả bằng lời, agent vẽ.
Ví dụ: quy trình duyệt chi, sơ đồ tổ chức, các bước xử lý đơn hàng, tiến độ dự án.

**Loại 2: biểu đồ số (vẽ từ dữ liệu).** Cần dữ liệu thật. Agent đọc dữ liệu, tính, rồi vẽ.
Ví dụ: chi phí theo tháng, doanh thu theo phân khúc, số lượng đơn theo khu vực.

| | Sơ đồ | Biểu đồ số |
| --- | --- | --- |
| Cần gì | Chỉ mô tả bằng lời | Tệp dữ liệu thật |
| Xuất hiện ở đâu | Ngay trong chat, xem được, phóng to được | Ảnh biểu đồ kèm báo cáo phân tích |
| Sửa nhanh không | Rất nhanh, nói một câu là sửa | Chậm hơn, phải tính lại |
| Dùng cho | Giải thích quy trình, cấu trúc, luồng việc | Trình bày số liệu, so sánh, xu hướng |

## Phần 2. Sơ đồ: chọn đúng loại

Agent vẽ được nhiều loại sơ đồ. Bạn không cần biết tên kỹ thuật, chỉ cần **tả đúng loại quan hệ**.

| Bạn muốn thể hiện | Nói thế nào | Loại sơ đồ nó vẽ |
| --- | --- | --- |
| Các bước nối nhau, có nhánh điều kiện | "Vẽ sơ đồ quy trình, có nhánh nếu duyệt và nếu từ chối" | Sơ đồ luồng |
| Ai gửi gì cho ai, theo thứ tự thời gian | "Vẽ sơ đồ trao đổi giữa khách, nhân viên bán hàng và kho, theo thứ tự" | Sơ đồ tuần tự |
| Tiến độ theo thời gian, các mốc | "Vẽ biểu đồ tiến độ dự án, các giai đoạn kèm ngày bắt đầu và kết thúc" | Biểu đồ Gantt |
| Tỷ trọng, phần trăm của một tổng | "Vẽ hình tròn tỷ trọng chi phí theo hạng mục" | Hình tròn |
| So sánh theo cột, hoặc xu hướng theo đường | "Vẽ biểu đồ cột doanh thu 4 quý, kèm đường xu hướng" | Cột và đường |
| Xếp ưu tiên theo hai trục | "Vẽ ma trận ưu tiên, trục ngang là công sức, trục dọc là giá trị" | Ma trận bốn ô |
| Cấu trúc tổ chức, phân cấp | "Vẽ sơ đồ tổ chức phòng tôi, 3 cấp" | Sơ đồ luồng dạng cây |

Cách hiển thị sơ đồ tùy công cụ. Một số công cụ hiện sơ đồ thành hình xem được ngay trong chat, kèm
các nút phóng to, thu nhỏ, đặt lại để xem cho rõ. Một số công cụ khác chỉ viết ra **mã sơ đồ** (dạng
văn bản), và bạn phải dán mã đó vào một công cụ vẽ sơ đồ để xem thành hình; với các công cụ này, cách
chắc hơn là nhờ nó xuất sơ đồ thành **ảnh** hoặc đưa thẳng vào **slide**.

### Ví dụ yêu cầu tốt cho một sơ đồ quy trình

```
Vẽ sơ đồ quy trình duyệt chi của công ty tôi:
- Nhân viên lập đề nghị chi
- Trưởng bộ phận xem: nếu dưới 5 triệu thì duyệt luôn, nếu từ 5 triệu trở lên thì chuyển kế toán trưởng
- Kế toán trưởng xem: nếu dưới 50 triệu thì duyệt, nếu từ 50 triệu thì chuyển giám đốc
- Giám đốc duyệt hoặc từ chối
- Duyệt rồi thì kế toán chi tiền và lưu hồ sơ
- Từ chối ở bất kỳ bước nào thì trả lại nhân viên kèm lý do

Nhãn trong sơ đồ viết ngắn, mỗi nhãn dưới 6 từ. Tiếng Việt đủ dấu.
```

Sau khi có sơ đồ, sửa từng chỗ:

```
Đúng rồi. Sửa hai chỗ: mốc 5 triệu đổi thành 10 triệu, và thêm một bước sau khi giám đốc duyệt là
"Thư ký vào sổ theo dõi". Giữ nguyên mọi thứ khác.
```

### Lưu ý về dấu tiếng Việt trong sơ đồ

Nhãn trong sơ đồ nên **ngắn**. Nếu bạn thấy sơ đồ không hiện ra được, hoặc nhãn bị lỗi, thử:

```
Sơ đồ không hiện được. Vẽ lại với nhãn ngắn hơn, mỗi nhãn dưới 5 từ, và đặt mỗi nhãn trong dấu
ngoặc kép. Giữ đầy đủ dấu tiếng Việt.
```

Nếu vẫn lỗi, cách chắc chắn nhất: nhờ nó xuất sơ đồ thành **ảnh** hoặc đưa vào **slide**.

## Phần 3. Biểu đồ số: chuẩn bị dữ liệu

Đây là chỗ quyết định thành công. Agent phân tích tốt khi dữ liệu **sạch và một nguồn**. Lưu ý về
bảo mật: nếu bạn dùng một chatbot đám mây thông thường, đừng tải tệp số liệu nội bộ lên (xem bài 18);
hãy dùng dữ liệu công khai, hoặc dùng một AI agent có kết nối an toàn vào hệ thống công ty cho dữ
liệu thật.

### Ba việc bạn phải làm trước khi đưa dữ liệu

**1. Một nguồn duy nhất.** Đừng đưa 5 tệp và nhờ nó tự ghép. Nếu số liệu nằm ở nhiều nơi, hãy nhờ nó
gộp trước thành một bảng, bạn kiểm bảng đó, rồi mới phân tích.

**2. Có tiêu đề cột rõ ràng.** `Thang`, `Hang muc`, `So tien` tốt hơn `Cột 1`, `Cột 2`. Có dấu tiếng
Việt trong tiêu đề cột cũng được, miễn là rõ.

**3. Bỏ các dòng rác.** Dòng tổng cộng nằm giữa bảng, dòng trống, ô gộp nhiều dòng, chú thích nằm
lẫn trong dữ liệu: tất cả đều gây sai. Nếu bảng Excel của bạn có nhiều thứ đó, cách nhanh nhất là
xuất phần dữ liệu thuần ra một tệp CSV.

### Câu yêu cầu mẫu cho phân tích số liệu

```
Đính kèm: chi-phi-6-thang.xlsx

Phân tích tệp này và trả lời 4 câu hỏi, mỗi câu một biểu đồ:
1. Chi phí tổng theo từng tháng, có tăng hay giảm?
2. Ba hạng mục chi lớn nhất, chiếm bao nhiêu phần trăm tổng?
3. Hạng mục nào tăng nhanh nhất so với tháng đầu?
4. Tháng nào bất thường so với các tháng còn lại?

Với mỗi biểu đồ: kèm bảng số liệu đã dùng để vẽ, để tôi đối chiếu.
Sau đó viết phần nhận xét: mỗi câu hỏi 2 tới 3 câu, có số cụ thể, và nói rõ điều gì cần làm.
Nhãn trên biểu đồ bằng tiếng Việt đủ dấu.
```

Ba điểm quan trọng trong yêu cầu trên:

- **Nêu câu hỏi, không nêu loại biểu đồ.** Bạn nói "có tăng hay giảm", nó tự chọn biểu đồ đường. Bạn
  nói "chiếm bao nhiêu phần trăm", nó chọn hình tròn. Cách này cho kết quả tốt hơn là bạn tự chọn.
- **"Kèm bảng số liệu đã dùng để vẽ".** Đây là câu cứu bạn. Không có bảng đó, bạn không kiểm được
  biểu đồ có đúng không.
- **"Nói rõ điều gì cần làm".** Nếu không yêu cầu, phần nhận xét sẽ chỉ mô tả lại biểu đồ, vô giá trị.

Với việc phân tích, nhiều công cụ giao cho một **trợ lý phân tích số liệu** chuyên trách (hoặc một
công cụ chạy mã bên trong). Bạn sẽ thấy nó tạo ra một báo cáo kèm các ảnh biểu đồ, đôi khi mất vài
phút. Đó là hành vi bình thường.

### Lưu ý về nhãn tiếng Việt trên biểu đồ

Nhãn tiếng Việt trên biểu đồ **hay bị mất dấu** ở nhiều công cụ, vì phông chữ mặc định của môi trường
vẽ. Cách xử lý: yêu cầu *"dùng phông chữ hỗ trợ tiếng Việt cho nhãn biểu đồ"*, và nếu vẫn lỗi thì yêu
cầu *"để nhãn bằng tiếng Anh, phần nhận xét bằng tiếng Việt"*.

## Phần 4. Kiểm số trên biểu đồ

Biểu đồ sai nguy hiểm hơn số sai, vì nó **trông rất thuyết phục**. Quy trình kiểm 3 phút:

1. **Kiểm tổng.** Lấy một biểu đồ có tổng (ví dụ hình tròn chi phí). Cộng các phần lại. Có khớp tổng
   trong tệp gốc không?
2. **Kiểm hai điểm cực.** Giá trị lớn nhất và nhỏ nhất trên biểu đồ, tra lại trong tệp gốc.
3. **Kiểm trục.** Trục dọc có bắt đầu từ 0 không? Nếu không, mức chênh lệch trông to hơn thực tế.
   Nếu bạn không muốn vậy: *"vẽ lại với trục dọc bắt đầu từ 0"*.
4. **Kiểm đơn vị.** Triệu hay tỷ, đồng hay nghìn đồng. Đây là chỗ sai thường xuyên với số liệu Việt Nam.

Nếu bạn thấy lệch, nói cụ thể:

```
Biểu đồ 2 sai: tổng các phần là 4,1 tỷ nhưng tổng trong tệp gốc là 4,38 tỷ. Kiểm lại xem bạn đã bỏ
sót hạng mục nào, và cho tôi xem bảng số liệu bạn đã dùng.
```

## Phần 5. Phần nhận xét: chỗ tạo giá trị thật

Đây là chỗ phân biệt một báo cáo tốt và một báo cáo đầy hình.

| Nhận xét vô giá trị | Nhận xét có giá trị |
| --- | --- |
| "Chi phí tháng 6 cao nhất trong 6 tháng" | "Chi phí tháng 6 là 890 triệu, cao hơn mức trung bình 5 tháng trước 34%. Nguyên nhân chính là chi phí thuê thiết bị 210 triệu, phát sinh do dự án Minh Long dùng thêm 2 máy. Việc này kết thúc tháng 7 nên tháng 8 dự kiến trở về mức 650 triệu." |
| "Ba hạng mục lớn nhất chiếm 68%" | "Ba hạng mục lớn nhất chiếm 68% tổng chi, nên mọi nỗ lực tiết giảm nên tập trung vào đây thay vì rải đều. Riêng chi phí đi lại (19%) là hạng mục duy nhất tăng liên tục 6 tháng, nên rà lại trước." |

Câu yêu cầu để nhận được loại thứ hai:

```
Phần nhận xét cho mỗi biểu đồ phải có: con số cụ thể, so sánh với một mốc (kỳ trước hoặc trung
bình), một giả thuyết về nguyên nhân, và một việc cần làm. Nếu bạn không biết nguyên nhân thì ghi
rõ "cần kiểm tra thêm", đừng suy đoán như thể đã biết.
```

Câu cuối rất quan trọng: nó cho phép agent nói "tôi không biết", và đó là điều bạn muốn.

## Thực hành

Làm trên bất kỳ công cụ AI nào phân tích được tệp và vẽ được biểu đồ. Chọn tệp phù hợp mức bảo mật:
dữ liệu công khai cho chatbot đám mây, dữ liệu thật của công ty cho agent có kết nối an toàn (bài 18).

**Thực hành 1: sơ đồ quy trình phòng bạn (15 phút).**

Tả bằng lời một quy trình thật của bộ phận bạn, có ít nhất 2 nhánh điều kiện. Yêu cầu vẽ sơ đồ.
Sau đó sửa 2 lần bằng các câu "sửa đúng chỗ này, giữ nguyên mọi thứ khác". Nếu công cụ chỉ trả về mã
sơ đồ chứ không hiện hình, nhờ nó xuất thành ảnh hoặc đưa vào slide.

Cuối cùng:

```
Đưa sơ đồ này vào một tệp Word kèm phần mô tả từng bước bằng chữ, để tôi dùng làm tài liệu hướng dẫn
cho người mới.
```

**Thực hành 2: phân tích số liệu thật (20 phút).**

Dùng một tệp số liệu thật của bạn (hoặc một bộ dữ liệu công khai nếu công cụ là chatbot đám mây), và
**4 câu hỏi** bạn thật sự muốn biết. Dùng câu yêu cầu mẫu ở Phần 3.

Rồi làm đủ 4 bước kiểm ở Phần 4. Ghi lại: có lệch chỗ nào không?

**Thực hành 3: bắt nó nói "không biết" (5 phút).**

```
Trong tệp này, có yếu tố nào cho biết nguyên nhân của mức tăng ở <tháng nào> không? Nếu dữ liệu
không cho biết nguyên nhân, hãy nói thẳng là không đủ dữ liệu để kết luận, và liệt kê những dữ liệu
nào tôi cần bổ sung.
```

Câu trả lời tốt là câu nói thẳng "dữ liệu này không cho biết nguyên nhân". Nếu nó vẫn đưa ra nguyên
nhân đầy tự tin, đó là suy đoán, và bạn biết mình phải cẩn thận với báo cáo này.

**Thực hành 4: ghép thành bộ slide (10 phút).**

```
Ghép các biểu đồ và phần nhận xét thành bộ slide 6 trang cho cuộc họp ban giám đốc. Mỗi slide: một
biểu đồ và tối đa 3 dòng nhận xét. Slide cuối là 3 đề xuất kèm người phụ trách và mốc thời gian.
Tiếng Việt đủ dấu.
```

**So sánh giữa các công cụ (tùy chọn).** Nếu bạn dùng nhiều công cụ, lấy một bộ dữ liệu **công khai**
(ví dụ số liệu thống kê bạn tải từ trang chính thức), phân tích trên hai công cụ khác nhau, và so
chất lượng biểu đồ, cách hiển thị sơ đồ, và phần nhận xét.

## Bài tập

**Thời gian: 50 phút.**

1. Làm cả 4 thực hành với dữ liệu thật của bạn (chọn tệp phù hợp mức bảo mật của công cụ).
2. Nộp bảng kiểm số:

   | Hạng mục kiểm | Kết quả |
   | --- | --- |
   | Tổng các phần khớp tổng tệp gốc | |
   | Giá trị lớn nhất khớp tệp gốc | |
   | Giá trị nhỏ nhất khớp tệp gốc | |
   | Trục dọc bắt đầu từ 0 | |
   | Đơn vị ghi rõ và đúng | |
   | Nhãn tiếng Việt đủ dấu | |

3. Với phần nhận xét, chấm mỗi mục theo 4 tiêu chí: có số, có so sánh mốc, có giả thuyết nguyên
   nhân, có việc cần làm. Mục nào thiếu thì yêu cầu bổ sung.
4. Đưa các câu yêu cầu tốt nhất của bài này (câu yêu cầu phân tích 4 câu hỏi, câu yêu cầu nhận xét)
   vào một **kỹ năng** tên "Báo cáo số liệu có biểu đồ".

**Tiêu chí đạt:**

- Ít nhất một sơ đồ quy trình đúng thực tế phòng bạn, đã sửa 2 lượt.
- Bốn biểu đồ có bảng số liệu kèm theo, và bạn đã kiểm khớp ít nhất 3 con số.
- Phần nhận xét có đủ 4 tiêu chí cho mỗi biểu đồ.
- Một lần agent nói thẳng "dữ liệu không đủ để kết luận".

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Sơ đồ không hiện ra | Nhãn quá dài hoặc có ký tự gây lỗi, hoặc công cụ chỉ trả mã sơ đồ | Yêu cầu nhãn ngắn, đặt trong ngoặc kép. Hoặc xuất thành ảnh / đưa vào slide |
| Số trên biểu đồ không khớp tệp | Nó bỏ sót dòng, hoặc lấy sai cột, hoặc bảng có dòng tổng nằm giữa | Yêu cầu xem bảng số liệu đã dùng, chỉ ra chỗ lệch, và dọn tệp nguồn |
| Nhãn tiếng Việt trên biểu đồ mất dấu | Phông chữ của môi trường vẽ | Yêu cầu phông hỗ trợ tiếng Việt. Không được thì nhãn tiếng Anh, nhận xét tiếng Việt |
| Nó chọn loại biểu đồ không phù hợp | Bạn nêu loại biểu đồ thay vì nêu câu hỏi | Nêu câu hỏi cần trả lời, để nó chọn |
| Phần nhận xét chỉ mô tả lại biểu đồ | Bạn không yêu cầu 4 tiêu chí | Dùng câu yêu cầu ở Phần 5 |
| Nó tự tin đưa nguyên nhân mà dữ liệu không có | Bạn không cho nó đường nói "không biết" | Luôn thêm "nếu không đủ dữ liệu thì nói thẳng" |
| Phân tích rất lâu, nhiều phút | Việc nặng, đang giao cho trợ lý phân tích chuyên | Bình thường. Đợi, hoặc xem bài 16 về tác vụ chuyên sâu |
| Đưa 5 tệp, kết quả lộn xộn | Nhiều nguồn không ghép được tự động | Nhờ gộp thành một bảng trước, bạn kiểm bảng đó, rồi mới phân tích |

## Tự kiểm tra

1. Sơ đồ và biểu đồ số khác nhau ở chỗ nào về mặt bạn phải chuẩn bị gì?
2. Bạn nên nói "vẽ hình tròn" hay nên nói "cho tôi biết tỷ trọng"? Vì sao?
3. Câu nào bạn phải luôn thêm để kiểm được biểu đồ?
4. Bốn bước kiểm một biểu đồ số?
5. Bốn tiêu chí của một phần nhận xét có giá trị?
6. Ba việc bạn phải làm với tệp Excel trước khi đưa cho agent phân tích?

## Mang về

- Nêu **câu hỏi cần trả lời**, đừng nêu loại biểu đồ. Agent chọn hình tốt hơn bạn.
- Luôn yêu cầu **bảng số liệu kèm theo biểu đồ**. Không có nó thì bạn không kiểm được gì.
- Biểu đồ sai thuyết phục hơn số sai. Kiểm tổng, hai điểm cực, trục, và đơn vị.
- Cho agent đường nói "không đủ dữ liệu". Một báo cáo dám nói không biết đáng tin hơn nhiều.

## Bài tiếp theo

[Bài 12. Email và tin nhắn](../12-email-va-tin-nhan/README.md)
