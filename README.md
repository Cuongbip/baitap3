# Hệ thống giám sát ô tô Client–Server

Mô phỏng quá trình trao đổi thông tin giữa **ô tô (Client)** và **trung tâm giám sát (Server)** qua mạng máy tính.

Mỗi ô tô có các thông tin: **mã xe, tốc độ, nhiệt độ động cơ, mức nhiên liệu và áp suất lốp**. Hệ thống cho phép theo dõi dữ liệu vận hành, xử lý dữ liệu từ xa và tiếp nhận thông báo/cảnh báo từ ô tô.


## 1. Chạy chương trình

### Cách 1: Chạy kèm web dashboard (khuyên dùng khi demo)
```bash
python app.py
```
Mở trình duyệt vào địa chỉ:

```
http://127.0.0.1:8080
```

Một lệnh này chạy đồng thời toàn bộ hệ thống: TCP, UDP, RPC, Broker, Stream và web dashboard. Bấm các nút trên web để demo từng cơ chế. Dữ liệu trên web đồng bộ realtime với chương trình socket thật. Nhấn **Ctrl + C** trong terminal để dừng.

### Cách 2: Chạy từng thành phần bằng terminal
Mở 4 terminal trong thư mục `car_monitoring`:

```bash
# Terminal 1: Server trung tâm giám sát
python server.py

# Terminal 2: Subscriber nhận cảnh báo Publish–Subscribe
python subscriber.py garage alerts

# Terminal 3: Subscriber nhận tin trực tiếp và tin trong hàng đợi offline
python subscriber.py garage direct:garage

# Terminal 4: Ô tô (Client), có thể đổi mã xe
python client.py 29A-12345
```

Trong client, chọn chức năng bằng phím số:

| Phím | Cơ chế | Mô tả |
|---|---|---|
| 1 | TCP | Gửi yêu cầu bảo dưỡng, nhận thông báo xác nhận từ Server |
| 2 | UDP | Gửi dữ liệu cảm biến của ô tô đến Server |
| 3 | RPC | Gọi hàm từ xa: tốc độ trung bình, tiêu thụ nhiên liệu, thời gian dự kiến |
| 4 | Direct message | Gửi thông báo trực tiếp, bên nhận offline thì mất tin (tạm thời) |
| 5 | Message Queue | Gửi thông báo qua hàng đợi, bên nhận offline vẫn nhận được khi online lại (bền vững) |
| 6 | Publish–Subscribe | Phát cảnh báo tới mọi subscriber đã đăng ký topic `alerts` |
| 7 | Stream | Truyền dữ liệu vận hành liên tục, cập nhật realtime |
| 0 | | Thoát |

## 2. Kiến trúc và các cổng kết nối

| Thành phần | Cổng | Vai trò |
|---|---|---|
| TCP Server | 5000 | Nhận yêu cầu bảo dưỡng, gửi xác nhận |
| UDP Server | 5001 | Nhận dữ liệu cảm biến |
| Broker | 5002 | Message Queue và Publish–Subscribe |
| Stream Server | 5003 | Nhận luồng dữ liệu realtime |
| RPC Server | 8000 | Các hàm tính toán từ xa |
| Web Dashboard | 8080 | Giao diện giám sát, chạy offline |

Cấu trúc thư mục:

```
car_monitoring/
├── app.py           # Chạy toàn hệ thống + web dashboard
├── server.py        # Server: TCP, UDP, RPC, Stream
├── client.py        # Ô tô: menu 7 chức năng
├── broker.py        # Message Queue + Publish–Subscribe
├── subscriber.py    # Garage/kỹ thuật viên nhận thông báo
├── common.py        # Cấu hình host và cổng
├── dashboard.html   # Giao diện web
├── tests.py         # Test tự động
├── TEST_REPORT.md   # Báo cáo kết quả thử nghiệm
└── README.md        # File hướng dẫn này
```

## 3. Kịch bản thử nghiệm

### Kịch bản 1: Các thành phần cùng hoạt động
Chạy server, 2 subscriber và client như Cách 2, thử lần lượt phím 1 đến 7. Mọi chức năng hoạt động, RPC trả kết quả: tốc độ trung bình 57.14 km/h, tiêu thụ 6.0 L/100km, ETA 2.0 giờ.

### Kịch bản 2: Bên nhận ngừng hoạt động rồi kết nối lại
1. Tắt terminal 3 (subscriber `direct:garage`) bằng Ctrl + C.
2. Trong client chọn phím **4** gửi một tin, chọn phím **5** gửi một tin.
3. Mở lại terminal 3: chỉ nhận được tin của phím 5 kèm nhãn `[offline queue]`, tin phím 4 đã mất.
4. Kết luận: Direct là trao đổi tạm thời, Queue là trao đổi bền vững.

### Kịch bản 3: Cảnh báo tự động
Gửi dữ liệu UDP (phím 2) hoặc Stream (phím 7). Khi nhiệt độ động cơ trên 100°C hoặc áp suất lốp dưới 1.8 bar, Server tự phát cảnh báo tới mọi subscriber của topic `alerts`.

### Test tự động
```bash
python tests.py
```
Chương trình tự kiểm tra 9 kịch bản và ghi kết quả vào `TEST_REPORT.md`.

## 4. So sánh các cơ chế trao đổi thông tin

| Cơ chế | Độ tin cậy | Tốc độ | Nhận khi offline | Phù hợp với |
|---|---|---|---|---|
| TCP | Cao | Trung bình | Không | Yêu cầu bảo dưỡng, lệnh quan trọng |
| UDP | Thấp | Cao | Không | Dữ liệu cảm biến tần suất cao |
| RPC | Cao | Trung bình | Không | Tính toán từ xa, che giấu chi tiết mạng |
| Direct message | Trung bình | Cao | Không (tạm thời) | Thông báo tức thời |
| Message Queue | Cao | Trung bình | Có (bền vững) | Thông báo quan trọng |
| Publish–Subscribe | Trung bình | Cao | Tùy cấu hình | Cảnh báo một–nhiều |
| Stream | Cao | Liên tục | Không | Giám sát realtime |

## 5. Xử lý lỗi thường gặp

- **Web không mở được:** kiểm tra terminal còn đang chạy `app.py` không, địa chỉ đúng `http://127.0.0.1:8080`, bấm Ctrl + F5 để tải lại trang.
- **Lỗi Address already in use:** chương trình cũ vẫn đang chạy, nhấn Ctrl + C ở terminal cũ hoặc đóng terminal đó rồi chạy lại.
- **Client báo lỗi kết nối:** Server chưa chạy, hãy chạy `python app.py` hoặc `python server.py` trước.

## 6. Đối chiếu yêu cầu đề bài

| Yêu cầu | Triển khai |
|---|---|
| TCP gửi yêu cầu bảo dưỡng, nhận xác nhận | `server.py`, `client.py` phím 1 |
| UDP gửi dữ liệu cảm biến | `server.py`, `client.py` phím 2 |
| RPC tính tốc độ trung bình, tiêu thụ nhiên liệu, thời gian dự kiến | `server.py`, `client.py` phím 3 |
| Gửi thông báo trực tiếp (tạm thời) | `broker.py`, `client.py` phím 4 |
| Hàng đợi lưu thông báo khi bên nhận offline (bền vững) | `broker.py`, `client.py` phím 5 |
| Publish–Subscribe cảnh báo | `broker.py`, `subscriber.py`, phím 6 |
| Truyền dữ liệu liên tục, cập nhật realtime | Stream cổng 5003, phím 7, web dashboard |
| Thử nghiệm online/offline, so sánh cơ chế | Mục 4, mục 5, `tests.py`, `TEST_REPORT.md` |
