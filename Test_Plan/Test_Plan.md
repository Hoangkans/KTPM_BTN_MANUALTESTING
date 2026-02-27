# KẾ HOẠCH KIỂM THỬ (TEST PLAN)

**Dự án:** Website Thương mại điện tử (Giả lập)  
**Nhóm dự án:** Nguyễn Thị Xinh - Hoàng Minh Thiện - Đỗ Thị Phúc - Nguyễn Thị Thanh Ngân - Nguyễn Thị Tâm

---

## 1. Giới thiệu (Introduction)

### 1.1 Mục đích

Test plan này mô tả chiến lược, phạm vi, phương pháp, nguồn lực và lịch trình kiểm thử cho hệ thống website Lazada giả lập.

**Mục tiêu chính:**

- Xác minh hệ thống đáp ứng đầy đủ yêu cầu R1–R16
- Phát hiện lỗi trước khi phát hành
- Đánh giá mức độ sẵn sàng release
- Đảm bảo chất lượng các luồng nghiệp vụ cốt lõi

### 1.2 Tổng quan hệ thống

Hệ thống gồm 3 module chính:

1. **Authentication** (xác thực người dùng)
2. **Product & Cart** (sản phẩm và giỏ hàng)
3. **Checkout** (thanh toán)

Đây là các luồng nghiệp vụ có rủi ro cao và ảnh hưởng trực tiếp đến doanh thu.

---

## 2. Danh sách yêu cầu tham chiếu (Requirement Reference)

Danh sách requirement là cơ sở để:

- thiết kế test case
- xây dựng RTM (Requirements Traceability Matrix)
- đo coverage

| ID  | Requirement                               |
| --- | ----------------------------------------- |
| R1  | Người dùng đăng ký bằng email hợp lệ      |
| R2  | Không cho đăng ký khi email sai định dạng |
| R3  | Mật khẩu tối thiểu 8 ký tự                |
| R4  | Đăng nhập thành công                      |
| R5  | Đăng nhập thất bại khi sai mật khẩu       |
| R6  | Quên mật khẩu gửi email đặt lại           |
| R7  | Tìm kiếm hiển thị đúng                    |
| R8  | Lọc theo giá đúng                         |
| R9  | Xem chi tiết sản phẩm                     |
| R10 | Thêm vào giỏ thành công                   |
| R11 | Cập nhật số lượng                         |
| R12 | Xóa khỏi giỏ                              |
| R13 | Checkout bắt buộc địa chỉ                 |
| R14 | Chọn phương thức thanh toán               |
| R15 | Đặt hàng thành công                       |
| R16 | Lưu lịch sử đơn hàng                      |

---

## 3. Phạm vi kiểm thử (Scope)

### 3.1 Trong phạm vi (In-scope)

- **Auth:** Đăng ký, Đăng nhập, Quên mật khẩu, Đăng xuất
- **Product:** Tìm kiếm, Bộ lọc, Xem chi tiết
- **Cart:** Thêm sản phẩm, Cập nhật số lượng, Xóa sản phẩm
- **Checkout:** Nhập địa chỉ, Chọn thanh toán, Đặt hàng, Xem lịch sử

### 3.2 Ngoài phạm vi (Out-of-scope)

- Performance testing
- Automation testing
- Penetration testing chuyên sâu
- Cross-browser trên trình duyệt cũ

---

## 4. Phương pháp kiểm thử (Test Approach)

### 4.1 Chiến lược tổng thể

Áp dụng risk-based testing:

| Module   | Mức rủi ro | Ưu tiên test |
| -------- | ---------- | ------------ |
| Checkout | Rất cao    | High         |
| Cart     | Cao        | High         |
| Auth     | Trung bình | Medium       |
| Product  | Trung bình | Medium       |

_Các luồng liên quan đến thanh toán được kiểm thử sâu hơn._

### 4.2 Functional Testing

- **Phương pháp:** Black-box
- **Kỹ thuật áp dụng:**
  - Equivalence Partitioning
  - Boundary Value Analysis
  - Negative testing
  - Integration flow testing
- **Mục tiêu:**
  - xác nhận nghiệp vụ đúng
  - validate input
  - đảm bảo luồng end-to-end

---

## 5. Môi trường kiểm thử (Test Environment)

| Thành phần       | Cấu hình                       |
| ---------------- | ------------------------------ |
| **Trình duyệt**  | Google Chrome / Microsoft Edge |
| **Hệ điều hành** | Windows 10 / Windows 11        |
| **Thiết bị**     | PC / Laptop                    |
| **Môi trường**   | Staging                        |
| **Dữ liệu test** | Tài khoản giả lập              |

---

## 6. Điều kiện vào / ra (Entry & Exit Criteria)

### 6.1 Entry Criteria

Bắt đầu test khi:

- Requirement R1–R16 đã freeze
- Test Plan được phê duyệt
- Test case ≥ 45 đã review
- Môi trường staging sẵn sàng

### 6.2 Exit Criteria

Kết thúc test khi:

- 100% test case executed
- Pass rate ≥ 95%
- Không còn bug Critical/Major mở
- Test report hoàn thành

---

## 7. Rủi ro & Biện pháp giảm thiểu (Risks & Mitigation)

### 7.1 Phương pháp đánh giá rủi ro

- **Impact (Ảnh hưởng):** High / Medium / Low
- **Probability (Xác suất):** High / Medium / Low
- **Risk Level:** xác định dựa trên Impact × Probability
- **Owner:** người chịu trách nhiệm theo dõi
- **Mitigation:** hành động phòng ngừa
- **Contingency:** phương án dự phòng nếu rủi ro xảy ra

### 7.2 Risk Register

| ID  | Rủi ro                                      | Impact | Probability | Risk Level | Mitigation (Phòng ngừa)                              | Contingency (Dự phòng)                             |
| --- | ------------------------------------------- | ------ | ----------- | ---------- | ---------------------------------------------------- | -------------------------------------------------- |
| R01 | Thiếu dữ liệu thẻ Visa giả lập cho Checkout | High   | Medium      | High       | Phối hợp Dev cung cấp sandbox hoặc mock payment      | Sử dụng dữ liệu test nội bộ để tiếp tục smoke flow |
| R02 | Requirement thay đổi vào cuối sprint        | High   | Medium      | High       | Theo dõi change request hằng ngày, cập nhật RTM ngay | Ưu tiên test luồng critical trước                  |
| R03 | Môi trường Staging không ổn định            | Medium | Medium      | Medium     | Kiểm tra health môi trường trước mỗi vòng test       | Chuyển sang môi trường Local test                  |
| R04 | Build giao trễ từ team Dev                  | Medium | Medium      | Medium     | Thống nhất lịch build cố định                        | Thực hiện regression rút gọn (smoke)               |
| R05 | Dữ liệu test bị trùng hoặc bẩn              | Medium | Low         | Low        | Chuẩn hóa bộ test data trước khi chạy                | Reset database test                                |
| R06 | Lỗi tích hợp giữa Cart và Checkout          | High   | Low         | Medium     | Tăng cường integration test sớm                      | Ưu tiên fix blocker trước khi full test            |

---

## 8. Vai trò & trách nhiệm (Roles & Responsibilities)

| Vai trò       | Người phụ trách   | Trách nhiệm                                |
| ------------- | ----------------- | ------------------------------------------ |
| **Test Lead** | Nguyễn Thị Xinh   | Test Plan, Test Report                     |
| **Tester 01** | Hoàng Minh Thiện  | Auth (20 TC) -> RTM, Bug Reports           |
| **Tester 02** | Đỗ Thị Phúc       | Product & Cart (25 TC) -> RTM, Bug Reports |
| **Tester 03** | Đỗ Thị Thanh Ngân | Checkout (10 TC) -> RTM, Bug Reports       |

---

## 9. Test Deliverables

Các tài liệu kiểm thử (Test Deliverables) sẽ được tạo ra và bàn giao trong suốt vòng đời kiểm thử nhằm đảm bảo khả năng truy vết, minh bạch chất lượng và hỗ trợ quyết định phát hành hệ thống.

| STT | Deliverable  | Mô tả                                          | Thời điểm              |
| --- | ------------ | ---------------------------------------------- | ---------------------- |
| 1   | Test Plan    | Kế hoạch tổng thể cho hoạt động kiểm thử       | Trước khi test         |
| 2   | Test Cases   | Bộ ca kiểm thử chi tiết cho từng chức năng     | Trước & trong khi test |
| 3   | RTM          | Ma trận truy vết giữa Requirement và Test Case | Trong khi test         |
| 4   | Bug Reports  | Báo cáo lỗi phát hiện trong quá trình test     | Trong khi test         |
| 5   | Test Report  | Báo cáo tổng kết kết quả kiểm thử              | Sau khi test           |
| 6   | Test Metrics | Các chỉ số đánh giá chất lượng kiểm thử        | Sau khi test           |

**Định dạng lưu trữ:**

- Test Plan: Word/PDF
- Test Cases: Excel/Google Sheets
- RTM: Excel/Google Sheets
- Bug Reports: Excel/Google Sheets
- Test Report: Word/PDF
- Test Metrics: Excel/Google Sheets

---

## 10. Lịch trình kiểm thử (Test Schedule – giả lập)

| Giai đoạn        | Thời gian | Deliverable  |
| ---------------- | --------- | ------------ |
| Test Planning    | 2 ngày    | Test Plan    |
| Test Case Design | 4 ngày    | 45+ TC, RTM  |
| Test Execution   | 5 ngày    | Bug reports  |
| Regression       | 2 ngày    | Smoke result |
| Closing          | 2 ngày    | Test Report  |
