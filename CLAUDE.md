# Ghi chú cho Claude: web HÀ NAM AGENCY

Đọc file này trước khi làm việc với repo. Sau đó đọc:
- `docs/IMPLEMENTATION_STATUS.md`: hạng mục nào đã xong, đang chờ gì
- `docs/HA_NAM_AGENCY_CONTEXT.md`: định vị, khách hàng, các quyết định đã thống nhất, cách diễn đạt
- `docs/CHANGELOG.md`: lịch sử thay đổi (mới nhất ở trên)
- `docs/TRACKING_PLAN.md`: GTM, GA4, Meta Pixel, Google Ads, ChatGPT Ads, cách đặt tên trong GTM và các sự kiện, khi đụng tới đo lường, form, nút liên hệ
- `docs/CONTENT_AND_BLOG_WORKFLOW.md`: khi viết bài cho mục Kiến thức
- `docs/HUONG_DAN_VIEC_CAN_LAM.md`: các việc Nam tự làm ngoài web (Apps Script, GTM, Search Console, Google Business)

Repo công khai trên GitHub, Nam quyết định giữ công khai (13/10/2026). Không chuyển repo sang riêng tư khi tài khoản còn ở gói Free, vì GitHub Pages sẽ ngừng xuất bản web. Không ghi vào bất kỳ file nào trong repo: thông tin thuế, doanh thu, chiến lược kinh doanh riêng, mật khẩu, token, email cá nhân của Nam.

## Web và triển khai

- https://hanamagency.github.io/ chạy GitHub Pages từ nhánh `main` của repo `hanamagency/hanamagency.github.io`. Gộp vào `main` là xuất bản.
- Trang .html viết tay, không có phần khai báo đầu file nên Jekyll chép nguyên trạng: `facebook-ads.html`, `shopee-ads.html`, `qua-tang.html` (Checklist), `cam-on.html`, `chinh-sach.html`, `404.html`.
- Jekyll dựng: `index.html` (có phần khai báo đầu file để chèn 3 bài mới), `sitemap.xml`, mục Kiến thức (`_posts/`, `_layouts/`, `_includes/`, `kien-thuc/`). Trong mọi trang không được có dấu ngoặc nhọn đôi hay `{%` ngoài mã Liquid cố ý.
- `_config.yml` loại `CLAUDE.md`, `docs/` khỏi web. `asset_v` trong đó phải bằng số `?v=` ở các trang .html.
- `404.html` dùng đường dẫn từ gốc (`/assets/...`). Khuôn mục Kiến thức cũng dùng đường dẫn từ gốc.
- Mã Apps Script nhận form nằm trong Google Sheet của Nam, không có trong repo (bản đang triển khai 2.6 từ 16/10/2026: gửi thêm Lead từ máy chủ cho ChatGPT Ads, Meta, TikTok). Bản sao Nam lưu trên máy, ngoài repo. Mã truy cập CAPI chỉ nằm trong Thuộc tính tập lệnh của Apps Script, không bao giờ ghi vào repo.

## Quy trình làm việc với Nam (bắt buộc)

1. Đọc mã thật trước khi kết luận. Không mặc định bản trên máy giống bản trên web.
2. Đề xuất trước với thay đổi lớn (kiến trúc, CMS, thiết kế lại, quy trình thanh toán thật).
3. Làm trên nhánh riêng, mở PR nháp vào `main`, gửi ảnh chụp các phần đã sửa.
4. Chỉ gộp vào `main` khi Nam trả lời đúng chữ "duyệt" (ngoại lệ đã dùng: phiên ngày 16/10/2026 và hai đợt 27/12, 28/12/2026, Nam đồng ý trong chat cho tự kiểm thử và xuất bản; phiên khác vẫn hỏi).
5. Cập nhật `docs/CHANGELOG.md` và `docs/IMPLEMENTATION_STATUS.md` sau mỗi đợt sửa.

Trước khi sửa luôn `git fetch` và xem nhánh mới nhất, vì có hơn một phiên Claude cùng làm trên repo này. Không ghi đè việc của phiên khác.

Xem trước: link `https://raw.githack.com/hanamagency/hanamagency.github.io/<mã commit>/facebook-ads.html` xem được các trang .html cố định. Trang chủ và mục Kiến thức cần Jekyll dựng nên chỉ xem được bằng ảnh chụp hoặc máy chủ thử. Dặn Nam không bấm gửi form trên link xem trước.

Cách trả lời Nam: tiếng Việt, không dùng ký tự markdown (dấu sao, dấu thăng, gạch ngang đôi), dùng icon thay gạch đầu dòng, xuống dòng đơn, không để dòng trống giữa các mục. Trả lời đủ mọi ý Nam hỏi trong một lượt. Tách rõ phần đã làm và phần mới là đề xuất.

## Quy ước nội dung

- Không dùng: cam kết, đảm bảo, bảo đảm, 100%, tốt nhất, số 1, hàng đầu, duy nhất, tuyệt đối, chắc chắn, ngay lập tức và các lời hứa kết quả tương tự.
- Không bịa con số, lời chứng thực, logo khách. Số liệu mẫu ghi "Ví dụ minh họa".
- Luôn viết theo hướng tích cực (Nam yêu cầu 28/12/2026), áp cho mọi câu chữ của HÀ NAM AGENCY: web, Checklist, bài viết, quảng cáo, fanpage, video. Nói điều chủ shop đạt được và việc nên làm, thay cho điều đáng lo, lỗi hay khoản mất. Câu gọn, tự nhiên như người làm kinh doanh nói với nhau, bỏ câu thừa và câu rập khuôn. Cặp câu mẫu:
  - "Biết một đơn được tốn tối đa bao nhiêu tiền quảng cáo" thành "Xác định ngân sách quảng cáo phù hợp cho mỗi đơn hàng để tối ưu lợi nhuận".
  - "Sản phẩm đem chạy đã có người lạ mua và còn đủ hàng" thành "Ưu tiên những sản phẩm đã có tín hiệu mua hàng tốt và nguồn hàng ổn định".
  - "Đủ tiền để thử cho ra kết quả" thành "Chuẩn bị ngân sách phù hợp để đánh giá hiệu quả quảng cáo".
  - "Chưa đạt: ..." thành "Muốn tốt hơn: ...", "Nếu còn thiếu: ..." kèm việc làm cụ thể.
  - Viết tích cực vẫn phải đúng sự thật: giữ ý "không hứa trước con số", "thời gian và kết quả do Facebook quyết định".
- Tránh từ suồng sã ("nói chuyện", "chuyện", "hở", "đội lên", "gánh"). Dùng "trao đổi", "trường hợp".
- Tên thương hiệu luôn ghi đủ "HÀ NAM AGENCY" để tăng nhận diện (Nam chốt 29/12/2026). Không viết "HÀ NAM" đứng một mình vì đọc như tên riêng. Câu đã có tên đủ rồi mà cần nhắc lại thì viết "agency". Ngoại lệ duy nhất: tên pháp lý "HỘ KINH DOANH HÀ NAM" ở chân trang, trang Chính sách và `legalName`.
- Người sáng lập: "Lê Nam, người sáng lập HÀ NAM AGENCY", dòng nhỏ "Người trực tiếp đồng hành cùng bạn". Câu văn gọi ngắn là "Nam". Tác giả bài viết ở mục Kiến thức ghi "Lê Nam, HÀ NAM AGENCY". Không dùng "CEO", "founder", "giám đốc", "nhà sáng lập".
- Trang nào cũng giữ đủ mục điều hướng ở đầu trang (Nam không muốn thanh trên cùng bị thu gọn).
- Số điện thoại: 0986 219 360 (Zalo, số chính hiện tại) và 0356 256 128. Nam sẽ chuyển dần sang số 0356. Các bước đổi số chính ở `docs/HA_NAM_AGENCY_CONTEXT.md`.
- Thanh toán tiền quảng cáo luôn có 2 lựa chọn ngang nhau (thẻ của khách, hoặc thẻ của HÀ NAM AGENCY), phí dịch vụ ghi tách riêng. Không tự đổi khi chưa hỏi Nam.
- Tài khoản agency (Nam chốt lại 28/12/2026): không viết "kênh hỗ trợ riêng", "xử lý nhanh hơn". Ghi: khi phát sinh sự cố, HÀ NAM AGENCY kiểm tra và gửi yêu cầu qua các kênh hỗ trợ Meta phù hợp, thời gian xử lý và quyết định cuối cùng thuộc về Meta. Dùng thẻ của agency thì shop chuyển trước theo đợt 10 ngày hoặc theo tháng, phần chưa dùng hoàn trả sau khi hoàn tất đối soát.
- Pixel theo tình huống: shop đã có thì shop giữ và cấp quyền; chưa có thì HÀ NAM AGENCY tạo mới trong tài khoản của agency và cấp quyền để shop theo dõi cùng; shop chỉ chốt đơn qua tin nhắn thì chưa cần Pixel.
- Checklist và bài viết phải thực tế: mỗi mục nêu xem ở đâu, số nào là ổn, gợi ý để làm tốt hơn. Không khuyên điều ai cũng biết, không bắt chủ shop ghi chép mỗi ngày.
- Thông tin phải giống nhau ở mọi trang, sửa một chỗ thì tìm và sửa hết: buổi kiểm tra "khoảng 20 đến 30 phút", miễn phí, 5 suất mỗi tuần, gửi 1 trang nhận xét; bạn duyệt 2 lần (kế hoạch, nội dung); báo cáo và "bảng đối soát chi phí" mỗi thứ Hai; ngừng hợp tác "báo trước 15 ngày làm việc", hoàn trả tiền quảng cáo chưa dùng; bảng giá khớp hàm `feeFor` trong `site.js`.
- Thương hiệu viết `HÀ&nbsp;NAM&nbsp;AGENCY` trong HTML. Số điện thoại, "30&nbsp;phút" và mã số hộ kinh doanh cũng giữ liền một dòng (`&nbsp;` hoặc `<span class="nb">`). Trong bài viết Markdown gõ bình thường, khuôn bài tự xử lý.

## Giao diện và mã

- Biến màu ở đầu `assets/site.css`, có chế độ tối. `[hidden] { display: none !important; }` áp toàn web: muốn phần tử có `hidden` vẫn hiện ở một cỡ màn hình thì dùng `!important` trong media query.
- Màu nút theo nền tảng (Nam chốt 28/12/2026): nút dẫn tới nội dung Facebook dùng `btn-fb` (#0866FF), Shopee dùng `btn-shopee` (#D73211), Zalo dùng `btn-zalo`. Nút phụ `btn-ghost` lấy màu chữ và viền theo `body[data-platform]` qua biến `--nut-phu`; trang chung dùng xanh cổ vịt. Mỗi khung chỉ một nút nổi nhất. Chữ trên nút giữ tương phản từ 4,5 trở lên ở cả chế độ sáng và tối.
- Mục blog hiển thị là "Kiến thức quảng cáo" (Nam chốt 29/12/2026), địa chỉ giữ `/kien-thuc/`, dòng đường dẫn đầu bài giữ "Kiến thức" cho gọn. Tên dài trên thanh menu bọc phần đuôi trong `<span class="nav-dai">` để tự ẩn ở 900 đến 1079px.
- Menu "Dịch vụ" (`.nav-drop`, mỗi mục có `data-menu`) chép tay ở 5 trang .html và ở `_includes/dau-trang.html`. Sửa menu thì sửa đủ 6 chỗ.
- Câu hướng dẫn phải gọi đúng tên nút trong ngoặc kép và nói nút nằm ở đâu, ví dụ: Bấm nút “Chép danh sách việc cần làm” ngay dưới dòng này. Không viết "bấm nút dưới đây", "nút bên dưới" mà thiếu tên nút. Đổi chữ trên nút thì sửa luôn câu nhắc tới nút đó. Nhiều thao tác thì chia bước, nút đặt ngay trong bước của nó (Nam chốt 28/12/2026).
- Checklist và bài viết ghi việc làm được ngay, tránh tên tính năng, giới hạn số lượng hay thế hệ mạng dễ đổi theo nền tảng; cần nhắc thì viết theo mục đích để câu vẫn đúng khi nền tảng đổi.
- Trang in và PDF: `@media print` ở cuối `site.css` ép chữ đen nền trắng cho cả chế độ tối, chân trang in nằm ở `@page`. Thêm phần mới vào Checklist hoặc bài viết thì in thử ra PDF với tùy chọn in màu nền đang tắt.
- Con số ví dụ phải kèm phép tính hoặc nói lấy từ mục nào. Từ viết tắt như ROAS giải thích ở lần nhắc đầu của trang.
- Nút liên hệ nổi do `site.js` tạo, chỉ hiện sau khi cuộn xuống 480px. Thêm `data-no-float` vào `<body>` để tắt ở một trang.
- Sửa `site.css` hoặc `site.js` thì tăng `?v=` ở mọi trang .html và `asset_v` trong `_config.yml`, trừ khi số hiện tại chưa từng được xuất bản.
- Ảnh chia sẻ `og-*.jpg` (1200 x 630) có chữ: đổi tiêu đề trang thì làm lại ảnh và sửa `og:image:alt`.
- Không đổi tên sự kiện đo lường khi chưa hỏi Nam.

## Kiểm tra trước khi gửi Nam

- `jekyll build --safe` bằng Jekyll 3.10 (cùng bản GitHub Pages), không lỗi.
- Chạy máy chủ thử trong `_site`, xem ở 360, 390, 900, 1280, 1440px: không tràn ngang, không lỗi JavaScript, ảnh có `alt`, link nội bộ không hỏng.
- Gửi thử form với từng lựa chọn "Bạn cần gì?" và xem trang cảm ơn.
- Soát từ cấm.
- Đọc lại từng câu mới một lượt: có câu nào gây cảm giác lo, thừa ý hoặc nghe như máy viết thì viết lại.
