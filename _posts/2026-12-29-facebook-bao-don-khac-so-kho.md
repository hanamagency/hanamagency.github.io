---
title: "Facebook báo 50 đơn, kho đóng 20 gói: đọc hai số thế nào"
description: Dành cho shop bán qua website, cách tách số đơn Facebook báo thành đơn thật, lượt đếm trùng, đơn hủy và đơn khách tự vào, để tính đúng chi phí mỗi đơn.
date: 2026-12-29 00:03:00 +0700
chu_de: Đo lường
nen_tang: facebook
tags: [số đơn lệch, Trình quản lý sự kiện, đo lường website]
image: /assets/kien-thuc/og-facebook-bao-don-khac-so-kho.jpg
image_alt: Facebook báo 50 đơn, kho đóng 20 gói, cách đọc hai con số
lien_quan: [pixel-shop-nao-nen-co, quang-cao-tin-nhan-bao-nhieu-thanh-don, doc-bao-cao-quang-cao-hang-tuan]
---
Facebook và kho hàng đếm hai thứ khác nhau, nên hai con số lệch nhau là bình thường. Tách được phần lệch đó ra, bạn biết ngay số nào dùng để tính lời lãi, số nào dùng để so các mẫu quảng cáo.

**Bài này dành cho shop bán qua website** có gắn mã theo dõi Facebook (Pixel). Shop chỉ chốt đơn qua tin nhắn thì đọc bài [từ tin nhắn đến đơn hàng](/kien-thuc/quang-cao-tin-nhan-bao-nhieu-thanh-don/) sẽ hợp hơn.

## 50 đơn gồm những gì

![50 lượt mua Facebook báo gồm 14 đơn khách bấm quảng cáo rồi mua, 6 đơn khách tự vào web, 18 lượt đếm trùng và 12 đơn hủy](/assets/kien-thuc/facebook-bao-don-khac-so-kho.webp)

| Ví dụ minh họa | Số lượt | Kho có đóng gói không |
|---|---|---|
| Khách bấm quảng cáo rồi mua | 14 | Có |
| Khách thấy quảng cáo, sau đó tự vào web mua | 6 | Có |
| Một đơn được đếm hai lần trở lên | 18 | Không, vì không có đơn thật |
| Khách đặt rồi hủy hoặc không xác nhận | 12 | Không |
| **Tổng Facebook báo** | **50** | **Kho đóng 20 gói** |

Cộng lại: 14 + 6 + 18 + 12 = 50, còn 14 + 6 = 20 là số gói hàng thật.

Tuần đó shop chi 2.400.000đ cho quảng cáo:

> Tính theo Facebook: 2.400.000đ ÷ 50 = 48.000đ mỗi đơn.
>
> Tính theo kho: 2.400.000đ ÷ 20 = 120.000đ mỗi đơn.

Con số 120.000đ là con số đem so với mức chi phù hợp của shop trước khi tăng ngân sách.

## Vì sao Facebook đếm khác

**Đếm theo khoảng thời gian.** Theo mặc định, Facebook tính cả lượt mua trong 7 ngày sau khi khách bấm quảng cáo và 1 ngày sau khi khách nhìn thấy quảng cáo. Khách thấy quảng cáo buổi sáng, buổi tối tự gõ tên shop vào mua thì vẫn được tính.

**Ghi vào ngày quảng cáo hiển thị.** Khách bấm quảng cáo thứ Hai, thứ Sáu mới mua thì Trình quản lý quảng cáo ghi đơn đó vào thứ Hai. Sổ của shop ghi thứ Sáu. Vì vậy so theo tuần hoặc theo tháng sẽ dễ khớp hơn so từng ngày.

**Đếm lúc khách bấm đặt, chưa biết đơn có giao được không.** Đơn hủy sau đó vẫn nằm trong báo cáo.

**Một đơn gửi về hai lần.** Khách tải lại trang cảm ơn, hoặc web gửi đơn bằng cả mã theo dõi và đường gửi thẳng từ máy chủ mà hai bên chưa khớp mã đơn.

Một phần kết quả cũng có thể là ước tính của Meta khi thiếu dữ liệu. Hiểu vậy để bạn dùng số của Facebook đúng việc: so mẫu này với mẫu kia, còn tính tiền thì lấy sổ của shop.

## Dò 10 đơn, khoảng 20 phút

1. Mở phần quản lý đơn của website, lấy 10 đơn gần nhất. Ghi ngày đặt, số tiền, tình trạng đơn.
2. Mở **Trình quản lý sự kiện**, chọn **Nguồn dữ liệu**, bấm vào tên nguồn dữ liệu của web.
3. Xem sự kiện **Mua** của đúng những ngày đó: số lượt mỗi ngày là bao nhiêu.
4. Đặt hai cột cạnh nhau.

| Ví dụ minh họa | Đơn trên web | Lượt Mua Facebook nhận | Chênh |
|---|---|---|---|
| Thứ Hai | 3 | 6 | 3 |
| Thứ Ba | 4 | 8 | 4 |
| Thứ Tư | 3 | 6 | 3 |

Ở đây, ngày nào Facebook cũng nhận gấp đôi số đơn trên web. Lệch đều như vậy thường do một đơn gửi về hai lần. Lệch vài lượt, ngày có ngày không, thì thường do khách tải lại trang cảm ơn.

Trình quản lý sự kiện đếm mọi đơn trên web, kể cả khách không đến từ quảng cáo. Nên bước này dùng để kiểm phần đếm, chưa dùng để tính hiệu quả quảng cáo.

## Kiểm bằng một đơn thử

1. Trong Trình quản lý sự kiện, vẫn ở nguồn dữ liệu đó, mở thẻ **Thử nghiệm sự kiện**.
2. Nhập địa chỉ website, bấm **Mở trang web**, giữ nguyên trang thử nghiệm đang mở.
3. Đặt thử một đơn, chọn thanh toán khi nhận hàng.
4. Quay lại xem có mấy lượt **Mua**, số tiền có đúng không. Rồi tải lại trang cảm ơn, xem có thêm lượt nào không.

Kết quả gọn nhất là 1 đơn ra 1 lượt, đúng số tiền, tải lại trang không tăng thêm. Web gửi bằng hai đường thì có thể thấy 2 dòng, trong đó một dòng được ghi là đã bỏ trùng lặp, như vậy cũng đúng. Xong thì hủy đơn thử trên web.

## Gặp từng loại thì làm gì

| Phần lệch | Nên làm |
|---|---|
| Đếm trùng | Nhờ người làm web gửi cùng một mã đơn ở cả hai đường, và chỉ ghi nhận một lần ở trang cảm ơn |
| Đơn hủy | Nhắn hoặc gọi xác nhận trước khi gói, ghi rõ phí giao và ngày nhận trên trang đặt hàng |
| Khách tự vào web | Giữ nguyên, đây là đơn thật và quảng cáo có góp phần |
| Lệch ngày | So theo tuần, chờ thêm vài ngày rồi chốt số của tuần trước |

Muốn biết bao nhiêu đơn đến từ lượt bấm, bạn vào Trình quản lý quảng cáo, bấm **Cột** và tìm mục so sánh cài đặt phân bổ (Compare attribution settings). Chọn xem riêng phần sau khi bấm và phần sau khi xem.

Câu gửi người làm web, bạn có thể chép nguyên:

> Web đang gửi sự kiện Mua về Facebook nhiều hơn số đơn thật. Nhờ bạn kiểm giúp: mã theo dõi và API Chuyển đổi đã gửi cùng tên sự kiện, cùng event_id chưa, và trang cảm ơn có gửi lại khi khách tải lại trang không.

## Khi nào chưa cần dò

Hai số lệch nhau dưới khoảng 20% và lệch đều các tuần thì vẫn dùng để so mẫu được, bạn cứ lấy sổ của shop để tính tiền. Mới có vài đơn mỗi tuần thì đợi đủ 10 đơn rồi dò một lần.

## Việc làm được ngay hôm nay

Lấy số đơn web đã giao tuần trước, chia vào tiền quảng cáo tuần trước. Một phép chia là có chi phí mỗi đơn theo kho. Từ nay mỗi lần nhìn báo cáo, bạn đặt con số này bên cạnh số của Facebook.

Web chưa có mã theo dõi hoặc chưa rõ ai đang giữ thì xem bài [Pixel: shop nào nên có và ai nên giữ](/kien-thuc/pixel-shop-nao-nen-co/). Phần cài và kiểm tra đo lường của HÀ NAM AGENCY có ở trang [quảng cáo Facebook](/facebook-ads.html).

## Nguồn tham khảo

- Trung tâm trợ giúp doanh nghiệp của Meta: [Cách Meta ghi nhận kết quả cho quảng cáo](https://www.facebook.com/business/help/1997130013754737)
- Trung tâm trợ giúp doanh nghiệp của Meta: [So sánh cài đặt phân bổ trong Trình quản lý quảng cáo](https://www.facebook.com/business/help/854500742637772)
- Trung tâm trợ giúp doanh nghiệp của Meta: [Bỏ trùng lặp cho sự kiện Pixel và API Chuyển đổi](https://www.facebook.com/business/help/823677331451951)
- Trung tâm trợ giúp doanh nghiệp của Meta: [Công cụ thử nghiệm sự kiện](https://www.facebook.com/business/help/2040882565969969)

Tên nút, tên cột có thể khác đôi chút tùy phiên bản. Các số trong bài là ví dụ minh họa, không phải số liệu của khách.
