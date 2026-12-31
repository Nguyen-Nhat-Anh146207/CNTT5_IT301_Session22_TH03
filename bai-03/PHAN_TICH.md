# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem số chuyến từng giờ** | Lựa chọn `"1"` (`str`) | `<giờ>h: <số> chuyến` (từ `0h` đến `<n-1>h`), cuối cùng `Có <n> giờ` | **Bẫy 4**: không làm thay đổi list `trips`. |
| **2. Khung giờ đông nhất** | Số giờ của khung `k` (`str`), chuyển thành `int` trong `[1, n]` | `Đông nhất: <s>h-<s+k-1>h, <tổng> chuyến` | **Bẫy 1** (bằng nhau): `k = 1`, giờ 8 và giờ 18 cùng `510` → chọn `8h-8h`. **Bẫy 2** (`k = 1` → 24 khung, `k = 24` → `0h-23h`). **Bẫy 3** (`0`, `25`, chữ): in `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (hàm `busiest` trả `None` nếu `k` không hợp lệ). **Bẫy 5** (`300.000` giờ, `k = 100.000`): xong trong 2 giây. |
| **3. Khung giờ vắng nhất** | Số giờ của khung `k` (`str`), chuyển thành `int` trong `[1, n]` | `Vắng nhất: <s>h-<s+k-1>h, <tổng> chuyến` | **Bẫy 1** (bằng nhau): giữ khung sớm nhất (dùng `<`). **Bẫy 2** (`k = 24` → `Vắng nhất: 0h-23h, 5550 chuyến`). **Bẫy 3**: `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (hàm `quietest` trả `None` nếu `k` không hợp lệ). |
| **4. Trung bình trượt** | Số giờ của khung `k` (`str`), chuyển thành `int` trong `[1, n]` | `Trung bình trượt <k> giờ (<m> khung): <v1> <v2> ...` (1 chữ số thập phân, cách nhau 1 dấu cách) | **Bẫy 2**: `k = 24` → `1 khung` (`231.2`). **Bẫy 3**: `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (hàm `moving_average` trả `[]` nếu `k` không hợp lệ). |
| **5. Thoát** | Lựa chọn `"5"` (`str`) | `Tạm biệt!` rồi dừng vòng lặp | Thoát an toàn, không lỗi. |
| **Menu sai** | Lựa chọn khác `"1"`–`"5"` (`str`) | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu. |

## 2. Luồng chương trình

Mã giả tổng thể cho `main.py`:

```text
KHỞI TẠO:
    trips = make_trips()
    hours = độ dài trips

LẶP VÔ HẠN:
    show_menu()
    choice = đọc lựa chọn người dùng (strip)

    NẾU choice == "1":
        Với mỗi (hour, count) trong trips:
            In "<hour>h: <count> chuyến"
        In "Có <hours> giờ"
    NGƯỢC LẠI NẾU choice == "2":
        Đọc window_text
        THỬ:
            k = check_window(window_text, hours)
            best_start, best_sum = busiest(trips, k)
            In "Đông nhất: <span(best_start, k)>, <best_sum> chuyến"
        BẮT ValueError e:
            In "Lỗi: <e>"
    NGƯỢC LẠI NẾU choice == "3":
        Đọc window_text
        THỬ:
            k = check_window(window_text, hours)
            best_start, best_sum = quietest(trips, k)
            In "Vắng nhất: <span(best_start, k)>, <best_sum> chuyến"
        BẮT ValueError e:
            In "Lỗi: <e>"
    NGƯỢC LẠI NẾU choice == "4":
        Đọc window_text
        THỬ:
            k = check_window(window_text, hours)
            averages = moving_average(trips, k)
            Định dạng từng giá trị với 1 chữ số thập phân, nối bằng dấu cách
            In "Trung bình trượt <k> giờ (<số lượng averages> khung): <chuỗi>"
        BẮT ValueError e:
            In "Lỗi: <e>"
    NGƯỢC LẠI NẾU choice == "5":
        In "Tạm biệt!"
        THOÁT VÒNG LẶP
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

Các hàm trong `chuyen_theo_gio.py` không gọi `input()`/`print()` và không sửa list `trips`.

## 3. Các bước, lưu đồ của window_sums; chạy tay k = 3

### Các bước thuật toán `window_sums(trips, k)`

- **B1.** Lấy `total_hours = len(trips)`. Kiểm tra hợp lệ: nếu `k <= 0` hoặc `k > total_hours` thì trả về `[]` ngay (tránh lỗi chỉ số).
- **B2.** Tính tổng khung đầu tiên gồm `k` giờ `0..k-1`: `current_sum = sum(trips[:k])`.
- **B3.** Khởi tạo danh sách kết quả `sums = [current_sum]`.
- **B4.** Duyệt chỉ số giờ kết thúc `end` từ `k` đến `total_hours - 1`:
  - Cập nhật cửa sổ trượt: `current_sum += trips[end] - trips[end - k]` (thêm giờ mới vào bên phải, bỏ giờ cũ nhất bên trái).
  - Thêm `current_sum` vào cuối `sums`.
- **B5.** Trả về `sums` (gồm `total_hours - k + 1` phần tử).

### Lưu đồ thuật toán

```mermaid
flowchart TD
    Start(["Bắt đầu window_sums(trips, k)"]) --> Check{"B1: k <= 0 hoặc k > len(trips)?"}
    Check -- "Có" --> Empty(["Trả về []"])
    Check -- "Không" --> Init["B2-B3: current_sum = sum(trips[:k]); sums = [current_sum]; end = k"]
    Init --> Loop{"B4: end < len(trips)?"}
    Loop -- "Không" --> Ret(["B5: Trả về sums"])
    Loop -- "Có" --> Slide["current_sum += trips[end] - trips[end - k]; sums.append(current_sum); end += 1"]
    Slide --> Loop
```

### Bảng chạy tay với `k = 3` (5 khung đầu)

Dữ liệu đầu ngày: `0h: 40`, `1h: 25`, `2h: 15`, `3h: 10`, `4h: 20`, `5h: 60`, `6h: 180`.

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---|
| `0h-2h` | Khởi tạo (`0h: 40, 1h: 25, 2h: 15`) | Không có | `40 + 25 + 15 = 80` |
| `1h-3h` | `3h` (`10`) | `0h` (`40`) | `80 + 10 - 40 = 50` |
| `2h-4h` | `4h` (`20`) | `1h` (`25`) | `50 + 20 - 25 = 45` |
| `3h-5h` | `5h` (`60`) | `2h` (`15`) | `45 + 60 - 15 = 90` |
| `4h-6h` | `6h` (`180`) | `3h` (`10`) | `90 + 180 - 10 = 260` |

## 4. Số khung; dấu so sánh trong busiest

### Số khung khi có `n` giờ và khung `k` giờ

- Một khung `k` giờ bắt đầu tại `s` gồm các giờ `s, s + 1, ..., s + k - 1`.
- Để khung nằm gọn trong `[0, n - 1]`, cần `0 <= s` và `s + k - 1 <= n - 1`, tức `0 <= s <= n - k`.
- Do đó số lượng khung là:

$$m = n - k + 1$$

- Khi `k = 1`, có `n` khung (`24` khung với ngày 24 giờ); khi `k = n`, có `1` khung duy nhất (`0h-23h`).
- **Vì sao `k > n` thì không có khung nào:** một khung cần đủ `k` giờ liên tiếp, nhưng dữ liệu chỉ có `n < k` giờ nên không tồn tại giờ bắt đầu `s >= 0` hợp lệ (`n - k + 1 <= 0`). Vì vậy `window_sums` trả `[]`, còn `busiest`/`quietest` trả `None`.

### Dấu so sánh trong `busiest`

Phải dùng dấu **`>`** (lớn hơn hẳn), **không** dùng `>=`.

- **Ví dụ `k = 1`:** giờ `8` có `510` chuyến và giờ `18` cũng có `510` chuyến.
  - Khi duyệt tới `start = 8`: `510 > 420` (giá trị lớn nhất trước đó ở `7h`) → cập nhật `best_start = 8`, `best_sum = 510`.
  - Khi duyệt tới `start = 18`:
    - Nếu dùng `>`: `510 > 510` là **Sai** → **giữ nguyên** `best_start = 8` (`8h-8h`, khung sớm hơn).
    - Nếu dùng `>=`: `510 >= 510` là **Đúng** → ghi đè `best_start = 18` (`18h-18h`, khung muộn hơn — sai yêu cầu của đội điều phối).
- Tương tự, `quietest` dùng dấu **`<`** để giữ khung sớm nhất khi nhiều khung có cùng tổng nhỏ nhất.

## 5. Số phép cộng và Big-O

Với `n = 300.000` giờ và khung `k = 100.000` giờ, số khung cần tính là:

$$m = n - k + 1 = 300.000 - 100.000 + 1 = 200.001 \text{ khung}$$

- **Bản cũ (cộng lại `k` số cho mỗi khung):**
  - Mỗi khung cần `k - 1 = 99.999` phép cộng.
  - Tổng số phép cộng: `200.001 × 99.999 = 19.999.899.999` phép cộng (xấp xỉ **20 tỷ** phép cộng; nếu cộng dồn từ `0` với `k` phép cộng/khung là `20.000.100.000` phép cộng).
- **Bản mới (cửa sổ trượt):**
  - Khung đầu tiên: `k - 1 = 99.999` phép cộng (bằng `sum(trips[:k])`).
  - Mỗi khung trong `n - k = 200.000` khung tiếp theo: **1 phép cộng** (thêm giờ mới) và **1 phép trừ** (bỏ giờ cũ).
  - Tổng số phép tính cộng/trừ: `(k - 1) + 2(n - k) = 2n - k - 1 = 499.999` phép tính (tính riêng phép cộng là `n - 1 = 299.999`).
  - Nhanh hơn bản cũ khoảng **40.000 lần**.

### So sánh Big-O

| Tiêu chí | Bản cũ (cộng lại từng khung) | Bản mới (cửa sổ trượt) |
|---|---|---|
| **Thời gian** | `O(n · k)` (tới `O(n²)` khi `k ≈ n/2`) | `O(n)` |
| **Bộ nhớ phụ (`window_sums`)** | `O(n - k + 1)` | `O(n - k + 1)` (tối đa `O(n)`) |
| **Thực tế với `n = 300.000, k = 100.000`** | ~20 tỷ phép cộng → chạy rất lâu | ~500 nghìn phép cộng/trừ → xong trong chưa đầy 1 giây (đạt yêu cầu 2 giây) |

