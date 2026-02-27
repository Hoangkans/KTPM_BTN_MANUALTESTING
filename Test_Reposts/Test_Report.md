# TEST REPORT

## EXECUTIVE SUMMARY

Chu kỳ kiểm thử đã được thực hiện cho hệ thống Website Lazada (E-commerce) với phạm vi gồm các module: Authentication, Product, Cart và Checkout. Tổng cộng có 55 test case được thiết kế, trong đó 52 test case đã được thực thi.
Mặc dù tỷ lệ thực thi đạt mức cao (94.5%) và phần lớn test case đã pass (81.8%), hệ thống vẫn tồn tại 3 lỗi mức Critical ảnh hưởng trực tiếp đến các luồng nghiệp vụ cốt lõi. Vì vậy, sản phẩm hiện chưa đáp ứng tiêu chí phát hành lên production (No-Release)

## 1. Thông tin chung

| Thuộc tính    | Giá trị                |
| ------------- | ---------------------- |
| Project       | E-commerce Web Testing |
| Loại kiểm thử | Manual Testing         |
| Mức kiểm thử  | System Testing         |
| Test Cycle    | Cycle 1                |
| Môi trường    | Chrome trên Windows    |

**Mục tiêu:** Xác nhận tính đúng đắn của chức năng, phát hiện lỗi nghiêm trọng và đánh giá mức độ sẵn sàng phát hành.

## 2. Phạm vi bao phủ kiểm thử

### 2.1 Module trong phạm vi

- Authentication
- Product
- Cart
- Checkout

### 2.2 Bao phủ tổng thể

| Chỉ số                 | Giá trị |
| ---------------------- | ------- |
| Tổng test case         | 55      |
| Requirement được cover | 100%    |
| Bao phủ luồng chính    | Cao     |

Mức độ bao phủ phù hợp cho vòng kiểm thử đầu tiên.

## 3. Tổng quan thực thi kiểm thử

### 3.1 Thống kê thực thi

| Chỉ số         | Giá trị |
| -------------- | ------- |
| Tổng test case | 55      |
| Đã thực thi    | 52      |
| Blocked        | 3       |

### 3.2 Kết quả chi tiết

| Trạng thái | Số lượng | Tỷ lệ |
| ---------- | -------- | ----- |
| Pass       | 45       | 81.8% |
| Fail       | 7        | 12.7% |
| Blocked    | 3        | 5.5%  |

### 3.3 Tỷ lệ thực thi (Test Execution Rate)

- **Công thức:** Execution Rate = (Executed / Total) × 100
- **Tính toán:**
  - Executed = 52
  - Total = 55
- Execution Rate = 94.5%
- Đánh giá: Mức độ hoàn thành test cycle cao.

## 4. Bảng chỉ số chất lượng (Metrics Dashboard)

### 4.1 Các chỉ số chính

| Metric           | Giá trị      | Đánh giá   |
| ---------------- | ------------ | ---------- |
| Pass Rate        | 81.8%        | Trung bình |
| Fail Rate        | 12.7%        | Cần chú ý  |
| Execution Rate   | 94.5%        | Tốt        |
| Defect Density   | 10/55 = 0.18 | Hơi cao    |
| Critical Defects | 3            | Cao        |

### 4.2 Đánh giá rủi ro lọt lỗi

- **Mức rủi ro:** CAO
- **Nguyên nhân:** còn lỗi Critical ở các luồng chính.

## 5. Phân tích lỗi (Defect Analysis)

### 5.1 Tổng số lỗi

- Phát hiện: 10 defects

### 5.2 Phân bố theo Severity

| Severity | Số lượng | Mức rủi ro |
| -------- | -------- | ---------- |
| Critical | 3        | Cao        |
| Major    | 4        | Trung bình |
| Minor    | 3        | Thấp       |

Tỷ lệ Critical = 30% tổng bug → mức đáng lo ngại.

### 5.3 Phân bố theo module

| Module         | Số bug | Nhận xét              |
| -------------- | ------ | --------------------- |
| Authentication | 4      | Có lỗi chặn đăng nhập |
| Product & Cart | 5      | Mật độ lỗi cao nhất   |
| Checkout       | 1      | Tương đối ổn          |

Module lỗi nhiều nhất: Product & Cart

## 6. Top 5 lỗi nghiêm trọng

1. **BUG_AUTH_002 – Không thể đăng nhập dù thông tin đúng**
   - **Severity:** Critical
   - **Tác động:** Người dùng không thể truy cập hệ thống
   - **Mức rủi ro:** Cao
   - **Khuyến nghị:** Fix ngay

2. **BUG_CART_002 – Lỗi khi nhập ký tự đặc biệt trong search**
   - **Severity:** Critical
   - **Tác động:** Có nguy cơ bảo mật
   - **Mức rủi ro:** Cao
   - **Khuyến nghị:** Validate & sanitize input

3. **BUG_CART_005 – Cho phép số lượng âm**
   - **Severity:** Critical
   - **Tác động:** Sai dữ liệu đơn hàng
   - **Mức rủi ro:** Cao
   - **Khuyến nghị:** Thêm validation phía server

4. **BUG_CART_004 – Cho phép số lượng = 0**
   - **Severity:** Major
   - **Tác động:** Sai logic giỏ hàng
   - **Khuyến nghị:** Validate min quantity

5. **BUG_CART_001 – Search trả kết quả sai**
   - **Severity:** Major
   - **Tác động:** Trải nghiệm người dùng kém
   - **Khuyến nghị:** Fix logic tìm kiếm

## 7. Đánh giá chất lượng hệ thống

### 7.1 Điểm tích cực

- Độ bao phủ test tốt
- Tỷ lệ thực thi cao
- Luồng Checkout cơ bản hoạt động
- Quản lý session ổn
- Validation cơ bản hoạt động

### 7.2 Vấn đề tồn tại

- Đăng nhập chưa ổn định
- Validation giỏ hàng còn yếu
- Search chưa an toàn
- Vẫn tồn tại lỗi Critical

### 7.3 Đánh giá tổng thể QA

| Tiêu chí             | Mức           |
| -------------------- | ------------- |
| Độ ổn định chức năng | Trung bình    |
| Rủi ro nghiệp vụ     | Cao           |
| Mức sẵn sàng release | Chưa sẵn sàng |

## 8. Đánh giá rủi ro phát hành

**Mức rủi ro:** CAO
Nếu phát hành ngay có thể xảy ra:

- Người dùng không đăng nhập được
- Dữ liệu đơn hàng sai
- Nguy cơ lỗi bảo mật
- Trải nghiệm mua hàng kém

## 🧾 9. Kết luận & khuyến nghị

- **Quyết định phát hành:** NO-RELEASE
- **Điều kiện để có thể Release:** Đội phát triển cần:
  - Fix toàn bộ bug Critical
  - Fix các bug Major liên quan Cart
  - Retest toàn bộ luồng Authentication
  - Chạy Smoke Regression
  - Xác nhận không còn blocker

## 10. Nhận xét

Hệ thống đã có nền tảng chức năng tương đối đầy đủ và nhiều test case đã pass. Tuy nhiên, do vẫn tồn tại các lỗi mức Critical trong các luồng nghiệp vụ chính (đặc biệt là Authentication và Cart), hệ thống chưa sẵn sàng cho production release.

**Giải pháp:** ưu tiên sửa lỗi và thực hiện regression đầy đủ trước khi xem xét phát hành.
