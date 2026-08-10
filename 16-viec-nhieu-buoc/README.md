# Bài 16. Việc lớn nhiều bước, nhiều trợ lý

Các bài trước làm những việc gọn: một tài liệu, một báo cáo, một email. Bài này về việc **lớn**: thứ
mà bạn tự làm mất nửa ngày, có nhiều nguồn dữ liệu, nhiều sản phẩm đầu ra, và nhiều chỗ dễ đi sai
hướng.

Đây cũng là bài dạy bạn một chuyện quan trọng: agent **không chỉ có một mình**. Với việc nặng, nhiều
công cụ AI sẽ gọi thêm trợ lý chuyên và mở thêm luồng xử lý riêng, và bạn cần biết cách theo dõi.

## Tình huống

Chị Hương phải làm hồ sơ dự thầu. Việc gồm: đọc yêu cầu của bên mời thầu (một PDF 40 trang), rà lại
năng lực công ty từ các tài liệu cũ, dựng bảng giá, viết phần thuyết minh, làm bộ slide trình bày, và
tổng hợp thành một bộ hồ sơ.

Nếu chị gõ một câu "làm hồ sơ dự thầu cho tôi", kết quả sẽ là một bản chung chung dài dòng, sai hướng
ở vài chỗ quan trọng, và chị mất nhiều thời gian sửa hơn là tự làm.

Bài này dạy cách chia việc đó thành các giai đoạn có chốt duyệt, để mỗi giai đoạn đi đúng hướng trước
khi sang giai đoạn sau.

## Mục tiêu bài học

- [ ] Chia được một việc lớn thành các giai đoạn có chốt duyệt
- [ ] Bắt agent nêu kế hoạch trước và sửa kế hoạch rẻ
- [ ] Hiểu **tác vụ chạy nền** và theo dõi nó
- [ ] Nhắn thêm vào giữa lúc agent đang chạy (khi công cụ cho phép)
- [ ] Biết agent gọi những trợ lý chuyên nào và giới hạn của từng loại

## Phần 1. Chia giai đoạn có chốt duyệt

Đây là phần **quan trọng nhất của bài, và nó dùng được với mọi công cụ AI.** Nguyên tắc: **việc càng
lớn, chốt duyệt càng phải sớm.** Mỗi giai đoạn nên có một sản phẩm cụ thể mà bạn kiểm được trong vài
phút.

Cấu trúc chuẩn cho một việc lớn:

```
Giai đoạn 0. LẬP KẾ HOẠCH        Sản phẩm: danh sách các bước. Bạn duyệt.
Giai đoạn 1. THU THẬP            Sản phẩm: một bản tổng hợp nguyên liệu. Bạn kiểm đủ chưa.
Giai đoạn 2. DỰNG KHUNG          Sản phẩm: mục lục hoặc dàn ý. Bạn duyệt.
Giai đoạn 3. LÀM TỪNG PHẦN       Sản phẩm: từng phần một. Bạn đọc từng phần.
Giai đoạn 4. GHÉP VÀ ĐỊNH DẠNG   Sản phẩm: tệp cuối. Bạn kiểm chất lượng.
```

Vì sao phải tách giai đoạn 2 (dựng khung)? Vì sửa một mục lục mất 2 phút, còn sửa một tài liệu 20
trang đã viết sai hướng mất 2 giờ. Đây là chỗ tiết kiệm thời gian lớn nhất của bài này.

### Áp vào ví dụ hồ sơ dự thầu

**Giai đoạn 0:**
```
Tôi cần làm hồ sơ dự thầu. Đính kèm: yêu cầu của bên mời thầu (PDF).

Đọc yêu cầu, rồi nêu cho tôi kế hoạch làm hồ sơ theo các bước, kèm: mỗi bước cần nguyên liệu gì từ
tôi, sản phẩm của bước đó là gì. ĐỪNG LÀM GÌ CẢ. Tôi duyệt kế hoạch rồi bạn mới bắt đầu.

Nếu trong yêu cầu có mục nào bạn thấy khó hoặc rủi ro, nói rõ ngay bây giờ.
```

Câu cuối rất giá trị: bạn muốn biết chỗ khó **trước**, không phải sau.

**Giai đoạn 1:**
```
Kế hoạch được. Làm giai đoạn 1: trích ra từ PDF yêu cầu một bảng gồm mọi yêu cầu bắt buộc của bên mời
thầu, mỗi yêu cầu một dòng, kèm trang số trong PDF, và cột "chúng ta đáp ứng được chưa" để trống cho
tôi điền. Chưa viết gì khác.
```

Bảng này là thứ chị Hương cần nhất, và nó là sản phẩm kiểm được trong 5 phút.

**Giai đoạn 2:**
```
Dựng mục lục hồ sơ theo đúng thứ tự mà bên mời thầu yêu cầu, mỗi mục ghi một câu sẽ viết gì và lấy
thông tin từ đâu. Chưa viết nội dung.
```

**Giai đoạn 3:** làm từng mục, mỗi lượt một mục.

**Giai đoạn 4:** ghép và xuất tệp theo bài 10.

## Phần 2. Tác vụ chạy nền

Ở nhiều công cụ, khi bạn giao một việc nặng, agent trả lời nhanh ngay tại chỗ và **tự tách phần nặng
ra một luồng xử lý riêng** (thường gọi là tác vụ chạy nền, chế độ agent, hay deep research). Bạn
thường thấy một thông báo kiểu:

> **"Đã bắt đầu một tác vụ chạy nền"**
> Tôi đã mở một luồng riêng để xử lý việc này. Bạn có thể vào đó xem chi tiết, hoặc ở lại đây. Tôi sẽ
> gửi bản tóm tắt về khi xong.

Thường có hai lựa chọn: **mở luồng tác vụ để xem chi tiết** hoặc **ở lại và chờ tóm tắt**.

Vì sao thiết kế như vậy: luồng trò chuyện chính của bạn cần nhanh. Một việc nặng chạy trong đó sẽ chặn
mọi việc khác. Nên nó được đưa ra một chỗ riêng.

Cách theo dõi (tên gọi tuỳ công cụ, ý tưởng thì giống nhau):

| Bạn muốn | Làm gì |
| --- | --- |
| Xem chi tiết từng bước | Mở luồng tác vụ đang chạy |
| Cứ làm việc khác, chờ tóm tắt | Ở lại luồng chính |
| Biết nó xong chưa | Xem danh sách trò chuyện gần đây; luồng đang chạy thường có dấu hiệu đang xử lý |
| Điều khiển nó khi đang chạy | Nhắn thêm nếu công cụ cho phép, xem Phần 3 |

Trong phần **xem lại các bước** (nhật ký hành động), bạn thường thấy các dòng cho biết agent đang mở
một luồng phụ, đang trao đổi thêm ở luồng phụ, hoặc đang xem lại kết quả của luồng phụ.

Một điểm tiện có ở nhiều công cụ: nếu bạn đóng trình duyệt hoặc mất mạng giữa lúc việc đang chạy, việc
**vẫn tiếp tục** phía sau. Mở lại công cụ, bạn thấy nó ở chỗ nó đang tới. (Không phải công cụ nào cũng
vậy, nên với việc rất dài đừng phụ thuộc hoàn toàn vào điều này.)

## Phần 3. Nhắn thêm giữa lúc nó đang chạy

Một số công cụ cho bạn **nhắn thêm giữa lúc agent đang làm**, và tin nhắn của bạn được đưa vào ngay
trong lượt đang chạy. Một số công cụ khác bắt bạn **đợi hết lượt** rồi mới nói tiếp. Hãy biết công cụ
của bạn thuộc loại nào, vì nó đổi cách bạn chia giai đoạn.

Nếu công cụ cho nhắn giữa chừng, dùng để:

| Tình huống | Bạn nhắn gì |
| --- | --- |
| Nó đi sai hướng | "Dừng phần đó lại. Yêu cầu của bên mời thầu ở trang 12 mới là phần quan trọng, tập trung vào đó." |
| Bạn nhớ ra thông tin thiếu | "Bổ sung: đơn giá thiết bị đã đổi, dùng 4,2 triệu thay vì 3,8 triệu." |
| Bạn muốn nó đổi thứ tự | "Làm phần bảng giá trước, phần thuyết minh sau." |
| Bạn muốn nó dừng | "Dừng lại, tôi cần xem phần đã làm trước khi bạn tiếp tục." |

Nhiều công cụ có cách rút lại một tin nhắn nếu nó chưa được xử lý tới (kiểu "bỏ khỏi hàng đợi").

**Nếu công cụ của bạn không cho nhắn giữa chừng**, cách xử lý là chia giai đoạn **nhỏ hơn**: mỗi lượt
một giai đoạn ngắn, để bạn có nhiều điểm dừng mà xem và chỉnh hướng. Đây là lý do việc dài nên làm ở
chế độ hoặc công cụ nào cho bạn nhiều quyền điều khiển giữa đường nhất.

## Phần 4. Các trợ lý chuyên

Với một số loại việc, agent chính gọi thêm **trợ lý chuyên** (sub-agent) hoặc công cụ chuyên. Bạn
không gọi trực tiếp, nhưng cần biết chúng tồn tại và **giới hạn** của chúng, để không yêu cầu sai chỗ.
Cách phân công và tên gọi khác nhau tuỳ công cụ, nhưng hai loại dưới đây rất hay gặp:

| Trợ lý | Làm được | **Không** làm |
| --- | --- | --- |
| **Trợ lý slide và video** | Tạo và sửa bộ slide, dựng khung video | Thường không đọc, không tóm tắt tài liệu; không tạo ảnh đơn hay tệp âm thanh |
| **Trợ lý phân tích số liệu** | Đọc một nguồn dữ liệu và trả về báo cáo phân tích kèm các biểu đồ | Thường không tự đi lấy dữ liệu, không tra web, không nhận nguồn ngoài định dạng nó cần |

Hệ quả thực tế cho bạn:

**1. Với phân tích số liệu, agent chính phải gom dữ liệu trước.** Nếu số liệu của bạn nằm ở nhiều nơi
(một tệp Excel, một hệ thống, một kênh chat), agent chính phải gộp thành một nguồn rồi mới đưa cho
trợ lý phân tích. Đây là lý do bài 11 nhấn mạnh "một nguồn duy nhất".

**2. Với tệp bạn đã tải lên, đừng bắt nó làm lại từ đầu.** Tệp bạn đính kèm thường đã được xử lý sẵn.
Nếu bạn thấy nó loay hoay chuẩn bị lại dữ liệu bạn vừa đưa, nhắc:

```
Tệp tôi đã đính kèm rồi, dùng trực tiếp tệp đó, đừng chuẩn bị lại.
```

**3. Với slide, đừng nhờ trợ lý slide đọc tài liệu.** Đúng cách là: agent chính đọc tài liệu và rút ra
nội dung, rồi mới chuyển sang làm slide. Bạn diễn đạt như một việc hai bước:

```
Bước 1: đọc tệp báo cáo và rút ra 6 điểm chính, mỗi điểm 2 câu.
Bước 2: từ 6 điểm đó làm bộ slide 8 trang.
```

**4. Kết quả nên tới trong cùng lượt.** Khi agent giao việc cho một trợ lý chuyên, nó thường **đợi**
trợ lý trả kết quả rồi mới viết câu trả lời cho bạn. Nên nếu nó nói "tôi sẽ thông báo khi có kết quả"
mà không đưa gì, đó thường là câu nói sai (agent không tự chạy lại sau khi lượt kết thúc). Hãy nhắc:

```
Bạn nói sẽ thông báo sau, nhưng không có lượt nào tự chạy sau này. Đưa kết quả ngay trong lượt này.
```

## Phần 5. Bốn dấu hiệu việc lớn đang đi sai

Nhận ra sớm, dừng sớm.

| Dấu hiệu | Nghĩa là | Làm gì |
| --- | --- | --- |
| Nó viết dài mà không có số nào cụ thể | Nó chưa đọc được nguyên liệu, đang viết chung chung | Dừng. Kiểm nguyên liệu đã đưa đủ chưa, và bắt nó ghi nguồn từng số |
| Nó lặp lại một bước đã làm | Ngữ cảnh đã đầy, nó mất dấu | Làm bản chuyển giao sang cuộc trò chuyện mới (bài 05) |
| Nó hỏi bạn thứ bạn đã nói ở trên | Cùng nguyên nhân | Cùng cách xử lý |
| Sản phẩm của giai đoạn không kiểm được trong 5 phút | Bạn chia giai đoạn quá to | Chẻ nhỏ hơn. Mỗi giai đoạn một sản phẩm kiểm nhanh |

## Thực hành

**Thực hành: một việc lớn thật của bạn, chia giai đoạn (40 phút).**

Chọn một việc bạn tự làm mất **ít nhất 2 giờ**, có nhiều nguồn và nhiều phần.

Bước 1. Nếu công cụ của bạn có chế độ cho **nhắn thêm giữa lúc nó chạy**, dùng chế độ đó, vì bạn cần
chỉnh hướng giữa đường. Nếu không có, chuẩn bị tinh thần chia giai đoạn nhỏ hơn.

Bước 2. Giai đoạn 0, bắt nó nêu kế hoạch:

```
Tôi cần <việc lớn của bạn>. Nguyên liệu tôi có: <liệt kê>.
Nêu kế hoạch theo các bước, mỗi bước ghi: cần nguyên liệu gì từ tôi, sản phẩm của bước đó là gì, và
tôi kiểm sản phẩm đó bằng cách nào.
ĐỪNG LÀM GÌ CẢ. Tôi duyệt kế hoạch rồi bạn mới bắt đầu.
Nếu có bước nào bạn thấy khó hoặc rủi ro, nói rõ ngay bây giờ.
```

Bước 3. Đọc kế hoạch và **sửa nó**. Đây là 5 phút giá trị nhất trong cả việc này. Ví dụ:

```
Sửa kế hoạch: gộp bước 3 và 4 lại. Thêm một bước sau bước 2 là dựng dàn ý cho tôi duyệt. Bỏ bước 6,
phần đó tôi tự làm.
```

Bước 4. Chạy từng giai đoạn, mỗi lượt một giai đoạn. Sau mỗi giai đoạn, **thật sự kiểm** sản phẩm
trước khi cho sang giai đoạn sau.

Bước 5. Ở một giai đoạn nào đó, thử **chỉnh hướng giữa chừng**. Nếu công cụ cho nhắn giữa lúc chạy,
nhắn thêm ngay trong lúc nó làm; nếu không, dừng ở cuối một lượt ngắn và chỉnh:

```
Bổ sung: <một thông tin mới>. Đưa vào phần đang làm.
```

Bước 6. Nếu ở giai đoạn nào nó tự mở một **tác vụ chạy nền**, mở luồng đó một lần để xem nó làm gì bên
trong, rồi quay lại luồng chính.

Bước 7. Ghi lại: bạn tự làm mất bao nhiêu phút, làm theo cách này mất bao nhiêu phút, và có bao nhiêu
lần bạn phải chỉnh hướng.

**Lưu ý theo loại công cụ.** Cách chia giai đoạn có chốt duyệt là phần cốt lõi và dùng được ở mọi công
cụ. Ba điểm hay khác nhau giữa các công cụ:

1. **Có cho nhắn giữa lúc đang chạy hay không.** Nếu không, hãy chia giai đoạn nhỏ hơn.
2. **Có tách tác vụ chạy nền riêng hay không.** Nếu mọi thứ nằm trong một cuộc trò chuyện, với việc
   lớn bạn dễ chạm giới hạn độ dài. Cách xử lý: mỗi giai đoạn một cuộc trò chuyện mới, và mang theo bản
   chuyển giao (bài 05).
3. **Có kết nối vào nguồn nội bộ hay không.** Với công cụ không kết nối, bạn phải mang mọi nguyên liệu
   tới, và cân nhắc bảo mật (bài 18).

Câu hữu ích khi phải chia một việc lớn thành nhiều cuộc trò chuyện:

```
Việc này dài, và tôi sẽ chia thành nhiều cuộc trò chuyện. Cuối mỗi lượt, hãy viết cho tôi một khối
"BẢN CHUYỂN GIAO" gồm: mục tiêu, các quyết định đã chốt, các ràng buộc, đã làm xong gì, việc kế tiếp.
Tôi sẽ dán khối đó vào cuộc trò chuyện sau.
```

## Bài tập

**Thời gian: 60 phút.**

1. Làm hết 7 bước của phần thực hành với một việc lớn thật.
2. Nộp kế hoạch bạn đã duyệt (bản sau khi bạn sửa), và ghi rõ bạn đã sửa những gì so với bản đầu.
3. Bảng theo dõi giai đoạn:

   | Giai đoạn | Sản phẩm | Tôi kiểm mất mấy phút | Đạt hay phải làm lại |
   | --- | --- | --- | --- |

4. Ghi lại một lần bạn nhắn chỉnh hướng giữa đường, và kết quả sau khi chỉnh.
5. Bảng đo:

   | | Tôi tự làm | Làm theo cách chia giai đoạn |
   | --- | --- | --- |
   | Thời gian (phút) | | |
   | Số lần phải làm lại từ đầu | | |

**Tiêu chí đạt:**

- Không có giai đoạn nào phải làm lại từ đầu. Nếu có, nguyên nhân gần như luôn là bạn không duyệt
  sản phẩm của giai đoạn trước.
- Mỗi sản phẩm giai đoạn kiểm được trong dưới 5 phút.
- Bạn đã chỉnh được hướng giữa chừng, dù bằng cách nhắn giữa lúc nó chạy hay bằng cách dừng ở một điểm
  chốt ngắn.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Giao một câu, nhận về bản dài sai hướng | Không có giai đoạn 0 và giai đoạn 2 | Luôn bắt nêu kế hoạch, và luôn duyệt dàn ý trước khi viết nội dung |
| Nó viết dài mà không có số cụ thể | Chưa đọc được nguyên liệu | Kiểm nguyên liệu, bắt ghi nguồn từng số |
| Nó lặp lại việc đã làm | Ngữ cảnh đầy | Bản chuyển giao sang cuộc trò chuyện mới |
| Nó nói "tôi sẽ thông báo khi xong" rồi không có gì | Câu nói sai, không có lượt tự chạy sau | Nhắc nó đưa kết quả ngay trong lượt này |
| Nó chuẩn bị lại dữ liệu bạn vừa đính kèm | Bước gom nguyên liệu bị làm trùng | Nhắc: dùng trực tiếp tệp đã đính kèm |
| Bộ slide nội dung sai vì trợ lý slide không đọc tài liệu | Bạn nhờ làm slide trực tiếp từ tài liệu | Chia hai bước: rút nội dung trước, làm slide sau |
| Việc chạy mãi không xong | Việc quá lớn cho một lượt | Chia giai đoạn nhỏ hơn. Mỗi lượt một giai đoạn |
| Mất mạng giữa lúc chạy, tưởng mất hết | Ở một số công cụ, việc vẫn chạy tiếp phía sau | Mở lại công cụ, xem luồng đó. Với công cụ không giữ được thì làm lại từ điểm chốt gần nhất |

## Tự kiểm tra

1. Vì sao phải tách riêng giai đoạn dựng khung (dàn ý, mục lục)?
2. Sản phẩm của một giai đoạn nên kiểm được trong bao lâu? Vì sao?
3. **Tác vụ chạy nền** là gì, và bạn theo dõi nó bằng cách nào?
4. Việc nhắn giữa lúc agent đang chạy khác gì với việc phải đợi hết lượt, và nó đổi cách bạn chia giai
   đoạn ra sao?
5. Trợ lý phân tích số liệu thường **không** làm được gì? Điều đó buộc bạn phải làm gì trước?
6. Bốn dấu hiệu việc lớn đang đi sai hướng?

## Mang về

- Việc càng lớn, chốt duyệt càng phải sớm. Duyệt kế hoạch, duyệt dàn ý, rồi mới cho viết.
- Sửa mục lục mất 2 phút, sửa 20 trang sai hướng mất 2 giờ.
- Việc dài thì làm ở chế độ hoặc công cụ cho bạn chỉnh hướng giữa đường; nếu không có, chia giai đoạn
  nhỏ hơn.
- Agent thường có trợ lý chuyên, và mỗi trợ lý có giới hạn. Chia việc theo đúng giới hạn đó.
- Mỗi giai đoạn phải có một sản phẩm bạn kiểm được trong 5 phút.

## Bài tiếp theo

[Bài 17. Kiểm chứng: khi nào agent nói sai và cách bắt lỗi](../17-kiem-chung-va-tin-cay/README.md)
