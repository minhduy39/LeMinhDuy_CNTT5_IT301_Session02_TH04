# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng           | Dữ liệu nhập (kiểu)        | Kết quả in ra khi hợp lệ                 | Thông báo trong các bẫy               |
|---------------------|----------------------------|------------------------------------------|---------------------------------------|
| 1 (2 cách xem)      |Cách xem                    |Mỗi nhân viên một dòng có số thứ tự, theo |Bảng rỗng: Chưa có nhân viên nào       |
|                     |                            |thứ tự bảng hoặc xếp hạng giảm dần        |Lựa chọn không hợp lệ                  |
| 2 (2 thao tác)      |Mã; thao tác 1 thêm doanh số|Đã cập nhật: <nhân viên>                  |Lỗi: Không có nhân viên <MÃ>           |
|                     |                            |hoặc Đã xóa <mã> - <tên>                  |Doanh số phải là số nguyên dương       |
| 3                   |không nhập                  |Cao nhất: ... và Thấp nhất: ...           |Bảng rỗng: Chưa có nhân viên nào       |
| 4 (2 thống kê)      |Thống kê 1 thêm ngưỡng KPI  |Đạt KPI <ngưỡng> triệu: k/n nhân viên     |Lỗi: Ngưỡng KPI phải là số nguyên dương|
|                     |                            |hoặc Doanh số trung bình:...              |Bảng rỗng: Chưa có nhân viên nào       |
| Menu chính, menu phụ|Lựa chọn                    |Chạy chức năng tương ứng                  |Lựa chọn không hợp lệ                  |

## 2. Luồng chương trình
staff = bản sao bảng mẫu
lặp mãi:
    in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu)
    "1": bảng rỗng -> báo rỗng; ngược lại hỏi cách xem, in bảng gốc hoặc ranking(staff)
    "2": hỏi thao tác, mã; cộng doanh số hoặc xóa; ValueError thì in "Lỗi: ..."
    "3": best_and_worst; rỗng thì báo rỗng, không thì in hai dòng
    "4": bảng rỗng -> báo rỗng; ngược lại hỏi thống kê: đếm KPI hoặc trung bình
    "5": in lời chào, thoát vòng lặp
    ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
## 3. Xếp hạng: sort() hay sorted()
list.sort() sắp xếp tại chỗ nên làm đổi thứ tự bảng gốc, nhưng không tốn bộ nhớ phụ đáng kể. sorted() trả về list mới nên bảng gốc giữ nguyên, đổi lại tốn bộ nhớ phụ O(n). Cả hai đều ổn định và đều O(n log n) thời gian. Chọn sorted() vì không đổi thứ tự bảng, và bảng gốc cần giữ nguyên quan trọng hơn việc tiết kiệm O(n) tham chiếu
## 4. Cao nhất và thấp nhất trong một lượt

| Cách                      | Big-O thời gian | Bộ nhớ phụ |
|---------------------------|-----------------|------------|
| Một lượt duyệt            |O(n)             |O(1)        |
| Sắp xếp rồi lấy đầu, cuối |O(n log n)       |O(n)        |
