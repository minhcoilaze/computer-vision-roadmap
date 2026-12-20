# Computer Vision Roadmap

[Mở trang học trên GitHub Pages](https://minhcoilaze.github.io/computer-vision-roadmap/) · [Xem mã nguồn trên GitHub](https://github.com/minhcoilaze/computer-vision-roadmap)

Lộ trình tự học bằng tiếng Việt dành cho người đã biết Python cơ bản và muốn ứng tuyển **Computer Vision Intern hoặc Fresher**. Bản HTML trong thư mục này gồm 8 giai đoạn, 32 tuần và 304 nhiệm vụ. Với lịch học 12 giờ mỗi tuần, tổng thời gian dự kiến là 384 giờ.

## Mục tiêu

Bạn sẽ thực hành từ xử lý ảnh bằng NumPy và OpenCV đến huấn luyện mô hình bằng PyTorch, phân tích video và triển khai dịch vụ nhận diện. Qua lộ trình này, bạn sẽ hoàn thiện ba dự án cho hồ sơ ứng tuyển.

- **Kiểm tra bề mặt** — phát hiện vùng lỗi và so sánh các phương pháp xử lý ảnh.
- **Phân loại ảnh** — so sánh mô hình học máy, CNN tự xây dựng và mô hình đã huấn luyện trước.
- **Đếm lượt người qua vạch** — phát hiện và theo dõi người trong video, đo hiệu năng rồi đóng gói dịch vụ bằng FastAPI và Docker.

## Cách dùng

1. Mở trang học và chọn **Bắt đầu từ đâu?** để xem kiến thức cần chuẩn bị. Chọn một giai đoạn trong mục lục hoặc nhấn **Học tiếp** để đến tuần đầu tiên chưa hoàn thành.
2. Trong mỗi tuần, đánh dấu từng bước ở ba nhóm **Học**, **Thực hành** và **Đạt khi**. Cuối mỗi tuần có câu hỏi tự kiểm tra và liên kết tài liệu.
3. Khi đạt yêu cầu, tích **Hoàn thành tuần**. Ô này độc lập với các nhiệm vụ nhỏ và quyết định số tuần đã hoàn thành, kết quả lọc và vị trí **Học tiếp**.
4. Chọn **Chưa hoàn thành** để ẩn các tuần đã xong. Dùng **In / PDF** để in hoặc lưu toàn bộ lộ trình.

### Sao lưu và khôi phục tiến độ

Tiến độ được lưu trong trình duyệt nếu trình duyệt cho phép. Trang GitHub Pages, địa chỉ localhost và tệp HTML mở trực tiếp có thể có tiến độ riêng. Trước khi đổi máy, trình duyệt hoặc địa chỉ truy cập, hãy chọn **Sao lưu cả tuần và nhiệm vụ** ở phần hướng dẫn phía trên tuần 1.

| Lựa chọn | Tệp tải về | Khi nhập lại |
| --- | --- | --- |
| **Sao lưu** | `tien-do-cv.json` | Cập nhật trạng thái 32 tuần, giữ nguyên dấu tích nhiệm vụ hiện có |
| **Sao lưu cả tuần và nhiệm vụ** | `tien-do-cv-day-du.json` | Khôi phục cả trạng thái tuần và nhiệm vụ |

Để khôi phục, mở trang tại nơi bạn muốn tiếp tục học, chọn **Nhập tiến độ**, chọn tệp JSON rồi đọc thông báo trước khi xác nhận. Giữ bản sao lưu cá nhân ngoài thư mục mã nguồn.

## Xem bản cục bộ

Mở trực tiếp [index.html](index.html) trong trình duyệt. Nếu có Python trên Windows, bạn cũng có thể khởi động máy chủ cục bộ bằng lệnh sau trong PowerShell tại thư mục dự án.

```powershell
py -3 -m http.server 8000 --bind 127.0.0.1
```

Truy cập [http://127.0.0.1:8000/](http://127.0.0.1:8000/). Nhấn `Ctrl+C` trong PowerShell để dừng máy chủ.

## Cách cập nhật roadmap

1. Sửa nội dung, giao diện hoặc JavaScript trong [index.html](index.html). Mỗi tuần nằm trong một thẻ `article` có mã từ `w1` đến `w32`.
2. Giữ nguyên thứ tự tuần và mã của các nhiệm vụ hiện có. Tiến độ tuần dùng khóa `cv-roadmap-32-v1` với 32 giá trị đúng/sai theo thứ tự. Tiến độ nhiệm vụ dùng khóa `cv-roadmap-tasks-v1` với danh sách mã đã tích. Khi thêm nhiệm vụ, dùng mã mới và cập nhật tổng số trong tuần.
3. Đồng bộ thay đổi sang [Roadmap-CV.html](Roadmap-CV.html) để hai bản HTML giống nhau. [Roadmap-CV.md](Roadmap-CV.md) là bản đọc riêng, cần cập nhật thủ công khi nội dung học thay đổi.
4. Kiểm tra cả hai bản trên màn hình máy tính và điện thoại. Dùng dữ liệu giả trên một cổng thử nghiệm riêng để thử đánh dấu, tải lại trang, lọc, học tiếp, nhập và xuất cả hai loại bản sao lưu.

Thay đổi cục bộ chỉ xuất hiện trên GitHub Pages sau khi bạn cập nhật nhánh dùng để xuất bản và GitHub triển khai thành công.
