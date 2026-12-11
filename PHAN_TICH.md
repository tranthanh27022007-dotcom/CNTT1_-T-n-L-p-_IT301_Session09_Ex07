# Phân tích lỗi: hàng đợi tổng đài

## 1. Chạy tay kịch bản với mã hiện tại

Kịch bản trong `tong_dai.py`, với `waiting` ghi từ trái sang phải:

| Thao tác | `waiting` sau thao tác | Kết quả |
|---|---|---|
| Bắt đầu | `[]` | |
| `add("YC01")` | `[YC01]` | |
| `add("YC02")` | `[YC01, YC02]` | |
| `add("YC03")` | `[YC01, YC02, YC03]` | |
| `add_urgent("GAP1")` (mã cũ dùng `append`) | `[YC01, YC02, YC03, GAP1]` | |
| `serve()` (mã cũ dùng `pop`) | `[YC01, YC02, YC03]` | `GAP1` |
| `serve()` | `[YC01, YC02]` | `YC03` |
| `serve()` | `[YC01]` | `YC02` |
| `add("YC04")` | `[YC01, YC04]` | |
| `serve()` | `[YC01]` | `YC04` |
| `serve()` | `[]` | `YC01` |
| `serve()` | `[]` | `IndexError` vì gọi `pop()` trên deque rỗng |

`add` dùng `append`, còn `serve` dùng `pop`, tức thêm và lấy cùng một đầu. Vì vậy hàng đang hoạt động như **ngăn xếp (LIFO)**, không phải hàng đợi (FIFO).

## 2. Vì sao yêu cầu gấp bị mất ưu tiên trong mã cũ?

`add_urgent("GAP1")` dùng `append`, đặt GAP1 ở cuối/phải; `serve()` dùng `pop`, lấy đúng đầu phải đó nên GAP1 tình cờ được phục vụ đầu tiên. Nhưng nếu thêm yêu cầu thường YC04 sau GAP1, nó cũng được `append` vào phải và `pop()` sẽ lấy YC04 trước GAP1. Hành vi này không bảo toàn ưu tiên.

## 3. Hai yêu cầu gấp sau khi sửa

`add_urgent` dùng `appendleft` và `serve` dùng `popleft`. Thêm G1 rồi G2 tạo `waiting = [G2, G1]`, nên G2 được phục vụ trước. Điều này khớp đặc tả đưa từng yêu cầu gấp mới lên đầu hàng.

## 4. Hàng rỗng

`serve` kiểm tra `waiting` rỗng và trả `None` trước khi gọi `popleft()`. Không ghi `None` vào `recent`: deque gần nhất chỉ lưu mã của yêu cầu thực sự được phục vụ. Nếu đã có mã gần nhất, gọi `serve` trên hàng rỗng không làm thay đổi danh sách đó.

## 5. Giới hạn `recent`

`recent` dùng `deque(maxlen=3)` và `appendleft`, nên mã mới nhất nằm bên trái. Khi deque đã đủ ba mã, thêm mã mới sẽ tự loại mã ở bên phải, tức mã cũ nhất/ít gần nhất.

Nếu đổi sang `append`, mã mới nằm bên phải và khi đầy thì mã cũ nhất bên trái bị loại. Để `recent_list()` vẫn trả mã mới nhất trước, cần trả `list(reversed(self.recent))`.

## 6. Bộ dữ liệu thử và kết quả mong đợi sau sửa

| Trường hợp | Thao tác | Kết quả |
|---|---|---|
| Hàng rỗng | `serve()` | Trả `None`; `recent_list()` là `[]`. |
| Chỉ có yêu cầu gấp | `add_urgent("G1")`; `serve()` | Trả `"G1"`; `recent_list()` là `["G1"]`. |
| Phục vụ 5 lượt | Thêm thường A, B, C, D, E; gọi `serve()` năm lần | Phục vụ A, B, C, D, E; gần nhất là `["E", "D", "C"]`. |
| Xen kẽ thêm và phục vụ | `add(A)`, `add(B)`, `serve()`, `add_urgent(G)`, `serve()`, `add(C)`, `serve()`, `serve()` | Lần lượt phục vụ A, G, B, C; cuối cùng `waiting = []`, gần nhất `["C", "B", "G"]`. |

## 7. Big-O

| Thao tác | Thời gian |
|---|---|
| `add` (`append`) | O(1) |
| `add_urgent` (`appendleft`) | O(1) |
| `serve` (`popleft`) | O(1) |
| `recent_list` | O(1), vì chỉ sao chép tối đa 3 mã |

`waiting` dùng O(n) bộ nhớ với n yêu cầu đang chờ; `recent` dùng O(1) bộ nhớ do giới hạn tối đa ba phần tử.
