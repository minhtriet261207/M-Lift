# M Lift

Ứng dụng ghi lại buổi tập gym có xếp hạng sức mạnh cho từng nhóm cơ, lấy cảm hứng từ các app tập có xếp hạng (ranked gym apps). Toàn bộ app nằm trong một file `index.html`, không cần cài đặt hay server.

## Tính năng

- **Xếp hạng 8 nhóm cơ**: Ngực, Lưng, Vai, Tay trước, Tay sau, Chân, Mông, Bụng. Hạng gồm Sắt, Đồng, Bạc, Vàng, Bạch kim, Kim cương, Huyền thoại, M-Elite (mỗi hạng chia I, II, III).
- **Gợi ý lên hạng**: cho biết cần nâng khoảng bao nhiêu kg × số reps để lên hạng tiếp theo.
- **Ghi buổi tập**: mẫu Push / Pull / Legs / Upper / Lower / Full body, lặp lại buổi trước, hiện số liệu lần trước, đồng hồ nghỉ giữa set.
- **Lịch tập gợi ý**: Jeff Nippard Upper/Lower 2 giờ (4 buổi, nghỉ theo từng bài), Upper/Lower 4 buổi và Upper/Lower Infinity (xoay vòng, ít set, RIR 0–2, nghỉ khi cần), cùng Push/Pull/Legs 6 buổi và Full body 3 buổi. App cho biết hôm nay tập gì và đánh dấu các ngày đã tập trong tuần.
- **Gợi ý mức tạ** cho từng set theo phong độ: đạt đỉnh khoảng reps ở mọi set thì tăng tạ, chưa đạt đáy thì giảm nhẹ, còn lại giữ tạ và thêm 1 rep. Gợi ý tự chỉnh trong buổi theo set vừa làm; bài mới được ước tính từ sức mạnh nhóm cơ.
- **Cài như app thật (PWA)**: thêm vào màn hình chính, mở toàn màn hình, chạy offline ở phòng gym.
- **Set khởi động và tính đĩa**: tự tính các set khởi động từ mức tạ làm việc, và số đĩa mỗi bên thanh đòn.
- **Set mỗi nhóm cơ trong tuần**: đếm kiểu "phân đoạn" (nhóm phụ tính 0,5) theo Pelland và cộng sự (2024), so với khoảng nên đạt.
- **RIR từng set và deload**: ghi còn mấy rep, gợi ý mức tạ dùng RIR; phát hiện bài chững lại và gợi ý tuần nhẹ.
- **Cân nặng cơ thể**: biểu đồ, thay đổi 30 ngày; hạng tự tính lại theo lần cân mới nhất.
- **Hướng dẫn form** cho từng bài, kèm link video YouTube.
- **Hơn 40 bài tập** có chuẩn xếp hạng, và bài tập tự tạo.
- **XP và cấp độ**: 50 XP mỗi buổi, 10 XP mỗi set, 25 XP mỗi kỷ lục cá nhân.
- **Chuỗi tuần**: tăng khi bạn đạt mục tiêu số buổi trong tuần. Lịch tập 12 tuần.
- **16 thành tích** để mở khóa.
- **Biểu đồ tiến độ 1RM** cho từng bài.
- Đơn vị kg hoặc lb, giao diện sáng/tối, sao lưu và khôi phục dữ liệu.

## Cách tính hạng

1. Mỗi set được đổi ra 1RM ước tính theo công thức Epley: `1RM = tạ × (1 + reps / 30)`.
2. Với bài dùng cân nặng cơ thể (pull-up, dips, push-up…), tạ = phần cân nặng cơ thể được nâng + tạ đeo thêm.
3. Điểm bài = `(1RM / cân nặng) / chuẩn elite của bài × 100`, tối đa 100. Chuẩn của nữ được điều chỉnh (thân trên ×0,62, thân dưới ×0,75).
4. Điểm nhóm cơ = bài có điểm cao nhất trong nhóm. Hạng tổng = trung bình các nhóm đã tập.

| Hạng | Từ điểm |
|---|---|
| Sắt | 0 |
| Đồng | 20 |
| Bạc | 35 |
| Vàng | 50 |
| Bạch kim | 62 |
| Kim cương | 74 |
| Huyền thoại | 85 |
| M-Elite | 95 |

Chuẩn sức mạnh là mức ước lượng để tạo động lực, không phải tiêu chuẩn thi đấu.

## Chạy app

- Mở `index.html` trong trình duyệt, hoặc
- Bật **GitHub Pages**: Settings → Pages → Source: *Deploy from a branch* → `main` / `root`. App sẽ chạy tại `https://<tên-github>.github.io/M-Lift/`.

Trên điện thoại, mở link rồi chọn "Thêm vào màn hình chính" để dùng như một app.

## Dữ liệu

Khi chạy ngoài Claude, dữ liệu lưu trong trình duyệt (localStorage) của máy đó. Dùng **Hồ sơ → Sao chép bản sao lưu** để chuyển sang máy khác. Khi mở trong Claude, dữ liệu được đồng bộ vào tài khoản Claude.
