# PCB Defect Detection

Dự án nghiên cứu phát hiện lỗi trên bảng mạch in (PCB) bằng thị giác máy tính. Nhóm hợp nhất và chuẩn hóa dữ liệu từ nhiều nguồn, huấn luyện các mô hình object detection, đánh giá trên tập validation/test cố định và thử nghiệm các cải tiến cho lỗi nhỏ.

Dữ liệu ảnh, nhãn đầy đủ và checkpoint được lưu trên Kaggle. Repository này lưu notebook, cấu hình, báo cáo, hình minh họa và các kết quả tổng hợp.

## Bài toán và nhãn

Bài toán phát hiện bounding box cho 5 lớp lỗi:

| ID | Lớp |
|---:|---|
| 0 | spur |
| 1 | mouse_bite |
| 2 | open_circuit |
| 3 | short |
| 4 | spurious_copper |

Danh sách lớp được khai báo trong 2.TrainingModel/PCB5_Train_Config/data.yaml.

## Dữ liệu

Các nguồn đầu vào được sử dụng trong quá trình xây dựng bộ PCB5:

- [DeepPCB](https://github.com/tangsanli5201/DeepPCB)
- [DsPCBSD+](https://figshare.com/articles/dataset/DsPCBSD_/24970329?file=44069552)
- [HRIPCB](https://www.kaggle.com/datasets/akhatova/pcb-defects)

Bộ dữ liệu đã chuẩn hóa theo định dạng YOLO và chia train/validation/test được lưu trên Kaggle:

- [PCB dataset đã chuẩn hóa](https://www.kaggle.com/datasets/khangisme/pcb-dataset-raw)
- [PCB5 merged và augmented](https://www.kaggle.com/datasets/nghmkhang/pcb5-mergeaug)
- [PCB5 báo cáo và kết quả thí nghiệm](https://www.kaggle.com/datasets/khangisme/pcb5-reportfinal)

Notebook thống kê dữ liệu ghi nhận tập PCB5 sau khi gộp có 12.602 ảnh train, 2.264 ảnh validation và 1.232 ảnh test. Augmentation chỉ áp dụng cho train; validation và test được giữ nguyên để phục vụ so sánh.

## Quy trình và thí nghiệm

1. **Chuẩn bị dữ liệu** — kiểm tra nhãn, bổ sung một số bounding box bị thiếu, ánh xạ lớp chung, gộp nguồn dữ liệu, xử lý ảnh trùng và tạo tập YOLO.
2. **Huấn luyện baseline** — so sánh YOLOv8s, YOLOv9s, YOLOv10s, YOLO11s, RT-DETR, FCOS và RetinaNet.
3. **Tinh chỉnh** — thử kích thước ảnh, mosaic, scale, learning rate, số epoch và các hyperparameter khác.
4. **Cải tiến lỗi nhỏ** — thử nhánh P2, CARAFE và loss NWD trên cấu hình YOLO11s đã tinh chỉnh.
5. **Đánh giá** — chọn confidence trên validation theo ngân sách tối đa 499 false positives, sau đó khóa ngưỡng để đánh giá test.

YOLO11s được chọn làm baseline nhờ mAP50 cao trong vòng sàng lọc và chi phí tính toán thấp hơn đáng kể so với RT-DETR-L. Trong các biến thể cải tiến, P2 đạt mAP50–95 validation cao nhất; CARAFE có recall tốt nhất cho nhóm box nhỏ; hp7-10 + NWD đứng đầu theo tiêu chí lấy được nhiều true positives nhất khi giới hạn false positives ở 499.

Trên test, hp7-10 thuần có F1 và mAP50–95 cao nhất trong các cấu hình được so sánh. NWD giảm 84 false positives so với baseline và phát hiện thêm 7 lỗi so với hp7-10 thuần, đồng thời tăng 28 false positives so với hp7-10. Kết quả thể hiện sự đánh đổi giữa giảm bỏ sót và giảm báo sai; xem notebook tổng hợp để biết bảng số liệu và điều kiện đánh giá chi tiết.

## Cấu trúc repository

| Thư mục / file | Nội dung |
|---|---|
| 1.Data/ | Notebook chuẩn hóa, gộp, kiểm tra và trực quan hóa dữ liệu |
| 2.TrainingModel/ | Notebook huấn luyện baseline và cấu hình validation |
| 3.Evaluation/ | Kiểm toán validation, review lỗi và so sánh kết quả |
| 4.Adjust_Confidence/ | Quét confidence trên validation |
| 5. Adjust_Hyperparameter/ | Các lượt tinh chỉnh hyperparameter T1–T12 |
| 6.Model-Improvement/ | Thí nghiệm P2, CARAFE và NWD |
| 7.TestingResult/ | Đánh giá các checkpoint trên test |
| Figure_FixBbox/ | Một số ảnh được dùng để rà soát/sửa bounding box |
| report_figures/ | Hình và notebook tạo hình cho báo cáo |
| pcb5-summary_Final.ipynb | Notebook tổng hợp dữ liệu, validation, lựa chọn mô hình và test |
| Bao_Cao_Phat_Hien_Loi_PCB_YOLO11.pdf | Báo cáo PDF |
| Báo cáo phát hiện lỗi PCB đa nguồn.docx | Báo cáo Word |
| Slide_Thuyet_Trinh_PCB5_YOLO11.pptx | Slide thuyết trình |
| LinkData.txt | Danh sách liên kết tới nguồn dữ liệu |

## Chạy notebook

Notebook được thiết kế chủ yếu để chạy trên Kaggle:

1. Mở hoặc tải notebook trong repository lên Kaggle.
2. Thêm dataset đầu vào phù hợp từ mục [Dữ liệu](#dữ-liệu).
3. Chọn GPU phù hợp cho notebook huấn luyện; các notebook kiểm tra và tổng hợp có thể không cần GPU.
4. Kiểm tra các biến đường dẫn dataset/checkpoint ở đầu notebook và sửa theo vị trí dataset được Kaggle mount.
5. Chạy các cell theo thứ tự. Với notebook tổng hợp, cần gắn dataset báo cáo pcb5-reportfinal để đọc các CSV/kết quả đã lưu.

Một số notebook huấn luyện cần dataset và checkpoint nằm ngoài repository. Repo không bao gồm toàn bộ ảnh, nhãn, output huấn luyện hay model weights; các file đó được quản lý trên Kaggle. Vì vậy, clone repo riêng lẻ chưa đủ để chạy lại toàn bộ thí nghiệm.

## Model checkpoint và file lớn

Checkpoint và output training không được commit trực tiếp vào Git repository. Nếu cần tải hoặc dùng checkpoint, lấy từ dataset Kaggle báo cáo/kết quả tương ứng và cập nhật đường dẫn trong notebook. Quy tắc loại trừ file lớn được khai báo trong .gitignore.

## Tài liệu và kết quả

- Báo cáo đầy đủ: [Bao_Cao_Phat_Hien_Loi_PCB_YOLO11.pdf](Bao_Cao_Phat_Hien_Loi_PCB_YOLO11.pdf)
- Báo cáo Word: [Báo cáo phát hiện lỗi PCB đa nguồn.docx](B%C3%A1o%20c%C3%A1o%20ph%C3%A1t%20hi%E1%BB%87n%20l%E1%BB%97i%20PCB%20%C4%91a%20ngu%E1%BB%93n.docx)
- Slide: [Slide_Thuyet_Trinh_PCB5_YOLO11.pptx](Slide_Thuyet_Trinh_PCB5_YOLO11.pptx)
- Notebook tổng hợp: [pcb5-summary_Final.ipynb](pcb5-summary_Final.ipynb)
- Hình báo cáo: [report_figures/](report_figures/)

## Ghi chú

- Kết quả phụ thuộc vào phiên bản dataset, checkpoint, thư viện và cấu hình validation/test được ghi trong từng notebook.
- Khi so sánh mô hình, cần dùng cùng manifest test và cùng thiết lập đánh giá; notebook tổng hợp có kiểm tra manifest test.
- Tên thư mục thí nghiệm phản ánh các lượt nghiên cứu và có thể chứa cấu hình khác nhau; hãy xem phần đầu notebook trước khi chạy.
