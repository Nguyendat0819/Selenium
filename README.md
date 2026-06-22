# Selenium
BÁO CÁO BÀI TẬP LỚN: KIỂM THỬ TỰ ĐỘNG VỚI SELENIUM IDE
# LAB 9: BÁO CÁO KIỂM THỬ TỰ ĐỘNG VỚI SELENIUM & PYTEST

* **Môn học:** Đảm bảo chất lượng và Kiểm thử phần mềm
* **Bài tập:** Lab 9 - Thực hành công cụ kiểm thử Selenium
* **Công cụ sử dụng:** Selenium WebDriver, Python 3.11, Pytest Framework
* **Trạng thái kết quả:** 6/6 Test Cases PASSED (100%)

---

## 1. Danh sách các Test Cases thực hiện
Hệ thống đã xây dựng và kiểm thử tự động thành công 06 kịch bản (vượt mức tối thiểu 3 test cases của đề bài) bao gồm các chức năng cốt lõi:

| STT | Mã Test Case | Tên Kịch Bản Kiểm Thử (Test Scenario) | Trạng thái |
| :--- | :--- | :--- | :---: |
| 1 | `test_TC01` | Đăng nhập thành công với tài khoản hợp lệ (`login_success_valid_credentials`) | **PASSED** |
| 2 | `test_TC02` | Đăng nhập thất bại với tài khoản không hợp lệ (`login_fail_invalid_credentials`) | **PASSED** |
| 3 | `test_TC03` | Thêm sản phẩm thành công vào giỏ hàng (`add_product_to_cart`) | **PASSED** |
| 4 | `test_TC04` | Xóa sản phẩm khỏi giỏ hàng trước khi đặt hàng (`remove_product_from_cart`) | **PASSED** |
| 5 | `test_TC05` | Đăng xuất khỏi hệ thống thành công (`logout_success`) | **PASSED** |
| 6 | `test_TC06` | Sắp xếp sản phẩm theo giá từ thấp đến cao (`sort_products_by_price_low_to_high`) | **PASSED** |

---
<img width="1865" height="398" alt="image" src="https://github.com/user-attachments/assets/518f3e48-1a7d-4e29-8754-45f55be04816" />

## 2. Cấu trúc thư mục dự án (Project Structure)
Mã nguồn được tổ chức theo mô hình quản lý kiểm thử chuẩn hóa:
```text
selenium-tests/
│
├── pytest.ini               # File cấu hình thực thi của Pytest
├── requirements.txt         # Danh sách thư viện (selenium, pytest, html...)
│
└── tests/                   # Thư mục chứa các kịch bản test chính
    ├── test_login.py        # Kiểm thử chức năng Đăng nhập (TC01, TC02)
    ├── test_cart.py         # Kiểm thử chức năng Giỏ hàng (TC03, TC04)
    ├── test_logout.py       # Kiểm thử chức năng Đăng xuất (TC05)
    └── test_sorting.py      # Kiểm thử chức năng Sắp xếp sản phẩm (TC06)
3. Hướng dẫn chạy Test (Execution Guide)
Môi trường yêu cầu:
Linux / Windows / MacOS

Python 3.11+

Thư viện: pytest, selenium, pytest-html

Lệnh thực thi:
Để chạy toàn bộ các test cases và hiển thị kết quả chi tiết từng bước, sử dụng lệnh sau trong Terminal:

Bash
python -m pytest -v
4. Kết quả thực thi thực tế (Test Execution Results)
Khi chạy lệnh trên môi trường Linux runner workspace, hệ thống trả về kết quả kiểm thử thành công tuyệt đối:

[THÔNG TIN MÔI TRƯỜNG CHẠY]

Platform: Linux-6.18.34-x86_64-with-glibc2.40

Python Version: 3.11.14

Pytest Version: 9.1.1

Plugins đã nạp: metadata-3.1.1, html-4.2.0

Nhật ký Log Console Output:
Plaintext
============================= test session starts =============================
collected 6 items

tests/test_cart.py::TestShoppingCart::test_TC03_add_product_to_cart PASSED   [ 16%]
tests/test_cart.py::TestShoppingCart::test_TC04_remove_product_from_cart PASSED [ 33%]
tests/test_login.py::TestLogin::test_TC01_login_success_valid_credentials PASSED [ 50%]
tests/test_login.py::TestLogin::test_TC02_login_fail_invalid_credentials PASSED [ 66%]
tests/test_logout.py::TestLogout::test_TC05_logout_success PASSED            [ 83%]
tests/test_sorting.py::TestProductsSorting::test_TC06_sort_products_by_price_low_to_high PASSED [100%]

============================== 6 passed in 100% ===============================
Kết luận: Hệ thống phản hồi chính xác với tất cả các kịch bản kiểm thử giả lập thao tác người dùng. Các tính năng cốt lõi (Đăng nhập, Giỏ hàng, Bộ lọc, Đăng xuất) hoạt động đúng đặc tả yêu cầu phần mềm.
