# Câu 1

## Lỗi 1: Tin tưởng `unitPrice ` do client gửi lên

double totalPrice = request.getUnitPrice() \* request.getQuantity();

- unitPrice lấy trực tiếp từ request , tức là dữ liệu do phía client gửi lên
- Người dùng có thể sửa request , ví dụ giá sản phẩm thực tế là 500.000đ nhưng gửi unitPrice = 1.000đ.
- khi đó hệ thống lưu totalPrice sai -> thất thoát doanh thu và dữ liệu đơn hàng không chính xác
  Cách sửa :
- Lấy giá từ database của sản phẩm :
  double totalPrice = product.getPrice() \* request.getQuantity();

## Lỗi 2 : Có thể bán vượt tồn kho khi nhiều request xảy ra đồng thời

Code:
if (product.getStock() >= request.getQuantity()) {
product.setStock(product.getStock() - request.getQuantity());
productRepository.save(product);
}
Có lỗi race condition .
Ví dụ tồn kho chỉ còn 5 sản phẩm nhưng có 2 khách cùng lúc mua 4 sản phẩm :

- Request A kiểm tra -> stock = 5 -> đủ .
- Request B cũng kiểm tra -> stock = 5 -> đủ
- Cả hai cùng được mua 4 sản phẩm
- Thực tế bán 8 sản phẩm trong khi chỉ có 5 sản phẩm
  -> Có thể dẫn đến bán tồn kho , sai số lượng hàng thực tế
  Cách sửa : Dùng transaction kết hợp khóa/ optimistic locking hoặc cập nhật tồn kho nguyên từ ở database

  ## Câu 2

  Đối với lỗi 1
  Không tin tưởng unitprice từ client
  Lấy giá sản phẩm trực tiếp từ database:
  double totalPrice = product.getprice() \* request.getQuantity();
  Như vậy người dùng không thể tự thay đổi giá sản phẩm trong requset
  Đối với lỗi 2
  Sử dụng transaction kết hợp với locking hoặc cập nhật tồn kho nguyên từ ở database
  Ví du:
  Update products
  Set stock = stock - ?
  Where id = ?
  AND stock >= ?
  Sau đó kiểm tra số dòng đc update
  nếu ko có số dòng nào đc cập nhật thì có nghĩa là tồn kho không đủ

  ## Câu 3
  - Em sẽ ưu tiên lỗi kiểm tra và trừ tồn kho trước
  - Vì lỗi này có thể sảy ra khi nhiều khách hàng mua sản phẩm cùng lúc và dẫn đến bán vượt số lượng thực tế điều này
    làm sai dữ liệu tồn kho và có thể khiến hệ thống xác nhận những đơn hàng không đủ hàng để giao
