# AIInAction RoboTaxi Data Centric Competition — Đội 37

> **README tạm thời** — tổng hợp thông tin cuộc thi và quy ước ban đầu của đội. Cập nhật nhật ký dữ liệu, nguồn dữ liệu công khai và kết quả từng vòng khi triển khai.

## Thông tin cuộc thi

- **Tên:** AIInAction RoboTaxi Data Centric Competition
- **Đội:** Đội 37
    - Lê Tiến Bình - 2A2026032346
    - Trần Thu Huyền - 2A202603274
    - Đỗ Hoàng Anh - 2A202603187
    - Chu Tuấn Ngọc - 2A202603234
    - Ninh Hải Nam - 2A202603276
    - Nguyễn Quốc Hưng - 2A202604038
- **TEAM_ID / seed:** `42`
- **Bài toán:** Instance segmentation ảnh giao thông tại Việt Nam, dự đoán mask riêng cho từng đối tượng.
- **Thiết lập cố định:** YOLO26n-seg, `imgsz=640`. Cuộc thi tập trung cải thiện dữ liệu huấn luyện, không thay đổi kiến trúc mô hình.

## Lịch trình (giờ Việt Nam, UTC+7)

| Mốc | Thời gian |
|---|---|
| Mở nộp bài | 09:00, 27/11/2026 |
| Đóng nộp bài | 10:30, 28/11/2026 |
| Công bố bảng xếp hạng Private | 11:00, 28/11/2026 |
| Bắt đầu thuyết trình giải pháp | 11:30, 28/11/2026 (BTC chọn đội sau khi công bố điểm Private) |

## Danh sách lớp

| ID | Tên lớp | Quy ước ngắn |
|---:|---|---|
| 0 | Car | Ô tô con, gồm xe 9–15 chỗ, bán tải, taxi, van cứu thương |
| 1 | Bus | Xe buýt/xe khách từ 16 chỗ trở lên |
| 2 | Truck | Xe tải; đầu kéo gồm cabin và thân đầu kéo |
| 3 | Other vehicle | Ba gác, xích lô, xe công trình, rơ-moóc/container và phương tiện khác |
| 4 | Motorcycle | Xe máy không có người ngồi (kể cả đang dắt) |
| 5 | Motorcyclist | Một instance gộp xe máy và tất cả người ngồi trên xe |
| 6 | Bicycle | Xe đạp không có người |
| 7 | Cyclist | Một instance gộp xe đạp và người đang đi xe |
| 8 | Pedestrian | Người không ngồi trên phương tiện, gồm người dắt xe |
| 9 | Sign | Mặt biển báo giao thông, không gồm cột |
| 10 | Traffic light | Toàn bộ hộp đèn tín hiệu |

Chi tiết phân lớp và tình huống đặc biệt xem [labeling_guideline.md](labeling_guideline.md).

## Quy ước gán nhãn chính

- Nhãn là polygon YOLO-seg; một dòng tương ứng một instance: `<class_id> <x1> <y1> <x2> <y2> ...`. Tọa độ chuẩn hóa trong `[0,1]` theo kích thước ảnh. Ảnh không có đối tượng thì tệp nhãn để rỗng.
- Mask chỉ bao phủ phần nhìn thấy, không chồng lấn; không bao gồm bóng, phản chiếu hay ánh đèn pha.
- Xe hai bánh có người ngồi được gộp cùng người thành `Motorcyclist` hoặc `Cyclist`; xe không người là `Motorcycle` hoặc `Bicycle`. Người dắt xe là instance `Pedestrian` riêng.
- Đầu kéo và rơ-moóc/container là hai instance: `Truck` và `Other vehicle`.
- Biển báo chỉ lấy mặt biển; đèn giao thông lấy cả hộp đèn. Không gán biển quảng cáo/cửa hàng, người hoặc phương tiện trong ảnh áp phích, động vật và vật quá nhỏ (cạnh ngắn dưới khoảng 1,25% cạnh dài ảnh).
- Khi chưa rõ, thống nhất theo [labeling_guideline.md](labeling_guideline.md) và ghi lại quyết định để cả đội dùng nhất quán.

## Cấu trúc dữ liệu dự kiến

```text
dataset.zip
├── images/          # ảnh .jpg/.png
├── labels/          # một tệp .txt tương ứng mỗi ảnh
└── data.yaml        # tùy chọn
```

Dữ liệu minh họa hiện có trong [sample_data/](sample_data/); đây là 10 ảnh tổng hợp vẽ bằng mã, không phải ảnh giao thông thực tế. Hướng dẫn xem [sample_data/README_VI.md](sample_data/README_VI.md).

## Quy trình dự kiến

Notebook mẫu: [notebooks/train_and_export_sample.ipynb](notebooks/train_and_export_sample.ipynb).

1. Điền `TEAM_ID=42`.
2. Nạp dữ liệu YOLO-seg, kiểm tra nhãn và chia train/validation.
3. Fine-tune YOLO26n-seg trên dữ liệu đội.
4. Xuất ONNX theo cấu hình bắt buộc, chạy kiểm tra của hệ thống chấm và đóng gói submission.
5. Phân tích lỗi, bổ sung dữ liệu/cải thiện nhãn và ghi lại kết quả qua từng vòng.

Có thể dùng dữ liệu công khai; báo cáo cần ghi tên bộ dữ liệu, đường dẫn, giấy phép, số ảnh sử dụng và cách ánh xạ nhãn về 11 lớp thi. BTC gợi ý bổ sung cảnh khó (đêm, mưa, đông đúc, che khuất), dùng nhãn nháp từ mô hình lớn rồi hiệu đính, data augmentation, active learning hoặc dữ liệu tổng hợp.

## Chấm điểm và xếp hạng

- Điểm kỹ thuật: `100 × mask mAP@[.5:.95]`, lấy trung bình AP theo lớp và các ngưỡng IoU mask từ 0.50 đến 0.95, bước 0.05.
- Xếp hạng chung cuộc: 50% thứ hạng theo điểm Private và 50% đánh giá phần thuyết trình giải pháp.

## Nộp bài

- Tối đa **20 lượt nộp/đội**; mỗi đội chỉ có một bài đang được chấm tại một thời điểm.
- Nộp một tệp `.zip`, tối đa **42 MB**, bên trong chỉ có một tệp `model.onnx`.
- Mô hình phải là YOLO26n-seg, xuất từ notebook mẫu, chuẩn FP32, `imgsz=640`.
- Bài bị từ chối do sai định dạng, sai kiến trúc hoặc quá thời gian chấm không bị trừ lượt.
- Trước 10:30 ngày 28/11/2026, chọn tối đa hai bài đã chấm để tính điểm Private. Nếu không chọn, hệ thống tự lấy hai bài đã chấm gần nhất.
- Không nộp checkpoint trùng với đội khác. Vi phạm bị trừ điểm và lượt nộp theo quy định cuộc thi.

## Báo cáo và tái lập

Mọi đội cần chuẩn bị slide trình bày toàn bộ quy trình: thu thập dữ liệu, gán nhãn, guideline, duyệt nhãn, dữ liệu công khai đã dùng, huấn luyện và các vòng cải thiện kèm số liệu. Lưu lại notebook, bộ dữ liệu và `run_report.json` để BTC kiểm tra hoặc chạy lại khi cần.

## Nhật ký thực nghiệm của đội

| Vòng | Thay đổi dữ liệu / nhãn | Số ảnh train / val | Kết quả mask mAP | Ghi chú |
|---|---|---:|---:|---|
| Chưa thực hiện | — | — | — | Cập nhật sau lần chạy đầu tiên |

