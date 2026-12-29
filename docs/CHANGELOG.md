# Lịch sử thay đổi web HÀ NAM AGENCY

Ghi mới nhất ở trên cùng. Mỗi lần sửa web thêm một mục gồm: ngày, file đã sửa, nội dung trước và sau (tóm tắt), lý do, kết quả kiểm thử, trạng thái và việc còn lại. Chỉ ghi "đã xong" khi đã kiểm thử. Thư mục `docs` không xuất bản lên web (khai báo trong `_config.yml`), nhưng vẫn đọc được trên GitHub vì repo công khai. Trước ngày 13/10/2026 file này nằm ở `_ghi_chu/LICH_SU.md`.

Phiên bản CSS và JS hiện tại: `site.css?v=16`, `site.js?v=16` (biến `asset_v` trong `_config.yml` dùng cho mục Kiến thức).

## 2026-12-29 (lượt 14): Viết lại bài "bao nhiêu tin nhắn ra một đơn"

Nam duyệt đăng trong chat 29/12/2026. Bản trước: `5944fd6`.

- `_posts/2026-12-29-quang-cao-tin-nhan-bao-nhieu-thanh-don.md`: viết lại toàn bài, đổi tiêu đề, giữ nguyên địa chỉ. Thêm tỷ lệ chốt hòa vốn, chi phí mỗi đơn giao thành công, cách tính theo ngày khách nhắn, bảng theo dõi 4 cột, hỏi đáp. Câu hỏi gợi sẵn của hai mẫu cùng một ý hỏi. Khung mời đứng trước Nguồn tham khảo.
- Điều kiện tối ưu theo lượt mua sửa theo Trung tâm trợ giúp Meta (xem 29/12/2026): chung là 10 sự kiện trong 30 ngày, Việt Nam và Thái Lan chưa cần gửi sự kiện với quảng cáo tới Messenger. Trang giới thiệu của Meta còn ghi 5.
- `assets/kien-thuc/`: làm lại hình và ảnh chia sẻ của bài, thêm hình 4 ô `-4-o.webp`.
- Giữ nguyên: giá, form, đo lường, `site.css` và `site.js` (`?v=16`).
- Kiểm thử trên máy: `jekyll build --safe` không lỗi; bài ở 360, 768, 1280px không tràn; phép tính khớp; link nội bộ không hỏng; soát từ không dùng đạt. Chưa xem chế độ tối, bản in.

## 2026-12-29 (lượt 13): Mục "Kiến thức" đổi tên thành "Kiến thức quảng cáo"

Nam đồng ý sửa và đăng trong chat 29/12/2026. Bản trước: `e674fb6`. (Lượt 12 chỉ thay ảnh fanpage, web không đổi.)

- Menu, chân trang, khối bài viết trên trang chủ: "Kiến thức" thành "Kiến thức quảng cáo". Dòng mô tả trong menu Dịch vụ thành "Bài viết, ví dụ và cách làm cho chủ shop".
- `index.html`: thêm mục Kiến thức quảng cáo vào thanh menu trên cùng.
- `kien-thuc/index.html`: dòng nhỏ trên tiêu đề thành "Blog HÀ NAM AGENCY".
- `assets/site.css`: từ 900 đến 1079px ẩn phần đuôi trong `.nav-dai` (còn "Kiến thức", "Checklist") để menu nằm một dòng; từ 900 đến 959px thu khoảng cách menu (trang Facebook trước đó xuống 2 dòng); đầu trang gọn hơn áp tới 399px, trước là 379px (nút menu mục Kiến thức sát mép phải). `?v=16`, `asset_v: 16`.
- Giữ nguyên: địa chỉ `/kien-thuc/`, dòng đường dẫn đầu bài "Trang chủ › Kiến thức › ..." (tên dài xuống 2 dòng ở 360px), mã `data-menu="kien_thuc"`, giá, form, đo lường.
- Kiểm thử trên máy: `jekyll build --safe` không lỗi; 9 trang ở 14 cỡ màn hình 360 đến 1280px không tràn, menu một dòng; link nội bộ không hỏng.

## 2026-12-29 (lượt 11): Viết lại bài dịp Tết, ghi đủ tên HÀ NAM AGENCY

Nam duyệt đăng cả hai phần trong chat 29/12/2026. Bản trước: `7e6122b`.

- `_posts/2026-12-28-quang-cao-facebook-dip-tet.md`: viết lại toàn bài, giữ nguyên địa chỉ. Thêm việc nên xong trước 04/01, mức chi theo đơn chốt và đơn giao thành công, bán theo bộ, tiền nhập hàng, chia 2 nhóm giao nhanh và tỉnh xa, bảng 3 ngày xem một lần, hỏi đáp. 2 hình và ảnh chia sẻ mới trong `assets/kien-thuc/`.
- `_layouts/bai-viet.html`: thêm `cta_truoc_nguon: true` ở đầu bài để khung mời kiểm tra tài khoản đứng trước Nguồn tham khảo (đang dùng cho bài dịp Tết). Tên HÀ NAM AGENCY ở dòng tác giả có link về trang chủ.
- `facebook-ads.html`, `shopee-ads.html`, `index.html`, 4 bài Kiến thức, `site.webmanifest`: đổi "HÀ NAM" đứng một mình thành "HÀ NAM AGENCY"; câu nhắc hai lần thì chỗ sau viết "agency". Tên pháp lý "HỘ KINH DOANH HÀ NAM" giữ nguyên.
- Giữ nguyên: giá, form, đo lường, đường dẫn, `site.css` và `site.js` (`?v=15`).
- Lịch vận chuyển trong bài dịp Tết quy đổi từ lịch GHN 2026. Có lịch 2027 thì thay bảng ngày và hình.
- Kiểm thử trên máy: `jekyll build --safe` không lỗi; 8 trang ở 360, 390, 768, 1280px không tràn; quét chữ hiển thị 30 trang chỉ còn "HÀ NAM" trong tên pháp lý; phép tính trong bài tính lại khớp; link nội bộ không hỏng; soát từ cấm đạt.

## 2026-12-29 (lượt 10): 17 bài Kiến thức về quảng cáo Facebook, hình minh họa, bài liên quan

Nam giao viết và đồng ý đăng luôn trong chat tối 28/12/2026. Bản trước: `a0008a8`.

- 17 bài mới trong `_posts`. Đợt 1, 11 bài: báo cáo tuần, tài khoản bị hạn chế, 3 con số trước khi tăng ngân sách, 15 phút mỗi tuần, rà quyền Fanpage, khi nào nên chỉnh, Facebook lệch số kho, nút Quảng cáo bài viết, làm mới mẫu, Pixel, từ tin nhắn đến đơn hàng. Đợt 2, 6 bài: ngân sách bao nhiêu nên thuê, tự chạy hay thuê, tuyển nhân viên hay thuê agency, ai giữ Fanpage và Pixel, gộp số nhiều kênh, chuẩn bị cho buổi kiểm tra.
- Phí trong 2 bài so sánh lấy đúng bảng giá ở `facebook-ads.html`. Đổi giá thì sửa cả `ngan-sach-bao-nhieu-nen-thue-quan-ly-quang-cao` và `tuyen-nhan-vien-hay-thue-agency-quang-cao`, kèm hình.
- `assets/kien-thuc/`: mỗi bài 1 hình minh họa `<slug>.webp` (1080x810) và 1 ảnh chia sẻ `og-<slug>.jpg` (1200x630). Hình tự làm, không dùng logo hay giao diện của nền tảng.
- `_layouts/bai-viet.html`: thêm `lien_quan: [slug-1, slug-2, slug-3]` ở đầu bài để chọn bài liên quan; hình trong `assets/kien-thuc/` tự có kích thước và tải chậm.
- `kien-thuc/index.html`, `index.html`: thêm `ghim: true` để giữ một bài đứng đầu danh sách. Đang ghim bài Tết 2027, sau Tết bỏ dòng này.
- `assets/site.css`: khung hình trong bài. `?v=15`, `asset_v: 15`.
- Giữ nguyên: giá, form, đo lường, đường dẫn, nội dung các trang dịch vụ.
- Kiểm thử trên máy: `jekyll build --safe` không lỗi; 17 bài và trang mục lục ở 360, 390, 1280px không tràn ngang, hình hiện đủ; phép tính trong bài tính lại khớp; link nội bộ không hỏng; soát từ cấm đạt.

## 2026-12-28 (lượt 9): Viết lại nội dung theo bản đề xuất của Nam, đồng bộ các trang còn lại

Nam gửi bản nội dung đề xuất ngày 28/12/2026 và giao dò tiếp các mục chưa nhắc tới. Bản trước: `7acd606`.

- `index.html`: hai câu dẫn đầu trang, phiếu rà soát, thẻ nền tảng, 4 nguyên tắc, 3 thế mạnh, lĩnh vực, hỏi đáp.
- `facebook-ads.html`: đầu trang, báo cáo tuần mẫu, 3 giai đoạn, 4 điều chủ shop quan tâm, phạm vi công việc, tài khoản và thanh toán, Pixel, 4 bước, ví dụ kết quả, bảng giá, hỏi đáp.
- `shopee-ads.html`: đồng bộ cách viết với trang Facebook (câu dẫn, báo cáo mẫu kèm ROAS hòa vốn, quy trình, hỏi đáp). Giá và cách nạp tiền giữ nguyên.
- `qua-tang.html`: mục 11 Facebook đổi tên thành "Trang khách mở ra hiển thị tốt, đúng với nội dung quảng cáo", chia 4 điểm xem và giải thích vì sao thử bằng mạng di động; mục 14 câu Pixel.
- `chinh-sach.html`: chuyển trước theo đợt 10 ngày hoặc theo tháng, hoàn trả sau khi hoàn tất đối soát, shop được cấp quyền theo dõi Pixel do agency tạo.
- 3 bài Kiến thức: sửa câu Pixel, câu tài khoản agency; bỏ dòng ghi ngày cập nhật ở cuối bài.
- `CLAUDE.md`: quy tắc mới về tài khoản agency (gửi yêu cầu qua các kênh hỗ trợ Meta phù hợp, quyết định cuối cùng thuộc về Meta) và Pixel.
- `assets/site.css`: danh sách chấm tròn trong mục Checklist; font dự phòng của tiêu đề đổi sang Times New Roman để dấu tiếng Việt không bị tách khi mạng chậm. `?v=14`, `asset_v: 14`.
- Giữ nguyên: giá, form, đo lường, đường dẫn, cấu trúc trang.
- Kiểm thử trên máy (bản sao đã ngắt form và đo lường thật): `jekyll build --safe` không lỗi; 13 trang x 6 khổ (360 đến 1440px) và 4 trang chính giao diện tối không tràn ngang, không lỗi JavaScript; 520 link nội bộ không hỏng; menu, tính thử phí, chọn gói, 5 câu tự kiểm tra, form báo thiếu thông tin, Checklist, trang cảm ơn đều đạt; soát từ cấm đạt.

## 2026-12-28 (lượt 7): Màu cho từng ngành hàng, thời lượng buổi kiểm tra, trang link ngắn

Nam góp ý ngày 28/12/2026. Bản trước: `a905991`.

- `index.html`, `assets/site.css`: 8 thẻ ở mục "Ngành hàng" mỗi thẻ 1 màu nhẹ, chữ đậm cùng tông. Màu đặt bằng `--h` ở từng thẻ `li`, độ sáng ở 3 biến `--ng-nen`, `--ng-vien`, `--ng-chu`. Thêm ngành mới: thêm `<li style="--h:số từ 0 đến 359">`.
- Buổi kiểm tra tài khoản đổi từ "khoảng 20 phút" thành "khoảng 20 đến 30 phút" ở mọi trang.
- `k.html` (mới): trang chuyển tiếp nội bộ, noindex, không gắn GTM, không nằm trong sitemap và menu.
- `?v=13`, `asset_v: 13`.
- Kiểm thử trên máy: `jekyll build --safe` không lỗi; tương phản chữ của 8 thẻ từ 7,0 đến 11,7 (mức AA cần 4,5) ở cả giao diện sáng và tối; không tràn ngang ở 390px và 1200px; không lỗi JavaScript.

## 2026-12-28 (lượt 5): Checklist, bản in PDF, trang cảm ơn, ngày bài viết, xuất bản

Nam góp ý ngày 28/12/2026 sau khi xem web. Bản trước: `bdc8a46`. Muốn quay lại thì hoàn tác commit gộp (`git revert -m 1 <mã commit gộp>`).

- `qua-tang.html`, Checklist Facebook: mục 11 dùng "mạng di động" thay cho tên thế hệ mạng; mục 30 mới "Lưu lại mẫu quảng cáo bán tốt để dùng tiếp".
- `qua-tang.html`, Checklist Shopee: mục 14 nói rõ tính năng Tự Động Tăng Ngân Sách làm gì, tìm ở đâu, giữ ngân sách bằng cách nào, bỏ con số giới hạn sản phẩm; mục 15 viết theo "phần đang ra đơn" (sản phẩm, vị trí hoặc từ khóa) để vẫn đúng khi Shopee đổi cách đặt giá thầu; mục 27 mới "Đọc báo cáo tuần bằng 3 con số"; mục 28 mới "Dùng lại điểm mạnh của sản phẩm bán tốt". Nhóm 6 đổi tên thành "Quyền truy cập và kết quả kinh doanh".
- Bản in và PDF (`assets/site.css`): trước đây trình duyệt bỏ màu nền khi in nên tiêu đề chữ trắng bị mờ. Nay mọi chữ in màu đen hoặc gần đen trên nền trắng, kể cả khi máy để giao diện tối. Chân mỗi trang: bên trái địa chỉ web, bên phải Zalo và số trang (Chrome, Edge). Cuối Checklist có mã QR Zalo và địa chỉ bản mới nhất. Tiêu đề nhóm không nằm lẻ cuối trang. Checklist từ 7 trang còn 6 trang.
- `cam-on.html`, `assets/site.js`: thêm khung "Nhắn Zalo cho Nam trước" ở đầu trang, có tin mẫu ghi sẵn tên và nền tảng khách chọn, nút "Chép tin mẫu và mở Zalo", cách liên hệ khi sau 1 ngày làm việc chưa thấy tin. Ô cuối trang đổi thành gọi điện.
- `_posts/`: ngày hiển thị của 4 bài là 16/10, 18/10, 26/10 và 28/12/2026. Đường dẫn bài giữ nguyên. Bài Shopee ngày sale sửa 1 câu về nơi xem quảng cáo có bật tự tăng ngân sách.
- `?v=12`, `asset_v: 12`.
- Ngoài repo: Apps Script 2.7 đã soạn và kiểm thử, chờ Nam triển khai (link Google Sheet trong tin báo, nhãn rõ nghĩa, nhắc khách đang chờ, email khớp web).
- Kiểm thử trên máy chủ thử: `jekyll build --safe` không lỗi; 13 trang x 6 khổ không tràn ngang; 518 link nội bộ không hỏng; 30 ca chức năng cũ, các ca chép và in, 18 ca của trang cảm ơn đều đạt; đọc màu chữ trong 3 file PDF in không nền, có 2 file ở chế độ tối; mã QR trong PDF đọc ra đúng địa chỉ Zalo; không lỗi JavaScript. Chưa thử trên máy in thật và Safari.

## 2026-12-28 (lượt 4): Hướng dẫn gọi đúng tên nút, con số có kèm cách tính, xuất bản

Nam góp ý ngày 28/12/2026: đoạn "Bấm nút dưới đây để chép..." ở cuối Checklist chưa rõ nút nào, yêu cầu dò các chỗ tương tự, sửa và đăng luôn. Bản trước: `8815e32`. Muốn quay lại thì hoàn tác commit gộp (`git revert -m 1 <mã commit gộp>`).

- `qua-tang.html`, phần "Lên kế hoạch cho các mục còn lại" (cả 2 tab): chia 3 bước, mỗi nút nằm ngay dưới câu nhắc tới nó. Nút ghi số mục sẽ chép, ví dụ "Chép danh sách việc cần làm (28 mục)". Thêm nút mở ChatGPT, Gemini, Claude và cách dán trên điện thoại. Đầu trang có link tới phần này.
- Đoạn chép sang AI có thêm dòng "Cách xem" của từng mục, để AI biết mở chỗ nào.
- Câu "dùng chức năng In của trình duyệt" đổi thành nút "In hoặc lưu PDF". Bản in chỉ có 30 mục và dấu tick, bỏ menu, chân trang, khung đăng ký. Trong trình duyệt của Facebook, Zalo thì báo mở bằng Chrome hoặc Safari.
- 26 mục Checklist viết rõ hơn: số ví dụ có phép tính (mục 2 Facebook: 96.000đ từ đâu ra), ROAS được giải thích ở lần nhắc đầu, đường vào từng chỗ ghi đủ "Vào ..., mở ..., tìm ...", bỏ cụm "một bước", "sản phẩm đó", "phần này" khi chưa rõ là gì.
- Trang Facebook, Shopee: câu dẫn 3 thẻ giai đoạn chỉ rõ bấm vào đâu; kết quả tự kiểm tra ghi "câu bạn chọn “Có”" và báo còn mấy câu; "thanh trượt" thay cho "thanh kéo"; phần nhận Checklist nói rõ điền email ở form.
- 4 bài Kiến thức: gọi đúng tên nút "Chép đoạn này" và nói rõ sau khi chép thì làm gì.
- Trang chủ, cảm ơn, 404 và câu báo lỗi khi gửi form: gọi đúng tên nút.
- Kiểm thử trên máy chủ thử: `jekyll build --safe` không lỗi; 13 trang x 6 khổ không tràn ngang, không nút gãy; 516 link nội bộ không hỏng; 30 ca chức năng cũ và các ca mới (số mục trên nút, nội dung chép, bị chặn chép, tick đủ 30, link cuối trang, nút in, bản PDF 7 trang, chế độ tối) đều đạt; không lỗi JavaScript. Chưa thử dán thật vào từng ứng dụng AI.

## 2026-12-28 (lượt 3): Dò lại toàn web, đồng bộ câu chữ, làm lại 2 ảnh chia sẻ, xuất bản

Nam yêu cầu trong chat ngày 28/12/2026: tự quyết và đồng bộ chỗ "15 ngày", dò lại hình ảnh, câu chữ, bố cục, nút bấm; ổn hết thì đăng. Lượt này xuất bản luôn lượt 1 và lượt 2 cùng ngày. Bản trước đợt này: `0063ba1`. Muốn quay lại thì hoàn tác commit gộp (`git revert -m 1 <mã commit gộp>`).

- Thời hạn báo trước: 3 trang có 4 ô thông tin đều ghi "15 ngày làm việc" ngay ở dòng chữ lớn, khớp trang Chính sách và phần hỏi đáp.
- Trang Facebook: "đối soát tiền" đổi thành "đối soát chi phí" ở 7 chỗ, khớp trang chủ. Trang Chính sách giữ "Đối soát tiền quảng cáo" vì là văn bản điều khoản.
- "20 phút" trong câu văn đổi thành "khoảng 20 phút" ở mọi trang.
- Ghi chú trong khung tính phí (Facebook, Shopee): bỏ câu trùng với dòng ngay bên dưới.
- `chinh-sach.html`: ghi "Cập nhật tháng 12 năm 2026" vì nội dung Pixel sửa trong tháng 12; phiên bản văn bản đồng ý giữ `v2-2026-10` vì form không đổi. Dòng mô tả Checklist trong menu khớp 5 trang kia.
- `assets/og-image.jpg`: làm lại theo tiêu đề mới của trang chủ. `assets/og-checklist.jpg`: "Checklist 30 mục khi chạy quảng cáo" (trước là "trước khi chạy").
- `assets/site.js`: nút nổi "Nhắn tin tư vấn" chỉ hiện sau khi cuộn xuống 480px, để không che ô thông tin và thanh tiến độ. Câu mở đầu của đoạn chép từ Checklist: "Shop tôi vừa làm Checklist".
- `assets/site.css`: nút ở 3 gói giá và link cuối thẻ giai đoạn thẳng hàng; cột nhãn liên hệ rộng hơn; số liệu trong phiếu mẫu, số điện thoại, mã số hộ kinh doanh, tên HÀ NAM AGENCY không bị tách dòng; đoạn văn không còn dòng cuối đúng một chữ; tiêu đề trang Checklist trên máy tính rộng hơn.
- Kiểm thử trên máy chủ thử: `jekyll build --safe` không lỗi; 13 trang x 6 khổ 360, 390, 768, 900, 1280, 1440px không tràn ngang, không ảnh hỏng, không lỗi JavaScript; 508 link nội bộ không hỏng; chế độ tối; nút nổi, menu điện thoại, tính phí 10 mức, chọn gói, tự kiểm tra 5 câu, báo lỗi form, tick và lưu Checklist, chép danh sách, đổi tab đều đạt. Chưa gửi form thật (đợt này không đổi form).

## 2026-12-28 (lượt 2): Viết lại phần đầu trang chủ

Nam gửi bản đề xuất sửa phần đầu trang chủ ngày 28/12/2026. Cùng nhánh `claude/cau-chu-tich-cuc-2026-12-28`, xuất bản ở lượt 3.

- `index.html`, tiêu đề. Trước: "Quảng cáo đúng chính sách, đo được từng đồng". Sau: "Quảng cáo bài bản, rõ chi phí, rõ kết quả". Lý do: dễ hiểu, không hàm ý đo chính xác tuyệt đối.
- `index.html`, mô tả tách 2 đoạn ngắn: làm gì cho ai, và cách làm (thống nhất kế hoạch, chi phí, nội dung trước khi chạy; mỗi tuần biết chi phí, khách hỏi, đơn hàng).
- `index.html`, nút chính. Trước: "Xem dịch vụ quảng cáo Facebook" dẫn tới `facebook-ads.html`. Sau: "Tìm hiểu dịch vụ quảng cáo" dẫn xuống `#nen-tang` (4 nền tảng, Facebook đứng đầu), màu vàng của thương hiệu vì nút không thuộc riêng nền tảng nào.
- `index.html`, phiếu minh họa đổi tên "Phiếu rà soát trước khi chạy quảng cáo", kết quả màu xanh khi đạt, màu cam đậm khi cần chỉnh (`.report dd.dat`, `.report dd.chinh`).
- `index.html`, `facebook-ads.html`, `shopee-ads.html`, 4 ô thông tin: viết thành câu trọn ý, ghi rõ 2 lần duyệt là kế hoạch và nội dung. Giữ "15 ngày làm việc" đúng trang Chính sách.
- `index.html`: mô tả Google, thẻ chia sẻ (og), dữ liệu cấu trúc theo thông điệp mới; `og:image:alt` ghi đúng chữ trên ảnh.
- `assets/site.css`: chữ trong 4 ô thẳng hàng, mã số không ngắt dòng, `#nen-tang` không bị thanh trên che.
- Kiểm thử trên máy chủ thử: `jekyll build --safe` không lỗi; 3 trang x 6 khổ 360, 390, 768, 900, 1280, 1440px không tràn ngang; 508 link nội bộ không hỏng; hai nút dẫn đúng chỗ; chế độ tối đọc được.

## 2026-12-28: Câu chữ theo hướng tích cực, màu nút theo nền tảng

Nam nhận xét ngày 28/12/2026: nhiều câu gây cảm giác tiêu cực, thừa hoặc nghe như máy viết; nút của nền tảng nào nên mang màu nền tảng đó. Nhánh `claude/cau-chu-tich-cuc-2026-12-28`, xuất bản ở lượt 3. Bản trước đợt này: `0063ba1`.

- `qua-tang.html`: viết lại tiêu đề và nội dung các mục theo điều chủ shop đạt được. Trước: "Biết một đơn được tốn tối đa bao nhiêu tiền quảng cáo", dòng "Chưa đạt". Sau: "Xác định ngân sách quảng cáo phù hợp cho mỗi đơn hàng để tối ưu lợi nhuận", dòng gợi ý để làm tốt hơn. Mục 4 Facebook có cách tính ngân sách thử: số mẫu quảng cáo x 3 x chi phí mục tiêu. Số thứ tự, con số ví dụ và phép tính của các mục khác giữ nguyên.
- `index.html`, `facebook-ads.html`, `shopee-ads.html`, `cam-on.html`, `404.html`, `kien-thuc/index.html`: viết lại câu nói về nỗi lo, khoản mất, lỗi thành điều chủ shop muốn có. Phần "Chưa đạt" trong ví dụ minh họa đổi tên "Điều chỉnh trong kỳ", số liệu giữ nguyên.
- `_posts/`: viết gọn 4 bài, giữ nguyên đường dẫn và phép tính. Đổi tên 2 bài: "Cách tăng ngân sách quảng cáo Facebook mà vẫn giữ được lợi nhuận", "Quảng cáo Facebook dịp Tết 2027: lịch tăng, nghỉ và chạy lại".
- `assets/site.css`: thêm biến `--fb-text`, `--shopee-text`, `--nut-phu`; `btn-ghost` có nền, chữ và viền theo nền tảng của trang; tab Checklist và thanh tiến độ theo màu nền tảng.
- Nút: "Xem dịch vụ quảng cáo Facebook", "Checklist Facebook", "Đăng ký kiểm tra" màu Facebook; "Checklist Shopee" màu Shopee; nút cuối bài viết theo nền tảng của bài, nút Zalo màu Zalo; nút ở trang 404 theo nền tảng.
- `assets/site.js`: chữ nhận xét của Checklist và tự kiểm tra. Khóa lưu, ngưỡng 16 và 24, tên sự kiện đo lường giữ nguyên.
- `assets/og-shopee-ads.jpg`: chữ mới "Nắm rõ lợi nhuận từng sản phẩm".
- `?v=10`, `asset_v: 10`; `sitemap.xml` cập nhật ngày sửa.
- Giữ nguyên: giá, số điện thoại, form, `consent_version`, menu, 2 cách thanh toán, đo lường, ý không hứa kết quả.
- Kiểm thử trên máy chủ thử: `jekyll build --safe` không lỗi; 13 trang x 5 khổ 360, 390, 900, 1280, 1440px không tràn ngang; 508 link nội bộ không hỏng; tick, lưu sau khi tải lại, chép danh sách, đổi tab, tự kiểm tra 5 câu, báo lỗi form đều đạt; soát từ cấm đạt; đọc lại bằng mắt 421 chỗ đổi. Chưa gửi form thật, chưa kiểm link ngoài ở đợt này.

## 2026-12-27: Làm lại Checklist, tự kiểm tra, bài viết; Pixel theo tình huống

Nam đồng ý trong chat ngày 27/12/2026 cho làm lại nội dung web và đăng trong đợt này. Nhánh `claude/cai-tien-web-2026-12`, gộp vào `main` bằng một commit gộp. Muốn quay lại bản cũ thì hoàn tác commit gộp đó (`git revert -m 1 <mã commit gộp>`). Bản trước đợt này: `643dc91`.

- `qua-tang.html`: viết lại cả 60 mục (Facebook 30, Shopee 30). Trước: nhiều mục là lời khuyên chung. Sau: mỗi mục có chỗ xem, con số ví dụ và dòng "Chưa đạt" chỉ cách sửa; đánh số mục; tiêu đề đổi "trước khi chạy" thành "khi chạy quảng cáo". Thêm nút "Chép việc chưa xong" kèm câu lệnh để dán vào ứng dụng AI.
- `facebook-ads.html`, `shopee-ads.html`: 5 câu tự kiểm tra đổi từ câu hỏi kỹ thuật sang câu về lãi lỗ (mức chi tối đa mỗi đơn hoặc ROAS hòa vốn, đơn hủy và hoàn, tỷ lệ chốt hoặc trang sản phẩm...). Kết quả dẫn thêm sang Checklist.
- `facebook-ads.html`, `chinh-sach.html`: mục Pixel viết theo tình huống (shop đã có thì shop giữ, chưa có thì HÀ NAM AGENCY tạo và quản lý, chỉ chốt qua tin nhắn thì chưa cần). Câu về tài khoản agency viết rõ nghĩa: có kênh hỗ trợ riêng nên có thể được xử lý nhanh hơn, thời gian và kết quả do Facebook quyết định.
- `shopee-ads.html`: 12 chỗ còn nói theo cách chạy cũ (giá thầu từng từ khóa) đổi sang ROAS mục tiêu theo sản phẩm, đúng cách chạy Tối đa Doanh thu hiện nay. Từ khóa chỉ còn nhắc với loại quảng cáo vẫn cho chọn từ khóa.
- `_posts/`: viết lại 3 bài đã đăng (tăng ngân sách, quyền chỉ xem, ngày sale Shopee), giữ nguyên đường dẫn, có dòng cập nhật. Sửa tên trạng thái và các bước theo giao diện Meta hiện tại. Thêm bài mới "Quảng cáo Facebook dịp Tết".
- `_layouts/bai-viet.html`: tác giả "Lê Nam, HÀ NAM AGENCY"; link Checklist cuối bài theo nền tảng của bài.
- `assets/site.js`: khóa lưu Checklist mới `hn_checklist_v2_<nền tảng>` (dấu tick cũ không áp sang bộ mục mới), ngưỡng nhận xét 24 và 16 mục, chưa tick mục nào thì hiện "Bắt đầu từ nhóm 1", nút chép việc chưa xong, nút "Chép đoạn này" dưới khối câu lệnh trong bài viết. Không đổi tên sự kiện đo lường, không đổi form, không đổi `consent_version`.
- `assets/site.css`: kiểu cho các phần mới. Sửa 2 lỗi hiển thị: nút phụ trong ô kết quả tự kiểm tra bị chữ tối trên nền tối; đầu trang mục Kiến thức tràn ngang 5px ở màn hình 360px.
- `index.html`, `cam-on.html`, `404.html`, menu ở 6 chỗ: chữ mô tả Checklist cho khớp nội dung mới.
- `?v=9`, `asset_v: 9`; `sitemap.xml` cập nhật ngày sửa.
- Lý do: Nam nhận xét Checklist và bài viết còn lý thuyết, có mục quá đơn giản; web và giáo trình nói khác nhau về Pixel.
- Kiểm thử trên máy chủ thử (đo lường và form được ngắt khỏi địa chỉ thật): `jekyll build --safe` bằng Jekyll 3.10 không lỗi; 14 trang x 5 khổ 360, 390, 900, 1280, 1440px không tràn ngang, đủ `alt`, mỗi trang một `h1`, không trùng `id`; 557 link nội bộ không hỏng; tick, lưu sau khi tải lại, đổi tab, nút chép, tự kiểm tra 5 câu (3 mức kết quả), báo lỗi form và chuyển sang trang cảm ơn đều đạt; soát từ cấm bằng máy không còn câu bị chặn (trừ nhắc tên TikTok, vốn là tên dịch vụ).
- Nguồn đối chiếu: Trung tâm trợ giúp doanh nghiệp của Meta và trung tâm hướng dẫn quảng cáo của Shopee, đọc ngày 27/12/2026. Link ghi cuối từng bài.
- Việc còn lại: thay lịch vận chuyển Tết trong bài Tết khi GHN, GHTK ra thông báo; ảnh `assets/og-checklist.jpg` còn ghi "trước khi chạy quảng cáo"; bài về tin nhắn đang là bản nháp chờ Nam xem, chưa có trong repo.

## 2026-12-20: Nhãn hotline và nội dung báo cáo

Nam duyệt trong chat ngày 20/12/2026, đẩy thẳng lên `main`.

- `index.html`, `facebook-ads.html`, `shopee-ads.html`, `_includes/chan-trang.html`: nhãn của số 0356 256 128 đổi từ "Điện thoại" thành "Hotline hỗ trợ" ở chân trang và khung liên hệ. Dòng "Zalo, điện thoại: 0986 219 360" giữ nguyên.
- `index.html`: mô tả báo cáo thứ Hai đổi "và việc tuần tới" thành "và tiền còn lại".
- `facebook-ads.html`: bỏ dòng "Tuần tới" trong báo cáo mẫu; mục đối soát đổi "kèm việc sẽ làm tuần tới và lý do" thành "kèm chi phí mỗi kết quả".
- `shopee-ads.html`: bỏ dòng "Tuần tới" trong báo cáo mẫu và đoạn "kèm việc sẽ làm tuần tới và lý do".
- Bảng báo cáo mẫu ở 2 trang: thêm khoảng trống dưới bảng để con dấu "Đã duyệt" không che số cuối.
- Lý do: báo cáo chỉ nêu tiền đã chi, kết quả, chi phí mỗi kết quả và tiền còn lại.
- Kiểm thử: chụp 360, 390, 900, 1280, 1440px; soát từ cấm. Không đổi CSS, JS, `?v=`.

## 2026-11-14 (11:00): Chính sách thêm Pages API và hướng dẫn xóa dữ liệu

Nam đồng ý sửa và đẩy lên GitHub lúc 10:42 (trong chat dự án AutoPost).

- `chinh-sach.html`, mục 3: thêm dòng "Pages API (API Trang)" cho ứng dụng HA NAM AGENCY đăng bài, ảnh, bình luận theo lịch lên Trang của HÀ NAM AGENCY; thêm ý ứng dụng không đọc tin nhắn, không thu thập thông tin người theo dõi.
- Thêm đoạn `#xoa-du-lieu` "Hướng dẫn xóa dữ liệu" (Zalo, email, thời gian xử lý như mục Quyền của bạn, cách gỡ ứng dụng). Dùng làm "URL hướng dẫn xóa dữ liệu" trong cài đặt ứng dụng Meta.
- Lý do: chuẩn bị chuyển ứng dụng Meta HA NAM AGENCY sang chế độ Đăng để bài đăng tự động hiện công khai.
- Kiểm thử: HTML đọc được, soát từ cấm không có, không có mã Liquid. Chỉ thêm chữ, không đổi CSS, JS, `?v=`.

## 2026-10-16 (10:10): Đưa CAPI và TikTok lên thật

Nam trả lời "duyệt" lúc 09:50.

- Gộp PR số 5 vào `main` (a21216f) lúc 09:52. Web thật: trang chủ, Facebook, Shopee, Checklist, cảm ơn, chính sách, 404 đều tải `site.js?v=8`; `site.js` có `oppref`, `_ttp`, `user_agent`; chính sách có TikTok.
- Apps Script: lần triển khai `AKfycbz7BI9N59` đã ở Phiên bản 8 "HÀ NAM Leads v2.6" (tạo 09:31). Chạy `capNhatV2` lúc 09:59, tab Leads đủ 49 cột (thêm `oppref`, `obref`, `ttp`, `user_agent`, `capi_openai`, `capi_meta`, `capi_tiktok`). `/exec` trả `"version":"2.6"`, `capi` on cả 3 nơi.
- GTM: xuất bản Phiên bản 7 "Đo lường v7 - 16/10/2026 - thêm TikTok B2FG" lúc 10:03. `gtm.js` trên web có pixel B2FG, trình duyệt có cookie `_ttp`.
- Thử thật 10:06 (form Facebook đầy đủ, email `+test`, mở qua nút "Mở trang web" của TikTok Sự kiện thử nghiệm): Apps Script trả `ok`, sang trang cảm ơn; Sheet ghi `capi_openai` CHỈ KIỂM OK 200, `capi_meta` THỬ OK 200 nhận 1, `capi_tiktok` THỬ OK 200. Meta: Lead trình duyệt và máy chủ cùng ID sự kiện, cả hai ghi "Đã bỏ trùng lặp". TikTok: "Gửi biểu mẫu" (Lead) trình duyệt và máy chủ cùng `event_id`.
- Ghi nhận: từ lúc bấm gửi tới khi sang trang cảm ơn khoảng 8,6 giây (web chờ tối đa 25 giây).
- Việc còn lại: Nam xóa dòng thử trong Sheet; hành động chuyển đổi Google Ads và GTM bản 8; Search Console.

## 2026-10-16 (trưa): Gửi Lead từ máy chủ (CAPI), TikTok Pixel B2FG

Nhánh `claude/capi-tiktok-2026-10-16`, PR số 5. Nam giao Claude tự quyết lúc 08:21. Gộp vào `main` sau khi Nam trả lời "duyệt" lúc 09:50 (xem mục 10:10 ở trên).

- `assets/site.js`: form gửi kèm `oppref` (tham số `oppref` trên link quảng cáo ChatGPT, cookie `__oppref` của pixel OpenAI, hoặc bản web tự nhớ 30 ngày khi pixel bị chặn), `obref` (cookie `__obref`), `ttp` (cookie `_ttp` của TikTok Pixel), `user_agent`. Chỉ gửi trường có giá trị. Lý do: Apps Script 2.6 cần các mã này để gửi Lead từ máy chủ cho ChatGPT Ads, Meta, TikTok, nền tảng gộp với bản trình duyệt nhờ `event_id`.
- 5 form (trang chủ, Facebook 2 form, Shopee 2 form): thêm dòng nhỏ dưới nút gửi "Email và số Zalo được mã hóa một chiều trước khi gửi cho Meta, TikTok, OpenAI để đo hiệu quả quảng cáo. Xem chi tiết." Không đổi câu chữ ô đồng ý, không đổi `consent_version`.
- `chinh-sach.html`: thêm TikTok Pixel, mã `_ttp`, `__obref`, `oppref`, thông tin trình duyệt; mục Chia sẻ dữ liệu (`#chia-se-du-lieu`) giải thích thông báo đăng ký gửi từ máy chủ gồm gì, không gồm gì; cách tắt quảng cáo cá nhân hóa của TikTok.
- `?v=8`, `asset_v: 8`.
- Kiểm thử (Chromium thật, Apps Script giả): 4 ca mới (oppref từ link, từ cookie, nhớ qua trang khác; không có cookie thì không gửi trường rỗng) và 7 ca cũ đều đạt; không tràn ngang ở 360, 1280px. Không dựng được Jekyll trên máy chủ của Claude (bị chặn tải gói); `index.html` chỉ thêm một dòng HTML, không có mã Liquid.
- Ngoài repo, đã chuẩn bị: Apps Script 2.6 (đã lưu trong trình soạn, chưa triển khai), GTM không gian làm việc "Đo lường v7 - thêm TikTok B2FG" (chưa xuất bản). Xem `IMPLEMENTATION_STATUS.md`, `TRACKING_PLAN.md`.

## 2026-10-16 (sáng): Apps Script 2.5 đã chạy, kiểm đo lường trên web thật

Không sửa trang web, chỉ ghi trạng thái.

- Nam triển khai Apps Script 2.5 (lần triển khai `AKfycbz7BI9N59`), `/exec` trả `"version":"2.5"`.
- Thử thật 06:43 trên web đang chạy (không dùng Xem trước): form trả `ok: true, saved: true`, sang trang cảm ơn. Meta Thử nghiệm sự kiện nhận Lead có ID sự kiện bằng `event_id`, Contact, PageView. GA4 nhận `contact_panel_open`, `contact`, `generate_lead`. ChatGPT Ads nhận `lead_created`, `contact`.
- GA4: thêm phương diện tùy chỉnh `content_type`, `content_id` (tổng 11). `generate_lead` là sự kiện chính.
- Việc còn lại: Nam xóa các dòng thử trong Google Sheet; hành động chuyển đổi Google Ads và thẻ GTM bản 7; Search Console.

## 2026-10-16: Form xác nhận lưu thật, sửa nội dung theo 2 bản rà soát, GTM bản v6 có ChatGPT Ads

Nhánh `claude/xac-nhan-lead-va-noi-dung-2026-10-16`. Nam giao toàn quyền trong phiên này (tự kiểm thử, tự xuất bản).

- `assets/site.js`: bỏ `mode: 'no-cors'`, đọc trả lời JSON của Apps Script. Chỉ khi `ok: true` mới đẩy `generate_lead` và sang trang cảm ơn. `ok: false` kèm `errors` thì báo lỗi đúng ô; `ok: false` không kèm `errors`, mất mạng, trả lời không phải JSON hoặc quá 25 giây thì không đẩy `generate_lead`, giữ nguyên dữ liệu, nút đổi thành "Gửi lại", mời nhắn Zalo. Phần bổ sung ở trang cảm ơn cũng chỉ báo `lead_details_submit` khi lưu được. `GA4_ID` đổi thành `G-3RYL845LXP` (chỉ dùng khi tự tải thẻ). Lý do: trước đây Apps Script lỗi thì GA4, Meta vẫn đếm lead.
- Đã thử thật từ hanamagency.github.io: Apps Script 2.3 trả JSON đọc được (CORS), khoảng 1,7 giây. Không cần đổi Apps Script để form chạy đúng.
- Checklist (`qua-tang.html`): sửa 3 mục (xác minh tên miền không ngăn người khác dùng link; mốc khoảng 50 sự kiện tối ưu trong 7 ngày, không phải lúc nào cũng là đơn; "Hạn chế sửa liên tục khi chưa đủ dữ liệu" là kinh nghiệm, không phải quy định). Tiêu đề trang có cả Shopee.
- Bài tăng ngân sách Facebook: viết theo sự kiện tối ưu, "có thể được tính là sửa lớn", thêm trường hợp chốt qua tin nhắn, điện thoại, điều kiện nên tăng, nguồn tham khảo của Meta, dòng cập nhật.
- Bài ngân sách Shopee ngày sale: liệt kê đủ các khoản cần trừ khi tính ROAS hòa vốn (giá vốn, phí sàn, phí thanh toán, voucher, vận chuyển shop chịu, hoàn hàng, hoa hồng affiliate), khung giờ theo lịch sử từng shop.
- Ô tính phí Facebook, Shopee: ghi quy tắc gói, ví dụ sát ngưỡng (30 triệu phí 3 triệu, 31 triệu phí 3,72 triệu; Shopee 20 triệu phí 2 triệu, 21 triệu phí 2,52 triệu), phí chưa gồm thuế, thanh toán trước khi bắt đầu, thanh kéo theo bước 1 triệu. Không đổi giá.
- Trang Facebook: thêm câu Fanpage và tài khoản doanh nghiệp vẫn đứng tên khách, gỡ quyền được bất cứ lúc nào.
- Địa chỉ đăng ký ghi theo đơn vị hành chính mới ở chân trang, trang chủ, schema.org; trang chính sách ghi thêm cách ghi trên giấy chứng nhận. Bỏ `taxID` khỏi schema.org. Bỏ số mã số thuế khỏi mục 2026-09-24 bên dưới.
- `robots.txt`: bỏ dòng chặn `/cam-on.html` để Google đọc được `noindex` trong trang.
- Chính sách: nêu Google Ads, mã đo lường ChatGPT Ads (OpenAI), cách tắt quảng cáo cá nhân hóa của Google, Meta.
- `site.css`, `site.js` lên `?v=7`.
- GTM (ngoài repo): file `GTM-HANAM-do-luong-v6.json` nhập vào không gian làm việc mới "Đo lường v6 - tên theo nền tảng + ChatGPT" (Ghi đè). Xem `TRACKING_PLAN.md`.
- Kiểm thử: 7 ca form với Apps Script giả (lưu được, sai ô, lỗi lưu, mất mạng, trả lời lạ, trả lời chậm 4 giây, quá 27 giây) đều đạt, không lỗi JavaScript; 4 khu vực sửa không tràn ngang ở 360 và 1280px. Không dựng được Jekyll trên máy chủ của Claude (bị chặn tải gói), các file Jekyll chỉ đổi chữ, không thêm mã Liquid.

## 2026-10-13: Xuất bản PR số 3

- Nam trả lời "duyệt". PR số 3 (lượt 1 đến lượt 4 bên dưới) được gộp vào `main`, GitHub Pages dựng lại web.
- Chế độ repo: Nam quyết định giữ công khai cả `hanamagency.github.io` và `quang-cao-co-lai`, chấp nhận người khác có thể fork. Lý do: ở gói GitHub Free, repo riêng tư thì GitHub Pages ngừng xuất bản web.

## 2026-10-13 (lượt 4): Họ tên Lê Nam, đầu trang Checklist đủ mục, chốt các câu hỏi còn mở

Cùng nhánh và PR số 3. Trạng thái: đã xuất bản cùng PR số 3.

- Họ tên: tiêu đề mục người sáng lập (trang Facebook, Shopee) thành "Lê Nam, người sáng lập HÀ NAM AGENCY"; tên tác giả bài viết, mô tả ảnh, schema.org (`founder`, `author`) và nguồn tin dùng "Lê Nam". Câu văn bên trong vẫn gọi ngắn là "Nam".
- Đầu trang Checklist (`qua-tang.html`): trước chỉ có nút "Dịch vụ", nay thêm "Kiến thức", "Cách làm việc", "Hỏi đáp" như trang chủ. Lý do: Nam thấy thanh trên cùng bị thu gọn, khó thao tác. Sửa luôn khoảng trống thừa trong nút "Đăng ký kiểm tra".
- Nam xác nhận: giữ câu "5 suất mỗi tuần"; tạm coi 3 bài viết là ổn, sẽ sửa sau nếu cần.
- Thêm số điện thoại 0356 256 128 (giữ cả số 0986 219 360): khối liên hệ trang chủ, khối liên hệ cạnh form trang Facebook và Shopee, chân trang (trang chủ, Facebook, Shopee, mục Kiến thức), chính sách, schema.org (`contactPoint`). Nút Zalo, mã QR và khung liên hệ vẫn dùng số 0986. Apps Script 2.4 thêm số mới vào chữ ký email. Kế hoạch chuyển số chính ở `HA_NAM_AGENCY_CONTEXT.md`.
- 8 việc ngoài web (duyệt, Apps Script, GTM, Search Console, kế toán, trang TikTok và Google, khuôn dùng chung, Google Business và tên miền) chưa làm. Hướng dẫn ở `docs/HUONG_DAN_VIEC_CAN_LAM.md`.
- Kiểm thử: dựng Jekyll 3.10 không lỗi; đầu trang Checklist không tràn ở 900, 1024, 1280, 1730px; 7 trang không tràn ở 320 đến 768px; menu và nút nổi chạy đúng.

## 2026-10-13 (lượt 3): Mục Kiến thức, mục người sáng lập, menu Dịch vụ, bộ tài liệu docs

Cùng nhánh `claude/facebook-business-verify-address-00wvp2` và PR số 3. Trạng thái: đã kiểm thử trên máy chủ thử, chưa xuất bản, chờ Nam "duyệt".

Mục người sáng lập (trang Facebook, Shopee):
- Trước: dòng nhỏ "Người trực tiếp làm việc với bạn", tiêu đề "Nam, phụ trách HÀ NAM AGENCY", câu dẫn "Bạn trao đổi trực tiếp với người lên chiến dịch, soát nội dung và viết báo cáo, không qua khâu trung gian."
- Sau: dòng nhỏ "Người trực tiếp đồng hành cùng bạn" (khớp khẩu hiệu "Đồng hành tăng trưởng"), tiêu đề "Nam, người sáng lập HÀ NAM AGENCY", câu dẫn "Từ buổi trao đổi đầu tiên đến báo cáo mỗi thứ Hai, Nam trực tiếp lên kế hoạch, triển khai chiến dịch và giải thích số liệu cho bạn. Có việc cần hỏi, bạn liên hệ thẳng người đang theo sát tài khoản của mình."
- Lý do: Nam muốn ghi đúng vai trò người sáng lập nhưng không phô trương; "phụ trách" làm vai trò nhỏ đi; câu dẫn cũ dùng cách nói phủ định.
- Ảnh `assets/nam.jpg` thay bằng ảnh chân dung mới (áo sơ mi, nền trơn), cắt vuông 480px. Trang chủ thêm `founder` vào schema.org.

Câu chữ theo brief giai đoạn 2:
- Shopee: câu trích "Ngày sale, ngân sách quảng cáo tăng mạnh nhưng số đơn không tăng như kỳ vọng."; "tiền quảng cáo đi nhanh" thành "ngân sách quảng cáo tiêu nhanh".
- Tài khoản agency (trang Facebook): bỏ cách nói "thường được xử lý nhanh hơn" chung chung, thay bằng "phối hợp xử lý qua kênh hỗ trợ riêng, thường kịp thời hơn, tùy từng trường hợp"; thêm ý kênh hỗ trợ làm việc theo chính sách nền tảng và tài khoản agency dùng cho sản phẩm, nội dung đáp ứng chính sách quảng cáo của Meta.
- Thanh toán cách 2: thêm "Tiền quảng cáo và phí dịch vụ ghi tách riêng, kèm số liệu chi tiêu xuất từ trình quản lý quảng cáo". Điều khoản: tiền chuyển trước chỉ dùng để thanh toán cho nền tảng, phí dịch vụ ghi tách khỏi tiền quảng cáo.
- Câu "Facebook phải dò lại người xem từ đầu" (trang Facebook, Checklist) thành "dễ đưa nhóm quảng cáo quay lại giai đoạn máy học", vì câu cũ khẳng định quá mức.

Menu và đo lường:
- Nút menu "Nền tảng" đổi tên thành "Dịch vụ" ở 5 trang; nhãn nhóm trên điện thoại "Dịch vụ theo nền tảng". Thêm mục "Kiến thức" trong menu và chân trang.
- `site.js`: bấm mục trong menu Dịch vụ đẩy `select_content` với `content_type: service_menu`, `content_id` lấy từ thuộc tính `data-menu`. Mục TikTok, Google dẫn sang Zalo không đẩy thêm (đã có `contact`).

Mục Kiến thức (mới, dựng bằng Jekyll của GitHub Pages):
- File mới: `_layouts/trang.html`, `_layouts/bai-viet.html`, `_includes/dau-trang.html`, `_includes/chan-trang.html`, `kien-thuc/index.html`, `kien-thuc/feed.xml`, 3 bài trong `_posts/`.
- `sitemap.xml` chuyển sang dạng tự thêm bài viết. `index.html` có phần khai báo đầu file để hiện 3 bài mới (mục `#kien-thuc` trước phần Hỏi đáp; Hỏi đáp và Liên hệ đổi nền xen kẽ cho đúng thứ tự).
- 3 bài đầu Nam đã duyệt chủ đề: tăng ngân sách Facebook, ngân sách Shopee ngày sale, quyền chỉ xem tài khoản quảng cáo. Link nội bộ từ trang Facebook, Shopee, trang chủ, trang cảm ơn tới bài liên quan.
- `site.css`: thêm kiểu cho bài viết, danh sách bài, bảng trong bài.

Tài liệu:
- `_ghi_chu/LICH_SU.md` chuyển thành `docs/CHANGELOG.md`. Thêm `docs/HA_NAM_AGENCY_CONTEXT.md`, `docs/TRACKING_PLAN.md`, `docs/CONTENT_AND_BLOG_WORKFLOW.md`, `docs/IMPLEMENTATION_STATUS.md`. `CLAUDE.md` rút gọn, trỏ tới các file này.

Kiểm thử:
- `jekyll build --safe` bản 3.10.0 (cùng bản GitHub Pages dùng): không lỗi. 8 trang .html cũ ra đúng từng byte như file gốc.
- Sơ đồ trang và nguồn tin là XML hợp lệ (9 địa chỉ, 3 bài). Dữ liệu cấu trúc JSON-LD hợp lệ ở trang chủ, trang danh sách và 3 bài.
- 5 trang Kiến thức và trang chủ ở 1366px và 360px: không tràn ngang, không lỗi JavaScript, ảnh đủ mô tả, 20 link nội bộ không hỏng.
- Bấm menu Dịch vụ: `select_content:service_menu:shopee`; bấm TikTok mở khung liên hệ, không đẩy `select_content`.
- Các bài kiểm tra cũ (tràn ngang 7 trang, form 10 trường hợp, menu, 404): xem mục kiểm thử trong PR.

Còn lại:
- Nam "duyệt" để xuất bản. Sau khi xuất bản: khai báo Search Console, gửi sitemap.
- Nam dán Apps Script 2.4.
- Câu "5 suất mỗi tuần": lượt 4 Nam xác nhận giữ.

## 2026-10-13 (lượt 2): Tiêu đề khiêm tốn hơn, ảnh chân dung, tài khoản của khách, email theo lựa chọn

Cùng nhánh và PR với lượt 1. Nam đã xem và đồng ý các mục của lượt 1, chờ Nam "duyệt" lần cuối.

- Mục người phụ trách: "Nam, nhà sáng lập HÀ NAM AGENCY" đổi thành "Nam, phụ trách HÀ NAM AGENCY" (Nam thấy chữ "nhà sáng lập" phóng đại khi agency mới bắt đầu).
- Thay chữ "N" bằng ảnh `assets/nam.jpg` ở trang Facebook và Shopee. Ảnh tạm, cắt từ ảnh Nam gửi, chỉ lấy mặt Nam.
- Tài khoản quảng cáo: thêm lựa chọn chạy trên tài khoản đứng tên khách (thẻ cách 1, lời dẫn mục tài khoản, hỏi đáp trang Facebook, hỏi đáp trang chủ, điều khoản).
- Nam xác nhận BM đã được Meta xác minh, giữ câu "đã được Facebook xác minh".
- Apps Script 2.4 (gửi Nam để dán vào Google Sheet, không nằm trong repo): email gửi khách đổi theo lựa chọn "Bạn cần gì?", trước đây chọn gì cũng nhận email Checklist. Đây là nguyên nhân chính của lỗi "chọn gì cũng chỉ gửi Checklist".
- Quyết định về blog lúc đó: chưa mở mục Kiến thức khi chưa có bài. Lượt 3 đã mở sau khi Nam duyệt 3 chủ đề.
- Hướng dẫn Nam tự làm: Google Search Console, hồ sơ Google Business cho văn phòng Long Thành.

Còn chờ Nam:
- "Duyệt" để xuất bản.
- Dán Apps Script 2.4 và triển khai phiên bản mới (giữ nguyên link /exec).
- Thông tin trang TikTok và Google. Ảnh chân dung chuyên nghiệp khi có.

## 2026-10-13: Câu chữ chuyên nghiệp hơn, văn phòng mới, 2 cách thanh toán, menu Nền tảng, nút liên hệ nổi

Nhánh `claude/facebook-business-verify-address-00wvp2`, PR số 3. Chờ Nam "duyệt" rồi mới gộp.

Câu chữ:
- "Nói chuyện với HÀ NAM AGENCY" đổi thành "Trao đổi với HÀ NAM AGENCY". Dò cả web, bỏ các từ "chuyện", "hở", "lỗ hổng", "đội lên", "nhảy lên", "gánh", "nhờ người khác xem giúp".
- "Bốn chuyện hay gặp" đổi thành "Bốn trường hợp hay gặp" (trang Facebook và Shopee).
- Giai đoạn 2 trang Facebook: "Chạy 10 đến 30 triệu mỗi tháng thấy có lãi, nhưng cứ tăng lên là chi phí tăng đột biến không như kỳ vọng."
- Ngày sale trang Shopee: "...mà đơn không tăng theo đúng kỳ vọng."
- Mục người phụ trách: "Người trực tiếp làm việc với bạn", "Nam, nhà sáng lập HÀ NAM AGENCY" (lượt 2 đổi thành "phụ trách"), lead "Bạn trao đổi trực tiếp với người lên chiến dịch, soát nội dung và viết báo cáo, không qua khâu trung gian." Các ý bên dưới viết lại trang trọng hơn.
- Checklist: "Còn vài lỗ hổng cần vá" đổi thành "Còn vài mục cần hoàn thiện".

Địa chỉ:
- Thêm văn phòng Block E, Khu ID Town, đường N3, Khu đô thị iD Junction, đường Phạm Văn Đồng, phường Long Thành, thành phố Đồng Nai: khối liên hệ trang chủ, form trang Facebook và Shopee, chân trang, chính sách, schema.org (`location`).
- Giữ địa chỉ đăng ký kinh doanh 84/11/3 Lê Duẩn ở dòng pháp lý.

Tài khoản và thanh toán:
- Tài khoản agency: thêm ý có kênh hỗ trợ riêng của nền tảng, sự cố thường được xử lý nhanh hơn tài khoản cá nhân.
- Thanh toán tiền quảng cáo thành 2 lựa chọn: "Dùng thẻ của bạn" (Facebook trừ thẳng vào thẻ của khách, HÀ NAM AGENCY chỉ thu phí dịch vụ) hoặc "Dùng thẻ của HÀ NAM AGENCY" (chuyển trước theo tuần hoặc tháng, đối soát, hoàn phần chưa chạy). Sửa ở trang Facebook (chip đầu trang, nỗi lo, phạm vi, mục tài khoản, bảng giá, hỏi đáp), trang chủ, chính sách.

Form:
- Web vẫn gửi đúng `need` và `platform`. Lỗi "chọn gì cũng ra Checklist" là do trang cảm ơn giống nhau cho mọi lựa chọn. Đã sửa `cam-on.html` và `site.js` (`initThanks`) để hiện bước tiếp theo theo lựa chọn: kiểm tra tài khoản, kế hoạch tăng ngân sách (Shopee: ngân sách ngày sale), báo giá, Checklist, hoặc đề xuất hướng làm.
- Email báo do Apps Script gửi chưa sửa (mã không nằm trong repo).

Giao diện:
- Menu xổ xuống "Nền tảng" ở đầu trang (Facebook, Shopee, TikTok, Google, Checklist, Xem tất cả dịch vụ), đặt trước "Tự kiểm tra". Máy tính: rê chuột hoặc bấm để mở. Điện thoại: nút 3 gạch mở menu dọc.
- Trang Checklist có thêm thanh menu. Nút đầu trang thu gọn thành "Đăng ký" trên điện thoại nhỏ để không tràn ngang.
- Nút liên hệ nổi góc dưới bên phải, mở khung Zalo, Messenger, gọi điện. Điện thoại: chỉ hiện ở trang không có thanh liên hệ dưới đáy. Sự kiện đo: `contact_panel_open` và `contact` với `click_location: floating_button`.
- Chân trang chừa khoảng trống phía dưới để nút nổi không che chữ.
- Trang 404 riêng, ảnh chia sẻ riêng cho trang Facebook, Shopee, Checklist.
- Thêm `CLAUDE.md`, `_ghi_chu/LICH_SU.md` (nay là `docs/CHANGELOG.md`), `_config.yml`.

Còn chờ Nam:
- Trả lời "duyệt" để xuất bản.
- Thông tin để làm trang TikTok và trang Google.

## 2026-10-09: Trang Shopee, tính thử phí, Checklist 2 tab

- Thêm `shopee-ads.html`. Ô tính thử phí có ô nhập số. Checklist có tab Facebook và Shopee.
- Đổi "Checklist 30 điểm" thành "Checklist 30 mục". Thêm số phiên bản `?v=` vào link CSS và JS.

## 2026-10-08: Web v3 và v4

- Web mới: trang chủ, Facebook Ads, Checklist, trang cảm ơn, chính sách.
- Gắn form Apps Script, Google Tag Manager (GA4 và Meta Pixel chạy qua GTM). Tên sự kiện theo chuẩn Google và Meta, form nhanh 2 bước, khung liên hệ Zalo.

## 2026-09-29: Đổi địa chỉ web và email

- Chuyển sang repo `hanamagency/hanamagency.github.io`, địa chỉ https://hanamagency.github.io/.
- Email liên hệ trên web: hanamagency@gmail.com.

## 2026-09-28: Thiết kế lại theo bộ nhận diện V2

- Web giới thiệu dịch vụ theo bộ nhận diện HÀ NAM AGENCY V2. Giờ làm việc 8:00 đến 17:00.

## 2026-09-24: Web xác minh doanh nghiệp Meta

- Làm web cho HỘ KINH DOANH HÀ NAM để Meta xác minh doanh nghiệp, có mã số thuế (không ghi số ở đây vì repo công khai). Nội dung hiện đủ khi không chạy JavaScript để bot của Meta đọc được.
