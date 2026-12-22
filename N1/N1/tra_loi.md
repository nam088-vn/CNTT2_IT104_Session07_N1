# Kết quả đo trang ở chế độ thiết bị 390 px

| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px | 370.5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37.5 px |

Khung đặt lịch có `width: 100%` nhưng trang vẫn tràn vì quy tắc này chỉ đặt bề rộng của vùng nội dung; trước đó không dùng `border-box`, nên phần đệm 24 px mỗi bên và viền 2 px mỗi bên còn cộng thêm ngoài bề rộng 100%. Đồng thời, `main` cố định 960 px lớn hơn khung hình 390 px.

Đệm và viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt vì chúng là khoảng cách vật lý cố định, còn kích thước chữ được dùng đơn vị `rem` nên thay đổi theo cỡ chữ gốc do người đọc đặt. Việc dùng `px` cho đệm và viền không ngăn văn bản chữ lớn co giãn và không làm rem mất tác dụng.
