# TEST METRICS

## 1. TỔNG HỢP TEST METRICS

| Metric                  | Kết quả               |
| ----------------------- | --------------------- |
| Test Execution Rate     | 96.36%                |
| Tổng Defects            | 7                     |
| Defect Density (System) | 0.13                  |
| Module lỗi cao nhất     | Product & Cart (0.16) |
| Severity High           | 100%                  |
| Requirement Coverage    | 100%                  |

---

## 2. Tỷ lệ thực thi kiểm thử (Test Execution Rate)

| Chỉ số                    | Giá trị    |
| ------------------------- | ---------- |
| Tổng số Test Case         | 55         |
| Pass                      | 46         |
| Fail                      | 7          |
| Blocked                   | 3          |
| Đã thực thi (Pass + Fail) | 53         |
| **Test Execution Rate**   | **96.36%** |

> **Công thức:** Test Execution Rate = (Executed / Total) × 100

---

## 3. Mật độ lỗi theo từng Module (Defect Density per Module)

_(Defect = Test Case có trạng thái Fail)_

| Module            | Tổng TC | Số Fail | Defect Density |
| ----------------- | ------- | ------- | -------------- |
| Authentication    | 20      | 2       | 0.10           |
| Product & Cart    | 25      | 4       | 0.16           |
| Checkout          | 10      | 1       | 0.10           |
| **Toàn hệ thống** | **55**  | **7**   | **0.13**       |

> **Công thức:** Defect Density = Number of Defects / Total Test Cases

---

## 4. Độ bao phủ yêu cầu (Requirement Coverage %)

_Dựa trên RTM:_

| Module            | Total Requirement | Covered | Coverage % |
| ----------------- | ----------------- | ------- | ---------- |
| Authentication    | 8                 | 8       | 100%       |
| Product & Cart    | 7                 | 7       | 100%       |
| Checkout          | 6                 | 6       | 100%       |
| **Tổng hệ thống** | **21**            | **21**  | **100%**   |

> **Công thức:** Requirement Coverage = (Covered Requirements / Total Requirements) × 100

---

## 5. Phân bố mức độ nghiêm trọng (Severity Distribution)

_(Tất cả test case Fail đều có Priority = High)_

| Severity | Số lượng | Tỷ lệ (%) |
| -------- | -------- | --------- |
| Critical | 0        | 0%        |
| **High** | **7**    | **100%**  |
| Medium   | 0        | 0%        |
| Low      | 0        | 0%        |
| **Tổng** | **7**    | **100%**  |

> **Ghi chú quan trọng:** 100% lỗi ở mức High → Rủi ro cao trước khi release.
