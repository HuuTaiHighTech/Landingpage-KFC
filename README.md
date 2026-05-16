# Cybersoft-KFC Project Documentation

Dự án `Cybersoft-KFC` là một website homepage tĩnh được thiết kế để giới thiệu thương hiệu KFC, cung cấp trải nghiệm người dùng mượt mà và hỗ trợ tương tác thông qua chat và messaging.

## Mục tiêu dự án

- Xây dựng website tĩnh với giao diện dễ đọc, responsive và thân thiện trên desktop, tablet và mobile.
- Cung cấp điều hướng trang rõ ràng và điều hướng đến từng section trên homepage.
- Hỗ trợ khách hàng với chat trực tuyến và liên kết messaging.
- Tối ưu trải nghiệm điều hướng và giảm thời gian tải trang.

## Giá trị chính

- Page Navigation: điều hướng giữa các trang chính của site.
- Section Navigation: di chuyển trực tiếp đến từng phần nội dung trên homepage.
- Customer Support Chat: mở nhanh chat hỗ trợ khách hàng.
- Messaging Support: kết nối người dùng với nền tảng nhắn tin.

## Tài liệu phân tích trong `analytics`

- `overview-main` - Tổng quan chính thức về dự án, mô tả website và các tính năng quan trọng.
- `overview-draft` - Bản nháp tổng quan ban đầu về dự án và mục tiêu.
- `note` - Định nghĩa các khái niệm cơ bản như feature endpoint và function endpoint.
- `SDLC` - Lộ trình từ yêu cầu đến thiết kế và phát triển.
- `user-story` - Các User Story chính:
  - Page Navigation
  - Section Navigation
  - Customer Support Chat
  - Messaging Support
- `acceptance-criteria-main` - Acceptance Criteria hoàn chỉnh cho các tính năng chính.
- `acceptance-criteria-draft` - Bản nháp Acceptance Criteria.
- `requirement-main` - Yêu cầu chức năng (FR) và phi chức năng (NFR) chi tiết.
- `requirement-draft` - Bản nháp mô tả yêu cầu và tiêu chí chấp nhận.
- `sitemap-draft` - Sitemap phác thảo cấu trúc trang và section.
- `sitemap/` - Thư mục chứa sơ đồ sitemap hình ảnh `Cybersoft-KFC-VI.svg`.
- `Flow` - Mô tả luồng người dùng và tiến trình thiết kế/triển khai.
- `wireframe/` - Wireframe phác thảo giao diện:
  - `Giới thiệu & Lịch sử.png`
  - `Khuyến mãi & Sự kiện.png`
  - `Trang lỗi 404.png`

## User Stories

1. Page Navigation
   - Với vai trò người dùng, tôi muốn điều hướng giữa các trang trên website để truy cập thông tin nhanh chóng.
2. Section Navigation
   - Với vai trò người dùng, tôi muốn di chuyển đến từng section trên homepage để theo dõi nội dung dễ dàng.
3. Customer Support Chat
   - Với vai trò người dùng, tôi muốn sử dụng chat hỗ trợ khách hàng để nhận trợ giúp nhanh chóng.
4. Messaging Support
   - Với vai trò người dùng, tôi muốn liên hệ doanh nghiệp qua nền tảng nhắn tin để trao đổi thông tin thuận tiện.

## Yêu cầu chức năng chính

- `FR-01`: Page Navigation
  - Menu điều hướng hiển thị rõ ràng.
  - Người dùng có thể truy cập các trang liên kết.
  - Điều hướng hoạt động trên mọi kích thước màn hình.

- `FR-02`: Section Navigation
  - Cuộn mượt đến section tương ứng.
  - Điều hướng đến section chính xác.
  - Mục đang hoạt động được làm nổi bật.

## Yêu cầu phi chức năng chính

- `NFR-01`: Responsive Design
  - Website phản hồi tốt trên desktop, tablet và mobile.
  - Không xuất hiện thanh cuộn ngang.
  - Văn bản và hình ảnh giữ khả năng đọc tốt.

- `NFR-02`: Performance Optimization
  - Trang tải nhanh và hiệu suất mượt mà.
  - Hình ảnh được tối ưu.
  - Điều hướng và cuộn hoạt động ổn định.

## Sitemap và cấu trúc trang

- `Home` (Trang chủ)
  - Section: Giới thiệu KFC
  - Section: Hình thành nhà hàng
  - Section: Bảng giá
- `Tin tức` (News)
  - Section: Giới thiệu KFC
- `Khuyến mãi` (Promotions)
  - Section: Chưa công bố

## Lưu ý thiết kế

- Website là trang tĩnh, không hỗ trợ quản trị nội dung động.
- Mục tiêu tập trung vào trải nghiệm điều hướng và hiển thị thông tin thương hiệu.
- Các tài liệu phân tích là nguồn tham chiếu cho BA, UI/UX, developer và tester.

## Hướng dẫn sử dụng README

- Đọc `analytics/overview-main` để nắm tổng quan dự án.
- Xem `analytics/user-story` và `analytics/acceptance-criteria-main` để hiểu yêu cầu người dùng.
- Kiểm tra `analytics/requirement-main` để biết chi tiết FR/NFR.
- Tham khảo `analytics/sitemap-draft` và `analytics/wireframe/` để thiết kế giao diện và điều hướng.
