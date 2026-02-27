# REQUIREMENT TRACEABILITY MATRIX (RTM)

| Requirement ID                | Mô tả                                          | Test Case ID                                      | Status  | Ghi chú                                |
| ----------------------------- | ---------------------------------------------- | ------------------------------------------------- | ------- | -------------------------------------- |
| **Module 1 – Authentication** |                                                |                                                   |         |                                        |
| R1_AUTH                       | Đăng ký tài khoản bằng SĐT (Zalo/SMS OTP)      | TC_AUTH_001 → TC_AUTH_009                         | Covered | Positive, Negative, Validation         |
| R2_AUTH                       | Validate dữ liệu đầu vào (rỗng, sai định dạng) | TC_AUTH_003, TC_AUTH_004, TC_AUTH_005             | Covered | Negative / Boundary                    |
| R3_AUTH                       | Bảo mật OTP (OTP sai, hết hạn, gửi lại)        | TC_AUTH_006, TC_AUTH_007, TC_AUTH_008             | Covered | Security                               |
| R4_AUTH                       | Đăng nhập bằng SĐT/Gmail                       | TC_AUTH_011, TC_AUTH_012                          | Covered | Positive / Negative                    |
| R5_AUTH                       | Cơ chế khóa tài khoản & bảo mật đăng nhập      | TC_AUTH_013                                       | Covered | Security                               |
| R6_AUTH                       | Quản lý Session & Logout                       | TC_AUTH_014, TC_AUTH_015, TC_AUTH_016             | Covered | Security                               |
| R7_AUTH                       | Reset mật khẩu                                 | TC_AUTH_017, TC_AUTH_018                          | Covered | Positive / Negative                    |
| R8_AUTH                       | Đăng nhập mạng xã hội (Google, Facebook)       | TC_AUTH_019, TC_AUTH_020                          | Covered | Positive                               |
| **Module 2 – Product & Cart** |                                                |                                                   |         |                                        |
| R1_CART                       | Tìm kiếm sản phẩm                              | TC_CART_001 → TC_CART_007                         | Covered | Positive, Negative, Boundary, Security |
| R2_CART                       | Lọc sản phẩm theo giá                          | TC_CART_008 → TC_CART_013                         | Covered | Positive / Negative / Validation       |
| R3_CART                       | Xem chi tiết sản phẩm                          | TC_CART_014                                       | Covered | Positive                               |
| R4_CART                       | Thêm sản phẩm vào giỏ                          | TC_CART_015 → TC_CART_018                         | Covered | Positive / Negative / Boundary         |
| R5_CART                       | Cập nhật số lượng trong giỏ                    | TC_CART_019, TC_CART_020                          | Covered | Positive / Validation                  |
| R6_CART                       | Xoá sản phẩm khỏi giỏ                          | TC_CART_021, TC_CART_022                          | Covered | Positive                               |
| R7_CART                       | Đồng bộ & lưu trạng thái giỏ hàng              | TC_CART_023, TC_CART_024, TC_CART_025             | Covered | Functional                             |
| **Module 3 – Checkout**       |                                                |                                                   |         |                                        |
| R1_CHECKOUT                   | Đặt hàng với COD                               | TC_CHECKOUT_001                                   | Covered | Positive                               |
| R2_CHECKOUT                   | Đặt hàng với Visa                              | TC_CHECKOUT_002, TC_CHECKOUT_007                  | Covered | Positive / Negative                    |
| R3_CHECKOUT                   | Validate địa chỉ giao hàng                     | TC_CHECKOUT_003, TC_CHECKOUT_004, TC_CHECKOUT_005 | Covered | Negative / Positive                    |
| R4_CHECKOUT                   | Không cho đặt hàng khi giỏ trống               | TC_CHECKOUT_006                                   | Covered | Negative                               |
| R5_CHECKOUT                   | Validate phương thức thanh toán                | TC_CHECKOUT_009, TC_CHECKOUT_010                  | Covered | Negative                               |
| R6_CHECKOUT                   | Hiển thị lịch sử đơn hàng                      | TC_CHECKOUT_008                                   | Covered | Positive                               |
