# Phân tích lỗi: Máy gom đơn đứng yên khi tra mã tuyến (GHN)

## 1. Chạy tay `find_route(routes, "TD-11")` với mã hiện tại (giới hạn 5 vòng)

`routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (`len = 6`).

| Vòng | `lo` | `hi` | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn `hi - lo + 1` |
|---:|---:|---:|---:|---|---|---:|
| 1 | `0` | `5` | `2` | `"Q1-07"` | `"Q1-07" < "TD-11"` $\rightarrow$ `lo = mid = 2` | `6 -> 4` |
| 2 | `2` | `5` | `3` | `"Q3-02"` | `"Q3-02" < "TD-11"` $\rightarrow$ `lo = mid = 3` | `4 -> 3` |
| 3 | `3` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` $\rightarrow$ `lo = mid = 4` | `3 -> 2` |
| 4 | `4` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` $\rightarrow$ `lo = mid = 4` | `2 -> 2` (kẹt!) |
| 5 | `4` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` $\rightarrow$ `lo = mid = 4` | `2 -> 2` (treo vô hạn) |

## 2. Lỗi thứ nhất (`lo = mid`) & lỗi thứ hai (`hi = mid`)

- **Câu hỏi soát lỗi trả lời "Không":** *"Đoạn tìm kiếm có ngắn đi ít nhất 1 phần tử sau mỗi vòng không?"* — Từ vòng 4 trở đi (khi đoạn còn 2 phần tử `lo = 4, hi = 5`, `mid == lo`), dòng `lo = mid` giữ nguyên `lo = 4`, làm hàm lặp vô hạn.
- **Nếu chỉ sửa `lo = mid + 1` rồi chạy `find_route(routes, "AA-00")`:**
  - Vòng 1: `lo=0, hi=5, mid=2 ("Q1-07" > "AA-00")` $\rightarrow$ `hi = mid = 2`.
  - Vòng 2: `lo=0, hi=2, mid=1 ("Q1-01" > "AA-00")` $\rightarrow$ `hi = mid = 1`.
  - Vòng 3: `lo=0, hi=1, mid=0 ("BT-02" > "AA-00")` $\rightarrow$ `hi = mid = 0`.
  - Vòng 4: `lo=0, hi=0, mid=0 ("BT-02" > "AA-00")` $\rightarrow$ `hi = mid = 0` (treo vô hạn vì `hi = mid` không loại `mid`, phải là `hi = mid - 1`).
- **Vì sao `Q1-07`, `BT-02`, `Q1-01` không treo dù có cả 2 lỗi?** Vì `Q1-07` trúng ngay vòng 1 (`mid = 2`), `BT-02` trúng ở `mid = 0` (lúc `lo=0, hi=1`), `Q1-01` trúng ở `mid = 1` trước khi đoạn co về 1 phần tử.

## 3. Chứng minh dừng, số vòng tối đa & độ phức tạp

- Sau khi sửa thành `lo = mid + 1` và `hi = mid - 1`: mỗi vòng chưa tìm thấy đều loại bỏ ít nhất phần tử `mid`, nên độ dài đoạn `hi - lo + 1` giảm ít nhất `1` và chắc chắn vượt quá `0` (`lo > hi`) để dừng.
- Với `500` tuyến: cần nhiều nhất $\lfloor \log_2(500) \rfloor + 1 = 8 + 1 = 9$ vòng ($2^9 = 512 > 500$).
- **Độ phức tạp:** Thời gian **$O(\log n)$**, bộ nhớ phụ **$O(1)$**.

## 4. Bộ dữ liệu thử

| Trường hợp | Đầu vào `(routes, route)` | Mong đợi | Kết quả chạy thật |
|---|---|---|---|
| List rỗng | `([], "Q1-07")` | `None` | Đạt (`None`) |
| Một tuyến (nhỏ hơn / lớn hơn) | `(["Q1-07"], "AA-00")`, `(["Q1-07"], "TD-11")` | `None`, `None` | Đạt (`None`, `None`) |
| Hai tuyến (tìm từng tuyến) | `(["BT-02", "TD-11"], "BT-02")` / `"TD-11"` | `0`, `1` | Đạt (`0`, `1`) |
| Tuyến đầu / Tuyến cuối | `routes`, `"BT-02"` / `"TD-11"` | `0`, `5` | Đạt (`0`, `5`) |
| Mã không có | `routes`, `"Q2-04"` | `None` | Đạt (`None`) |
