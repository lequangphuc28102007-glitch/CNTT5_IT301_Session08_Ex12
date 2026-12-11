# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: kỳ vọng số nguyên dương (`int`, `>= 1`; lưu ý `bool` không phải `int` hợp lệ). Mặc định bài mô tả là 20, nhưng hàm nhận tham số bắt buộc `limit`. | Khởi tạo đối tượng lưu tối đa `limit` sản phẩm (mới nhất ở đầu/bên trái). | Bẫy 5: `0`, `-1`, `2.5`, `"3"`, `True`/`False`... báo `ValueError("Giới hạn phải là số nguyên dương")`. |
| `view` | `product`: chuỗi mã sản phẩm (`str`), có thể chữ thường, hoa lẫn lộn, có khoảng trắng đầu/cuối hoặc toàn khoảng trắng/rỗng. | Không trả về (`None`). Chuẩn hóa `code = product.strip().upper()`; nếu rỗng bỏ qua; nếu đã có thì đưa lên đầu; thêm vào đầu (bỏ phần tử cũ nhất nếu đầy). | Bẫy 1 (đã có -> lên đầu, không trùng), Bẫy 2 (`"sp01"`, `" SP01 "` -> `"SP01"`; `""`, `"   "` -> bỏ qua), Bẫy 3 (`limit=1` -> chỉ còn sản phẩm mới nhất), Bẫy 5 (200.000 lượt với `limit=20` chạy nhanh < 2s). |
| `items` | Không có tham số đầu vào. | Trả về `list[str]` chứa các mã sản phẩm theo thứ tự mới nhất trước (từ trái sang phải). | Khi rỗng hoặc sau `clear()` trả về `[]`; độ dài luôn `<= limit`; không có phần tử trùng lặp. |
| `set_limit`, `clear` | `set_limit(limit)`: kỳ vọng số nguyên dương (`int`, `>= 1`). `clear()`: không có tham số. | `set_limit`: cập nhật giới hạn mới (`_limit = limit`), cắt bớt phần tử cũ nhất nếu danh sách dài hơn `limit` mới. `clear`: xóa sạch lịch sử, giữ nguyên giới hạn hiện tại. | Bẫy 4 (`4 -> 2` giữ 2 mới nhất; `2 -> 3` rồi xem thêm thì dài tới 3). Bẫy 5 (`set_limit` giá trị sai báo `ValueError("Giới hạn phải là số nguyên dương")` và giữ nguyên danh sách cũ). |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- **Đầu mới nhất**: Chọn **bên trái (`head` / đầu `deque`)** là vị trí **mới nhất** (`appendleft` khi thêm/đưa lên đầu). Khi gọi `list(self._items)`, phần tử mới nhất sẽ nằm ở chỉ số `0` — khớp trực tiếp với yêu cầu `items()` trả về **mới nhất trước**.
- **Khi đầy, `maxlen` tự bỏ phía nào**: `collections.deque(maxlen=N)` khi thêm vào **bên trái** (`appendleft`) sẽ tự động loại bỏ phần tử ở **bên phải** (`pop` / đuôi `deque`). Vì phần tử mới nhất luôn được đẩy vào bên trái nên phần tử nằm xa nhất về bên phải chính là phần tử **cũ nhất** (ít được xem gần đây nhất). Do đó, việc `maxlen` tự bỏ bên phải khi `appendleft` hoàn toàn đúng với nghiệp vụ giữ các sản phẩm xem gần nhất. (Nếu thêm nhầm sang bên phải khi `maxlen` đầy thì sẽ bỏ phần tử ở bên trái, làm sai hướng ưu tiên theo thời gian).

## 3. Các bước của view; chạy tay

Khi gọi `view(product)`:
1. Chuẩn hóa mã: `code = product.strip().upper()`.
2. Nếu `not code` (chuỗi rỗng hoặc chỉ toàn khoảng trắng): thoát sớm, không thay đổi trạng thái.
3. Nếu `code` **đã có** trong deque: xóa phần tử cũ đó khỏi deque (`self._items.remove(code)`), rồi đưa `code` lên đầu bằng `self._items.appendleft(code)`. (Nhờ đó độ dài không đổi và không có mã trùng).
4. Nếu `code` **chưa có**: gọi `self._items.appendleft(code)` — nếu số lượng đã đạt `maxlen`, deque tự bỏ phần tử cũ nhất ở bên phải.

Chạy tay ví dụ mục 2.3 với `limit = 3` (mới nhất ở bên trái):

| Lượt xem | Danh sách sau lượt |
|---|---|
| `view("SP01")` | `['SP01']` |
| `view("sp02")` | `['SP02', 'SP01']` |
| `view(" SP03 ")` | `['SP03', 'SP02', 'SP01']` |
| `view("SP04")` | `['SP04', 'SP03', 'SP02']` (bỏ `'SP01'` cũ nhất) |
| `view("SP02")` | `['SP02', 'SP04', 'SP03']` (đưa `'SP02'` lên đầu, không trùng) |

## 4. set_limit

Thuộc tính `maxlen` của một `collections.deque` có tính chất **chỉ đọc (read-only)** sau khi khởi tạo (`deque.maxlen` không thể gán lại trực tiếp).

Vì vậy, `set_limit(limit)` thực hiện:
1. Kiểm tra tính hợp lệ của `limit` (`type(limit) is int and limit >= 1`); nếu sai thì ném `ValueError("Giới hạn phải là số nguyên dương")` và giữ nguyên dữ liệu hiện có.
2. Lưu `self._limit = limit`.
3. Tạo một `deque` mới với `maxlen=limit`, nạp các phần tử hiện có theo đúng thứ tự từ mới nhất đến cũ nhất (`deque(self._items, maxlen=limit)`):
   - Nếu `limit` mới **nhỏ hơn** số phần tử hiện tại (ví dụ từ 4 xuống 2): `deque(..., maxlen=2)` chỉ giữ lại 2 phần tử đầu tiên (2 sản phẩm mới nhất) và tự bỏ các phần tử cũ phía sau.
   - Nếu `limit` mới **lớn hơn hoặc bằng** số phần tử hiện tại (ví dụ từ 2 lên 5): giữ nguyên toàn bộ các phần tử hiện có và cho phép các lượt `view` tiếp theo mở rộng tối đa tới 5 phần tử.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1 (Xem lại): `limit=3`, xem `"A"`, `"B"`, `"C"`, `"A"` | `items()` -> `["A", "C", "B"]` | Đạt: `["A", "C", "B"]` |
| Bẫy 2 (Chuẩn hóa & rỗng): `limit=3`, xem `"sp01"`, `" SP01 "`, `"   "`, `""` | `items()` -> `["SP01"]` | Đạt: `["SP01"]` |
| Bẫy 3 (Giới hạn 1): `limit=1`, xem `"A"`, rồi `"B"` | `items()` -> `["B"]` | Đạt: `["B"]` |
| Bẫy 4 (Đổi giới hạn): `limit=4`, xem `"ABCD"`, `set_limit(2)` -> `["D", "C"]`; `set_limit(3)`, xem `"E"`, `"F"` | Sau đổi 2: `["D", "C"]`; sau thêm E, F: `["F", "E", "D"]` | Đạt: `["D", "C"]` rồi `["F", "E", "D"]` |
| Bẫy 5a (Giới hạn sai): `0`, `-1`, `2.5`, `"3"` khi khởi tạo hoặc `set_limit` | Báo `ValueError("Giới hạn phải là số nguyên dương")`, giữ nguyên lịch sử | Đạt: báo đúng `ValueError` và giữ nguyên lịch sử |
| Bẫy 5b (200.000 lượt): `limit=20`, chạy `k` từ `0` đến `199999` với `f"SP{k % 50}"` | Xong trong `< 2s`, `items()[:2]` -> `["SP49", "SP48"]` | Đạt: hoàn thành nhanh (< 2s) và trả về `["SP49", "SP48"]` |
| `clear()`: `limit=2`, xem `"A"`, gọi `clear()`, xem `"B"` | Sau `clear()` là `[]`, sau xem `"B"` là `["B"]` | Đạt: `[]` rồi `["B"]` |

- **Kiểm tra "sản phẩm đã có" trên deque tốn bao nhiêu phép so sánh**: Trong trường hợp xấu nhất (phần tử nằm ở cuối hoặc không có trong deque), kiểm tra thành viên (`code in self._items`) hoặc xóa (`self._items.remove(code)`) phải duyệt tuyến tính qua tối đa `N` phần tử (`N = limit`), tốn tối đa **$N$ phép so sánh**.
- **Vì sao test có sẵn dùng giới hạn 20 cho 200.000 lượt xem**: Với `N = 20`, mỗi lần duyệt/dịch chuyển tối đa chỉ khoảng 20 bước (hằng số nhỏ), nên dù lặp 200.000 lần (`~4 * 10^6` phép toán cơ bản trong C của `collections.deque`), tổng thời gian vẫn rất nhỏ (dưới 2 giây). Đây là cách kiểm tra tính ổn định và hiệu năng thực tế khi ứng dụng nhận lưu lượng lớn với giới hạn nhỏ.
- **So sánh với `list` và `insert(0, ...)`**: Trên `list` của Python, `insert(0, x)` phải dời toàn bộ `k` phần tử hiện có sang phải một vị trí, tốn $O(k)$ (tối đa $O(N)$) cho mỗi lần chèn, đồng thời khi vượt giới hạn phải `pop()` thêm. `collections.deque` được cài đặt bằng danh sách liên kết đôi theo từng khối (block doubly-linked list) ở tầng C, hỗ trợ `appendleft` và `pop` trong $O(1)$ thực tế với chi phí thao tác đầu/đuôi thấp và ít phân bổ/dịch chuyển bộ nhớ hơn.

## 6. Độ phức tạp

Đặt $N$ là giới hạn (`limit`) của danh sách:

| Phương thức | Độ phức tạp thời gian | Giải thích |
|---|---|---|
| `view(product)` | $O(N)$ | Chuẩn hóa chuỗi tốn $O(L)$ với $L$ là độ dài mã sản phẩm; kiểm tra/xóa phần tử trùng trên deque kích thước tối đa $N$ tốn $O(N)$, thêm vào đầu (`appendleft`) tốn $O(1)$. |
| `items()` | $O(N)$ | Sao chép tối đa $N$ phần tử từ deque sang một `list` mới (`list(self._items)`). |
| `set_limit(limit)` | $O(N)$ (hoặc $O(\min(\text{size}, \text{limit}))$) | Khởi tạo `deque` mới với `maxlen=limit` từ các phần tử hiện có tốn tối đa tỷ lệ thuận với $N$. |

- **Vì sao chấp nhận được khi $N$ nhỏ**: Trong ứng dụng thực tế (như mục "Sản phẩm đã xem gần đây" với giới hạn mặc định 20 hoặc vài chục sản phẩm), $N$ là một hằng số rất nhỏ. Do đó, các thao tác $O(N)$ chạy rất nhanh trên bộ nhớ cục bộ và không gây độ trễ cảm nhận được cho người dùng.