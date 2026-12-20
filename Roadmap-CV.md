# Computer Vision Engineer · 32 tuần thực hành · 384 giờ

Lộ trình ứng tuyển Intern và Fresher theo hướng xử lý ảnh, phân tích video và triển khai mô hình. Lịch mẫu dành cho người đã biết Python cơ bản, học 12 giờ mỗi tuần.

**Mốc gợi ý** — Tuần 8 hoàn thành dự án OpenCV · Tuần 15 ứng tuyển Intern · Tuần 24 ứng tuyển Fresher · Tuần 32 hoàn thiện hồ sơ.

## Bắt đầu từ đâu?

**Nếu chưa học Python** — Dành thêm 2–4 tuần trước tuần 1. Tuần đầu luyện biến, vòng lặp, hàm, list và dict. Tiếp theo đọc CSV, dùng pathlib, bắt lỗi và viết lớp đơn giản. Tự tạo chương trình liệt kê ảnh theo thư mục, đếm theo đuôi tệp và ghi báo cáo CSV. Khi làm được mà không chép lời giải, bắt đầu lịch chính.

**Nếu đã có nền tảng** — Thử bài cuối mỗi chặng trước. Chỉ bỏ qua phần bạn có thể tự làm lại, có kết quả kiểm tra và giải thích được câu hỏi phỏng vấn. Nếu đã train YOLO, vẫn nên thử tuần 16 và 19 về chất lượng nhãn và chọn ngưỡng.

**Chia 12 giờ mỗi tuần** — Hai buổi 90 phút học lý thuyết và đọc tài liệu tiếng Anh. Hai buổi 2 giờ viết code. Cuối tuần dành 3 giờ cho thí nghiệm và 2 giờ để kiểm thử, cập nhật README, luyện phỏng vấn hoặc nộp hồ sơ. Nếu học 8 giờ/tuần, dành khoảng 48 tuần. Với 16 giờ/tuần, dự trù 24 tuần.

**Buổi đầu tiên · 90 phút** — Dành 15 phút tạo repo và môi trường, 20 phút đọc một ảnh và in shape, dtype, 35 phút mở rộng cho cả thư mục, 20 phút thử tệp hỏng và viết lệnh chạy. Commit đầu tiên nên chứa mã và README. Loại venv, dữ liệu riêng và weights lớn khỏi Git.

**Thiết bị** — Mục tiêu ban đầu là máy có khoảng 8 GB RAM, dùng CPU để xử lý ảnh và kiểm thử. Khi cần train, có thể dùng GPU đám mây nếu sẵn có và dữ liệu được phép tải lên. Máy yếu thì giảm số mẫu, batch và số epoch, ghi rõ giới hạn. Không cần mua thiết bị Edge cho 32 tuần này.

## Ba dự án trong hồ sơ

**01 · surface-inspector  /  Tuần 4–8** — Đầu vào là ảnh bìa, đầu ra là vùng lỗi và quyết định đạt hoặc lỗi. So sánh hai cách đặt ngưỡng, nêu tình huống báo nhầm và bỏ sót. Công bố đây là mô phỏng có kiểm soát. Không suy rộng kết quả sang dây chuyền nhà máy.

**02 · image-classifier  /  Tuần 9–14** — Dùng một tập chia nhất quán để so HOG + SVM, CNN nhỏ và transfer learning. Báo macro F1, thời gian và giới hạn của phép so sánh với mô hình đã tiền huấn luyện. Giữ cấu hình, checkpoint và ví dụ lỗi.

**03 · people-counter  /  Tuần 15–31** — Bản đầu phát hiện người, bản tiếp theo đếm lượt theo chiều, bản cuối có dịch vụ và thử lỗi. Penn-Fudan dùng cho ảnh, MOT17 dùng cho video. Đo riêng từng miền dữ liệu. Không suy từ mAP ảnh sang độ chính xác đếm. Mã track chỉ có ý nghĩa trong video, không dùng nhận dạng danh tính.

**Mẫu README dùng chung** — Bài toán và giới hạn → nguồn dữ liệu, quyền sử dụng và cách chia → cài đặt → lệnh train, đánh giá và demo → bảng kết quả → ví dụ lỗi → việc sẽ sửa. Giữ mã trong src/, test trong tests/, cấu hình trong configs/ và báo cáo trong reports/. Chỉ đăng dữ liệu, ảnh và weights nếu có quyền.

**Nhật ký mỗi thí nghiệm** — Ghi ngày, mã commit, phiên bản dữ liệu, seed, cấu hình, phần cứng, thời lượng, chỉ số validation, thay đổi duy nhất và quyết định tiếp theo. Đặt tên rõ cho tập test. Nếu dùng test để điều chỉnh mô hình, cần một tập giữ lại mới để đánh giá cuối.

## Ứng tuyển song song

**Tuần 8 · Đọc tin tuyển dụng** — Lưu khoảng 5 mô tả phù hợp địa điểm và trình độ. Kiểm tra điều kiện sinh viên, thời gian làm việc, ngoại ngữ và yêu cầu C++ trước khi chọn. Lập bảng gồm vị trí, yêu cầu, bằng chứng, phần còn thiếu, hạn nộp và trạng thái.

**Tuần 15 · Thử sức Intern** — Sẵn sàng khi tự chạy lại hai dự án, xử lý ảnh bằng NumPy, viết vòng lặp PyTorch và giải thích cách tránh rò rỉ dữ liệu. Có thể nộp sớm hơn nếu đã đáp ứng mô tả. Với công việc yêu cầu detection, thêm demo tuần 20.

**Tuần 24 · Nhắm Fresher** — Tự chuyển định dạng nhãn, fine-tune detector, chọn ngưỡng từ validation và giải thích một lỗi tracking trên video. Từ đây có thể gửi 3–5 hồ sơ phù hợp mỗi tuần nếu có vị trí, đồng thời tiếp tục học triển khai.

**Khi viết CV** — Dùng cấu trúc hành động, dữ liệu, phép đo và kết quả. Ví dụ điền số thật vào câu “Trên [số] đoạn video, tôi thay [phương pháp A] bằng [B], đưa sai số đếm từ [x] xuống [y] tại [FPS] trên [thiết bị].” Nếu không cải thiện, trình bày kết luận đo được.

**Mỗi hai tuần** — Nếu ít được gọi, rà điều kiện bắt buộc, độ rõ của CV và khả năng mở demo. Nếu vướng vòng kỹ thuật, ghi lại câu hỏi, bổ sung một bài test hoặc thí nghiệm rồi trả lời lại bằng lời của mình. Mốc tuần là gợi ý, không bảo đảm được tuyển.

## 01 · Python, dữ liệu và toán (tuần 01–04)

Viết công cụ kiểm tra dữ liệu ảnh và giải thích được từng phép biến đổi.

### Tuần 01 · Môi trường và Git

**Học** — Hàm, vòng lặp, list, dict, pathlib, xử lý ngoại lệ. Học terminal qua các lệnh xem thư mục, tìm tệp, chuyển hướng đầu ra và đọc log.

**Thực hành** — Tạo thư mục dự án, môi trường venv, .gitignore và nhánh Git. Cài NumPy, OpenCV, pytest. Viết inspect_images.py nhận đường dẫn từ dòng lệnh, báo số ảnh đọc được, ảnh hỏng và kích thước.

- [ ] **Đạt khi** — Thử thư mục rỗng, 10 ảnh tốt và một tệp giả ảnh. Lưu lệnh chạy, phiên bản Python và thư viện vào README. Tạo lại môi trường và chạy được từ đầu.

**Tự phỏng vấn** — Vì sao cần cô lập thư viện theo dự án?

[Python Tutorial](https://docs.python.org/3/tutorial/) · [Pro Git · Ch. 1–3](https://git-scm.com/book/en/v2) · [pytest · Get started](https://docs.pytest.org/en/stable/getting-started.html)

### Tuần 02 · NumPy và biểu diễn ảnh

**Học** — Shape, dtype, trục HWC và CHW, slicing, broadcasting, bộ nhớ, RGB và BGR. Ôn độ phức tạp của vòng lặp.

**Thực hành** — Cắt vùng quan tâm, đổi màu, chuẩn hóa về [0, 1], tạo ảnh xám bằng NumPy. So sánh vòng lặp và phép toán vector trên cùng 20 ảnh.

- [ ] **Đạt khi** — Kiểm tra kích thước, thứ tự kênh và miền giá trị bằng pytest. Ghi thời gian trung vị và giải thích một lỗi tràn số uint8.

**Tự phỏng vấn** — Tại sao cộng độ sáng có thể khiến pixel tối đi?

[NumPy căn bản](https://numpy.org/doc/stable/user/absolute_beginners.html) · [OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) · [pytest · Get started](https://docs.pytest.org/en/stable/getting-started.html)

### Tuần 03 · Đại số và hình học ảnh

**Học** — Vector, tích vô hướng, chuẩn, nhân ma trận và tọa độ đồng nhất. Nắm trực giác trị riêng, PCA và SVD qua ví dụ nén ảnh.

**Thực hành** — Tự viết phép dịch, co giãn và xoay các góc của một hình chữ nhật bằng ma trận 3×3. Vẽ kết quả lên ảnh và đối chiếu với OpenCV.

- [ ] **Đạt khi** — Áp dụng ma trận nghịch đảo để khôi phục tọa độ gốc. Viết kiểm thử sai số trên điểm thực trước khi làm tròn và giải thích thứ tự nhân ma trận.

**Tự phỏng vấn** — Đổi thứ tự xoay và dịch ảnh sẽ ảnh hưởng gì?

[3Blue1Brown · Đại số](https://www.3blue1brown.com/topics/linear-algebra) · [OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) · [Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html)

### Tuần 04 · Xác suất và cách chia dữ liệu

**Học** — Kỳ vọng, phương sai, xác suất có điều kiện, mất cân bằng lớp, precision, recall, F1. Phân biệt train, validation và test.

**Thực hành** — Lên kịch bản chụp các tấm bìa có hoặc không có vết mực. Tạo CSV gồm đường dẫn, mã tấm, buổi chụp và nhãn. Chia nhóm theo vật thể trước khi tăng cường dữ liệu.

- [ ] **Đạt khi** — Tự tính confusion matrix, precision và recall trên 10 dự đoán. Đối chiếu thư viện và viết kiểm tra để một mã tấm chỉ nằm trong một tập.

**Tự phỏng vấn** — Vì sao chia ngẫu nhiên các ảnh gần giống nhau làm kết quả quá lạc quan?

[scikit-learn · Lỗi thường gặp](https://scikit-learn.org/stable/common_pitfalls.html) · [scikit-learn · Đánh giá](https://scikit-learn.org/stable/modules/model_evaluation.html)

## 02 · Xử lý ảnh và hình học (tuần 05–08)

Tìm lỗi bề mặt trong ảnh chụp có kiểm soát bằng OpenCV.

### Tuần 05 · Tự viết bộ lọc ảnh

**Học** — Tích chập, tương quan chéo, kernel, stride, padding và trực giác miền tần số. Tìm hiểu histogram, Gaussian, Sobel, Laplacian.

**Thực hành** — Dùng NumPy viết bộ lọc 3×3, làm mờ Gaussian và phát hiện biên Sobel. Thử kernel bất đối xứng, sau đó đối chiếu OpenCV với cùng cách xử lý biên.

- [ ] **Đạt khi** — Tạo lưới ảnh trước và sau lọc. Kiểm tra trên ảnh hằng và ảnh có một điểm sáng. Giải thích dấu của gradient và sai khác tại biên.

**Tự phỏng vấn** — Khi nào tích chập và tương quan chéo cho cùng kết quả?

[Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html) · [OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) · [NumPy căn bản](https://numpy.org/doc/stable/user/absolute_beginners.html)

### Tuần 06 · Tách vết lỗi khỏi nền

**Học** — Ảnh xám, HSV, Lab, cân bằng histogram, ngưỡng cố định, Otsu, ngưỡng thích nghi, co và giãn, opening và closing.

**Thực hành** — Chụp khoảng 60 ảnh từ ít nhất 20 tấm bìa độc lập, đủ cả hai nhãn ở mỗi tập. Thử Otsu và ngưỡng thích nghi trên vùng cần kiểm tra. Lọc nhiễu theo diện tích thành phần liên thông.

- [ ] **Đạt khi** — Xuất ảnh phủ vùng lỗi và CSV có mã ảnh, số vùng, diện tích lớn nhất và dự đoán. So sánh hai phương pháp trên validation trong hai điều kiện sáng.

**Tự phỏng vấn** — Opening có thể xóa mất loại lỗi nào?

[OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) · [OpenCV Tutorials](https://docs.opencv.org/4.x/d9/df8/tutorial_root.html)

### Tuần 07 · Căn chỉnh ảnh bằng đặc trưng

**Học** — Điểm góc, SIFT và ORB, ghép cặp đặc trưng, homography và RANSAC. Phân biệt biến đổi affine với phối cảnh.

**Thực hành** — Chụp một bìa in có họa tiết từ ba góc. Ghép đặc trưng ORB, loại cặp sai bằng RANSAC, đưa ảnh về mặt phẳng chuẩn. Thử lại trên bìa trơn của dự án.

- [ ] **Đạt khi** — Lưu ảnh ghép điểm, số cặp khớp hợp lệ và một ca thất bại. Với bìa ít họa tiết, thử dùng bốn góc hoặc cố định camera, ghi rõ lựa chọn.

**Tự phỏng vấn** — Vì sao phép biến đổi này hoạt động tốt với mặt phẳng?

[Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html) · [OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)

### Tuần 08 · Dự án 1 · Kiểm tra bề mặt

**Học** — Chọn ngưỡng theo chi phí bỏ sót và báo nhầm. Tách thời gian đọc ảnh khỏi thời gian xử lý. Hiểu giới hạn của tập mẫu nhỏ.

**Thực hành** — Khóa cấu hình trên validation, chạy một lần trên test. Đóng gói chương trình nhận thư mục ảnh và file cấu hình, xuất ảnh minh họa cùng báo cáo.

- [ ] **Đạt khi** — README có lệnh chạy, số mẫu từng tập, F1, recall lớp lỗi, thời gian mỗi ảnh và phân tích các ca sai. Nếu chưa thấy lỗi, thử riêng một ảnh thiếu sáng và ghi nhận giới hạn.

**Tự phỏng vấn** — Khi nào bạn chọn phương pháp cổ điển thay cho mạng học sâu?

[scikit-learn · Đánh giá](https://scikit-learn.org/stable/modules/model_evaluation.html) · [pytest · Get started](https://docs.pytest.org/en/stable/getting-started.html) · [Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html)

## 03 · Học máy và PyTorch (tuần 09–12)

Tự xây vòng lặp huấn luyện có thể chạy lại và tìm nguyên nhân mô hình học kém.

### Tuần 09 · Từ đặc trưng đến mô hình học máy

**Học** — HOG, SVM tuyến tính, logistic regression, chuẩn hóa, regularization và mô hình mốc để so sánh.

**Thực hành** — Tải CIFAR-10 qua torchvision. Chia phần train thành train và validation theo tỷ lệ lớp với seed cố định. Chọn tập con cân bằng nếu máy yếu. Dùng HOG và LinearSVC để phân loại.

- [ ] **Đạt khi** — Lưu danh sách mẫu và điểm macro F1 trên validation. Chỉ fit các phép chuẩn hóa trên train. Giữ nguyên cách chia khi chuyển sang CNN.

**Tự phỏng vấn** — Một mô hình luôn đoán lớp phổ biến có thể đạt accuracy cao đến đâu?

[PyTorch · CIFAR-10](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html) · [scikit-learn · Lỗi thường gặp](https://scikit-learn.org/stable/common_pitfalls.html) · [Stanford CS231n](https://cs231n.github.io/)

### Tuần 10 · Đạo hàm và lan truyền ngược

**Học** — Đạo hàm riêng, gradient, quy tắc dây chuyền, softmax, cross-entropy, SGD, momentum và learning rate.

**Thực hành** — Dùng NumPy huấn luyện bộ phân loại tuyến tính trên hai lớp. Tự tính gradient của một trọng số, sau đó kiểm chứng bằng sai phân hữu hạn và autograd.

- [ ] **Đạt khi** — Vẽ loss theo số bước cho ba learning rate. Báo sai số gradient và chỉ ra một ví dụ cập nhật quá mạnh.

**Tự phỏng vấn** — Tại sao tăng learning rate đôi khi làm loss tăng?

[3Blue1Brown · Mạng nơ-ron](https://www.3blue1brown.com/topics/neural-networks) · [Stanford CS231n](https://cs231n.github.io/) · [PyTorch · Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html)

### Tuần 11 · Tự viết vòng lặp PyTorch

**Học** — Tensor, device, dtype, Dataset, DataLoader, nn.Module, forward, backward, optimizer, train và eval.

**Thực hành** — Viết train.py và evaluate.py. Huấn luyện mạng nhỏ trên 32 mẫu, tắt augmentation để kiểm tra liệu mô hình có học thuộc được tập này. Lưu weights, optimizer, epoch và cấu hình.

- [ ] **Đạt khi** — Tải lại checkpoint để suy luận cùng một batch trong chế độ eval và đối chiếu đầu ra. Nếu loss đứng yên, kiểm tra nhãn, gradient, optimizer và dữ liệu đầu vào.

**Tự phỏng vấn** — model.eval() và torch.no_grad() khác nhau thế nào?

[PyTorch · Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html) · [PyTorch · CIFAR-10](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html)

### Tuần 12 · CNN đầu tiên

**Học** — Kênh, kích thước đầu ra, receptive field, pooling, BatchNorm, ReLU, dropout và weight decay.

**Thực hành** — Xây CNN nhỏ cho CIFAR-10. Ghi kích thước tensor qua từng tầng. Huấn luyện với tập chia tuần 9, ghi train loss, validation loss và macro F1 mỗi epoch.

- [ ] **Đạt khi** — Vẽ đường học, chọn checkpoint bằng validation và so sánh với HOG trên cùng số mẫu. Chỉ ra dấu hiệu overfit hoặc underfit từ đường học.

**Tự phỏng vấn** — Tăng padding và stride ảnh hưởng kích thước đầu ra ra sao?

[Stanford CS231n](https://cs231n.github.io/) · [PyTorch · CIFAR-10](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html)

## 04 · Phân loại và chuẩn bị nhãn (tuần 13–16)

Hoàn thiện dự án phân loại, bắt đầu ứng tuyển và chuẩn bị dữ liệu phát hiện người.

### Tuần 13 · Transfer learning có kiểm soát

**Học** — ResNet, kết nối tắt, MobileNet, trọng số tiền huấn luyện, đóng băng tầng và fine-tuning. Đọc về patch và attention của ViT để so sánh.

**Thực hành** — Thay tầng cuối của ResNet-18 hoặc MobileNet. Dùng chuẩn hóa và kích thước đầu vào phù hợp với weights. So sánh chỉ học đầu phân loại với mở thêm block cuối.

- [ ] **Đạt khi** — Ghi số tham số được cập nhật, thời gian và macro F1. Tách biệt ảnh hưởng của đổi kích thước đầu vào khi so với CNN tuần 12.

**Tự phỏng vấn** — Khi nào bạn mở thêm tầng để huấn luyện?

[PyTorch · Transfer learning](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) · [TorchVision · Models](https://docs.pytorch.org/vision/stable/models.html) · [Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html)

### Tuần 14 · Dự án 2 · Phân loại ảnh

**Học** — Augmentation an toàn cho nhãn, early stopping, confusion matrix, recall từng lớp và phân tích cặp lớp dễ nhầm.

**Thực hành** — Thử thay đổi một yếu tố như lật ngang hoặc random crop. Khóa mô hình tốt nhất theo validation rồi đánh giá trên test CIFAR-10. Viết predict.py cho ảnh ngoài tập.

- [ ] **Đạt khi** — Lập bảng thí nghiệm, báo macro F1 và accuracy trên test, trình bày ba dự đoán sai. Viết README tiếng Anh ngắn và chuẩn bị demo hai phút.

**Tự phỏng vấn** — Nếu accuracy tăng nhưng macro F1 giảm, bạn sẽ kiểm tra điều gì?

[PyTorch · CIFAR-10](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html) · [scikit-learn · Đánh giá](https://scikit-learn.org/stable/modules/model_evaluation.html) · [scikit-learn · Lỗi thường gặp](https://scikit-learn.org/stable/common_pitfalls.html)

### Tuần 15 · Hồ sơ Intern và dữ liệu phát hiện

**Học** — Đọc yêu cầu công việc, tách kỹ năng bắt buộc và điểm cộng. Học bounding box, định dạng xyxy, xywh, YOLO chuẩn hóa và COCO.

**Thực hành** — Ghim hai dự án trên GitHub khi đã kiểm tra quyền dữ liệu. Soạn CV một trang. Tải Penn-Fudan theo hướng dẫn TorchVision, chuyển mask từng người thành hộp và nhãn YOLO.

- [ ] **Đạt khi** — Chuyển nhãn đi và về với sai số tối đa một pixel, vẽ lại 20 ảnh. Nếu tự chạy và giải thích được hai dự án, gửi hồ sơ tới các vị trí Intern phù hợp.

**Tự phỏng vấn** — Điểm khác nhau giữa tọa độ góc và tọa độ tâm là gì?

[TorchVision · Penn-Fudan](https://pytorch.org/tutorials/intermediate/torchvision_tutorial.html) · [Ultralytics · Detection](https://docs.ultralytics.com/tasks/detect/)

### Tuần 16 · Kiểm định nhãn và phiên bản dữ liệu

**Học** — Trùng lặp, thiếu nhãn, vùng bị che, ảnh âm tính, nguồn dữ liệu, giấy phép và tăng cường ảnh kèm hộp.

**Thực hành** — Tạo manifest có mã ảnh, nguồn, nhóm cảnh và tập chia cho Penn-Fudan. Tách các khung cảnh gần trùng vào cùng nhóm. Viết script phát hiện hộp rỗng, vượt biên hoặc sai lớp.

- [ ] **Đạt khi** — Tạo báo cáo số ảnh, số người, phân bố kích thước hộp theo tập. Kiểm thử bằng ba nhãn hỏng tự tạo và kiểm tra phép lật ngang cả ảnh lẫn hộp.

**Tự phỏng vấn** — Nếu ảnh có người nhưng thiếu nhãn thì mô hình học được gì?

[TorchVision · Penn-Fudan](https://pytorch.org/tutorials/intermediate/torchvision_tutorial.html) · [Ultralytics · Detection](https://docs.ultralytics.com/tasks/detect/) · [scikit-learn · Lỗi thường gặp](https://scikit-learn.org/stable/common_pitfalls.html)

## 05 · Phát hiện đối tượng (tuần 17–20)

Tinh chỉnh YOLO, đo hiệu quả và chọn ngưỡng phù hợp với chi phí bỏ sót.

### Tuần 17 · IoU, NMS và phát hiện người

**Học** — So sánh cách hoạt động của Faster R-CNN, YOLO và DETR. Phân biệt điểm tin cậy, IoU ghép dự đoán với nhãn và IoU dùng khi loại hộp trùng.

**Thực hành** — Tự viết IoU, NMS bằng NumPy, thử các hộp trùng hoàn toàn, tách rời và lồng nhau. Chạy YOLO bản nhỏ có sẵn, chỉ giữ lớp người, trên validation.

- [ ] **Đạt khi** — Có kiểm thử cho IoU và NMS cùng kết quả mốc trước fine-tuning. Ghi rõ cách quy đổi mã lớp người giữa hai bộ nhãn.

**Tự phỏng vấn** — Khi hai người đứng sát nhau, NMS có thể làm mất dự đoán nào?

[Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html) · [Ultralytics · Detection](https://docs.ultralytics.com/tasks/detect/)

### Tuần 18 · Tinh chỉnh detector

**Học** — Kích thước ảnh, batch, learning rate, warm-up, mixed precision và giới hạn bộ nhớ. So sánh một lần chạy gốc và một lần cải tiến.

**Thực hành** — Kiểm tra nhanh trên vài ảnh trước khi train. Fine-tune YOLO một lớp với seed và cấu hình đã ghi. Chỉ thay một tham số, ví dụ kích thước đầu vào.

- [ ] **Đạt khi** — Lưu weights, phiên bản dữ liệu, log, thời gian, mAP50 và mAP50–95 của mỗi lần chạy trên validation. Ghi cả lần chạy không cải thiện.

**Tự phỏng vấn** — Khi GPU hết bộ nhớ, bạn sẽ thay đổi gì trước?

[Ultralytics · Detection](https://docs.ultralytics.com/tasks/detect/) · [TorchVision · Penn-Fudan](https://pytorch.org/tutorials/intermediate/torchvision_tutorial.html)

### Tuần 19 · Chọn ngưỡng theo chi phí lỗi

**Học** — Precision–recall, AP, FN là bỏ sót và FP là báo nhầm. Phân biệt lỗi định vị, hộp trùng và lỗi bỏ sót.

**Thực hành** — Giả sử bỏ sót đắt gấp ba lần báo nhầm. Trên validation, quét ngưỡng tin cậy từ 0,1 đến 0,9 và giảm 3 × FN + FP với ghép một-một ở IoU 0,5. Thử lại khi hai loại lỗi có giá bằng nhau.

- [ ] **Đạt khi** — Vẽ đường precision–recall, ghi ngưỡng chọn và lý do. Báo thêm kết quả trên ảnh mờ, thiếu sáng hoặc bị che, tách khỏi số liệu ảnh gốc.

**Tự phỏng vấn** — Tại sao cùng một mô hình lại cần hai ngưỡng cho hai mục tiêu khác nhau?

[scikit-learn · Đánh giá](https://scikit-learn.org/stable/modules/model_evaluation.html) · [Ultralytics · Detection](https://docs.ultralytics.com/tasks/detect/)

### Tuần 20 · Dự án 3 · Phát hiện người

**Học** — Phân biệt mAP trên dải ngưỡng với precision và recall tại ngưỡng vận hành. Đọc kết quả theo kích thước vật thể.

**Thực hành** — Chốt cấu hình, chạy test một lần, lưu kết quả và tạo demo nhận một ảnh. Ghi rõ giới hạn của bộ ảnh nhỏ, quyền sử dụng và bối cảnh dễ bỏ sót.

- [ ] **Đạt khi** — Viết thẻ mô hình có dữ liệu, cách huấn luyện, mAP50–95, precision, recall và ví dụ lỗi. Trình bày dự án trong ba phút và cập nhật CV bằng số liệu đã đo.

**Tự phỏng vấn** — Bạn chứng minh việc fine-tune có ích bằng phép so sánh nào?

[Ultralytics · Detection](https://docs.ultralytics.com/tasks/detect/) · [scikit-learn · Đánh giá](https://scikit-learn.org/stable/modules/model_evaluation.html)

## 06 · Phân đoạn và theo dõi (tuần 21–24)

Tạo mặt nạ từng người và đếm lượt qua vạch mà không đếm trùng.

### Tuần 21 · Phân đoạn từng đối tượng

**Học** — Phân biệt phân đoạn ngữ nghĩa và phân đoạn từng cá thể. Đọc U-Net, Mask R-CNN và SAM. Học Dice, mask IoU và ảnh hưởng của đường biên.

**Thực hành** — Tận dụng mask Penn-Fudan và tập chia cũ. Chạy Mask R-CNN có sẵn, ghép các mask người thành mask nhị phân để đánh giá vùng người. Nếu đủ GPU, fine-tune phần dự đoán mask.

- [ ] **Đạt khi** — So sánh IoU vùng người với cách tô kín hộp detector trên cùng validation. Minh họa ba ảnh giao nhau hoặc khó tách và ghi rõ đây là điểm theo vùng, không phải AP từng cá thể.

**Tự phỏng vấn** — Khi nào chỉ bounding box là chưa đủ?

[TorchVision · Penn-Fudan](https://pytorch.org/tutorials/intermediate/torchvision_tutorial.html) · [Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html)

### Tuần 22 · Từ ảnh sang video

**Học** — Đọc FPS, frame index và timestamp. Học optical flow Lucas–Kanade, Kalman, ghép cặp và vòng đời của một track.

**Thực hành** — Chọn hai chuỗi khác cảnh trong phần train của MOT17 có nhãn, mỗi chuỗi chỉ lấy một phiên bản. Dùng một chuỗi để chỉnh, giữ chuỗi kia để đánh giá. Chạy detector và nối hộp bằng IoU làm mốc.

- [ ] **Đạt khi** — Xuất tệp theo khung hình có ID tạm thời, hộp và điểm. Kiểm tra tỉ lệ tọa độ sau resize. Lưu đoạn có che khuất và mô tả vì sao ID đổi.

**Tự phỏng vấn** — Vì sao không thể cộng số người phát hiện ở từng khung hình để đếm lượt?

[MOTChallenge · MOT17](https://motchallenge.net/data/MOT17/) · [OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)

### Tuần 23 · ByteTrack và đếm qua vạch

**Học** — So sánh SORT, DeepSORT và ByteTrack. Học track bị mất, đổi ID, vùng đệm và hướng cắt vạch.

**Thực hành** — Dùng cùng detector để thay bộ ghép IoU bằng ByteTrack. Theo dõi điểm giữa cạnh đáy hộp qua hai phía vạch. Chỉ tính khi đổi phía rõ ràng, có quy tắc riêng cho quay đầu.

- [ ] **Đạt khi** — Tự gán nhãn lượt qua vạch trên đoạn phát triển. Kiểm thử đứng sát vạch, đi ngược và biến mất ngắn. Lưu thời điểm, hướng và mã lượt vào CSV.

**Tự phỏng vấn** — Nếu một người dừng ngay trên vạch, cách nào hạn chế đếm lặp?

[Ultralytics · Tracking](https://docs.ultralytics.com/modes/track/) · [MOTChallenge · MOT17](https://motchallenge.net/data/MOT17/)

### Tuần 24 · Đánh giá video và nộp Fresher

**Học** — IDF1, số lần đổi ID, tốc độ xử lý và sai số đếm. Phân biệt chất lượng bám đối tượng với độ chính xác của số lượt.

**Thực hành** — Chốt tham số, đánh dấu lượt thực ở chuỗi giữ lại trước khi xem dự đoán. Đánh giá hai cách theo dõi trên cùng đoạn. Nếu dùng TrackEval, tuân theo quy ước lớp và vùng bỏ qua của MOT.

- [ ] **Đạt khi** — Báo chênh lệch số lượt theo chiều, FPS và ba tình huống sai. Ghi IDF1 nếu đã đối chiếu với nhãn ID. Quay demo ngắn được phép chia sẻ hoặc dựng cảnh mô phỏng. Bắt đầu nộp Fresher phù hợp.

**Tự phỏng vấn** — Vì sao tổng lượt đúng vẫn có thể che giấu cả bỏ sót và đếm trùng?

[TrackEval](https://github.com/JonathonLuiten/TrackEval) · [MOTChallenge · MOT17](https://motchallenge.net/data/MOT17/) · [Ultralytics · Tracking](https://docs.ultralytics.com/modes/track/)

## 07 · Triển khai mô hình (tuần 25–28)

Đo tốc độ trên máy thật, đóng gói mô hình thành dịch vụ có kiểm thử.

### Tuần 25 · Xuất ONNX và kiểm tra kết quả

**Học** — Đồ thị tính toán, opset, đầu vào cố định và động, thứ tự kênh, chuẩn hóa, letterbox và NMS.

**Thực hành** — Xuất detector sang ONNX ở FP32. Chọn 20 ảnh validation đại diện. Đưa cùng tensor vào PyTorch và ONNX Runtime, giữ thống nhất bước hậu xử lý.

- [ ] **Đạt khi** — So sánh shape và sai lệch số trước NMS nếu lấy được đầu ra thô. Đối chiếu thêm số hộp, vị trí, điểm và mAP. Điều tra ảnh sai khác lớn nhất trước khi tối ưu.

**Tự phỏng vấn** — Khi kết quả lệch sau export, bạn sẽ kiểm tra bước nào trước?

[Ultralytics · Export](https://docs.ultralytics.com/modes/export/) · [ONNX Runtime](https://onnxruntime.ai/docs/tutorials/accelerate-pytorch/)

### Tuần 26 · Đo tốc độ trên máy thật

**Học** — Thời gian khởi động, warm-up, FPS, độ trễ p50 và p95, RAM, CPU và GPU. Hiểu đánh đổi giữa FP32, FP16 và INT8.

**Thực hành** — So PyTorch và ONNX Runtime trên cùng máy, ảnh, batch 1 và luồng xử lý. Chạy khởi động 20 lần rồi đo 3 lượt, mỗi lượt 100 ảnh hoặc khung hình. Đồng bộ GPU khi đo nếu có.

- [ ] **Đạt khi** — Ghi máy, phiên bản, độ phân giải, số luồng, độ chính xác và p95. Chia thời gian đọc ảnh, tiền xử lý, suy luận và hậu xử lý. Kết luận nút thắt thực tế.

**Tự phỏng vấn** — Vì sao suy luận nhanh hơn mà FPS toàn hệ thống có thể giữ nguyên?

[ONNX Runtime](https://onnxruntime.ai/docs/tutorials/accelerate-pytorch/) · [Ultralytics · Export](https://docs.ultralytics.com/modes/export/)

### Tuần 27 · API và lưu sự kiện

**Học** — HTTP, JSON, status code, schema, log, SQL căn bản, truy vấn tham số hóa và vòng đời mô hình.

**Thực hành** — Viết FastAPI với GET /health, GET /version, POST /predict. Nạp mô hình một lần. Giới hạn dung lượng ảnh, từ chối tệp hỏng và ghi số lượt tổng hợp vào SQLite.

- [ ] **Đạt khi** — Tạo test ảnh hợp lệ, sai định dạng, quá lớn và không có đối tượng. Viết truy vấn tổng hợp theo giờ. Chỉ lưu thông tin cần thiết, không lưu ảnh gốc mặc định.

**Tự phỏng vấn** — Điểm khác nhau giữa dịch vụ đang chạy và mô hình đã sẵn sàng là gì?

[FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) · [Python · SQLite](https://docs.python.org/3/library/sqlite3.html) · [pytest · Get started](https://docs.pytest.org/en/stable/getting-started.html)

### Tuần 28 · Docker và chạy lại từ đầu

**Học** — Dockerfile, biến môi trường, volume, phiên bản phụ thuộc, pytest và cách kiểm thử tự động khi thay đổi code.

**Thực hành** — Đóng gói bản CPU có thể chạy trên laptop. Gắn weights từ ngoài container hoặc có bước tải được phép. Thêm kiểm thử IoU, đổi tọa độ và yêu cầu API mẫu.

- [ ] **Đạt khi** — Từ thư mục mới, làm theo README để khởi động và gọi API. Thử thiếu weights và sai cấu hình. Ghi cách xử lý khi Docker không sẵn có bằng venv.

**Tự phỏng vấn** — Làm sao để đồng đội tái tạo đúng kết quả trên máy khác?

[Docker · Get started](https://docs.docker.com/get-started/) · [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) · [pytest · Get started](https://docs.pytest.org/en/stable/getting-started.html)

## 08 · Vận hành và phỏng vấn (tuần 29–32)

Kiểm tra khả năng phục hồi, hoàn thiện hồ sơ và luyện bảo vệ quyết định kỹ thuật.

### Tuần 29 · Camera và xử lý thời gian thực

**Học** — Hàng đợi hữu hạn, xử lý bất đồng bộ, tốc độ tiếp nhận và tốc độ xử lý, khung hình cũ.

**Thực hành** — Dùng webcam hoặc phát video theo tốc độ thật. Tách bước đọc ảnh và suy luận. So sánh xử lý tuần tự với hàng đợi giới hạn ưu tiên ảnh mới. Ghi timestamp và số khung bị bỏ.

- [ ] **Đạt khi** — Chạy liên tục 10 phút. So sánh FPS, p95 từ lúc nhận ảnh đến khi có kết quả, bộ nhớ và sai số đếm. Giải thích tác động khi bỏ khung hình.

**Tự phỏng vấn** — Khi nào nên bỏ khung hình và khi nào phải giữ đủ?

[OpenCV Python](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html) · [Ultralytics · Tracking](https://docs.ultralytics.com/modes/track/)

### Tuần 30 · Phục hồi lỗi và quan sát hệ thống

**Học** — Kiểm tra tình trạng camera, dữ liệu quá hạn, phiên bản mô hình, log có cấu trúc và quay lại phiên bản cũ.

**Thực hành** — Mô phỏng mất nguồn video, khung hình bị lặp và tải sai weights. Thêm cảnh báo, giới hạn số lần thử lại, đánh dấu dữ liệu cũ và lưu tiến độ đếm để tránh lặp sự kiện.

- [ ] **Đạt khi** — Lập bảng sự cố, tín hiệu phát hiện, hành vi mong muốn và thời gian phục hồi thực đo. Kiểm tra sau khởi động lại và thử đổi về mô hình trước.

**Tự phỏng vấn** — Khi camera ngắt, người dùng phân biệt thế nào giữa không có người và mất dữ liệu?

[FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) · [pytest · Get started](https://docs.pytest.org/en/stable/getting-started.html)

### Tuần 31 · Đồ án · Hệ thống đếm lượt

**Học** — Kết nối camera, detector, tracker, logic sự kiện, API và báo cáo thành một sản phẩm chạy được từ đầu đến cuối.

**Thực hành** — Tạo sơ đồ kiến trúc, video 60–90 giây, lệnh demo và bảng so sánh hai cấu hình. Dùng video tự quay có đồng ý hoặc mô phỏng nếu không được phép phát hành dữ liệu.

- [ ] **Đạt khi** — Nhờ người khác hoặc dùng môi trường sạch chạy thử. Trình bày số lượt thực và dự đoán, p95, FPS, máy đo, lỗi còn lại và cách phục hồi. Phân biệt kết quả trên laptop với kết quả Edge.

**Tự phỏng vấn** — Nếu cần giảm 30% độ trễ, bạn sẽ đo và thay đổi gì trước?

[ONNX Runtime](https://onnxruntime.ai/docs/tutorials/accelerate-pytorch/) · [Docker · Get started](https://docs.docker.com/get-started/)

### Tuần 32 · Phỏng vấn và vòng phản hồi

**Học** — Ôn cấu trúc dữ liệu, độ phức tạp, NumPy, CNN, leakage, NMS, tracking và cách đọc tài liệu tiếng Anh.

**Thực hành** — Tự phỏng vấn 45 phút gồm 15 phút viết IoU hoặc xử lý mảng, 15 phút bảo vệ dự án và 15 phút chẩn đoán hệ thống chậm. Thu âm phần giới thiệu dự án hai phút bằng tiếng Anh.

- [ ] **Đạt khi** — Chọn ba mô tả việc làm thật, nối mỗi yêu cầu với bằng chứng và ghi hai khoảng trống cần học tiếp. Cập nhật CV, ghim ba repo, kiểm tra liên kết và tiếp tục ứng tuyển theo phản hồi.

**Tự phỏng vấn** — Quyết định kỹ thuật nào của bạn đã thay đổi sau khi xem dữ liệu?

[Roadmap GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html) · [Stanford CS231n](https://cs231n.github.io/) · [Pro Git · Ch. 1–3](https://git-scm.com/book/en/v2)

## Chọn chuyên sâu theo công việc

**Camera AI và Edge · Thêm 4–6 tuần** — Kế thừa đồ án. Chọn một thiết bị thật và runtime phù hợp như Jetson với TensorRT hoặc Intel với OpenVINO. So sánh FP32, FP16 và INT8 nếu hỗ trợ, hiệu chuẩn trên dữ liệu đại diện tách khỏi test. Đo độ chính xác, p95, p99, FPS duy trì, nhiệt và điện năng nếu có dụng cụ. Tích hợp cảm biến ngoài, kiểm tra timestamp, gửi sự kiện MQTT và thử mất mạng. Đây là phần mở rộng theo đồ án của ZIP.

**Robotics và 3D · Thêm 5–8 tuần** — Quay lại Phase 3 của GitHub. Hiệu chuẩn camera, tìm cặp điểm, ước lượng F và E với RANSAC, chọn tư thế camera, tam giác hóa và đo sai số chiếu lại. Dựng đám mây điểm từ hai góc chụp rồi học PnP, stereo, SfM và SLAM. Bổ sung C++ và ROS 2 nếu công việc yêu cầu.

**Kiểm tra công nghiệp · Thêm 3–5 tuần** — Mở rộng dự án 1 với dữ liệu hợp lệ từ nhiều lô. Kiểm soát ánh sáng, thử phân đoạn bằng U-Net hoặc phát hiện bất thường, báo recall từng loại lỗi, thời gian mỗi ảnh và chi phí bỏ sót. Tách test theo lô sản xuất.

**Nghiên cứu mô hình · Thêm 4–6 tuần** — Chọn một câu hỏi hẹp như ảnh hưởng của kích thước patch trong ViT. Đọc phần attention của Phase 5, tái hiện một thí nghiệm nhỏ và kiểm tra từng biến. Học CLIP, SAM, diffusion, NeRF hoặc Gaussian Splatting theo đúng đề tài.

## Nguồn và phạm vi

Các tin tuyển dụng dưới đây dùng để đối chiếu kỹ năng và có thể đã hết hạn. Thời lượng, dữ liệu thực hành và mốc ứng tuyển là đề xuất của kế hoạch này.

[Computer Vision Roadmap · GitHub](https://sadhanasharma26.github.io/computer-vision-roadmap/roadmap.html) — Lấy phần toán, tự viết bộ lọc, hình học, CNN và bài luyện phỏng vấn. Phần dựng hình 3D được chuyển sang nhánh chuyên sâu.

Computer Vision & Edge AI Roadmap (2026) · 13 ảnh trong ZIP — Ảnh 1–4 cho nền tảng và hai dự án đầu. Ảnh 5–7 cho dữ liệu, phát hiện và theo dõi. Ảnh 8–12 cho tối ưu, đo hiệu năng và phục hồi. Ảnh 13 cho tài liệu học. Bốn dự án cuối được gộp thành các phiên bản của đồ án camera.

[Integrix · AI / Computer Vision Intern](https://vn.joboko.com/viec-lam-ai-computer-vision-intern-xvi6720375) — Ví dụ vị trí coi Python cơ bản là nền tảng và kinh nghiệm với công cụ CV là điểm cộng.

[Motorola Solutions · AI Fresher, Computer Vision & Video Analytics](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/Careers/job/AI-Fresher--Computer-Vision---Video-Analytics-_R67274) — Tham khảo yêu cầu về kiểm soát nhãn, mô hình nhẹ, phân tích video và thử hiệu năng trên thiết bị.

[Vega · Fresher AI Engineer](https://www.vega.vn/vi/tuyen-dung/da-het-han/Fresher-AI-Engineer) — Tham khảo trọng tâm xác suất, thuật toán, lập trình, học máy và đọc tài liệu tiếng Anh.
