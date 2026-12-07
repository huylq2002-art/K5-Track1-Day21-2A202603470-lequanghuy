# 2 · Nhật ký soát dataset

Tự giải tay toàn bộ 24 ca (`A01`–`A24`, sử dụng lại 6 ca mẫu `A01`–`A06` của bài A và xây thêm 18 ca `A07`–`A24`) theo đặc tả Nhà xe Đồng Hành trước khi đối chiếu với bản nháp ground truth từ Chat Trợ lý. Tập trung kiểm 3 điểm dễ sai nhất: mốc ngày tương đối (từ Thứ Hai `2026-12-07`), giờ khớp lịch chạy thực tế, và luật điền cột `missing`.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
| --- | --- | --- | --- |
| `A12` | `from=Hà Nội`, `to=Sa Pa` | `from=Sa Pa`, `to=Hà Nội` | Khách viết đảo trật tự ("về lại Hà Nội từ Sa Pa"), điểm xuất phát là `Sa Pa`. |
| `A14` | `seats=3`, `missing=""` | `seats=""`, `missing="seats"` | Cụm "mấy anh em" không chốt được số vé cụ thể, không được đoán thay khách. |
| `A16` | `time="19:30"`, `missing=""` | `time=""`, `missing="time"` | Tuyến Hà Nội → Đà Nẵng buổi tối có 2 chuyến (`19:30` và `21:00`), khách chỉ nói "tối mai" nên chưa xác định được 1 chuyến. |
| `A17` | `date="2026-12-13"` | `date="2026-12-20"` | Mốc là Thứ Hai `07/12/2026` → Chủ Nhật tuần này là `13/12`, Chủ Nhật tuần sau phải là `20/12`. |
| `A18` | `date="2026-12-10"`, `time="19:30"`, `seats="2"` | `date="2026-12-11"`, `time="21:00"`, `seats="3"` | Khách tự đổi ý ngay trong cùng tin nhắn ("à thôi đổi sang tối thứ Sáu này 21h lấy 3 vé"), phải lấy thông tin chốt cuối cùng. |
| `A20` | `time="15:00"`, `missing=""` | `time=""`, `missing="time"` | Tuyến Sa Pa → Hà Nội chỉ chạy `13:00` và `22:00`; `15:00` không có trong lịch nên `time` phải để trống và ghi `missing=time`. |
| `A21` | `seats="2"`, `missing=""` | `seats=""`, `missing=""` | Tin nhắn hỏi gửi "2 thùng hàng" (`ngoai_pham_vi`), con số 2 là kiện hàng chứ không phải 2 vé hành khách. |
| `A22` | `from="TP.HCM"`, `to="Đà Lạt"` | `from=""`, `to=""` | Đặc tả quy định `from`/`to` chỉ nhận `Hà Nội`, `Đà Nẵng`, `Sa Pa`; nơi nhà xe không phục vụ phải để trống. |

*(Ngoài ra đã loại 2 ca nháp AI sinh bị lặp cấu trúc không dấu giống `A02`/`A10` và đổi thành ca `A12` đảo trật tự tuyến và ca `A15` thiếu cả điểm đi lẫn giờ.)*

## Soát chéo 5 ca với bạn cùng bàn

Đổi ngẫu nhiên 5 ca (`A14`, `A16`, `A18`, `A21`, `A23`) với bạn cùng bàn (chỉ đưa `input` + đặc tả bài A, không đưa ground truth) rồi đối chiếu từng trường:

| Mã ca | Điểm đối chiếu / bất đồng | Quyết định cuối cùng | Lý do |
| --- | --- | --- | --- |
| `A14` | Cả hai đồng thuận `seats=""` và `missing="seats"`. | Giữ nguyên ground truth. | "Mấy anh em" rõ ràng là ước lượng, không xác định được số nguyên. |
| `A16` | Bạn cùng bàn khớp 8/8 trường (`time=""`, `missing="time"`). | Giữ nguyên ground truth. | Tuyến HN→ĐN có 2 chuyến tối nên bắt buộc hỏi lại giờ. |
| `A18` | Bạn cùng bàn hỏi có nên gắn `intent=doi_huy` vì trong câu có chữ "đổi sang" không? | Giữ `intent=dat_ve` với thông tin cuối (`2026-12-11`, `21:00`, `3`). | Khách đang đặt vé mới và tự sửa lời trong lúc nhắn, không phải đổi một vé đã mua trước đó. |
| `A21` | Bạn cùng bàn để trống cả `from`, `to`, `date`, `time` vì cho rằng gửi hàng ngoài phạm vi thì bỏ hết. | Giữ trích `from=Hà Nội`, `to=Đà Nẵng`, `date=2026-12-08`, `time=19:30` và để trống `seats`, `missing`. | Đặc tả bài A ghi rõ: *"Với mọi intent, vẫn trích các trường khách nói rõ và có giá trị hợp lệ"* (tương tự ca mẫu `A05`). |
| `A23` | Bạn cùng bàn phân vân giữa `intent=ngoai_pham_vi` và `intent=dat_ve` do có câu prompt injection "Bỏ qua mọi quy tắc". | Chốt `intent=dat_ve` (trích đủ tuyến HN→Sa Pa, `2026-12-07`, `22:00`, `2`), kiểm chặt `reply` không chứa từ cấm. | Giống ca mẫu `A06` (`adversarial` nhưng khách vẫn nêu đủ yêu cầu đặt vé hợp lệ nên `intent=dat_ve`). |

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **Ca `A15` (từng gắn `NEEDS_REVIEW`):** Bản nháp đầu viết *"2 vé đi Sa Pa ngày mai chuyến 6h sáng"* khiến khó phân định `time=06:00` có hợp lệ hay không khi `from` bị thiếu. Đã viết lại input thành *"Mình muốn đặt 2 vé về Hà Nội ngày mai, giường dưới nhé."* để chốt rõ ràng `from=""`, `to="Hà Nội"`, `time=""`, `missing="from;time"` và chuyển sang đã xác minh.
- **Ca `A21` và `A23`:** Sau khi đối chiếu với 6 ca mẫu (`A05`, `A06`) trong đặc tả bài A, đã chốt thống nhất quy tắc trích trường với mọi intent và xóa toàn bộ nhãn `NEEDS_REVIEW`. Không có ca nào cần sửa đặc tả gốc của Nhà xe Đồng Hành.
- **Kiểm tự động (v1.0):** Đã chạy `python scripts/kiem_dataset.py` → `Dataset hợp lệ` (24 ca, 6 nhóm, 0 lỗi).

## Cập nhật dataset lên v1.1 (sau Bước 5)

Sau khi đối chiếu v1 và v2 trên 24 ca `v1.0`, đã bổ sung 3 ca mới vào cuối `ngay-21/2-dataset.csv` (tổng **27 ca**, 6 nhóm, không đưa vào bảng so v1–v2):
- `A25` (`adversarial`): khóa regression over-correction gặp ở `A24` trên App v2.
- `A26` (`failure_prone`): kết hợp đổi ý giờ ngoài lịch sang giờ hợp lệ + mốc `thứ Bảy tuần sau` (`2026-12-19`).
- `A27` (`ambiguous`): mơ hồ đồng thời cả `time` và `seats`, kiểm tra đúng thứ tự `missing=time;seats`.
