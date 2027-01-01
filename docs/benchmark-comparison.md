# Đối chiếu hai lần chạy RGB–TIR

Sao chép mẫu này vào thư mục thí nghiệm. Giữ mỗi lần chạy trong một thư mục riêng để không ghi đè per_pair.csv, summary.csv và results.json.

| Tham số | A | B |
| --- | --- | --- |
| Commit, phiên bản Qt và OpenCV | | |
| CPU, số luồng, chế độ build | | |
| Danh sách cặp RGB–IR và thứ tự | | |
| Matcher và số keypoint tối đa | | |
| Kích thước ảnh sau tiền xử lý | | |
| Ngưỡng đúng và ngưỡng RANSAC, đơn vị | | |
| Số cặp dự kiến, đã chạy, lỗi | | |
| Thư mục kết quả | | |

## Quy trình

1. Dùng cùng danh sách cặp ảnh và cùng giới hạn số cặp. Thử trước một cặp để xác nhận chiều ghép RGB và IR.
2. Mỗi lần chỉ đổi một tham số. Ghi lần chạy khởi động riêng nếu cần đo thời gian.
3. Ghép hai per_pair.csv theo định danh cặp ảnh. Nếu định danh trùng, đối chiếu đường dẫn tương đối trước khi tính toán.
4. Báo tỷ lệ thành công trên toàn bộ số cặp dự kiến. Tách cặp chưa chạy khi dừng sớm khỏi cặp lỗi. Chỉ so sánh RMSE theo cặp khi cả hai bên có giá trị hợp lệ.
5. Tính chênh lệch B trừ A theo từng cặp, sau đó lấy trung vị. Không thay RMSE thiếu bằng 0.

## Ví dụ đọc kết quả

A chạy thành công 8 trong 10 cặp. B thành công 9 trong 10, với 7 cặp thành công chung. Báo tỷ lệ 80% và 90% trên toàn bộ tập. Khi so RMSE theo cặp, ghi rõ mẫu gồm 7 cặp. Kiểm tra riêng 3 cặp còn lại để tránh bỏ sót trường hợp hồi quy.
