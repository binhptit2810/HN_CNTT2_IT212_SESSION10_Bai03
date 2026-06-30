# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## 1. Prompt thiết kế

```text
Vai trò:
Bạn là một Senior System Analyst có kinh nghiệm phân tích mã nguồn Java và xây dựng tài liệu SRS.

Mục tiêu:
Phân tích đoạn mã CartService đã được Antigravity index, xác định các lỗ hổng logic và xây dựng danh sách Business Rules để cập nhật tài liệu SRS.

Ngữ cảnh:
Đoạn mã thuộc module Giỏ hàng (Cart) của dự án Guai-api. Chức năng addToCart() dùng để thêm sản phẩm vào giỏ hàng hoặc cập nhật số lượng nếu sản phẩm đã tồn tại.

Yêu cầu:
1. Phân tích luồng xử lý của phương thức addToCart().
2. Chỉ ra các lỗ hổng logic trong code hiện tại.
3. Đặc biệt kiểm tra các trường hợp:
   - Quantity nhỏ hơn hoặc bằng 0.
   - Quantity vượt quá số lượng tồn kho (Inventory).
4. Đề xuất cách xử lý phù hợp cho từng trường hợp.
5. Sinh danh sách Business Rules theo chuẩn SRS để nhóm phát triển có thể sử dụng làm căn cứ vá lỗi.

Định dạng:
- Logic Issues
- Recommended Fix
- Business Rules (BR-01, BR-02, ...)
```

---

## 2. Business Rules do AI sinh ra

```text
# Business Rules

BR-01:
Người dùng chỉ được thêm sản phẩm khi sản phẩm tồn tại trong hệ thống.

BR-02:
Quantity phải là số nguyên dương và lớn hơn 0. Nếu quantity nhỏ hơn hoặc bằng 0, hệ thống phải từ chối yêu cầu và trả về thông báo lỗi.

BR-03:
Tổng số lượng sản phẩm trong giỏ hàng không được vượt quá số lượng tồn kho hiện có.

BR-04:
Nếu số lượng yêu cầu vượt quá tồn kho, hệ thống phải từ chối yêu cầu và thông báo số lượng còn lại.

BR-05:
Nếu sản phẩm đã tồn tại trong giỏ hàng, hệ thống cập nhật số lượng mới sau khi kiểm tra điều kiện tồn kho.

BR-06:
Nếu sản phẩm chưa có trong giỏ hàng, hệ thống tạo mới CartItem sau khi tất cả điều kiện hợp lệ được kiểm tra.

BR-07:
Không lưu dữ liệu vào cơ sở dữ liệu nếu xảy ra bất kỳ lỗi kiểm tra nghiệp vụ nào.

BR-08:
Mọi thao tác thêm sản phẩm vào giỏ hàng phải được ghi log để phục vụ kiểm tra và truy vết khi cần.
```
