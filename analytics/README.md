# Analytics Documentation

Tài liệu này tóm tắt nội dung chính của thư mục `analytics` theo từng phần, giữ nguyên nội dung đầy đủ cho phần `overvew-main` và loại bỏ các thông tin lặp lại.

## 1. Overview chính (`overvew-main`)

Cybersoft-KFC là một website homepage được phát triển nhằm giúp khách hàng dễ dàng cập nhật thông tin và tiếp cận các nội dung giới thiệu về thương hiệu KFC.

Trang web cung cấp trải nghiệm điều hướng liền mạch thông qua chức năng chuyển trang (Page Navigation) và điều hướng đến từng section nội dung (Section Navigation), giúp người dùng dễ dàng tìm kiếm và theo dõi thông tin trên website.

Ngoài ra, hệ thống còn tích hợp các kênh hỗ trợ khách hàng như chat hỗ trợ trực tuyến và messaging support nhằm tăng khả năng tương tác giữa khách hàng và doanh nghiệp.

Đây là một website tĩnh (static website), vì vậy hệ thống không hỗ trợ chức năng quản trị để thay đổi nội dung trực tiếp trên trang web.

## 2. Overview nháp (`overview-draft`)

- Mô tả dự án: Cybersoft-KFC là website homepage giới thiệu thông tin về KFC.
- Tính năng chính: Page Navigation, Section Navigation, Customer Support Chat, Messaging Support.
- Website tĩnh, không hỗ trợ admin thay đổi nội dung.
- Mục tiêu doanh nghiệp: tạo trải nghiệm điều hướng mượt mà.
- Stakeholders: Client Cybersoft, Customers chị Nguyên, Designer/coder/BA Tài Nguyên.

## 3. Note (`note`)

- Feature endpoint: phần người dùng nhìn thấy và sử dụng.
- Function endpoint: hành động hoặc cơ chế hoạt động cụ thể bên trong feature.

## 4. SDLC (`SDLC`)

- Một lộ trình thiết kế/phát triển: Requirements → User Stories → Acceptance Criteria → User Flow → Sitemap/IA → Wireframe → UI Design → Prototype → Development.

## 5. User Story (`user-story`)

- Page Navigation: điều hướng giữa các trang.
- Section Navigation: di chuyển đến từng section trên homepage.
- Customer Support Chat: sử dụng chat hỗ trợ khách hàng.
- Messaging Support: liên hệ doanh nghiệp qua nhắn tin.

## 6. Acceptance Criteria chính (`acceptance-criteria-main`)

- Page Navigation:
  - Menu điều hướng hiển thị đầy đủ.
  - Nhấn vào menu điều hướng hoạt động.
  - Chuyển đúng đến trang tương ứng.
  - Trang hiện tại được đánh dấu active.
  - Hoạt động trên desktop và mobile.
- Section Navigation:
  - Cuộn mượt đến section.
  - Section hiển thị đúng.
  - Nổi bật mục điều hướng hiện tại.
  - Hoạt động trên nhiều kích thước màn hình.
- Customer Support Chat:
  - Nút chat hiển thị.
  - Mở cửa sổ chat.
  - Chuyển hướng đúng nền tảng chat.
  - Hoạt động trên mobile và desktop.
  - Đóng chat dễ dàng.
- Messaging Support:
  - Nút messaging hiển thị rõ.
  - Mở nền tảng nhắn tin.
  - Chuyển đúng đến ứng dụng nhắn tin.
  - Liên kết hoạt động chính xác trên mobile.
  - Quay lại website dễ dàng.

## 7. Acceptance Criteria nháp (`acceptance-criteria-draft`)

- Nội dung tương tự bản chính, là bản xây thảo để xác nhận chức năng Page Navigation, Section Navigation, Customer Support Chat và Messaging Support.

## 8. Requirement chính (`requirement-main`)

- FR-01 Page Navigation:
  - Cho phép điều hướng giữa các trang.
  - Menu hiển thị và truy cập tất cả trang.
  - Hoạt động trên mọi kích thước màn hình.
- FR-02 Section Navigation:
  - Điều hướng trực tiếp đến section với smooth scrolling.
  - Chuyển đúng section và làm nổi bật mục đang hoạt động.
- NFR-01 Responsive Design:
  - Website responsive trên desktop/tablet/mobile.
  - Không xuất hiện thanh cuộn ngang.
  - Văn bản dễ đọc.
- NFR-02 Performance Optimization:
  - Trang tải nhanh.
  - Hình ảnh được tối ưu.
  - Điều hướng và cuộn hoạt động mượt mà.

## 9. Requirement nháp (`requirement-draft`)

- Mô tả chi tiết các yêu cầu chức năng và phi chức năng bằng tiếng Việt.
- Nhấn mạnh Page Navigation, Section Navigation, responsive và hiệu năng.

## 10. Sitemap phác thảo (`sitemap-draft`)

- Home (trang chủ)
  - Section Giới thiệu KFC
  - Section Hình thành nhà hàng
  - Section Bảng giá
- Tin tức
  - Section giới thiệu KFC
- Khuyến mãi
  - Section chưa công bố

## 11. Sitemap ảnh (`sitemap/`)

- Chứa file sơ đồ sitemap: `Cybersoft-KFC-VI.svg`.

## 12. Flow (`Flow`)

- Mô tả luồng: từ yêu cầu đến thiết kế và triển khai.
- Giúp nhóm giữ đúng trình tự phát triển dự án.

## 13. Wireframe (`wireframe/`)

- Ba file wireframe:
  - `Giới thiệu & Lịch sử.png`
  - `Khuyến mãi & Sự kiện.png`
  - `Trang lỗi 404.png`

## Ghi chú chung

- Tài liệu này ưu tiên tóm tắt ý chính để giảm lặp.
- Phần `overvew-main` giữ lại nội dung đầy đủ theo yêu cầu.
- Các file khác được nêu dưới dạng điểm chính, vì nhiều thông tin trùng lặp với tổng quan dự án.
