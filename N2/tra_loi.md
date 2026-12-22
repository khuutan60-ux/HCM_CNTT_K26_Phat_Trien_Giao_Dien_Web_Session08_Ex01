# Báo cáo đo thẻ món

| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 27 px mỗi bên tính trong `main` |
| Chiều cao tính đến viền | 176 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

Nếu bỏ quy tắc `box-sizing`, thẻ rộng 367 px tính đến viền, vì `width: 20rem` chỉ đặt cho vùng nội dung và padding ngang 40 px cùng viền ngang 7 px sẽ được cộng thêm vào chiều rộng ngoài.

Ở Cỡ chữ Lớn, `1rem` tăng từ 16 px lên 20 px, nên `20rem` trở thành 400 px. Đây là chiều rộng cố định theo đơn vị tương đối, lớn hơn khung 390 px của điện thoại, nên thẻ có thể nằm ra ngoài khung và xuất hiện cuộn ngang.
