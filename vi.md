[English](./)

# Up For Real — Chính sách quyền riêng tư

Ngày hiệu lực: 2026-12-10
Nhà phát triển: Optimus.NTL
Liên hệ: 88luan@gmail.com

Up For Real là ứng dụng báo thức. Ứng dụng không có tài khoản, không có máy chủ, không có phân tích, không có quảng cáo, không có SDK báo lỗi và không có quyền truy cập internet. Mọi dữ liệu ứng dụng lưu đều chỉ nằm trên thiết bị của bạn.

## Dữ liệu ứng dụng lưu trên thiết bị

| Dữ liệu (Data) | Lý do |
|---|---|
| Cài đặt báo thức — Alarm settings (giờ, ngày lặp hoặc ngày cụ thể, nhãn, âm thanh, âm lượng, tăng dần âm lượng, rung, loại nhiệm vụ, độ khó và số lượng, giới hạn và thời lượng báo lại, trạng thái bật) | Để hẹn giờ và đổ chuông |
| Nhãn báo thức do người dùng nhập — Alarm label text typed by the user | Hiển thị trong danh sách và màn hình đổ chuông |
| Mã QR/mã vạch đã đăng ký cho mỗi báo thức — Registered QR/barcode value per alarm | So sánh với mã bạn quét trong nhiệm vụ QR |
| Kết quả nhiệm vụ — Mission results (hoàn thành, số lần trả lời sai, có dùng phương án dự phòng) | Hiển thị trong nhật ký đổ chuông |
| Nhật ký đổ chuông — Ring log (giờ hẹn, lúc bắt đầu reo, độ trễ, lý do kết thúc, số lần báo lại, lúc kết thúc, báo thức thử, báo thức bị lỡ) | Nhật ký độ tin cậy, thông báo báo thức bị lỡ, trạng thái đúng giờ và chuỗi ngày |
| Trạng thái đang reo — Active ringing state (báo thức nào đang reo hoặc báo lại, từ lúc nào) | Reo lại sau khi khởi động lại máy, xử lý báo lại |
| Chuỗi ngày — Streak (tính từ nhật ký đổ chuông) | Phần tóm tắt buổi sáng |
| Hãng, mẫu máy, phiên bản Android, trạng thái quyền và tối ưu pin — Device brand, model, Android version, permission and battery-optimization status (đọc tại máy) | Hiển thị đúng hướng dẫn cài đặt cho máy của bạn |
| Trạng thái cài đặt — Setup state (đã xem hướng dẫn, các bước đã đánh dấu, kết quả báo thức thử gần nhất, cảnh báo đã ẩn) | Biểu ngữ và danh sách kiểm tra |
| Âm lượng báo thức trước đó — Previous alarm stream volume | Khôi phục âm lượng sau khi báo thức kết thúc |
| Ngôn ngữ ứng dụng — App language choice (Android per-app language) | Hiển thị ứng dụng bằng ngôn ngữ của bạn |

Hình ảnh camera khi quét QR và dữ liệu cảm biến gia tốc trong nhiệm vụ lắc máy chỉ được xử lý trong bộ nhớ và không được lưu.

## Dữ liệu rời khỏi thiết bị

Không có dữ liệu nào tự động rời khỏi thiết bị. Ứng dụng không gửi yêu cầu mạng nào. Nhật ký đổ chuông chỉ rời khỏi thiết bị khi bạn tự xuất ra tệp CSV và chọn nơi chia sẻ; tệp đó chỉ đến ứng dụng hoặc người bạn chọn.

| Dữ liệu (Data) | Gửi đến | Lý do | Mã hóa khi truyền |
|---|---|---|---|
| Nhật ký đổ chuông — Ring log (chỉ trong tệp CSV bạn tự chia sẻ) | Nơi bạn chọn để chia sẻ | Bản ghi của riêng bạn | Tùy ứng dụng bạn chia sẻ |

Android Auto Backup đã bị tắt nên dữ liệu ứng dụng không được sao lưu lên Google Drive.

## Dịch vụ bên thứ ba

- Trình quét mã của Google Play services (chỉ dùng trong nhiệm vụ QR): đọc mã ngay trên thiết bị; ứng dụng chỉ nhận giá trị của mã, không bao giờ nhận hình ảnh camera.
- Google Play: số liệu sự cố và hiệu năng (Android vitals) do Google Play thu thập theo chính sách quyền riêng tư của Google; ứng dụng không tự thu thập.

## Lưu giữ và xóa dữ liệu

Dữ liệu nằm trên thiết bị cho đến khi bạn xóa. Xóa một báo thức trong ứng dụng để gỡ bỏ nó; nhật ký đổ chuông giữ các mục gần đây cho nhật ký độ tin cậy. Gỡ cài đặt ứng dụng hoặc xóa bộ nhớ của ứng dụng trong cài đặt Android sẽ xóa toàn bộ dữ liệu. Nhà phát triển không giữ bản sao nào của dữ liệu; mọi câu hỏi xin gửi đến 88luan@gmail.com.

## Trẻ em

Ứng dụng không hướng đến trẻ em dưới 13 tuổi.

## Thay đổi

Chúng tôi sẽ cập nhật trang này khi cách ứng dụng dùng dữ liệu thay đổi; ngày hiệu lực ở trên cho biết phiên bản mới nhất.
