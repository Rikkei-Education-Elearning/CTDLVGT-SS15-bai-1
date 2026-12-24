# Phân tích bài 1: Trộn thứ tự lên xe

## Chạy tay mã cũ

Ký hiệu tuple là `(giờ, mã)`. Trong mỗi vòng lặp, mã cũ so sánh toàn bộ tuple bằng `app[0] <= counter[0]` và dùng `pop(0)`.

| Vòng | app còn lại trước khi so | counter còn lại trước khi so | Cặp so sánh | Kết quả / result sau vòng |
|---|---|---|---|---|
| 1 | V512 07:05, V430 07:20, V601 08:00 | V108 07:05, V220 07:40, V305 09:10 | `(07:05,V512) <= (07:05,V108)` là sai vì so tiếp mã `V512 > V108` | Lấy V108; result = `[V108]` |
| 2 | V512 07:05, V430 07:20, V601 08:00 | V220 07:40, V305 09:10 | `(07:05,V512) <= (07:40,V220)` là đúng | Lấy V512; result = `[V108,V512]` |
| 3 | V430 07:20, V601 08:00 | V220 07:40, V305 09:10 | `(07:20,V430) <= (07:40,V220)` là đúng | Lấy V430; result = `[V108,V512,V430]` |
| 4 | V601 08:00 | V220 07:40, V305 09:10 | `(08:00,V601) <= (07:40,V220)` là sai | Lấy V220; result = `[V108,V512,V430,V220]` |
| 5 | V601 08:00 | V305 09:10 | `(08:00,V601) <= (09:10,V305)` là đúng | Lấy V601; result = `[V108,V512,V430,V220,V601]` |

Sau vòng 5, `app=[]`, `counter=[("09:10", "V305")]`. Vòng `for time, code in app` thứ nhất không chạy. Vòng `for time, code in app` thứ hai cũng duyệt nhầm `app`, nên không thêm V305. Phải duyệt `counter` ở vòng thứ hai.

## Nguyên nhân và cách sửa

- `app[0] <= counter[0]` so tuple theo thứ tự: giờ trước, rồi mã vé nếu giờ bằng nhau. Vì `V512` đứng sau `V108` theo thứ tự chữ, điều kiện sai và quầy được chọn. Đặc tả chỉ định giờ là tiêu chí, ứng dụng ưu tiên khi hòa: dùng `app[i][0] <= counter[j][0]`.
- Dòng lặp thứ hai `for time, code in app` gây bỏ V305; nó phải duyệt `counter`.
- `pop(0)` vừa phá hủy hai danh sách đầu vào, vừa dịch chuyển tối đa n−1 phần tử mỗi lần, nên một lần tốn O(n). Dùng hai chỉ số `i`, `j` giúp giữ nguyên input và chỉ tăng chỉ số sau khi lấy phần tử.
- Có thể gắn lỗi với các bước trộn B1–B5 như sau: B1 khởi tạo kết quả/chỉ số; B2 so hai phần tử đầu; B3 thêm phần tử nhỏ hơn và tăng chỉ số tương ứng; B4 nối phần còn lại của app; B5 nối phần còn lại của counter. So sánh sai hòa giờ nằm ở B2; bỏ sót phần đuôi counter là B5; làm thay đổi list đầu vào do `pop(0)` trái yêu cầu của B1/B3/B4/B5.
- Bản sửa so sánh giờ 5 lần trong kịch bản chính. Tổng quát với m và n vé, tối đa m+n−1 phép so sánh khi cả hai nguồn đều có vé; thời gian O(m+n), bộ nhớ kết quả O(m+n), ngoài ra chỉ dùng O(1) chỉ số.
- Nếu quầy cần ưu tiên khi cùng giờ, chỉ đổi `<=` thành `<`.

## Bộ dữ liệu thử

Kết quả dưới đây thu được khi chạy hàm đã sửa (các list đầu vào được giữ nguyên):

| Trường hợp | app | counter | Kết quả mong đợi và thực tế |
|---|---|---|---|
| Một nguồn rỗng | `[]` | `[("08:00","C1")]` | `['C1']` |
| Cùng giờ ở đầu | `[("07:00","A1")]` | `[("07:00","C1")]` | `['A1','C1']` |
| Quầy còn nhiều khi app hết | `[("07:00","A1")]` | `[("08:00","C1"),("09:00","C2")]` | `['A1','C1','C2']` |
| App còn nhiều khi quầy hết | `[("07:00","A1"),("08:00","A2")]` | `[("07:30","C1")]` | `['A1','C1','A2']` |

Chương trình chính in đúng 6 vé và giữ số lượng hai nguồn là 3 và 3.
