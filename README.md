# 🅿️ ParkVision AI: Hệ Thống Giám Sát Bãi Đỗ Xe Thời Gian Thực

> *Real-time parking-space monitor: a YOLOv8 model detects cars and free spaces, and each predefined parking polygon is marked free or occupied, served through FastAPI with a Streamlit dashboard.*

Hệ thống nhận ảnh hoặc video từ camera bãi đỗ, dùng YOLOv8 phát hiện xe (`car`) và ô trống (`free`), rồi đối chiếu với các ô đỗ được định nghĩa sẵn bằng polygon để trả về trạng thái từng ô.

## 🚀 Tính Năng

- **Phát hiện bằng YOLOv8**: model fine-tune hai lớp `car` và `free`, ngưỡng confidence chỉnh riêng cho từng lớp.
- **Trạng thái theo ô đỗ**: mỗi polygon được gán `occupied` / `free`, kèm tổng số chỗ, số chỗ trống và tỷ lệ lấp đầy.
- **Tự khớp độ phân giải**: tọa độ polygon được co giãn theo kích thước khung hình thực tế.
- **Hai cách dùng**: REST API (FastAPI, có Swagger tại `/docs`) và dashboard Streamlit cho ảnh hoặc video.
- **Stream video**: trả về luồng MJPEG đã vẽ trạng thái ô đỗ, xem trực tiếp bằng thẻ `<img>`.
- **Giảm tải xử lý**: bỏ qua khung hình (mặc định 5) và nạp model một lần rồi cache.

## 📁 Cấu Trúc Dự Án

```
Team2_Parking_Detection/
├── data/polygons/           # (Cục bộ, không có trong repo) file JSON định nghĩa ô đỗ
├── models/                  # (Cục bộ, không có trong repo) trọng số YOLO best.pt
├── src/
│   ├── main.py              # Điểm khởi đầu API (FastAPI)
│   ├── app_streamlit.py     # Dashboard giám sát (Streamlit)
│   ├── domain/              # ParkingDetector: chạy YOLO, đối chiếu polygon
│   ├── routers/             # Các endpoint /api/v1/parking/...
│   ├── schemas/             # Model dữ liệu Pydantic
│   └── utils/               # Cấu hình, xử lý ảnh/video/polygon, vẽ HUD
├── requirements.txt
└── README.md
```

## 🛠️ Cài Đặt

```bash
git clone https://github.com/itzzchann/Team2_Parking_Detection.git
cd Team2_Parking_Detection

python -m venv venv
# Windows
.\venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

pip install -r requirements.txt
```

### Chuẩn bị model và dữ liệu

Hai thư mục `models/` và `data/` không được đưa lên repo, cần tự tạo trước khi chạy:

1. **Trọng số model**: đặt file YOLOv8 đã fine-tune với hai lớp `car` và `free` tại `models/best.pt`. File trọng số hiện chưa được công bố trong repo này.
2. **Polygon ô đỗ**: tạo file JSON trong `data/polygons/` (mặc định `data/polygons/area_1.json`). Mỗi phần tử là một ô đỗ, `points` là tọa độ pixel các đỉnh:

```json
[
  { "id": 1, "points": [[120, 340], [210, 340], [215, 420], [118, 422]] },
  { "id": 2, "points": [[215, 340], [305, 341], [310, 421], [215, 420]] }
]
```

Đường dẫn và các ngưỡng nằm trong `src/utils/configs.py`.

## 📖 Hướng Dẫn Sử Dụng

1. **Khởi chạy API** (cổng mặc định 8000):

   ```bash
   uvicorn src.main:app --reload
   ```

2. **Khởi chạy dashboard** (gọi API tại `http://localhost:8000/api/v1/parking`):

   ```bash
   streamlit run src/app_streamlit.py
   ```

### Các Endpoint API

Mọi endpoint nằm dưới tiền tố `/api/v1/parking`. Tài liệu đầy đủ ở `http://localhost:8000/docs`.

| Phương thức | Endpoint | Mô tả |
| ----------- | -------- | ----- |
| GET  | `/health` | Kiểm tra trạng thái service |
| POST | `/detect` | Nhận ảnh base64, trả về trạng thái từng ô đỗ |
| GET  | `/polygons` | Danh sách file polygon có sẵn |
| POST | `/session/upload` | Upload video, nhận `session_id` để stream |
| GET  | `/session/{session_id}/stream` | Stream MJPEG từ video đã upload |
| POST | `/detect/stream` | Upload video và stream MJPEG trong một request |

## 📦 Thư Viện Chính

- **Framework**: FastAPI (backend), Streamlit (dashboard)
- **AI Engine**: Ultralytics YOLOv8
- **Computer Vision**: OpenCV
- **Xử lý dữ liệu**: Pydantic, NumPy

## 📄 Giấy Phép

Dự án này được cấp phép theo Giấy phép MIT.
