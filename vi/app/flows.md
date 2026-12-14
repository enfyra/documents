---
slug: ung-dung/luong-tu-dong
---

# Luồng - Hướng dẫn giao diện người dùng

Các luồng được quản lý từ **Cài đặt > Luồng** trong thanh bên.

## Danh sách luồng

Trang danh sách hiển thị tất cả các luồng dưới dạng thẻ có:
- Tên luồng và mô tả
- Huy hiệu loại kích hoạt (Lịch trình, Thủ công)
- Chuyển đổi trạng thái (Hoạt động/Không hoạt động)
- Đếm bước và thời gian chờ
- Nhấp vào thẻ để mở trình chỉnh sửa quy trình

**Hành động:**
- Nút **Tạo luồng** (trên cùng bên phải) — mở biểu mẫu tạo
- **Công tắc bật tắt** trên mỗi thẻ — bật/tắt luồng mà không cần mở
- Nút **Xóa** — xóa luồng (có xác nhận)

## Tạo luồng

Biểu mẫu tạo thu thập:
- **Tên** — mã định danh luồng duy nhất
- **Mô tả** — luồng làm gì
- **Loại kích hoạt** — chọn từ Lịch trình, Thủ công
- **Cấu hình kích hoạt** — các trường được tạo tự động dựa trên loại trình kích hoạt
- **Hết thời gian** — thời gian thực hiện tối đa tính bằng mili giây

Sau khi lưu, bạn sẽ được chuyển hướng đến trình chỉnh sửa quy trình.

## Trình chỉnh sửa luồng

Trang chỉnh sửa được tổ chức thành bốn tab trong `CommonPanel` (`?tab=...`): **Settings**, **Steps**, **Triggers** và **History**. Bạn có thể chuyển tab mà không mất thay đổi chưa lưu; nút **Run Now** trên header kích hoạt luồng thủ công và hệ thống hỗ trợ đồng nhất cả `id` (SQL) lẫn `_id` (MongoDB) cho luồng, bước và lịch sử thực thi.

### Settings

Chỉnh sửa tên luồng, mô tả, thời gian chờ (timeout) và trạng thái bật/tắt, sau đó bấm **Lưu** trên header để lưu thay đổi.

### Steps

Canvas luồng trực quan chạy trên Vue Flow (`FlowCanvas`) hiển thị:
- **Nút kích hoạt** (màu hổ phách) ở trên cùng — tóm tắt cấu hình trigger của luồng
- **Nút bước gốc** kết nối theo chiều dọc ở giữa — thực hiện tuần tự
- **Nút điều kiện** rẽ hai nhánh **Nhánh đúng** (cạnh xanh lá) và **Nhánh sai** (cạnh đỏ), hỗ trợ lồng nhiều tầng điều kiện đệ quy bên trong từng nhánh
- **Huy hiệu nhánh** trên nút bước cho biết nhánh thực thi ("true" / "false")
- **Nút "Thêm bước"** (nét đứt) ở dưới cùng — nhấp để thêm bước mới

**Nhấp vào nút bước bất kỳ** để mở ngăn soạn thảo bước.

### Triggers

Quản lý trigger kích hoạt của luồng (Lịch trình cron + múi giờ hoặc Thủ công / Webhook).

### History

Hiển thị các lần chạy gần đây của luồng với:
- Huy hiệu trạng thái (đang chờ xử lý, đang chạy, đã hoàn thành, không thành công, đã hủy)
- Thời gian bắt đầu
- Thời lượng
- Nút **Tải lại** để làm mới danh sách
- **Nhấp vào bất kỳ lệnh thực thi nào** để mở ngăn chi tiết hiển thị:
  - Trạng thái, thời lượng, thời gian bắt đầu/hoàn thành
  - Luồng dừng ở bước nào (có lý do nếu thất bại)
  - Danh sách các bước đã hoàn thành
  - Thông báo lỗi và dấu vết ngăn xếp nếu thất bại

## Ngăn kéo trình chỉnh sửa bước

Mở khi nhấp vào nút bước hoặc "Thêm bước". Lĩnh vực:

- **Khóa** — mã định danh duy nhất được sử dụng trong chuỗi dữ liệu (`@FLOW.<key>`)
- **Đơn hàng** — số thứ tự thực hiện
- **Hết giờ** — thời gian chờ cho mỗi bước tính bằng mili giây
- **Loại** — Script hoặc Condition
- **Mã nguồn** — Trình soạn thảo mã của bước. Dùng cú pháp mẫu: `@FLOW_PAYLOAD`, `@FLOW_LAST`, `@FLOW.<key>`, `#table_name`, `@HELPERS`, `@FETCH`, `@TRIGGER`, `@LOGS`. Bước Condition phải trả về boolean thật; trình soạn thảo chặn lưu nếu mã trả về object, array, string, number, `null`, `undefined` hoặc không trả về gì.
- **Bị lỗi** — Dừng luồng / Bỏ qua bước / Thử lại
- **Thử lại** — số lần thử lại (hiển thị khi Bật Lỗi = Thử lại)
- **Điều kiện gốc** — thả xuống để gán bước cho nhánh của điều kiện (hiển thị khi luồng có các bước điều kiện)- **Nhánh** — Đúng hoặc Sai (hiển thị khi Điều kiện gốc được chọn)

### Nút kiểm tra

Nhấp vào **Kiểm tra** để chạy ngay bước này mà không cần lưu. Kết quả xuất hiện nội tuyến:
- **Thành công**: dấu kiểm màu xanh lục + thời lượng + xem trước kết quả (chỉ đọc)
- **Thất bại**: thông báo lỗi X + màu đỏ

Điều này cho phép bạn xác minh logic bước trước khi thực hiện thay đổi.

### Hành động
- **Xóa** — xóa bước này (chỉ hiển thị khi chỉnh sửa bước hiện tại)
- **Hủy** — đóng ngăn mà không lưu
- **Tạo/Cập nhật** — lưu bước này

## Trạng thái URL

Việc mở ngăn bước hoặc chi tiết thực thi sẽ thêm các tham số truy vấn vào URL (`?editStep=...` hoặc `?exec=...`). Điều này có nghĩa là:
- Nút quay lại trình duyệt đóng ngăn kéo
- Liên kết trực tiếp tới công việc của trình chỉnh sửa bước cụ thể
- Làm mới trang duy trì trạng thái ngăn kéo

## Làm việc trong một bước script

Mọi bước của flow đều là script. Bước Condition chỉ dùng để rẽ nhánh. Thao tác nằm trong context của script:

| Nhu cầu | Dùng |
|---------|------|
| Đọc bản ghi | `await #table_name.find({ filter, fields, limit, sort })` |
| Tạo / cập nhật / xóa | `await #table_name.create/update/delete({ ... })` |
| Gọi API bên ngoài | `await @FETCH(url, options)` |
| Chờ trước thao tác kế tiếp | `await @HELPERS.$sleep(5000)` |
| Khởi động flow khác | `await @TRIGGER('flow-name', payload)` |
| Ghi output thực thi | `@LOGS(message, details?)` |

## Tham khảo nhanh cú pháp mẫu

Sử dụng các macro này trong mã bước Tập lệnh và Điều kiện. Chúng được tự động dịch sang cú pháp `$ctx` khi được lưu.

| Viết cái này | Được chuyển đổi thành |
|----------||-------------------|
| `@FLOW_PAYLOAD` | `$ctx.$flow.$payload` |
| `@TRIGGER` | `$ctx.$trigger` (các luồng kích hoạt từ trình xử lý) |
| `@FLOW_LAST` | `$ctx.$flow.$last` |
| `@FLOW.step_key` | `$ctx.$flow.step_key` |
| `@FLOW_META` | `$ctx.$flow.$meta` |
| `#enfyra_user` | `$ctx.$repos.enfyra_user` |
| `@NGƯỜI GIÚP ĐỠ` | `$ctx.$helpers` |
| `@TRIGGER(...)` | Kích hoạt một luồng khác từ trình xử lý |
| `@USER` | `$ctx.$user` |
| `@THROW404(message)` | `$ctx.$throw.http(404, message)` |
| `%dayjs` | `$ctx.$pkgs.dayjs` |

### Ví dụ
```javascript
// In a script step:
const user = await #enfyra_user.find({
  filter: { email: { _eq: @FLOW_PAYLOAD.email } },
  limit: 1
});
if (!user.data[0]) @THROW404('User not found');
return user.data[0];
```

