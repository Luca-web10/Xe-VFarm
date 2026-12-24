# 🌱 VFARM – AI-Powered Smart Agriculture Rover

**VFARM** là dự án robot nông nghiệp thông minh ứng dụng **Artificial Intelligence (AI)** và **Internet of Things (IoT)**, hướng đến tự động hóa quá trình giám sát, kiểm tra và theo dõi tình trạng cây trồng.

Dự án kết hợp công nghệ Robotics, Computer Vision và AI nhằm hỗ trợ người dùng quản lý khu vực trồng cây hiệu quả hơn, giảm sự phụ thuộc vào quá trình kiểm tra thủ công.

---

## 🚀 Key Features

- **Autonomous Inspection:** Tự động di chuyển theo tuyến đường và lịch trình được thiết lập trước.
- **Follow-me Mode:** Nhận diện và tự động di chuyển theo người dùng.
- **AI Crop Monitoring:** Phân tích hình ảnh để đánh giá tình trạng cây trồng và phát hiện dấu hiệu bất thường.
- **Environmental Monitoring:** Thu thập dữ liệu môi trường thông qua hệ thống cảm biến.
- **Real-time Data Transmission:** Truyền video và dữ liệu cảm biến về trạm trung tâm.
- **Inspection History:** Lưu trữ, xem lại và trích xuất video theo từng ngày kiểm tra.
- **Smart Notifications:** Gửi báo cáo và cảnh báo đến ứng dụng người dùng.
- **Charging Station:** Trạm sạc riêng giúp xe sẵn sàng cho lần vận hành tiếp theo.

## 🏗️ System Architecture

VFARM được cấu thành từ 3 thành phần chính:

### 1. Rover – Mobile Robot
- ESP32-S3 làm bộ điều khiển chính.
- Hệ thống 4 động cơ.
- USB Camera đặt trên cao.
- Hệ thống cảm biến môi trường.
- Đèn chiếu sáng phía trước.
- Khoang chứa dụng cụ và vật tư.

### 2. Station – Central Processing Unit
- Raspberry Pi xử lý dữ liệu và vận hành AI.
- Hỗ trợ AI Local và API.
- Ổ đĩa lưu trữ video và dữ liệu kiểm tra.
- Đế sạc cho robot.

### 3. Guidance System
- Hệ thống ray dẫn hướng.
- Bộ thiết kế và thiết lập lộ trình.
- Hỗ trợ robot di chuyển ổn định theo tuyến đường đã định.

## 🤖 Operating Modes

**Mode 1 – Autonomous Inspection**

Robot tự động di chuyển theo lịch trình và tuyến đường được thiết lập. Trong quá trình hoạt động, camera ghi hình, cảm biến thu thập dữ liệu và truyền về Raspberry Pi để phân tích sau khi hoàn thành chuyến kiểm tra.

**Mode 2 – Follow-me**

Robot sử dụng camera để nhận diện và bám theo người dùng khi di chuyển trong khu vực trồng cây. Video và dữ liệu cảm biến được truyền về trạm trung tâm để AI phân tích theo thời gian thực.

## 🛠️ Technologies

- ESP32-S3
- Raspberry Pi
- Python / C++
- Artificial Intelligence (AI)
- Computer Vision
- Internet of Things (IoT)
- USB Camera
- Environmental Sensors

## 🎯 Project Goals

- Tự động hóa quá trình kiểm tra và giám sát cây trồng.
- Ứng dụng AI vào phân tích tình trạng thực vật.
- Xây dựng hệ thống robot nông nghiệp có khả năng hoạt động linh hoạt.
- Tích hợp Robotics, AI và IoT vào một hệ thống thống nhất.
- Hướng đến giải pháp nông nghiệp thông minh và bền vững.

## 👨‍💻 Development Team

**VFARM Project**

- **Lục Nhất Thịnh** (Github username: Luca-web10)
- **Trần Lê Nam Khánh** (Github username: TLNKhanh)

## 📌 Project Information

- **Project Name:** VFARM
- **Category:** Robotics / Artificial Intelligence / IoT
- **Field:** Smart Agriculture
- **Platform:** ESP32-S3 & Raspberry Pi

---

*VFARM – Bringing Intelligence to Agriculture.* 🌱
