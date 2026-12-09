# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | `orders: list[tuple[str, str]]` — danh sách các bộ `(mã, trạng thái)` (sửa trực tiếp tại chỗ). | `int` — số đơn đã hủy bị xóa; `orders` giữ nguyên định danh (`is`), chỉ còn các đơn chưa hủy theo đúng thứ tự ban đầu. | - **Bẫy 1 (hủy liền nhau)**: vẫn đếm đủ và xóa sạch tất cả đơn hủy liền nhau.<br>- **Bẫy 2 (không có / toàn bộ hủy / rỗng)**: không có đơn hủy → trả `0`, `orders` giữ nguyên; toàn bộ hủy → trả `len(orders)`, `orders` thành `[]`; rỗng `[]` → trả `0`, `orders` là `[]`.<br>- **Bẫy 4 (tại chỗ)**: giữ nguyên cùng đối tượng list (`same is orders == True`).<br>- **Bẫy 5 (200.000 đơn)**: hoàn thành trong $O(n)$, dưới 1 giây. |
| `keep_last` | `orders: list[tuple[str, str]]` — danh sách đơn hiện có (sửa tại chỗ); `k: int` — số đơn mới nhất cần giữ ở cuối list. | `int` — số đơn cũ bị bỏ (`len(orders) - k`); `orders` chỉ còn `k` đơn cuối theo đúng thứ tự, giữ nguyên định danh (`is`). | - **Bẫy 3 (`k` ở biên)**: `k >= len(orders)` → trả `0`, `orders` giữ nguyên; `k <= 0` (`0` hoặc âm) → trả `len(orders)`, `orders` thành `[]`.<br>- **Bẫy 4 (tại chỗ)**: giữ nguyên cùng đối tượng list (`is`).<br>- **Bẫy 5 (200.000 đơn)**: hoàn thành trong $O(n)$, dưới 1 giây. |
| `cleanup_message` | `orders: list[tuple[str, str]]` — danh sách đơn trong ngày (sửa tại chỗ); `k: int` — số đơn mới nhất cần giữ lại sau khi bỏ đơn hủy. | `str` — chuỗi `"Đã xóa {x} đơn hủy, bỏ {y} đơn cũ, còn {z} đơn."` với `x` là kết quả `remove_cancelled`, `y` là kết quả `keep_last`, `z = len(orders)`. | - Kết hợp đầy đủ hành vi của các bẫy 1–5 từ `remove_cancelled` và `keep_last`: luôn giữ nguyên định danh `orders` (`is`), xử lý chính xác trường hợp toàn bộ hủy (`x = n, y = 0, z = 0`), `k <= 0` (`y` bằng toàn bộ đơn còn lại, `z = 0`), `k >= số đơn còn lại` (`y = 0`), và 200.000 đơn dưới 1 giây. |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Xét bản cũ duyệt trực tiếp qua `orders` và gọi `orders.remove(order)` khi gặp đơn hủy trên ví dụ 7 đơn:
`ORDERS = [('GF1', 'DONE'), ('GF2', 'CANCELLED'), ('GF3', ' cancelled '), ('GF4', 'DONE'), ('GF5', 'PENDING'), ('GF6', 'Cancelled'), ('GF7', 'DONE')]`

### Vì sao bỏ sót đơn hủy liền nhau?
Khi dùng vòng lặp `for order in orders:`, iterator của Python duy trì một **chỉ số ngầm** tăng tuần tự `0, 1, 2, ...`:
1. **Bước `i = 0`**: đọc `orders[0]` là `'GF1'` (`DONE`) → giữ lại.
2. **Bước `i = 1`**: đọc `orders[1]` là `'GF2'` (`CANCELLED`) → gọi `orders.remove(('GF2', 'CANCELLED'))`. Lệnh này tìm từ đầu (2 bước), xóa phần tử ở chỉ số `1` và **dồn toàn bộ phần sau sang trái 1 vị trí**. List lúc này thành:
   `['GF1', 'GF3', 'GF4', 'GF5', 'GF6', 'GF7']` — lúc này `'GF3'` đã dời sang **chỉ số `1`**.
3. **Bước `i = 2`**: iterator tăng chỉ số ngầm lên `2`, đọc `orders[2]` là `'GF4'` → **bỏ qua hẳn `'GF3'` đang nằm ở chỉ số `1`!** Do đó `'GF3'` (đơn hủy đứng liền sau `'GF2'`) bị bỏ sót lại trong danh sách.
4. **Bước `i = 3`**: đọc `orders[3]` là `'GF5'` (`PENDING`) → giữ lại.
5. **Bước `i = 4`**: đọc `orders[4]` là `'GF6'` (`Cancelled`) → gọi `orders.remove(...)`, dồn `'GF7'` từ chỉ số `5` sang chỉ số `4`.
6. **Bước `i = 5`**: vượt quá độ dài list mới (`5`), vòng lặp kết thúc với kết quả sai `['GF1', 'GF3', 'GF4', 'GF5', 'GF7']`.

### Đếm số tham chiếu phải dịch
- Trong lượt chạy thực tế của bản cũ trên ví dụ trên:
  - Lần `remove` thứ nhất (`'GF2'` tại vị trí `1` trong list 7 phần tử): phải dời **5 tham chiếu** (`GF3, GF4, GF5, GF6, GF7`) sang trái 1 ô.
  - Lần `remove` thứ hai (`'GF6'` tại vị trí `4` trong list 6 phần tử): phải dời **1 tham chiếu** (`GF7`) sang trái 1 ô.
  - Tổng cộng bản cũ đã dời **6 tham chiếu** (và vẫn bị sót `'GF3'`).
- Nếu sửa logic để không bỏ sót mà vẫn dùng `remove` (xóa cả `'GF2'`, `'GF3'`, `'GF6'`): số tham chiếu phải dời lần lượt là `5 + 4 + 1 = 10` tham chiếu (chưa kể số lần duyệt tìm từ đầu trong `remove` là `2 + 2 + 4 = 8` phép so sánh).
- Trên $n = 200.000$ đơn (với $n/3$ đơn hủy), mỗi lần `remove` ở vị trí $p$ phải tìm kiếm $p$ bước và dời $n - p$ phần tử, dẫn tới tổng cộng hàng tỉ thao tác ($\Theta(n^2)$), vượt xa giới hạn 1 giây.

## 3. Cách dọn một lượt; chạy tay ví dụ

### Mô tả giải thuật `remove_cancelled(orders)`
Sử dụng kỹ thuật **hai con trỏ** sửa tại chỗ trong đúng một lượt duyệt:
- `read_idx`: chỉ số đọc, chạy từ `0` đến `len(orders) - 1`, đọc mỗi phần tử đúng 1 lần.
- `write_idx`: chỉ số ghi, khởi tạo bằng `0`, luôn trỏ tới vị trí tiếp theo sẽ lưu đơn hợp lệ (`write_idx <= read_idx`).
- Ở mỗi bước: lấy `order = orders[read_idx]`. Nếu `not is_cancelled(order[1])`, ghi `orders[write_idx] = order` và tăng `write_idx += 1`. Nếu là đơn hủy thì bỏ qua (không tăng `write_idx`).
- Sau khi duyệt hết list: toàn bộ `write_idx` đơn hợp lệ đã nằm gọn ở đoạn đầu `orders[0 : write_idx]` theo đúng thứ tự. Số đơn hủy đã xóa là `removed_count = len(orders) - write_idx`. Cuối cùng dùng `del orders[write_idx:]` để cắt bỏ phần thừa ở đuôi list tại chỗ.

### Chạy tay trên ví dụ `ORDERS` (7 đơn)

| Bước | Chỉ số đọc (`read_idx`) | Chỉ số ghi (`write_idx`) | List (`orders`) sau bước |
|---|---|---|---|
| Khởi tạo | — | `0` | `['GF1'(D), 'GF2'(C), 'GF3'(c), 'GF4'(D), 'GF5'(P), 'GF6'(C), 'GF7'(D)]` |
| 1 | `0` (`GF1` - giữ) | `0 → 1` | `['GF1', 'GF2', 'GF3', 'GF4', 'GF5', 'GF6', 'GF7']` |
| 2 | `1` (`GF2` - hủy) | `1` (giữ nguyên) | `['GF1', 'GF2', 'GF3', 'GF4', 'GF5', 'GF6', 'GF7']` |
| 3 | `2` (`GF3` - hủy) | `1` (giữ nguyên) | `['GF1', 'GF2', 'GF3', 'GF4', 'GF5', 'GF6', 'GF7']` |
| 4 | `3` (`GF4` - giữ) | `1 → 2` (`orders[1] = GF4`) | `['GF1', 'GF4', 'GF3', 'GF4', 'GF5', 'GF6', 'GF7']` |
| 5 | `4` (`GF5` - giữ) | `2 → 3` (`orders[2] = GF5`) | `['GF1', 'GF4', 'GF5', 'GF4', 'GF5', 'GF6', 'GF7']` |
| 6 | `5` (`GF6` - hủy) | `3` (giữ nguyên) | `['GF1', 'GF4', 'GF5', 'GF4', 'GF5', 'GF6', 'GF7']` |
| 7 | `6` (`GF7` - giữ) | `3 → 4` (`orders[3] = GF7`) | `['GF1', 'GF4', 'GF5', 'GF7', 'GF5', 'GF6', 'GF7']` |
| Cắt đuôi | — | `4` (`del orders[4:]`) | `['GF1', 'GF4', 'GF5', 'GF7']`, trả về `7 - 4 = 3` |

*(Ghi chú viết tắt trong bảng: `D = DONE`, `C = CANCELLED/Cancelled`, `c = ' cancelled '`, `P = PENDING`.)*

### Kiểm chứng đề xuất `orders = [o for o in orders if not is_cancelled(o[1])]`
Cách viết này **KHÔNG** đáp ứng yêu cầu sửa tại chỗ:
- Biểu thức list comprehension tạo một **đối tượng list mới** trong bộ nhớ, sau đó phép gán `orders = ...` chỉ gán lại biến tham chiếu cục bộ `orders` bên trong hàm sang list mới đó.
- Các biến bên ngoài hàm (như màn hình hiển thị, bộ đếm doanh thu, biến `same` hoặc `ref`) vẫn trỏ tới đối tượng list cũ chưa hề thay đổi.
- **Kiểm chứng thực tế bằng `is`**:
  Chạy thử với `lst = [('GF1', 'DONE'), ('GF2', 'CANCELLED')]`, `ref = lst`, gọi hàm dùng list comprehension gán lại `orders = ...` và trả về `res`:
  - Kết quả thu được: `ref is lst = True`, `lst = [('GF1', 'DONE'), ('GF2', 'CANCELLED')]` (list gốc không đổi), `res = [('GF1', 'DONE')]`, `res is lst = False` (tạo list khác).

### Chi phí lệnh cắt đuôi cuối cùng (`del orders[write_idx:]`)
- Vì thao tác cắt nằm ở **đuôi** mảng động (từ `write_idx` đến cuối), Python **không cần dời** bất kỳ phần tử nào phía trước. Lệnh này chỉ giảm bộ đếm tham chiếu (decref) của $r = n - \text{write\_idx}$ phần tử bị cắt ở cuối và cập nhật độ dài mảng động (tốn tối đa $O(r) \subseteq O(n)$ thao tác).
- Do vòng lặp hai con trỏ trước đó đã chạy trong $\Theta(n)$ thời gian, tổng thời gian của cả hàm là $\Theta(n) + O(r) = O(n)$. Vì vậy lệnh cắt đuôi không làm thay đổi Big-O của cả hàm.

## 4. keep_last có ghi đè không

Trong `keep_last(orders, k)`, với trường hợp $0 < k < n$ (trong đó $n = \text{len(orders)}$):
- Số đơn cũ cần bỏ ở đầu là `drop_count = n - k > 0`.
- Ta dùng vòng lặp `write_idx` chạy tăng dần từ `0` đến `k - 1` để chép `orders[write_idx] = orders[drop_count + write_idx]`, rồi cắt đuôi `del orders[k:]`.
- **Không bao giờ ghi đè lên đơn chưa kịp dời**, vì `drop_count = n - k > 0` nên ở mọi bước lặp ta luôn có:
  $$\text{write\_idx} < \text{drop\_count} + \text{write\_idx}$$
  Điều này bảo đảm vị trí đang ghi (`write_idx`) luôn nằm **phía bên trái** (đã bị bỏ hoặc đã được đọc và dời lên trước đó rồi), tuyệt đối không chạm tới vùng dữ liệu từ `drop_count + write_idx` trở về sau đang chờ đọc.
- Ở hai biên: nếu `k <= 0` thì xóa toàn bộ tại chỗ (`del orders[:]`) và trả `n`; nếu `k >= n` thì không sửa và trả `0`. Trong mọi trường hợp, đối tượng `orders` giữ nguyên định danh (`is`).

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (đơn hủy liền nhau)**: `cleanup_message(ORDERS, 3)` với `ORDERS` 7 đơn (`GF2`, `GF3` hủy liền nhau, `GF6` hủy) | `"Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn."`; list còn `[('GF4', 'DONE'), ('GF5', 'PENDING'), ('GF7', 'DONE')]` | `"Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn."` \| `[('GF4', 'DONE'), ('GF5', 'PENDING'), ('GF7', 'DONE')]` |
| **Bẫy 2a (không có đơn hủy)**: `remove_cancelled([('A', 'DONE'), ('B', 'PENDING')])` | Trả `0`; list giữ nguyên `[('A', 'DONE'), ('B', 'PENDING')]` | `0` \| `[('A', 'DONE'), ('B', 'PENDING')]` |
| **Bẫy 2b (toàn bộ hủy & rỗng)**: `remove_cancelled([('A', 'CANCELLED'), ('B', ' cancelled ')])` và `remove_cancelled([])` | Trả `2`, list thành `[]`; với `[]` trả `0`, list thành `[]` | `2 []` \| `empty: 0 []` |
| **Bẫy 3a (`k >= len`)**: `keep_last([('GF1', 'DONE'), ('GF2', 'DONE'), ('GF3', 'DONE')], 5)` | Trả `0`; list giữ nguyên 3 đơn | `0` \| `[('GF1', 'DONE'), ('GF2', 'DONE'), ('GF3', 'DONE')]` |
| **Bẫy 3b (`k <= 0`)**: `keep_last([('GF1', 'DONE'), ('GF2', 'DONE')], 0)` và `keep_last(..., -4)` | Cả hai trả `2`; list đều thành `[]` | `k=0 -> 2 []` \| `k=-4 -> 2 []` |
| **Bẫy 4 (sửa tại chỗ)**: `same6 = c6`; `cleanup_message(c6, 2)` với 4 đơn (1 hủy) | `"Đã xóa 1 đơn hủy, bỏ 1 đơn cũ, còn 2 đơn."`; `same6 is c6 == True`; còn `GF3, GF4` | `"Đã xóa 1 đơn hủy, bỏ 1 đơn cũ, còn 2 đơn."` \| `same6 is c6 = True` \| `[('GF3', 'DONE'), ('GF4', 'PENDING')]` |
| **Bẫy 5 (200.000 đơn trong 1 giây)**: `cleanup_message(big, 1000)` với `big` có `k % 3 == 0` là hủy | `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."`; đầu `GF198500`, cuối `GF199999`, `same is big == True`, thời gian < 1s | `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."` \| `dau: GF198500` \| `cuoi: GF199999` \| `same_big is big = True` \| `time=0.0443s` |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | $O(n^2)$ (mỗi lần `remove` mất $O(n)$ tìm kiếm và dồn phần tử, lặp tối đa $n$ lần) | $O(1)$ |
| `remove_cancelled` | $O(n)$ (1 lượt duyệt $n$ phần tử + cắt đuôi $O(n - \text{write\_idx}) \subseteq O(n)$) | $O(1)$ (chỉ dùng biến chỉ số, sửa trực tiếp trên `orders`) |
| `keep_last` | $O(n)$ (chính xác là $O(k + (n - k)) = O(n)$ khi $0 < k < n$; $O(n)$ khi $k \le 0$; $O(1)$ khi $k \ge n$) | $O(1)$ (chỉ dùng biến chỉ số, sửa trực tiếp trên `orders`) |
