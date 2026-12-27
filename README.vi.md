<div align="center">
  <img src="pics/Icon.png" width="96" height="96" alt="Biểu tượng Coursera Helper" />
  <h1>Coursera Helper</h1>
  <p>Side panel của Chrome dành cho việc học trên Coursera: sao chép câu hỏi thành JSON có cấu trúc và đánh dấu các mục không chấm điểm là đã hoàn thành qua các lần ghi được xác minh.</p>
  <p><a href="README.md"><b>English</b></a> | <a href="README.vi.md"><b>Tiếng Việt</b></a></p>
  <p>
    <img src="https://img.shields.io/badge/Version-2.4-1f2937?style=flat-square" alt="Phiên bản 2.4" />
    <img src="https://img.shields.io/badge/Manifest-V3-1f2937?style=flat-square" alt="Manifest V3" />
    <img src="https://img.shields.io/badge/Quy%E1%BB%81n-3-1f2937?style=flat-square" alt="Ba quyền" />
    <img src="https://img.shields.io/badge/Storage-Ch%E1%BB%89%20l%C6%B0u%20c%E1%BB%A5c%20b%E1%BB%99-1f2937?style=flat-square" alt="Lưu trữ cục bộ" />
    <img src="https://img.shields.io/badge/Gi%E1%BA%A5y%20ph%C3%A9p-MIT-1f2937?style=flat-square" alt="Giấy phép MIT" />
  </p>
</div>

## Xem trước

| Sáng | Tối |
| :---: | :---: |
| <img src="pics/Lightmode.png" alt="Side panel chế độ sáng" width="280" /> | <img src="pics/Darkmode.png" alt="Side panel chế độ tối" width="280" /> |

## Tiện ích làm gì

- **Sao chép câu hỏi.** Đọc trang bài kiểm tra hoặc bài tập (kể cả khung widget cross-origin) thành JSON có cấu trúc: nội dung, phương án, loại câu hỏi, công thức LaTeX, khối code kèm ngôn ngữ, liên kết ảnh, bảng và phần bạn đã gõ. Có thể thêm hai dòng hướng dẫn định dạng ở đầu cho mô hình bạn vốn dùng. Không giải, không nộp, không lưu khoá AI.
- **Hoàn thành mục không chấm điểm.** Đánh dấu video bài giảng, bài đọc, thảo luận, bài thực hành, lab và mục ứng dụng chưa cho điểm qua API của chính Coursera, từng mục một. Mọi lần ghi đều được đọc lại qua danh sách tiến độ: chỉ tính là xong khi lần đọc lại đồng ý, nếu không báo là chưa xác minh hoặc thất bại.
- **Ranh giới cứng với bài chấm điểm.** Bài kiểm tra, bài thi, bài tập chấm điểm, peer review và chứng chỉ không bao giờ bị chạm tới. *Kiểm tra bài chấm điểm* chỉ đọc.

## Side panel

- **Bảng tin (Dashboard)** gộp thông tin tài khoản, tiến độ học tập và tiến độ khoá học thành một widget duy nhất với một pill trạng thái chung (`Chưa đồng bộ` / `Đang đồng bộ` / `Đã đồng bộ`). Khung *Thông tin người dùng* luôn hiện; *Tiến độ học tập* và *Tiến độ khoá học* chỉ xuất hiện độc lập khi lần đọc riêng của chính khung đó thành công, và tự ẩn khi chưa đồng bộ (kể cả lúc mới tải panel). Mỗi khung tiến độ có thanh, phần trăm và chi tiết theo loại bài.
- **Tác vụ nhanh** gồm nút sao chép và hàng bỏ qua chia đôi: bên trái *Bỏ qua từng bước*, bên phải *Bỏ qua ngay lập tức*. Cả hai chạy cùng sáu module hoàn thành không chấm điểm theo thứ tự; nút được bấm chỉ chọn nhịp cho lần chạy đó, không đổi *Chế độ bỏ qua* đã lưu.
- **Các chức năng bỏ qua độc lập** gồm bảy nút xếp thành ba hàng đôi đều nhau và một hàng cuối căn giữa *Kiểm tra bài chấm điểm*: `Bỏ qua video | Bỏ qua bài đọc`, `Bỏ qua thảo luận | Bỏ qua lab`, `Bỏ qua bài thực hành | Bỏ qua lab chưa cho điểm`, `Kiểm tra bài chấm điểm`. Mọi lần chạy báo tiến độ ở dải trạng thái cuối panel.
- **Góc vuông nhẹ (3px)**, checkbox dấu tích xanh nước biển và nút thu gọn 16px; trạng thái thu gọn được ghi nhớ.

## Thiết lập

| Thiết lập | Mặc định | Ý nghĩa |
| :--- | :--- | :--- |
| **Tự động sao chép** | Tắt | Tự sao chép câu hỏi khi mở trang bài học hoặc bài tập được hỗ trợ. |
| **Gửi kèm prompt mẫu** | Bật | Thêm hai dòng hướng dẫn định dạng trước mảng JSON; tắt thì chỉ copy nguyên JSON. |
| **Chế độ bỏ qua cho các chức năng độc lập** | Từng bước | `Từng bước` chờ giữa các mục; `Ngay lập tức` bỏ khoảng chờ đó. Yêu cầu luôn tuần tự, không chạy song song. |
| **Ngôn ngữ** | Tiếng Anh | Đổi ngôn ngữ panel và thông báo giữa tiếng Anh và tiếng Việt. |
| **Giao diện** | Theo hệ thống | Theo hệ thống / Sáng / Tối; biểu tượng thanh công cụ đi theo lựa chọn. |

Luôn bật và ẩn khỏi thiết lập: **chờ 3 giây** trước khi tự sao chép, **tự tải lại sau khi bỏ qua** (tải lại đúng tab Coursera một lần sau khi lần chạy kết thúc, không bao giờ giữa lúc đang chạy) và **tự cập nhật thông tin** (làm mới Bảng tin khi mở hoặc chuyển tab Coursera).

## Cài đặt

1. Clone hoặc tải kho mã nguồn này.
2. Trong Chrome/Chromium, mở `chrome://extensions/` và bật **Chế độ dành cho nhà phát triển**.
3. Nhấn **Tải tiện ích đã giải nén** (Load unpacked) và chọn thư mục này. Yêu cầu Chrome 116 trở lên.
4. Nhấn biểu tượng trên thanh công cụ để mở side panel, rồi mở một trang khoá học hoặc bài kiểm tra Coursera.
5. Sau khi cập nhật, tải lại tiện ích và tải lại tab Coursera một lần.

## Quyền riêng tư

Ba quyền là `storage`, `clipboardWrite` và `sidePanel`; content script chạy trên `https://*.coursera.org/*` và host khung widget `d10o6em2qtnr4q.cloudfront.net` (chỉ đọc). Không gửi dữ liệu tới máy chủ bên thứ ba, không lưu khoá AI, không đọc cookie, không analytics hay cấu hình từ xa. Thông tin tài khoản chỉ nằm trong bộ nhớ panel.

## Cấu trúc tệp

```text
manifest.json   Manifest MV3                 popup.html/css/js   Giao diện và thiết lập side panel
background.js   Mở side panel, đổi biểu tượng  content.js          Trích xuất câu hỏi, clipboard, tài khoản
overview.js     Đọc tiến độ cho Bảng tin       video.js            Hoàn thành video bài giảng
readings.js     Hoàn thành bài đọc             discussions.js      Trả lời thảo luận
plugins.js      Thực hành / lab / LTI          skipall.js          Điều phối bỏ qua toàn bộ khoá
pics/           Ảnh xem trước cho README       icons/              Biểu tượng thanh công cụ
```

Mã nguồn phát hành không rút gọn; không có bước build và không có dependency cần cài.

## Ghi chú

Chỉ dành cho học tập và nghiên cứu. Tự động hoàn thành không đáp ứng Quy tắc Danh dự Coursera; mục bị khoá được bỏ qua và bài chấm điểm không bao giờ bị sửa. Không liên kết với Coursera.

## Giấy phép

[MIT](LICENSE)
