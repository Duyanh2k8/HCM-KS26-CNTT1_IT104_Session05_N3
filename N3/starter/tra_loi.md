### Họ và tên: Nguyễn Ngọc Duy Anh
### Lớp: HCM-KS26-CNTT1

## Các quy tắc CSS

1. **Bộ chọn:** `h1, h2`  
   **Số phần tử khớp:** 4 (1 phần tử `h1` và 3 phần tử `h2`).  
   **Vì sao không dùng bộ chọn rộng hơn:** Không dùng `*` hay `body *` vì bộ chọn đó sẽ áp kiểu cho toàn bộ phần tử trên trang, ngoài nhóm tiêu đề h1/h2 cần thống nhất.

2. **Bộ chọn:** `.schedule > li`  
   **Số phần tử khớp:** 4.  
   **Vì sao không dùng bộ chọn rộng hơn:** Không dùng `.schedule li` hay `li` vì bộ chọn rộng hơn sẽ chạm cả các mục cấp 2 trong lịch (và có thể cả danh sách khác), không còn chỉ chọn đúng các mốc giờ cấp 1.

3. **Bộ chọn:** `.schedule > li > ul > li`  
   **Số phần tử khớp:** 4.  
   **Vì sao không dùng bộ chọn rộng hơn:** Không dùng `.schedule li` hay `li` vì chúng sẽ bao gồm cả các mục cấp 1 của lịch và có thể áp kiểu nhầm cho các danh sách ngoài lịch.

## Kiểm tra ở ngăn Computed

| Phần tử | Kiểu tính toán |
|---|---|
| "7 giờ 30: Kéo co" | `font-weight: 700`, `color: rgb(27, 79, 114)` |
| "Tổ 1 gặp Tổ 2" | `font-weight: 400`, `color: rgb(61, 61, 61)` |
| "Đội nhất kéo co..." | `font-weight: 400`, `color: rgb(0, 0, 0)` |

