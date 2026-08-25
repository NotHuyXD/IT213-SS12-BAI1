# BÁO CÁO PHÂN TÍCH VÀ LỰA CHỌN PHƯƠNG THỨC TRUYỀN TẢI (TRANSPORT) CHO MCP SERVER

---

## I. BẢNG MA TRẬN SO SÁNH STDIO TRANSPORT VÀ SSE TRANSPORT

| Tiêu chí kỹ thuật | Stdio Transport (Standard Input/Output) | SSE Transport (Server-Sent Events) |
| :--- | :--- | :--- |
| **Kênh truyền thông vật lý** | Truyền thông liên tiến trình (IPC - Inter-Process Communication) qua luồng `stdin` và `stdout` của Hệ điều hành. | Giao thức tầng ứng dụng HTTP/HTTPS (Sử dụng HTTP POST cho Client -> Server và SSE Event Stream cho Server -> Client). |
| **Phạm vi triển khai mạng** | **Cục bộ (Local):** Client và Server phải chạy trên cùng một máy chủ / môi trường HĐH. | **Phân tán (Distributed/Remote):** Hoạt động qua mạng Intranet, Internet, Cross-domain, Cloud-to-Cloud. |
| **Độ trễ (Latency)** | **Cực thấp (Gần như bằng 0):** Truyền dữ liệu trực tiếp qua bộ nhớ / OS Pipe, không có chi phí tạo kết nối mạng. | **Trung bình - Cao:** Chi phí TCP Handshake, TLS Negotiation, HTTP Header overhead và độ trễ đường truyền mạng (Network RTT). |
| **Mức độ phức tạp bảo mật** | **Rất thấp:** Dựa trên phân quyền tiến trình của OS (Process Permissions) và File System Access. Không lộ cổng mạng (Port). | **Phức tạp:** Yêu cầu HTTPS/TLS, cơ chế xác thực (Bearer Tokens, API Keys, OAuth2), cấu hình CORS, Firewall/Ingress Rules. |

---

## II. LỰA CHỌN PHƯƠNG THỨC TỐI ƯU VÀ LẬP LUẬN CHO TỪNG KỊCH BẢN

### 1. Kịch bản A: Local IDE Tooling (Cursor / Antigravity + Local PostgreSQL)
* **Phương thức lựa chọn:** **Stdio Transport**
* **Lập luận kỹ thuật:**
  * **Cùng môi trường:** IDE (Client) và MCP Server (Java) cùng chạy trực tiếp trên máy tính cá nhân của lập trình viên.
  * **Tốc độ & Trải nghiệm:** Thao tác sinh câu lệnh SQL và kiểm tra DB schema yêu cầu độ phản hồi tức thì để không làm gián đoạn luồng suy nghĩ của lập trình viên. Stdio cung cấp latency cực thấp.
  * **Bảo mật cục bộ:** Việc đọc DB Schema nội bộ không cần và không nên mở cổng mạng out-of-process để tránh các nguy cơ quét cổng (port scanning) hoặc tấn công từ mạng LAN.
  * **Quản lý vòng đời (Lifecycle):** IDE có thể trực tiếp spawn (khởi tạo) và terminate (tiêu hủy) tiến trình MCP Server dễ dàng thông qua lệnh hệ thống.

---

### 2. Kịch bản B: Cloud Multi-Tenant Microservices (Tổng đài CSKH K8s + GPS Tracker Third-Party)
* **Phương thức lựa chọn:** **SSE Transport**
* **Lập luận kỹ thuật:**
  * **Hạ tầng phân tán:** Hệ thống CSKH nằm trên cụm K8s Cloud của RikkeiExpress, còn MCP Server lại ở máy chủ Cloud riêng của đối tác vận tải (bên thứ ba). Kết nối bắt buộc phải đi qua môi trường Internet.
  * **Tính chất dữ liệu Real-time:** GPS Tracker yêu cầu cơ chế đẩy dữ liệu trạng thái xe liên tục. SSE (Server-Sent Events) là chuẩn HTTP thiết kế riêng cho việc streaming dữ liệu 1 chiều từ Server về Client với hiệu năng cao, rất phù hợp cho tracking thời gian thực.
  * **Chuẩn hóa API & Bảo mật:** Dễ dàng triển khai các lớp phòng thủ chuẩn doanh nghiệp như HTTPS/TLS, OAuth2/API Key để xác thực request giữa 2 tổ chức (RikkeiExpress & Đối tác).

---

### 3. Kịch bản C: Local Automated Testing Suite (Spring Boot QA + Local Log Files)
* **Phương thức lựa chọn:** **Stdio Transport**
* **Lập luận kỹ thuật:**
  * **Truy cập tệp tin cục bộ:** Đọc/ghi log trực tiếp trên hệ thống thư mục cục bộ (`C:/test-reports/`) của QA Tester.
  * **Tinh gọn hạ tầng test:** Khi chạy Test Suite, việc khởi tạo process con nhẹ nhàng hơn nhiều so với việc phải dựng một Web Server (Tomcat/Netty) chỉ để phục vụ đọc/ghi file log.
  * **Tránh xung đột cổng (Port Conflict):** Chạy test tự động thường triển khai song song hoặc lặp đi lặp lại; dùng Stdio tránh hoàn toàn lỗi "Address already in use" do đụng độ cổng HTTP.

---

## III. PHÂN TÍCH RỦI RO & LÃNG PHÍ TÀI NGUYÊN KHI CHỌN PHƯƠNG THỨC NGƯỢC LẠI

### 1. Nếu chọn SSE cho Kịch bản A (Local IDE Tooling):
* **Rủi ro bảo mật:** Mở một cổng HTTP local (ví dụ: port 8080) có nguy cơ bị các phần mềm độc hại (Malware/Spyware) chạy ngầm trên máy cá nhân hoặc các thiết bị cùng mạng LAN truy cập trái phép vào DB Schema.
* **Lãng phí tài nguyên:** MCP Server Java phải tích hợp thêm Web Server embedded (như Spring Boot Web/Tomcat/Netty), làm tăng dung lượng bộ nhớ RAM tiêu tốn và thời gian khởi động (Startup Time).
* **Độ phức tạp thừa thãi:** Phải xử lý thêm vấn đề Port Binding (nếu trùng port phải đổi port), cấu hình CORS, cài đặt Header token xác thực không cần thiết cho một ứng dụng thuần local.

### 2. Nếu chọn Stdio cho Kịch bản B (Cloud Multi-Tenant Microservices):
* **Bất khả thi về mặt kỹ thuật (Technical Impossibility):** Tiến trình client trên Kubernetes Cloud **không thể** đọc/ghi vào `stdin`/`stdout` của một tiến trình đang chạy trên máy chủ vật lý/Cloud hoàn toàn độc lập của đối tác bên thứ ba mà không có lớp mạng trung gian.
* **Nguy cơ hệ thống:** Nếu cố gắng bọc Stdio qua SSH Tunnel:
  * Cực kỳ thiếu ổn định, dễ rớt kết nối pipe.
  * Phức tạp hóa việc auto-scaling và load balancing trên Kubernetes.
  * Rất khó triển khai các cơ chế kiểm soát truy cập (Access Control) và Log Auditing chuẩn RESTful.

### 3. Nếu chọn SSE cho Kịch bản C (Local Automated Testing Suite):
* **Lãng phí tài nguyên & Giảm hiệu năng Test:** Thao tác I/O đọc/ghi log bị chậm đi do phải đi qua tầng HTTP Stack, TCP Handshake, serialization/deserialization JSON qua HTTP.
* **Phát sinh lỗi Test Flakiness (Test chập chờn):** Quá trình chạy Automation Test có thể bị fail bất ngờ do nghẽn HTTP Socket, hết Port khả dụng (Ephemeral Port Exhaustion), hoặc Web Server chưa kịp khởi động xong trước khi Test Runner gửi request.