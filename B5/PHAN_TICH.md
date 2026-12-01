# Phân tích lỗi: kiểm tra tồn kho trước flash sale

## 1. Vì sao gian hàng đủ hàng bị báo SP01; dòng gây IndexError

Dòng `result = products[0]["code"]` lấy sẵn mã của sản phẩm đầu tiên (`SP01`) gán cho `result` ngay trước vòng lặp. Khi gian hàng đủ hàng, không có sản phẩm nào làm điều kiện `if` đúng để đổi lại `result`, nên chạy xong vòng lặp hàm trả về luôn `SP01`.

Chính dòng `result = products[0]["code"]` này cũng gây ra lỗi `IndexError` khi truyền vào danh sách rỗng `[]`, do danh sách chưa có phần tử nào mà lại truy cập vào vị trí 0.

## 2. Bảng chạy tay trên gian hàng 6 sản phẩm

Trước vòng lặp: `result = "SP01"`, `checked = 0`.

| Lượt | checked | p["code"] | p["stock"] | result |
|---|---|---|---|---|
| 1 | 1 | SP01 | 12 | SP01 |
| 2 | 2 | SP02 | 0 | SP02 |
| 3 | 3 | SP03 | 5 | SP02 |
| 4 | 4 | SP04 | -2 | SP02 |
| 5 | 5 | SP05 | 30 | SP02 |
| 6 | 6 | SP06 | 0 | SP06 |

Vì sao kết quả cuối là SP06: Ở lượt 2 hàm đã gặp SP02 có tồn kho bằng 0 nhưng chỉ gán vào `result` rồi vẫn chạy tiếp chứ không dừng ngay, đến lượt 6 gặp SP06 cũng có tồn kho bằng 0 nên `result` bị ghi đè lại thành SP06.

## 3. Điều kiện hết hàng đúng

Điều kiện `p["stock"] == 0` bỏ sót các sản phẩm có tồn kho âm do bán vượt tồn kho (như SP04 có `stock = -2`).

Điều kiện viết lại đúng quy tắc nghiệp vụ là `if p["stock"] <= 0:`.

## 4. Cách dừng ngay và giá trị trả về khi không gặp

Bỏ dòng gán `result = products[0]["code"]` ở đầu hàm. Trong vòng lặp, hễ gặp sản phẩm thỏa `p["stock"] <= 0` thì gọi `return p["code"], checked` để trả kết quả và thoát khỏi hàm ngay.

Khi vòng lặp chạy hết danh sách mà không gặp sản phẩm nào hết hàng thì ở cuối hàm trả về `None, checked`.

## 5. Trường hợp tốt nhất và xấu nhất

| Trường hợp | Khi nào | Số sản phẩm đã xét | Big-O |
|---|---|---|---|
| Tốt nhất | Sản phẩm đầu tiên trong danh sách hết hàng ngay (`stock <= 0`) | 1 | `O(1)` |
| Xấu nhất | Sản phẩm hết hàng đầu tiên nằm ở cuối danh sách, hoặc cả gian hàng đều còn hàng | n | `O(n)` |

Trường hợp dùng khi nói độ phức tạp, và lý do: Ta dùng trường hợp xấu nhất là `O(n)`, vì cần biết mức thời gian tối đa mà hàm có thể mất trong tình huống tệ nhất để đảm bảo hệ thống vẫn kịp kiểm tra hết các gian hàng trước giờ mở sale.

## 6. Tổng số sản phẩm phải xét trong đợt kiểm tra 3.000 gian hàng

Với gian hàng có n sản phẩm (n >= 1), mã cũ không dừng sớm nên lúc nào cũng xét hết cả n sản phẩm.

Trong đợt kiểm tra 3.000 gian hàng, mỗi gian hàng 1.000 sản phẩm và hầu hết đều có sản phẩm hết hàng ngay ở đầu trang:
- Mã hiện tại vẫn duyệt từ đầu đến cuối mọi gian hàng nên phải xét tổng cộng `3000 * 1000 = 3.000.000` sản phẩm.
- Mã đã sửa gặp sản phẩm hết hàng ngay đầu trang là dừng luôn nên mỗi gian hàng hầu như chỉ xét 1 sản phẩm, tổng cộng chỉ xét khoảng 3.000 sản phẩm.
