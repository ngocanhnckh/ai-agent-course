# Slide cho khoá học AI Agent

23 bộ slide HTML, mỗi bài một bộ. Mỗi tệp `index.html` là **một tệp độc lập**: mở trực tiếp
bằng trình duyệt là chạy được, không cần cài gì.

## Cách dùng

| Thao tác | Phím |
| --- | --- |
| Slide tiếp theo | `→` , `Space` , `PageDown` , hoặc vuốt ngang |
| Slide trước | `←` , `PageUp` |
| Slide đầu / cuối | `Home` / `End` |
| **Ghi chú người trình bày** | `N` |
| Xuất PDF | In trang (`Cmd/Ctrl + P`) → Save as PDF, chọn khổ ngang |

Deck ghi nhớ vị trí bạn đang xem, nên mở lại là quay về đúng slide cũ.

## Quiz

Mỗi bài có một slide **quiz** ở gần cuối, gồm 3 câu trắc nghiệm. Bấm vào một phương án là
biết ngay đúng hay sai: phương án đúng sáng lên, phương án sai bị gạch đi, và phần giải thích
hiện ra nói rõ **vì sao**. Ô kết quả ở dưới đếm số câu đúng.

Dùng trên lớp: cho học viên 30 giây mỗi câu rồi bấm đáp án cùng nhau. Nếu nhiều người sai
cùng một câu, quay lại đúng slide mà câu đó kiểm — phần ghi chú người trình bày (phím `N`)
có nói rõ nên quay lại slide nào.

## Danh sách

| Bài | Chủ đề | Slide |
| --- | --- | --- |
| 00 | Chuẩn bị và làm quen | [mở](00-chuan-bi/index.html) |
| 01 | AI agent là gì, khác chatbot chỗ nào | [mở](01-agent-la-gi/index.html) |
| 02 | Bản đồ một công cụ AI agent | [mở](02-ban-do-cong-cu/index.html) |
| 03 | Cách ra yêu cầu cho ra kết quả dùng được | [mở](03-cach-ra-yeu-cau/index.html) |
| 04 | Giao việc thay vì hỏi | [mở](04-giao-viec-thay-vi-hoi/index.html) |
| 05 | Cho agent đủ ngữ cảnh: tệp, ảnh, thư mục | [mở](05-ngu-canh-va-tep/index.html) |
| 06 | Agent dùng công cụ, và cách bạn kiểm tra nó | [mở](06-cong-cu-va-minh-bach/index.html) |
| 07 | Kho tri thức: dạy agent tài liệu công ty | [mở](07-kho-tri-thuc/index.html) |
| 08 | Bộ nhớ: để không phải giải thích lại lần thứ mười | [mở](08-bo-nho/index.html) |
| 09 | Kỹ năng: đóng gói cách làm việc của bạn | [mở](09-ky-nang/index.html) |
| 10 | Word, Excel, slide, PDF, website | [mở](10-san-pham-tai-lieu/index.html) |
| 11 | Biểu đồ, sơ đồ và báo cáo có số | [mở](11-bieu-do-va-bao-cao/index.html) |
| 12 | Email và tin nhắn | [mở](12-email-va-tin-nhan/index.html) |
| 13 | Việc, bảng nhiệm vụ và quản lý dự án | [mở](13-viec-va-du-an/index.html) |
| 14 | Không gian: ghi chú và cơ sở dữ liệu dùng chung | [mở](14-khong-gian-lam-viec/index.html) |
| 15 | Lịch tác vụ: việc tự chạy mỗi ngày, mỗi tuần | [mở](15-tu-dong-hoa-lich-tac-vu/index.html) |
| 16 | Việc lớn nhiều bước, nhiều trợ lý | [mở](16-viec-nhieu-buoc/index.html) |
| 17 | Kiểm chứng: khi nào agent nói sai và cách bắt lỗi | [mở](17-kiem-chung-va-tin-cay/index.html) |
| 18 | Bảo mật, quyền và dữ liệu | [mở](18-bao-mat-va-du-lieu/index.html) |
| 19 | Chế độ học: dạy agent từ nguồn của bạn | [mở](19-che-do-hoc/index.html) |
| 20 | Chọn và chuyển giữa các công cụ AI | [mở](20-chon-va-doi-cong-cu/index.html) |
| 21 | Đo hiệu quả và lan ra cả đội | [mở](21-do-luong-va-nhan-rong/index.html) |
| 22 | Dự án tốt nghiệp: trợ lý cho vai trò của bạn | [mở](22-du-an-tot-nghiep/index.html) |

## Ghi chú kỹ thuật

- Slide dùng phông chữ từ Google Fonts, nên lần đầu mở cần có mạng. Sau đó trình duyệt tự lưu.
- Mỗi bài có 9–12 slide, kèm 2–4 biểu đồ hoặc sơ đồ minh hoạ dựng riêng cho nội dung bài đó.
- Toàn bộ màu và phông nằm trong khối `:root` của mỗi tệp; đổi ở đó là đổi cả bộ.
