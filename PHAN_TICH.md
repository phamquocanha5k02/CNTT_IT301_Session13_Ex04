# Phân tích lỗi: bảng tài xế tự mở rộng

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
|---|---:|---:|---:|---|
| `put("TX1001", ...)` | 1 | 8 | `1 // 8 = 0` | Không |
| `put("TX1002", ...)` | 2 | 8 | `2 // 8 = 0` | Không |
| `put("TX1003", ...)` | 3 | 8 | `3 // 8 = 0` | Không |
| `put("TX1004", ...)` | 4 | 8 | `4 // 8 = 0` | Không |
| `put("TX1005", ...)` | 5 | 8 | `5 // 8 = 0` | Không |
| `put("TX1006", ...)` | 6 | 8 | `6 // 8 = 0` | Không |
| `put("TX1007", ...)` | 7 | 8 | `7 // 8 = 0` | Không |
| `put("TX1008", ...)` | 8 → 16 → **24** | 8 → 16 → **32** | `8 // 8 = 1` (`16 // 16 = 1`, `24 // 32 = 0`) | **Có** (gọi `_resize` lần 1, kéo theo `_resize` lồng lần 2) |
| `put("TX1009", ...)` | 25 | 32 | `25 // 32 = 0` | Không |
| `put("TX1010", ...)` | 26 | 32 | `26 // 32 = 0` | Không |
| `put("TX1011", ...)` | 27 | 32 | `27 // 32 = 0` | Không |
| `put("TX1012", ...)` | 28 | 32 | `28 // 32 = 0` | Không |
| `put("TX1013", ...)` | 29 | 32 | `29 // 32 = 0` | Không |

## 2. Phép chia trong load_factor và lần mở rộng đầu

- Trong mã hiện tại, `load_factor()` dùng phép chia lấy phần nguyên `self._size // self._capacity`. Khi `0 <= _size < _capacity`, thương luôn là `0`; khi `_size == _capacity`, thương nhảy lên `1`. Do đó với kịch bản này `load_factor()` chỉ trả về `0` hoặc `1`.
- Với điều kiện `>= 0.75` trên phép chia nguyên `//`, bảng chỉ thỏa mãn khi `load_factor()` đạt `1` (tức `_size == _capacity = 8`), nên bảng mở rộng lần đầu ở **tài xế thứ 8** (`TX1008`) thay vì tài xế thứ 7.

## 3. put bên trong _resize

- Trong `_resize()` của mã hiện tại, mỗi lệnh `self.put(pair[0], pair[1])` **tăng `self._size` thêm 1** (vì mảng `_buckets` mới vừa được tạo rỗng nên không có cặp nào trùng) và lại kiểm tra điều kiện mở rộng.
- Ngay sau lần mở rộng đầu tiên ở tài xế thứ 8:
  - Trước `_resize`: `_size = 8`, `_capacity = 8`.
  - `_resize` lần 1 gấp đôi `_capacity = 16`, băm lại 8 cặp bằng `self.put(...)` làm `_size` tăng từ `9` lên `16`.
  - Tại cặp thứ 8 được đưa lại (`TX1004`), `16 // 16 = 1 >= 0.75`, nên `put` bên trong `_resize` lại **kích hoạt `_resize` lần 2** ngay lúc đang mở rộng: `_capacity = 32`, 8 cặp lại bị `put` thêm một lượt nữa khiến `_size` tăng từ `17` lên **`24`**.
- Chuỗi gọi lồng nhau tại `TX1008`:

```text
put("TX1008") [_size=8, cap=8, lf=1]
  └─> _resize() [cap=16]
        ├─ put("TX1005")..put("TX1003") [_size=9..15, lf=0]
        └─ put("TX1004") [_size=16, cap=16, lf=1]
              └─> _resize() [cap=32]
                    └─ put("TX1005")..put("TX1004") [_size=17..24, lf=0]
```

## 4. Chỉ sửa phép chia thì còn lỗi gì

Nếu chỉ sửa `//` thành `/` mà vẫn giữ `_resize()` gọi `self.put()` (và `>= 0.75`), chạy lại kịch bản cho kết quả:

```text
Sau  6 tài xế: 32 ô, size 18, hệ số tải 0.5625
Sau  7 tài xế: 32 ô, size 19, hệ số tải 0.59375
Sau 13 tài xế: 64 ô, size 37, hệ số tải 0.578125
Tra đúng: 13/13
```

**Lỗi còn lại:**
1. `_size` vẫn bị đếm gấp nhiều lần (13 tài xế thành `size = 37`, và bảng bị phình tới `64` ô) vì `_resize()` vẫn gọi `put()`.
2. Tại tài xế thứ 6 (`6 / 8 = 0.75`), điều kiện `>= 0.75` kích hoạt mở rộng sớm (`8 -> 16`), rồi trong `_resize()` `12 / 16 = 0.75 >= 0.75` lại kích hoạt mở rộng lồng lần 2 (`16 -> 32`).

## 5. > 0.75 hay >= 0.75

- Với `>= 0.75`, bảng 8 ô mở rộng ở **tài xế thứ 6** (`6 / 8 = 0.75`); còn theo đặc tả `"lớn hơn 0,75"` (`>`), bảng 8 ô mở rộng ở **tài xế thứ 7** (`7 / 8 = 0.875`).
- Chạy thử với **1.000 tài xế**:
  - Dùng `> 0.75`: mở rộng **8 lần** tại tài xế thứ `7, 13, 25, 49, 97, 193, 385, 769` → số ô cuối cùng là **`2048`**.
  - Dùng `>= 0.75`: mở rộng **8 lần** tại tài xế thứ `6, 12, 24, 48, 96, 192, 384, 768` → số ô cuối cùng vẫn là **`2048`** (bằng nhau vì $769 \le 1000 < 1536$, chỉ khác các mốc mở rộng ở giữa).

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

Sau khi sửa (`>` 0.75 và `_resize` không gọi `put`), với **100 tài xế**:
- Bảng mở rộng **5 lần**, ở tài xế thứ: **`7, 13, 25, 49, 97`** (`8 -> 16 -> 32 -> 64 -> 128 -> 256` ô).
- Tổng số cặp được băm lại trong 5 lần mở rộng là: `7 + 13 + 25 + 49 + 97 = 191` cặp.

## 7. Gấp đôi hay cộng thêm 8 ô

- **Tại sao gấp đôi:** Khi gấp đôi dung lượng ($8 \to 16 \to 32 \to \dots$), số lần mở rộng tăng theo hàm logarit $O(\log n)$, và tổng số cặp phải băm lại sau $n$ lần thêm là cấp số nhân $\le \frac{4}{3}n$ nên chi phí trung bình (amortized) mỗi lần `put` vẫn là **$O(1)$**. Ngược lại, cộng thêm 8 ô mỗi lần đầy khiến số lần mở rộng tỉ lệ tuyến tính $O(n)$, tổng số lần băm lại cộng dồn thành $O(n^2)$ (chi phí trung bình mỗi lần `put` suy giảm thành $O(n)$).
- **Số lần mở rộng với 1.000 tài xế (ngưỡng `> 0.75`):**
  - Cách gấp đôi: **8 lần** (`8 -> 2048` ô).
  - Cách cộng thêm 8 ô: **166 lần** (`8 -> 1336` ô).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Thêm 6 tài xế (`TX1001..TX1006`) | `capacity = 8`, `size = 6`, `load_factor() = 0.75` | `capacity = 8`, `size = 6`, `load_factor() = 0.75` (Đạt) |
| Thêm 7 tài xế (`TX1001..TX1007`) | `capacity = 16`, `size = 7`, `load_factor() = 0.4375` | `capacity = 16`, `size = 7`, `load_factor() = 0.4375` (Đạt) |
| Cập nhật tên 20 lần cho `TX1001` trên bảng 6 tài xế | `capacity = 8`, `size = 6`, `get("TX1001") == "mới"` | `capacity = 8`, `size = 6`, `get("TX1001") == "mới"` (Đạt) |
| Thêm 100 tài xế (`TX1001..TX1100`) | `capacity = 256`, `size = 100`, mọi cặp ở đúng `_index(key)` và tra đúng 100/100 | `capacity = 256`, `size = 100`, mọi cặp ở đúng `_index(key)`, tra đúng 100/100 (Đạt) |
| Tra mã không có (`get("TX9999", "Không thấy")`) | Trả về `"Không thấy"` (mặc định `None`), không làm đổi `size` | Trả về `"Không thấy"` (mặc định `None`), `size` không đổi (Đạt) |
