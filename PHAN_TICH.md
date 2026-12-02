# Phân tích hệ thống tiết kiệm tích lũy Techcombank

## 1. Dữ liệu vào và kết quả

| Chức năng | Dữ liệu nhập | Kết quả và trường hợp biên |
|---|---|---|
| 1. Lưu tiền gửi và lãi suất | Tiền nguyên từ 1.000.000 đến 10.000.000.000 đồng. Lãi suất từ 0 đến 20%/năm, tối đa hai chữ số thập phân. | Gửi 100.000.000đ với lãi suất 6,5 hoặc 6.5 thì lưu 650 điểm cơ bản và hiển thị 6.50%/năm. Nếu một trường sai, giữ nguyên thông tin đã lưu. |
| 2. Tính số dư | Số tháng nguyên từ 1 đến 600 | Với ví dụ trên, sau 12 tháng số dư là 106.697.178đ. Lãi suất 0% giữ nguyên tiền gốc. |
| 3. Tìm thời gian đạt mục tiêu | Mục tiêu bằng đồng, cùng miền giá trị với tiền gửi | Từ 100 triệu tới 120 triệu ở 6,5%/năm cần 34 tháng. Mục tiêu nhỏ hơn hoặc bằng tiền gửi cần 0 tháng. |
| 4. Xem bảng cuối năm | Số năm nguyên từ 1 đến 50 | In một dòng mỗi năm theo thứ tự. Ví dụ năm 1 là 106.697.178đ, năm 2 là 113.842.881đ, năm 3 là 121.467.143đ. |
| 5. Thoát | Chọn 5 | In lời cảm ơn và kết thúc. |

Nếu chưa có thông tin gửi tiền, chọn 2–4 sẽ in “Chưa nhập tiền gửi và lãi suất (chức năng 1).” rồi trở về menu. Chọn sai mục in “Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.”

Các lỗi dữ liệu in với tiền tố “Lỗi: ” theo bảng sau.

| Tình huống | Thông báo |
|---|---|
| Tiền gửi hoặc mục tiêu sai | Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000 |
| Lãi suất sai | Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân |
| Số tháng sai | Số tháng phải là số nguyên từ 1 đến 600 |
| Số năm sai | Số năm phải là số nguyên từ 1 đến 50 |
| Chưa đạt mục tiêu và lãi tháng bằng 0 | Số dư không tăng, không bao giờ đạt mục tiêu |
| Hết tháng 600 mà chưa đạt mục tiêu dù vẫn sinh lãi | Cần hơn 600 tháng để đạt mục tiêu |

## 2. Luồng chương trình

Ban đầu chưa có khoản gửi. Menu 1 đọc và kiểm tra cả hai trường trước khi lưu. Các mục 2–4 dùng khoản gửi đã lưu để tính một dự báo độc lập. Sau khi in kết quả hoặc báo lỗi, chương trình quay lại menu. Ví dụ, xem số dư sau 12 tháng rồi xem bảng 3 năm vẫn tính cả hai dự báo từ khoản gửi ban đầu.

Lãi tháng được làm tròn xuống theo đồng trước khi nhập gốc. Với 100.000.000đ và 650 điểm cơ bản, tháng đầu có lãi 100.000.000 × 650 // 120.000 = 541.666đ. Tháng sau dùng số dư mới 100.541.666đ.

## 3. Thiết kế ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy và lý do dừng |
|---|---|---|
| balance_after | Còn 0 tháng thì trả số dư hiện tại. | Cộng lãi tháng vào số dư rồi gọi lại với số tháng còn lại giảm 1. Kể cả khi lãi bằng 0, số tháng vẫn giảm đến 0. |
| months_to_reach | Khi số dư đạt hoặc vượt mục tiêu, trả số tháng đã qua. Nếu chưa đạt mà lãi tháng bằng 0, báo lỗi ngay. Nếu đã qua 600 tháng mà chưa đạt, báo lỗi giới hạn. | Mỗi lần gọi cập nhật số dư và tăng số tháng lên 1. Hàm kiểm tra từng tháng theo thứ tự nên lần đầu đạt ngưỡng chính là số tháng ít nhất. |
| yearly_table | 0 năm cho danh sách rỗng. | Lấy bảng của số năm giảm 1. Khi quay về, dùng số dư cuối bảng (hoặc tiền gốc nếu bảng rỗng) để tính thêm đúng 12 tháng rồi nối kết quả. Số năm và số tháng trong từng phép tính đều hữu hạn. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

Bắt đầu ở tháng 0, hàm months_to_reach có tối đa 601 tầng gọi đồng thời, tính cả tháng 600. Tại tầng cuối, hàm kiểm tra mục tiêu trước: nếu vừa đủ thì trả 600; nếu còn thiếu và lãi vẫn dương thì báo lỗi ngay, không mở tầng 601 theo chỉ số tháng. Độ sâu này thấp hơn giới hạn đệ quy mặc định thường gặp của Python (khoảng 1.000) khi gọi từ menu.

Nếu lãi đã làm tròn bằng 0 thì tháng sau vẫn có cùng số dư, cùng lãi suất và cùng kết quả làm tròn. Vì thế, chờ thêm đến tháng 600 cũng không thể đạt mục tiêu cao hơn.
