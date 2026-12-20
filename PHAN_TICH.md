# Phân tích và thiết kế: đơn thuốc An Khang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Tạo đơn) | `phone_text` (`str`: SĐT 10 chữ số bắt đầu bằng `0`), `items_text` (`str`: các dòng `MÃ xSỐ_LƯỢNG` cách nhau `,`) | Cấp mã `DTxxxx`, lưu vào `orders` và `by_phone`, in `Đã tạo đơn <MÃ>.` (**Bẫy 3:** chỉ tăng `next` sau khi mọi kiểm tra đều hợp lệ) | Sai SĐT: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. **Bẫy 1 (thuốc lặp khác hoa thường):** `Lỗi: Thuốc lặp trong đơn: <MÃ>`. **Bẫy 2 (sai dạng, thiếu `x`, SL `0`/`11`, mã <2/>8 ký tự, ký tự lạ, phần rỗng giữa dấu phẩy):** `Lỗi: Dòng thuốc sai dạng: <phần sai>`. |
| 2 (Tra cứu theo khách, 2 cách) | `phone_text` (`str`), `sub_choice` (`str`: `"1"` danh sách đơn, `"2"` thuốc mua nhiều nhất) | Chọn `1`: in `Các đơn: DTxxxx, ...` (**Bẫy 5:** tra thẳng `by_phone` không duyệt toàn bộ đơn). Chọn `2`: cộng SL qua mọi đơn của khách, bằng nhau lấy thuốc xuất hiện trước, in `Mua nhiều nhất: <MÃ> (<SL>)`. | Sai SĐT: lỗi định dạng SĐT. **Bẫy 4 (chưa có đơn hoặc đã hủy hết):** `Lỗi: Khách <số> chưa có đơn`. Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 3 (Hủy đơn) | `order_text` (`str`: mã đơn `DTxxxx`, không phân biệt hoa thường) | Xóa khỏi `orders` và `by_phone[phone]` (xóa luôn khóa SĐT nếu hết đơn), in `Đã hủy đơn của khách <số>.` | **Bẫy 4 (không có hoặc đã hủy rồi):** `Lỗi: Không có đơn <MÃ>`. |
| 4 & Menu chính | `choice` (`str`: `"1"`–`"4"`) | Gọi chức năng 1–3; chọn `"4"` in `Đang lưu <số đơn> đơn. Tạm biệt!` và thoát | Nhập ngoài `1–4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và hỏi lại. |

## 2. Luồng chương trình

```text
Khởi tạo book = make_book()  # {"orders": {...}, "by_phone": {...}, "next": 4}
Lặp vô hạn:
    In menu chính (1..4)
    Đọc choice = input("Chọn chức năng (1-4): ").strip()
    Nếu choice == "1":
        Đọc SĐT, chuỗi thuốc -> thử add_order(book, phone_text, items_text) -> in "Đã tạo đơn <MÃ>." hoặc "Lỗi: <thông báo>"
    Ngược lại nếu choice == "2":
        Đọc SĐT, in menu phụ (1: Danh sách đơn, 2: Thuốc mua nhiều nhất), đọc sub_choice
        Thử gọi orders_of hoặc top_medicine -> in kết quả hoặc "Lỗi: <thông báo>"; chọn khác -> "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "3":
        Đọc mã đơn -> thử cancel_order(book, order_text) -> in "Đã hủy đơn của khách <số>." hoặc "Lỗi: <thông báo>"
    Ngược lại nếu choice == "4":
        In "Đang lưu <len(book['orders'])> đơn. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

## 3. Hai dict sau từng thao tác

Trạng thái `orders` và `by_phone` theo đúng kịch bản màn hình mẫu:

| Thao tác | `orders` | `by_phone` |
|---|---|---|
| Khởi tạo `make_book()` (`next = 4`) | `{"DT0001": {"phone": "0912345678", "items": [("PARA",2),("VITC",1)]}, "DT0002": {"phone": "0987654321", "items": [("AMOX",1)]}, "DT0003": {"phone": "0912345678", "items": [("VITC",3)]}}` | `{"0912345678": ["DT0001", "DT0003"], "0987654321": ["DT0002"]}` |
| `2` -> `0912345678` -> `1` (Danh sách đơn) | Không đổi | Không đổi (in `Các đơn: DT0001, DT0003`) |
| `2` -> `0912345678` -> `2` (Mua nhiều nhất) | Không đổi | Không đổi (in `Mua nhiều nhất: VITC (4)`) |
| `1` -> `0987654321` -> `PARA x1, VITC x2, para x3` (lỗi lặp) | Không đổi (`next` vẫn là `4`) | Không đổi |
| `1` -> `0987654321` -> `AMOX 2` (lỗi sai dạng) | Không đổi (`next` vẫn là `4`) | Không đổi |

## 4. Thời điểm tạo mã đơn; Big-O tra theo khách

- **Vì sao chỉ tạo mã đơn (`DTxxxx`) và tăng `book["next"]` sau khi đã kiểm tra xong dữ liệu:**
  Nếu tăng `book["next"]` trước khi gọi `_check_phone` và `parse_items`, mọi đơn bị từ chối (SĐT sai, dòng thuốc sai dạng, thuốc lặp) sẽ "tiêu mất" một mã đơn, làm dãy mã bị khuyết số (ví dụ từ `DT0003` nhảy thẳng lên `DT0006`). Kiểm tra toàn bộ trước rồi mới cấp mã bảo đảm dãy mã luôn liên tục và `orders`/`by_phone` không bao giờ lưu dữ liệu hỏng.
- **So sánh Big-O khi tra các đơn của một khách** (gọi `N` là tổng số đơn của cả chuỗi nhà thuốc, `k` là số đơn của riêng khách đó):
  - **Dùng `dict` (`by_phone`):** tra khóa SĐT mất **`O(1)`** trung bình, sao chép `k` mã đơn của khách mất **`O(k)`** -> tổng **`O(1 + k)`** (nhanh gần như tức thì với `30.000` đơn và `3.000` lần tra).
  - **Duyệt `list` toàn bộ đơn:** mỗi lần tra phải xét hết cả **`O(N)`** đơn; với `M = 3.000` lần tra trên `N = 30.000` đơn sẽ tốn **`O(M × N)`** (`~90 triệu` bước kiểm tra).
