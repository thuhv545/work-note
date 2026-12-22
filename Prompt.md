Hãy trình bày báo cáo về bug vừa sửa theo thứ tự sau:

1. **Luồng khởi chạy:** Liệt kê ngắn gọn các class theo thứ tự từ lúc ứng dụng bắt đầu đến class xử lý thay đổi; không giải thích chi tiết.
2. **Luồng thay đổi:** Tóm tắt thứ tự xử lý từ điểm bắt đầu tính năng đến kết quả cuối cùng.
3. **Bảng so sánh:** Dùng hai cột **Luồng cũ** và **Luồng mới**, tóm tắt các bước xử lý và kết quả người dùng thấy. Mỗi bước đặt trên một dòng riêng. Giữ các bước giống nhau ở dạng chữ thường; *in nghiêng phần thay đổi ở cột Luồng mới*.
4. **Thống kê dòng thay đổi:** Dựa trên diff của bug so với commit cha, ghi tổng số dòng thêm (+), dòng xóa (-) và tổng dòng thay đổi (dòng thêm + dòng xóa). Kèm số liệu theo từng file; không tính dòng ngữ cảnh và nêu rõ mốc so sánh.
5. **Bảng tổng hợp:** Gồm các cột **File**, **method thay đổi/thêm/xóa**, **mục đích tóm tắt**.
6. **Chi tiết từng cụm:** Sắp xếp theo luồng tính năng. Ghi rõ file, method và số dòng. Với mỗi cụm, dùng một khối `diff` ngắn để thể hiện dòng thêm (`+`), dòng xóa (`-`) và dòng ngữ cảnh. Không tách code cũ/mới thành hai khối; không đưa toàn bộ unified diff. Với method mới, hiển thị phần code thêm cần thiết để dễ hiểu.
7. **Tác động và giới hạn:** Nêu state, tài nguyên hoặc luồng dùng chung bị ảnh hưởng; ghi rõ điều chưa được xác minh. Nếu không có nội dung bị xóa hoặc thay thế, ghi rõ “không có”.
8. **Kiểm tra:** Ghi kết quả build, test và kiểm tra giao diện đã thực sự chạy.



=== bản full 

Hãy lập báo cáo bug bằng tiếng Việt theo cấu trúc dưới đây. So sánh commit [BUG_COMMIT] với commit cha trực tiếp [BUG_COMMIT]^.
1. Luồng khởi chạy
   Liệt kê ngắn gọn các class theo thứ tự từ lúc ứng dụng bắt đầu đến class xử lý thay đổi. Không giải thích chi tiết.
2. Luồng thay đổi
   Tóm tắt thứ tự xử lý từ điểm bắt đầu tính năng đến kết quả cuối cùng.
3. Bảng so sánh
   Dùng hai cột Luồng cũ và Luồng mới. Mỗi bước đặt trên một dòng riêng. Giữ các bước giống nhau ở dạng chữ thường; in nghiêng phần thay đổi ở cột Luồng mới.
4. Thống kê dòng thay đổi
   Nêu rõ mốc so sánh. Ghi tổng số dòng thêm (+), dòng xóa (-), tổng dòng thay đổi (dòng thêm + dòng xóa), và số liệu theo từng file. Không tính dòng ngữ cảnh.
5. Bảng tổng hợp
   Dùng các cột File, method thay đổi/thêm/xóa, mục đích tóm tắt.
6. Chi tiết từng cụm
   Sắp xếp theo luồng tính năng. Với mỗi cụm, ghi rõ file, method hoặc type, và số dòng trong phiên bản sau thay đổi. Dùng một khối diff riêng cho từng cụm, có dòng thêm (+), dòng xóa (-) và dòng ngữ cảnh.
Yêu cầu bắt buộc cho mục 6:
- Bao quát toàn bộ thay đổi trong diff ở tất cả các file; không chỉ đưa ví dụ hoặc đoạn tiêu biểu.
- Đưa từng dòng thêm và dòng xóa vào cụm phù hợp, mỗi dòng đúng một lần. Không bỏ sót code, comment, dấu ngoặc hoặc dòng trống thuộc diff.
- Chia diff thành các cụm ngắn để dễ review; không gộp toàn bộ unified diff thành một khối duy nhất.
- Với method mới, đưa đầy đủ phần code được thêm. Với method đã sửa, đưa đầy đủ các hunk thay đổi của method.
- Không dùng dấu ba chấm, placeholder, mã giả hoặc lời tóm tắt thay cho code.
- Không tách code cũ và mới thành hai khối riêng. Dùng dấu trừ (-) cho dòng bị xóa, dấu cộng (+) cho dòng được thêm, và dấu cách đầu dòng cho ngữ cảnh.
- Trước khi hoàn tất, đối chiếu số dòng thêm và xóa xuất hiện trong tất cả khối diff của mục 6 với diff gốc. Chỉ tính dòng có dấu cộng hoặc trừ; không tính ngữ cảnh và header.
- Tổng số dòng trong mục 6 phải khớp số liệu mục 4 theo từng file và toàn bộ commit. Nếu chưa khớp, tìm và sửa phần thiếu hoặc bị lặp. Không tuyên bố mục 6 đầy đủ trước khi đối chiếu xong.
7. Tác động và giới hạn
   Nêu state, tài nguyên hoặc luồng dùng chung bị ảnh hưởng; ghi rõ điều chưa được xác minh. Nếu không có nội dung bị xóa hoặc thay thế, ghi rõ “không có”.
8. Kiểm tra
   Chỉ ghi kết quả build, test và kiểm tra giao diện đã thực sự chạy. Nêu rõ phần nào chưa chạy hoặc chưa xác minh.
Nếu nội dung vượt giới hạn một câu trả lời, chia thành các phần có đánh số liên tục và tiếp tục cho đến khi toàn bộ báo cáo, đặc biệt là mục 6, đầy đủ. Không rút gọn mục 6 để vừa trong một câu trả lời.