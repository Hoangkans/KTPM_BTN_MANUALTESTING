# BÀI TẬP KIỂM THỬ PHẦN MỀM (MANUAL TESTING)

**Dự án:** Xây dựng bộ tài liệu kiểm thử thủ công cho hệ thống Web giả lập (E-commerce).
**Bộ môn:** Kiểm thử Phần mềm

---

## 🎯 1. Mục tiêu và Kết quả đạt được (Objectives)

Thông qua bài tập này, nhóm đã thực hiện quy trình QA thủ công (Manual QA) từ đầu đến cuối cho một hệ thống E-commerce, bao gồm:

- Viết **Kế hoạch kiểm thử (Test Plan)**
- Thiết kế **Ca kiểm thử (Test Case)**
- Lập **Ma trận truy vết yêu cầu (Requirement Traceability Matrix - RTM)**
- Ghi nhận **Báo cáo lỗi (Bug Report)**
- Tổng hợp **Báo cáo kiểm thử (Test Report)** và **Chỉ số kiểm thử (Test Metrics)**

Tất cả các tài liệu đều được chuẩn hóa mã số (TC ID, Bug ID), đánh giá mức độ nghiêm trọng (Severity) và độ ưu tiên (Priority) rõ ràng.

---

## 🛒 2. Bối cảnh Hệ thống (System Context)

Hệ thống được kiểm thử là một **Website bán hàng trực tuyến (E-commerce)** với 3 phân hệ (module) chính:

1. **Xác thực người dùng (Authentication):**
   - Đăng ký tài khoản, Đăng nhập, Quên mật khẩu, Đăng xuất.
2. **Sản phẩm & Giỏ hàng (Product & Cart):**
   - Tìm kiếm sản phẩm, Lọc theo giá / danh mục.
   - Xem chi tiết sản phẩm, Thêm sản phẩm vào giỏ.
   - Cập nhật số lượng, Xóa sản phẩm khỏi giỏ.
3. **Thanh toán (Checkout):**
   - Nhập địa chỉ giao hàng, Chọn phương thức thanh toán.
   - Đặt hàng, Xem lịch sử đơn hàng.

---

## 📁 3. Cấu trúc thư mục (Deliverables)

Cấu trúc tổ chức file trong thư mục mô phỏng theo chuẩn dự án kiểm thử thực tế với toàn bộ các "Artefact":

```text
/BTT_C5
 │
 ├── /Test_Plan
 │   └── Test_Plan.md                 # Kế hoạch kiểm thử chi tiết về phạm vi, phương pháp, môi trường và rủi ro.
 │
 ├── /Test_Case
 │   └── Test_Cases.md                # 55+ Ca kiểm thử (bao gồm positive, negative, boundary cases).
 │
 ├── /Requirement Tracibility Matrix
 │   └── RTM.md                       # Ma trận truy vết đảm bảo 100% các yêu cầu đều được bao phủ bởi Test Case.
 │
 ├── /Bug_Reposts
 │   └── Bug_Report.md                # Báo cáo các lỗi phát hiện được trong quá trình kiểm thử kèm mức độ ưu tiên.
 │
 ├── /Test_Reposts
 │   └── Test_Report.md               # Báo cáo tóm tắt quá trình thực thi: tỷ lệ Pass/Fail, các bug nghiêm trọng và nhận xét phát hành.
 │
 └── /Test_Metrics
     └── Test_Metrics.md              # Thống kê về tỷ lệ thực thi, mật độ lỗi, và mức độ bao phủ.
```

---

## 📊 4. Thông tin Kiểm thử Nổi bật

- **Tổng số Yêu cầu (Requirements):** 16 Requirement cốt lõi của E-commerce.
- **Tổng số Test Case thiết kế:** 55 TC (bao phủ 100% RTM, bao gồm Negative, Boundary cases).
- **Môi trường:** Chrome trên hệ điều hành Windows.
- **Loại hình kiểm thử:** Black-box, Functional testing, UI testing cơ bản.

---

## 🤝 5. Thông tin Nhóm

- **Nhóm dự án:** Nguyễn Thị Xinh - Hoàng Minh Thiện - Đỗ Thị Phúc - Nguyễn Thị Thanh Ngân - Nguyễn Thị Tâm
- **Danh sách thành viên & Vai trò:**
  1. **Nguyễn Thị Xinh** - Vai trò: Test Lead (Test Plan, Test Report)
  2. **Hoàng Minh Thiện** - Vai trò: Tester 01 (Module Auth: RTM, Test Cases, Bug Reports)
  3. **Đỗ Thị Phúc** - Vai trò: Tester 02 (Module Product & Cart: RTM, Test Cases, Bug Reports)
  4. **Đỗ Thị Thanh Ngân** - Vai trò: Tester 03 (Module Checkout: RTM, Test Cases, Bug Reports)
  5. **Nguyễn Thị Tâm** - Vai trò: Thành viên dự án

> **Ghi chú:** Bộ tài liệu này được thiết kế và triển khai dựa theo tinh thần của dự án Software-Testing-Projects chuẩn mực trên GitHub.
