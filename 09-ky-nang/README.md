# Bài 09. Kỹ năng: đóng gói cách làm việc của bạn

Bài 08 dạy agent **dữ kiện** về bạn. Bài này dạy nó **cách bạn làm việc**: quy trình, cấu trúc,
tiêu chuẩn, những chỗ dễ sai mà chỉ người trong nghề biết.

Và điểm đặc biệt: một kỹ năng bạn viết ra có thể **chia cho cả phòng**. Đây là chỗ AI chuyển từ
"công cụ cá nhân" thành "tài sản của tổ chức".

## Tình huống

Chị Mai ở phòng chăm sóc khách hàng là người viết thư xin lỗi khách giỏi nhất công ty. Thư của chị
luôn có: một câu nhận lỗi thẳng thắn không vòng vo, một câu nói rõ nguyên nhân, một cam kết có mốc
thời gian, và một đề nghị bù đắp cụ thể. Khách nhận thư của chị thường dịu xuống.

Năm người còn lại trong phòng viết mỗi người một kiểu.

Trước bài 09: chị Mai là một người giỏi, và khi chị nghỉ phép thì phòng mất năng lực đó.

Sau bài 09: cách viết của chị Mai thành một **kỹ năng**, phát cho cả phòng. Cả 6 người viết thư đạt
mức của chị Mai, kể cả người mới vào tuần trước. Chị Mai vẫn là người giỏi nhất, nhưng công ty
không còn phụ thuộc vào việc chị có đi làm hôm đó hay không.

## Mục tiêu bài học

- [ ] Hiểu kỹ năng là gì, khác bộ nhớ và kho tri thức chỗ nào
- [ ] Lưu một câu trả lời tốt thành kỹ năng
- [ ] Viết được một kỹ năng đàng hoàng, đủ 6 phần
- [ ] Kiểm được kỹ năng có thật sự được dùng
- [ ] Chia sẻ kỹ năng cho nhóm với đúng mức quyền
- [ ] Xét duyệt các thay đổi agent đề xuất cho kỹ năng

## Phần 1. Kỹ năng là gì

Một kỹ năng là một **bản hướng dẫn làm một loại việc**, viết bằng tiếng Việt bình thường, agent đọc
và làm theo. Nhiều công cụ AI có cách đóng gói tương đương: một số cho tạo trợ lý riêng có sẵn hướng
dẫn (ví dụ Custom GPTs trên ChatGPT, Gems trên Gemini, Projects trên Claude), một số cho lưu sẵn một
bộ chỉ dẫn để gọi lại. Tên gọi khác nhau, ý tưởng thì giống: đóng gói cách làm để dùng lại.

Ba chỗ chứa thông tin, phân biệt lần cuối:

| | Bộ nhớ | Kho tri thức | Kỹ năng |
| --- | --- | --- | --- |
| Chứa | Dữ kiện về bạn | Tài liệu để tra | **Cách làm** một loại việc |
| Ví dụ | "Tôi thích văn ngắn" | Sổ tay nhân sự 80 trang | "Cách viết thư xin lỗi khách của công ty mình" |
| Dài bao nhiêu | Một dòng | Hàng nghìn trang | Một tới ba trang |
| Chia sẻ được | Không, riêng của bạn | Có, theo người, nhóm, vai trò | Có, theo nhóm |
| Agent dùng khi nào | Luôn luôn | Khi câu hỏi cần tra tài liệu | Khi việc bạn giao **khớp với mô tả** của kỹ năng |

Dòng cuối rất quan trọng: khi công cụ tự chọn kỹ năng, nó chọn dựa trên **mô tả** của kỹ năng đó. Mô
tả tệ thì kỹ năng hay tới đâu cũng không được dùng. Phần 3 nói kỹ.

## Phần 2. Cách nhanh nhất: lưu lại một câu trả lời tốt

Bạn không cần viết kỹ năng từ đầu. Cách đúng là dùng bình thường, tới khi có một câu trả lời **rất
đạt**, rồi đóng gói nó lại.

1. Trong khung trò chuyện, tìm câu trả lời tốt đó.
2. Lưu lại cách làm để dùng lại. Tùy công cụ, đây có thể là nút "lưu thành kỹ năng", "lưu prompt",
   hoặc bạn tự tạo một trợ lý/Project rồi dán nội dung vào (xem phần Thực hành).
3. Đặt tên rõ ràng. Không đặt "Kỹ năng 1", đặt "Thư xin lỗi khách hàng, chuẩn CSKH".
4. Xem lại nội dung, sửa cho gọn.

Cách này đúng vì nó đi từ một ví dụ thật đã hoạt động, thay vì từ lý thuyết bạn tưởng tượng.

Sau khi lưu, kỹ năng nằm ở khu vực quản lý kỹ năng của công cụ (thư viện kỹ năng, danh sách trợ lý,
hoặc danh sách Project, tùy công cụ). Ở đó bạn mở ra sửa cho đàng hoàng theo Phần 3.

## Phần 3. Viết một kỹ năng đàng hoàng: 6 phần

Vào khu vực kỹ năng, tạo một kỹ năng mới (hoặc sửa kỹ năng vừa lưu). Dù công cụ nào, một kỹ năng tốt
gồm ba thứ: một **Tên**, một **Mô tả** (khi nào dùng), và **nội dung** hướng dẫn chi tiết.

### Ô "Tên"

Ngắn, nói rõ việc. `Thư xin lỗi khách hàng, chuẩn CSKH`.

### Ô "Mô tả": ô quan trọng nhất

Đây là ô quyết định kỹ năng có được dùng hay không. Với các công cụ tự chọn kỹ năng phù hợp, agent
đọc mô tả của tất cả kỹ năng và chọn cái khớp với việc bạn giao. Với các công cụ bạn phải tự mở đúng
trợ lý/Project, mô tả tốt vẫn giúp bạn (và đồng nghiệp) nhớ khi nào thì mở nó ra. Nên mô tả phải nói
rõ **khi nào dùng**, kèm những từ ngữ bạn thật sự sẽ gõ.

| Mô tả tệ | Mô tả tốt |
| --- | --- |
| "Kỹ năng viết thư" | "Dùng khi cần viết thư xin lỗi, thư phản hồi khiếu nại, hoặc thư giải thích sự cố cho khách hàng. Kích hoạt với các yêu cầu như: xin lỗi khách, trả lời khiếu nại, khách phàn nàn, giải thích chậm giao hàng." |
| "Làm báo cáo" | "Dùng khi cần làm báo cáo tiến độ tuần của nhóm dự án để gửi cấp trên. Kích hoạt khi người dùng nói: báo cáo tuần, cập nhật tiến độ, tình hình dự án tuần này." |
| "Giúp về hợp đồng" | "Dùng khi cần soát điều khoản của hợp đồng mua bán hoặc hợp đồng dịch vụ trước khi trình ký. Không dùng cho hợp đồng lao động." |

Mẹo: viết vào mô tả đúng những từ tiếng Việt bạn sẽ gõ khi cần việc đó. Kể cả cách nói tắt, nói kiểu
văn nói.

### Ô nội dung: SKILL.md, 6 phần

```markdown
# <Tên kỹ năng>

## Khi nào dùng kỹ năng này
<Một tới ba câu. Cả trường hợp KHÔNG nên dùng.>

## Cần biết gì trước khi làm
<Những thông tin phải có. Nếu thiếu thì hỏi người dùng, đừng đoán.>

## Các bước làm
1. <bước>
2. <bước>
3. <bước>

## Cấu trúc và mẫu
<Cấu trúc bắt buộc của sản phẩm. Kèm một bản mẫu thật, dán nguyên vào.>

## Quy tắc và điều cấm
- <quy tắc bắt buộc>
- Không được <điều cấm>

## Xong nghĩa là
- <điều kiện kiểm được 1>
- <điều kiện kiểm được 2>
```

### Ví dụ đầy đủ: kỹ năng của chị Mai

```markdown
# Thư xin lỗi khách hàng, chuẩn CSKH

## Khi nào dùng kỹ năng này
Dùng khi cần viết thư xin lỗi hoặc phản hồi khiếu nại của khách hàng, cho các sự cố:
giao hàng chậm, sản phẩm lỗi, tính sai hoá đơn, nhân viên phục vụ không tốt.
Không dùng cho: thư từ chối yêu cầu bồi thường (dùng kỹ năng "Từ chối bồi thường"),
thông báo tăng giá, hoặc trao đổi có yếu tố pháp lý (chuyển cho trưởng phòng).

## Cần biết gì trước khi làm
- Tên khách và cách gọi (anh, chị, Quý công ty)
- Sự cố gì, xảy ra khi nào, ảnh hưởng thế nào tới khách
- Nguyên nhân thật, đã xác định chưa
- Chúng ta đã và sẽ làm gì, kèm mốc thời gian cụ thể
- Có bù đắp không, mức nào đã được duyệt
Thiếu bất kỳ mục nào thì HỎI người dùng, không được tự suy ra.

## Các bước làm
1. Xác nhận đủ 5 thông tin trên. Thiếu thì hỏi.
2. Viết theo cấu trúc 5 đoạn ở dưới.
3. Đọc lại và bỏ mọi câu vòng vo, mọi lời bào chữa.
4. Đưa người dùng xem trước. TUYỆT ĐỐI không gửi.

## Cấu trúc và mẫu
Năm đoạn, theo đúng thứ tự:
1. Nhận lỗi thẳng, ngay câu đầu. Không mở đầu bằng "trước tiên chúng tôi xin cảm ơn".
2. Nói rõ chuyện gì đã xảy ra và nguyên nhân, bằng lời dễ hiểu, không thuật ngữ nội bộ.
3. Chúng ta đã làm gì rồi, kèm mốc thời gian.
4. Chúng ta sẽ làm gì để không lặp lại, kèm mốc thời gian.
5. Đề nghị bù đắp cụ thể, và một cách liên hệ trực tiếp.

Bản mẫu đạt chuẩn:
> Kính gửi anh Hùng,
> Chúng tôi đã giao đơn hàng số 4821 chậm 3 ngày so với cam kết, và đây là lỗi của chúng tôi.
> Nguyên nhân: kho ghi nhận sai số lượng tồn nên đơn của anh bị dừng lại chờ nhập bổ sung,
> và chúng tôi đã không thông báo kịp cho anh.
> Đơn hàng đã được giao xong ngày 12/08. Chúng tôi cũng đã liên hệ trực tiếp với kho để rà lại
> toàn bộ các đơn còn đang chờ.
> Từ tuần sau, mọi đơn bị dừng quá 24 giờ sẽ được hệ thống báo cho anh tự động, chúng tôi sẽ hoàn
> tất việc này trước ngày 20/08.
> Về đơn hàng này, chúng tôi xin miễn phí vận chuyển và gửi anh phiếu giảm 5% cho đơn kế tiếp.
> Nếu có bất kỳ vướng mắc nào, anh gọi trực tiếp số của tôi: 09xx xxx xxx.

## Quy tắc và điều cấm
- Câu đầu tiên phải là câu nhận lỗi. Không mở đầu bằng cảm ơn hay bối cảnh.
- Mọi cam kết phải có mốc ngày cụ thể. Không viết "trong thời gian sớm nhất".
- Không dùng bị động để trốn trách nhiệm ("đã có sự chậm trễ xảy ra").
- Không nhắc tên nhân viên cụ thể trong lỗi nội bộ.
- Không hứa mức bù đắp chưa được duyệt.
- Không được tự gửi. Luôn đưa người dùng xem trước.

## Xong nghĩa là
- Có đủ 5 đoạn theo đúng thứ tự
- Mọi cam kết đều có ngày cụ thể
- Dưới 250 từ
- Khách đọc xong biết chính xác chuyện gì đã xảy ra và sẽ được gì
```

Đọc lại ví dụ trên và để ý: nó không có gì kỹ thuật. Nó là những gì chị Mai vốn đã biết trong đầu,
viết ra thành chữ. Đó chính là toàn bộ công việc của bài này.

### Đính tệp vào kỹ năng

Nhiều công cụ cho đính kèm tệp vào một kỹ năng (hoặc vào phần kho tài liệu của trợ lý/Project). Dùng
để đính bản mẫu, biểu mẫu, danh sách kiểm. Ví dụ kỹ năng làm báo giá thì đính kèm tệp mẫu báo giá của
công ty.

## Phần 4. Kiểm kỹ năng có thật sự được dùng

Đây là bước người ta hay bỏ, và rồi kỹ năng nằm im trong thư viện mà không ai biết.

1. Mở một **cuộc trò chuyện mới** (bàn làm việc sạch, không có ngữ cảnh cũ). Nếu công cụ của bạn yêu
   cầu tự chọn trợ lý/Project, hãy mở đúng cái tương ứng với kỹ năng.
2. Giao đúng loại việc mà kỹ năng phục vụ, bằng cách gõ **tự nhiên** như bạn vẫn gõ.
3. Kiểm xem kỹ năng có được áp dụng không. Với công cụ tự chọn kỹ năng, nhiều công cụ hiện một dấu
   hiệu cho biết nó đang dùng kỹ năng nào (một nhãn dưới câu trả lời, hoặc một mục "kỹ năng đang
   dùng" ở khu vực bên cạnh). Nếu không có dấu hiệu rõ, hãy nhìn vào kết quả: nó có theo đúng cấu
   trúc và quy tắc bạn đã viết không?

Nếu **không** thấy kỹ năng được dùng, nguyên nhân gần như luôn là **ô "Mô tả"**. Sửa mô tả cho chứa
đúng những từ bạn vừa gõ, rồi thử lại. Với công cụ không tự chọn, hãy nhớ tự mở đúng trợ lý/Project
cho loại việc đó.

## Phần 5. Chia sẻ cho nhóm

Khả năng chia sẻ khác nhau tùy công cụ:

- **Chatbot AI thông thường (đám mây):** thường chỉ chia sẻ được bằng một liên kết tới trợ lý/Project
  bạn tạo. Ai có liên kết thì dùng được, nhưng không phân quyền theo vai trò, không có mức "chỉ dùng"
  và "được sửa" riêng biệt.
- **AI agent có kết nối vào hệ thống công ty:** thường cho phát kỹ năng cho từng nhóm, từng vai trò,
  với các mức quyền cụ thể.

Ở các công cụ có phân quyền, bạn thường chọn nhóm và một mức quyền:

| Mức | Nghĩa |
| --- | --- |
| **Được dùng** | Thành viên nhóm dùng được trong chat, không sửa |
| **Được sửa** | Sửa được nội dung kỹ năng |

Thành viên của nhóm **và các nhóm con** đều dùng được.

Nguyên tắc: mặc định **"Được dùng"**. Chỉ cho **"Được sửa"** với một hoặc hai người thật sự phụ
trách chất lượng của kỹ năng đó. Lý do giống bài 07: một kỹ năng sai sẽ lan ra công việc của cả nhóm.

Nếu bạn là quản trị viên của một công cụ có kết nối, thường còn có khu vực phát kỹ năng theo **vai
trò** và **nhóm** một lượt, với ba mức quyền: chỉ dùng, dùng và đề xuất sửa, toàn quyền sửa. Có công
cụ còn cho biết **phạm vi ước tính**, tức bao nhiêu người sẽ nhận. Chi tiết ở bài 21.

## Phần 6. Kỹ năng là tài liệu sống

Kỹ năng không phải viết một lần rồi để đó. Trong lúc làm việc, một số agent có thể **đề xuất cải
tiến** cho kỹ năng: nó thấy một trường hợp mà hướng dẫn hiện tại chưa bao phủ, và đề xuất thêm vào.
Nếu công cụ của bạn không có tính năng đề xuất, bạn tự làm việc này: mỗi khi gặp một tình huống kỹ
năng chưa bao phủ, mở kỹ năng ra và bổ sung.

Ở các công cụ có tính năng này, các đề xuất thường vào một khu vực **xét duyệt**, kèm nhãn cho biết
là kỹ năng mới hay cập nhật, và nút duyệt hoặc từ chối.

Vài công cụ quản lý khác thường có trong khu vực kỹ năng:

| Chức năng | Dùng khi |
| --- | --- |
| **Lịch sử phiên bản** và **khôi phục** | Một thay đổi làm kỹ năng tệ đi. Xem lịch sử và khôi phục bản cũ |
| **Khóa** | Kỹ năng quan trọng, không cho ai sửa nữa |
| **Tự động hợp nhất** | Cho phép agent tự áp dụng thay đổi, bỏ qua xét duyệt |

Lời khuyên: với kỹ năng dùng chung cho cả nhóm, **giữ chế độ xét duyệt** (tức tắt tự động hợp nhất
nếu công cụ có). Chi phí là vài phút mỗi tuần, và nó chặn được việc kỹ năng dùng chung âm thầm bị đổi.

Nếu bạn thấy nhãn báo kỹ năng đã bị khóa, hoặc thông báo kỹ năng đã thay đổi kể từ khi đề xuất, hãy
tải lại trang và xem lại từ đầu.

## Thực hành

**45 phút.** Làm trên bất kỳ công cụ AI nào bạn đang dùng. Nơi có chỗ khác nhau giữa các công cụ, bài
sẽ ghi rõ "tùy công cụ".

Bước 1. Chọn một việc bạn làm **hằng tuần** và bạn làm tốt hơn người khác. Đây là kỹ năng đầu tiên
của bạn. Đừng chọn việc bạn cũng đang loay hoay.

Bước 2. Làm việc đó một lần với agent, dùng đủ 5 thành phần của bài 03 và định nghĩa hoàn thành của
bài 04. Chỉnh sửa tới khi kết quả **thật sự đạt**.

Bước 3. Đóng gói cách làm để dùng lại. Tùy công cụ:
- Công cụ có nút "lưu thành kỹ năng": bấm lưu, đặt tên rõ ràng.
- Công cụ cho tạo trợ lý riêng (ví dụ Custom GPT trên ChatGPT, Gem trên Gemini) hoặc Project (ví dụ
  trên Claude, ChatGPT): tạo một cái mới, dán nội dung hướng dẫn vào phần chỉ dẫn, tải bản mẫu lên
  phần tài liệu. Đây là bản tương ứng gần nhất, và thường chia sẻ được cho người khác bằng liên kết.
- Không có gì trong hai loại trên: lưu nội dung SKILL.md thành một prompt mẫu để dán lại mỗi lần.

Bước 4. Mở kỹ năng (hoặc trợ lý/Project) vừa lưu ra sửa, và viết lại cho đủ 6 phần theo mẫu ở Phần 3.
Đặc biệt dành thời gian cho:
- Ô **"Mô tả"** (hoặc phần "khi nào dùng"): ghi đúng những từ tiếng Việt bạn sẽ gõ.
- Phần **"Cấu trúc và mẫu"**: dán một bản mẫu thật.
- Phần **"Quy tắc và điều cấm"**: đây là chỗ chứa kinh nghiệm của bạn, phần giá trị nhất.

Bước 5. Lưu lại. Mở một **cuộc trò chuyện mới** (với công cụ phải tự chọn thì mở đúng trợ lý/Project),
giao việc đó bằng một câu ngắn tự nhiên:

```
Viết cho tôi <việc đó> cho <trường hợp cụ thể>.
```

Kiểm xem kỹ năng có được áp dụng không, theo Phần 4. Không thấy thì sửa lại ô Mô tả.

Bước 6. So kết quả này với Bước 2. Bạn chỉ gõ một câu mà nhận về chất lượng của cả một yêu cầu dài.
Đây là toàn bộ giá trị của kỹ năng.

Bước 7. Chia sẻ cho một đồng nghiệp (mức "Được dùng" nếu công cụ có phân quyền, hoặc gửi liên kết
trợ lý/Project). Nhờ họ giao đúng loại việc đó và gửi cho bạn kết quả.

Bước 8. Nếu công cụ có khu vực xét duyệt, vào xem có đề xuất nào chờ không. Nếu không, tự nghĩ xem
lần dùng vừa rồi có tình huống nào kỹ năng chưa bao phủ, và bổ sung.

## Bài tập

**Thời gian: 60 phút.**

1. Viết **một** kỹ năng hoàn chỉnh đủ 6 phần cho việc bạn làm hằng tuần. Bắt buộc có bản mẫu thật
   trong phần "Cấu trúc và mẫu" và ít nhất 4 dòng trong "Quy tắc và điều cấm".
2. Kiểm nó được áp dụng trong cuộc trò chuyện mới. Nếu không, sửa ô Mô tả, tối đa 3 lần thử.
3. Ghi bảng so sánh:

   | | Trước khi có kỹ năng | Sau khi có kỹ năng |
   | --- | --- | --- |
   | Số chữ tôi phải gõ | | |
   | Số lượt chỉnh sửa | | |
   | Thời gian (phút) | | |

4. Chia sẻ cho một đồng nghiệp, nhờ họ thử và ghi lại phản hồi của họ.
5. Viết ra tên **hai** kỹ năng tiếp theo bạn sẽ làm, kèm một câu mô tả cho mỗi cái.

**Tiêu chí đạt:**

- Kỹ năng được áp dụng khi bạn gõ một câu ngắn tự nhiên (tự chọn hoặc sau khi mở đúng trợ lý/Project),
  không phải viết lại toàn bộ yêu cầu dài.
- Số chữ bạn phải gõ giảm ít nhất 70% so với yêu cầu đầy đủ ban đầu.
- Một đồng nghiệp dùng được và cho kết quả đạt.

## Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Kỹ năng không bao giờ được dùng (dù công cụ tự chọn) | Ô **Mô tả** không chứa từ ngữ bạn thật sự gõ | Viết lại Mô tả, kèm cả cách nói tắt và văn nói của bạn |
| Kỹ năng được dùng nhưng kết quả vẫn chung chung | Nội dung chỉ có các bước, thiếu bản mẫu và điều cấm | Dán bản mẫu thật. Phần "Quy tắc và điều cấm" là chỗ chứa giá trị của bạn |
| Kỹ năng quá dài, agent bỏ sót yêu cầu | Bạn nhồi ba loại việc vào một kỹ năng | Chẻ thành nhiều kỹ năng, mỗi cái một loại việc |
| Đồng nghiệp không thấy kỹ năng | Chưa chia sẻ, hoặc họ không thuộc nhóm bạn chia, hoặc bạn quên gửi liên kết | Kiểm lại phần chia sẻ và nhóm |
| Kỹ năng dùng chung tự nhiên đổi nội dung | Đang bật tự động hợp nhất | Tắt tự động hợp nhất, hoặc khóa kỹ năng |
| Một thay đổi làm kỹ năng tệ đi | Đã duyệt một đề xuất không tốt | Dùng lịch sử phiên bản rồi khôi phục bản cũ (nếu công cụ có) |
| Có kỹ năng rồi mà kết quả không ổn định | Việc phụ thuộc dữ liệu mà kỹ năng không chỉ nguồn | Ghi rõ trong kỹ năng: lấy số ở kho tri thức nào, tệp nào |

## Tự kiểm tra

1. Kỹ năng khác bộ nhớ ở đâu? Cho một ví dụ của bạn cho mỗi loại.
2. Phần nào của kỹ năng quyết định nó có được dùng (hoặc dễ nhớ để mở) hay không? Vì sao?
3. Phần nào của SKILL.md chứa giá trị kinh nghiệm của bạn nhiều nhất?
4. Bạn kiểm kỹ năng có được áp dụng bằng những dấu hiệu nào?
5. Vì sao nên giữ chế độ xét duyệt cho kỹ năng dùng chung?
6. Bạn cho đồng nghiệp mức "Được dùng" hay "Được sửa"? Vì sao?

## Mang về

- Đi từ một ví dụ thật đã hoạt động, rồi đóng gói lại. Đừng viết kỹ năng từ lý thuyết.
- Ô "Mô tả" quyết định kỹ năng có sống hay không. Ghi đúng từ ngữ bạn sẽ gõ.
- Phần "Quy tắc và điều cấm" là chỗ kinh nghiệm của bạn được đóng gói. Đừng bỏ.
- Kỹ năng là cách một người giỏi thành năng lực của cả phòng.
- Kỹ năng dùng chung thì giữ xét duyệt, và biết đường khôi phục bản cũ.

## Bài tiếp theo

[Bài 10. Word, Excel, slide, PDF, website](../10-san-pham-tai-lieu/README.md)
