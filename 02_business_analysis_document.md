# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ
# HỆ THỐNG eKYC - ABC BANK
## (Electronic Know Your Customer - Mở Tài Khoản Ngân Hàng Trực Tuyến)

---

**Phiên bản:** 1.0  
**Ngày lập:** 2026-07-16  
**Người lập:** Senior Business Analyst (10 năm kinh nghiệm FinTech)  
**Dự án:** ABC Bank eKYC Platform  
**Phân loại:** Tài liệu nội bộ - Mật  

---

## MỤC LỤC

1. [Actors - Các tác nhân tham gia hệ thống](#phần-a---actors)
2. [Business Flow - Luồng nghiệp vụ](#phần-b---business-flow)
3. [Functional Requirements - Yêu cầu chức năng](#phần-c---functional-requirements)
4. [Non-Functional Requirements - Yêu cầu phi chức năng](#phần-d---non-functional-requirements)
5. [Assumptions & Business Rules](#phần-e---assumptions--business-rules)
6. [User Stories](#phần-f---user-stories)
7. [Use Cases](#phần-g---use-cases)

---

## PHẦN A - ACTORS (Các tác nhân tham gia hệ thống)

### A.1. Phân loại Actors

| Loại Actor | Tên Actor | Mô tả |
|-----------|-----------|-------|
| **Primary Actor** | Khách hàng tiềm năng (New Customer) | Người muốn mở tài khoản lần đầu, chưa có tài khoản ABC Bank |
| **Primary Actor** | Khách hàng hiện hữu (Existing Customer) | Người đã có tài khoản, muốn mở thêm sản phẩm mới |
| **Secondary Actor** | Hệ thống OCR Engine | Dịch vụ AI/ML đọc và trích xuất thông tin từ ảnh CCCD |
| **Secondary Actor** | Hệ thống Face Recognition | Dịch vụ đối chiếu khuôn mặt và Liveness Detection |
| **Secondary Actor** | Cổng CCCD Quốc gia (VNeID/CSDLQG) | Hệ thống xác minh dữ liệu dân cư của Bộ Công an |
| **Secondary Actor** | Hệ thống Core Banking | Hệ thống ngân hàng lõi (T24/Flexcube) cấp số tài khoản |
| **Secondary Actor** | SMS Gateway / Email Service | Dịch vụ gửi OTP và thông báo |
| **Secondary Actor** | Hệ thống AML/Blacklist | Hệ thống chống rửa tiền, kiểm tra danh sách đen |
| **System Actor** | eKYC Platform | Hệ thống trung tâm điều phối toàn bộ quy trình |
| **Support Actor** | Giao dịch viên (Teller/CSR) | Can thiệp thủ công khi hệ thống không xử lý được |
| **Support Actor** | Quản trị viên hệ thống (Admin) | Quản lý cấu hình, giám sát và báo cáo hệ thống |
| **Support Actor** | Nhân viên Compliance/KYC Review | Xem xét các hồ sơ bị gắn cờ (flagged cases) |

### A.2. Mô tả chi tiết từng Actor

#### 🧑‍💼 Khách hàng tiềm năng (New Customer)
- **Vai trò:** Người dùng chính, khởi tạo quy trình eKYC
- **Đặc điểm:** Công dân Việt Nam từ 18 tuổi, có CCCD chip gắn thẻ, có smartphone
- **Quyền hạn:** Nhập liệu, chụp ảnh, thực hiện Liveness Check
- **Kênh tương tác:** Mobile App (iOS/Android), Web App

#### 🤖 OCR Engine
- **Vai trò:** Trích xuất thông tin từ ảnh CCCD (họ tên, ngày sinh, địa chỉ, số CCCD...)
- **Công nghệ:** AI/ML, OpenCV, hoặc dịch vụ bên thứ 3 (VD: Viettel AI, FPT.AI)
- **SLA:** Xử lý < 3 giây/ảnh, độ chính xác ≥ 98%

#### 🏛️ Cổng CCCD Quốc gia
- **Vai trò:** Xác minh tính xác thực của CCCD với CSDL của Bộ Công an
- **Phương thức:** API tích hợp theo chuẩn của Bộ Công an Việt Nam
- **Yêu cầu bảo mật:** Kết nối qua đường truyền mã hóa TLS 1.3+

---

## PHẦN B - BUSINESS FLOW (Luồng nghiệp vụ chi tiết)

### B.1. Sơ đồ tổng quan (Overview Diagram)

```mermaid
flowchart TD
    A([🚀 Bắt đầu]) --> B[Tải App & Mở App]
    B --> C[Nhập thông tin cơ bản]
    C --> D{Thông tin hợp lệ?}
    D -- Không --> C
    D -- Có --> E[Gửi OTP xác thực số ĐT]
    E --> F{Nhập OTP đúng?}
    F -- Sai 3 lần --> Z1([❌ Khóa phiên])
    F -- Đúng --> G[Chụp ảnh mặt trước CCCD]
    G --> H[Chụp ảnh mặt sau CCCD]
    H --> I[OCR Engine xử lý ảnh]
    I --> J{Ảnh rõ nét & đọc được?}
    J -- Không --> K[Yêu cầu chụp lại - Max 3 lần]
    K --> G
    J -- Có --> L[Thực hiện Liveness Check]
    L --> M[Face Matching CCCD vs Selfie]
    M --> N{Match ≥ 85%?}
    N -- Không --> Z2([❌ Từ chối - Chuyển thủ công])
    N -- Có --> O[Đối chiếu với CSDL Quốc gia]
    O --> P{Dữ liệu hợp lệ?}
    P -- Không --> Z3([❌ Từ chối - Thông báo lý do])
    P -- Có --> Q[Kiểm tra AML/Blacklist]
    Q --> R{Có trong danh sách đen?}
    R -- Có --> Z4([🔴 Từ chối & Báo cáo])
    R -- Không --> S[Cấp số tài khoản - Core Banking]
    S --> T[Gửi thông báo qua SMS & Email]
    T --> U([✅ Hoàn tất - Tài khoản kích hoạt])
```

### B.2. Main Flow - Luồng chính (Happy Path)

| Bước | ID | Mô tả | Actor | Hệ thống xử lý |
|------|-----|-------|-------|----------------|
| 1 | 1.0 | Tải và mở ứng dụng ABC Bank | Khách hàng | Mobile App |
| 2 | 2.0 | Chọn "Mở tài khoản mới" | Khách hàng | Mobile App |
| 3 | 3.0 | Nhập thông tin cơ bản: Họ tên, SĐT, Email | Khách hàng | eKYC Platform |
| 4 | 4.0 | Hệ thống validate dữ liệu đầu vào | eKYC Platform | Validation Engine |
| 5 | 5.0 | Gửi OTP 6 số đến số điện thoại đã nhập | eKYC Platform | SMS Gateway |
| 6 | 6.0 | Khách hàng nhập mã OTP | Khách hàng | Mobile App |
| 7 | 7.0 | Xác thực OTP (hiệu lực 5 phút) | eKYC Platform | OTP Service |
| 8 | 8.0 | Hướng dẫn chụp ảnh CCCD - mặt trước | Mobile App | Camera Module |
| 9 | 9.0 | Khách hàng chụp mặt trước CCCD | Khách hàng | Camera |
| 10 | 10.0 | Hướng dẫn chụp ảnh CCCD - mặt sau | Mobile App | Camera Module |
| 11 | 11.0 | Khách hàng chụp mặt sau CCCD | Khách hàng | Camera |
| 12 | 12.0 | Upload ảnh và gọi OCR Engine xử lý | eKYC Platform | OCR Engine |
| 13 | 13.0 | Trích xuất thông tin từ CCCD | OCR Engine | AI/ML Service |
| 14 | 14.0 | Hiển thị thông tin trích xuất cho KH xác nhận | Mobile App | eKYC Platform |
| 15 | 15.0 | Hướng dẫn Liveness Check (nhìn thẳng, xoay đầu...) | Mobile App | Biometric Module |
| 16 | 16.0 | Thu thập video/ảnh khuôn mặt | Khách hàng | Camera |
| 17 | 17.0 | Phân tích Liveness (chống ảnh giả/mask) | eKYC Platform | Liveness Engine |
| 18 | 18.0 | Đối chiếu khuôn mặt KH với ảnh trên CCCD | eKYC Platform | Face Matching |
| 19 | 19.0 | Xác minh CCCD với CSDL Quốc gia | eKYC Platform | CSDL Quốc gia API |
| 20 | 20.0 | Kiểm tra AML và Blacklist | eKYC Platform | AML System |
| 21 | 21.0 | Tạo hồ sơ khách hàng trong Core Banking | eKYC Platform | Core Banking |
| 22 | 22.0 | Cấp số tài khoản tự động | Core Banking | Account Engine |
| 23 | 23.0 | Gửi thông báo xác nhận qua SMS và Email | eKYC Platform | Notification Service |
| 24 | 24.0 | Khách hàng có thể sử dụng tài khoản ngay | Khách hàng | Mobile App |

### B.3. Alternative Flows

**ALT-1: OTP hết hạn**
- Tại bước 7.0, nếu OTP hết hạn (> 5 phút)
- → Hiển thị nút "Gửi lại OTP"
- → Cho phép gửi lại tối đa 3 lần/phiên
- → Sau 3 lần, khóa phiên 30 phút

**ALT-2: Ảnh CCCD không rõ**
- Tại bước 12.0, nếu OCR không đọc được
- → Thông báo lỗi cụ thể (che khuất, ánh sáng kém...)
- → Cho phép chụp lại tối đa 5 lần
- → Sau 5 lần, suggest dùng NFC chip của CCCD

**ALT-3: Liveness Check thất bại**
- Tại bước 17.0, nếu phát hiện ảnh/video giả
- → Cho phép thử lại tối đa 3 lần
- → Ghi log sự kiện và alert cho team Security
- → Sau 3 lần thất bại, chuyển sang luồng Review thủ công

**ALT-4: Face Matching < 85%**
- Tại bước 18.0, nếu tỷ lệ khớp thấp
- → Cho phép thử lại Liveness Check (tối đa 2 lần)
- → Nếu vẫn không đạt, tạo hồ sơ chờ duyệt thủ công (MANUAL_REVIEW)

### B.4. Exception Flows

**EXC-1: Mất kết nối Internet giữa chừng**
- → Lưu trạng thái hiện tại (session persistence 24h)
- → Thông báo lỗi kết nối
- → Khi có kết nối lại, tiếp tục từ bước đang dở

**EXC-2: CCCD đã được đăng ký**
- → Kiểm tra CCCD đã tồn tại trong hệ thống
- → Nếu đã có tài khoản, redirect sang luồng đăng nhập
- → Nếu trùng nhưng khác người, alert fraud

**EXC-3: Hệ thống Core Banking không phản hồi**
- → Retry 3 lần với exponential backoff
- → Chuyển sang chế độ Queue (xử lý bất đồng bộ)
- → Thông báo KH: "Tài khoản đang được xử lý, vui lòng chờ 15 phút"

**EXC-4: API CSDL Quốc gia không khả dụng**
- → Ghi log và alert team kỹ thuật
- → Lưu hồ sơ vào hàng chờ xử lý sau
- → Thông báo KH và cung cấp mã hồ sơ theo dõi

---

## PHẦN C - FUNCTIONAL REQUIREMENTS (Yêu cầu chức năng)

### FR-01: Module Đăng ký tài khoản (Registration)

| Mã | Tên yêu cầu | Mô tả | Ưu tiên | Acceptance Criteria |
|----|-------------|-------|---------|---------------------|
| FR-01-01 | Nhập thông tin cơ bản | Khách hàng nhập họ tên, SĐT, email, ngày sinh | Must Have | Validation đúng định dạng; SĐT đầu số VN (03x/07x/08x/09x) |
| FR-01-02 | Kiểm tra trùng lặp SĐT | Hệ thống kiểm tra SĐT đã đăng ký chưa | Must Have | Alert rõ ràng nếu SĐT đã tồn tại |
| FR-01-03 | Xác thực OTP qua SĐT | Gửi OTP 6 số qua SMS, hiệu lực 5 phút | Must Have | OTP hết hạn sau đúng 5 phút; Gửi lại tối đa 3 lần |
| FR-01-04 | Lưu trạng thái phiên | Lưu tiến trình đăng ký 24h nếu mất kết nối | Should Have | Tiếp tục được từ bước dừng sau khi reconnect |
| FR-01-05 | Hiển thị tiến trình | Thanh tiến trình (Progress Bar) cho biết đang ở bước nào | Should Have | 6 bước được hiển thị rõ ràng |

### FR-02: Module OCR - Đọc CCCD

| Mã | Tên yêu cầu | Mô tả | Ưu tiên | Acceptance Criteria |
|----|-------------|-------|---------|---------------------|
| FR-02-01 | Chụp ảnh CCCD 2 mặt | Hướng dẫn và chụp ảnh mặt trước, mặt sau CCCD | Must Have | Ảnh đủ nét, đủ sáng, không bị cắt mép |
| FR-02-02 | Auto-detect & crop ảnh | Tự động phát hiện biên CCCD và crop chính xác | Should Have | Độ chính xác crop ≥ 95% |
| FR-02-03 | OCR trích xuất dữ liệu | Đọc: Số CCCD, Họ tên, Ngày sinh, Địa chỉ, Ngày cấp/Hết hạn | Must Have | Độ chính xác ≥ 98%, xử lý < 3 giây |
| FR-02-04 | Xác nhận thông tin OCR | Hiển thị dữ liệu trích xuất cho KH xem lại và xác nhận | Must Have | KH có thể sửa nếu OCR nhận sai |
| FR-02-05 | Hỗ trợ NFC chip | Đọc chip NFC trên CCCD mới để lấy dữ liệu chính xác hơn | Nice to Have | Hỗ trợ CCCD gắn chip từ 2021 |
| FR-02-06 | Kiểm tra CCCD hợp lệ | Kiểm tra CCCD còn hiệu lực, đúng format 12 số | Must Have | CCCD hết hạn/sai format bị từ chối |

### FR-03: Module Xác thực khuôn mặt (Biometric)

| Mã | Tên yêu cầu | Mô tả | Ưu tiên | Acceptance Criteria |
|----|-------------|-------|---------|---------------------|
| FR-03-01 | Liveness Detection | Phát hiện người thật (không phải ảnh in, video replay, 3D mask) | Must Have | False Acceptance Rate ≤ 0.1% |
| FR-03-02 | Thu thập ảnh selfie | Hướng dẫn KH chụp ảnh selfie theo góc yêu cầu | Must Have | Ảnh đủ sáng, mặt chiếm ≥ 70% khung hình |
| FR-03-03 | Face Matching | So sánh khuôn mặt selfie với ảnh trên CCCD | Must Have | Tỷ lệ khớp ≥ 85% để chấp nhận |
| FR-03-04 | Liveness Challenge | Yêu cầu KH thực hiện hành động: chớp mắt, quay đầu, mỉm cười | Should Have | Passive liveness là đủ, active là tùy chọn |
| FR-03-05 | Xử lý thất bại | Cho phép thử lại tối đa 3 lần, sau đó chuyển thủ công | Must Have | Sau 3 lần, trạng thái MANUAL_REVIEW |

### FR-04: Module Xác minh dữ liệu

| Mã | Tên yêu cầu | Mô tả | Ưu tiên | Acceptance Criteria |
|----|-------------|-------|---------|---------------------|
| FR-04-01 | Xác minh với CSDL Quốc gia | Gọi API Bộ Công an xác minh CCCD | Must Have | Phản hồi trong 5 giây; tỷ lệ match ≥ 99% |
| FR-04-02 | Kiểm tra AML/Blacklist | Đối chiếu với danh sách đen ngân hàng và NHNN | Must Have | Kiểm tra trong 2 giây; nếu có → từ chối & alert |
| FR-04-03 | Kiểm tra tuổi | Xác nhận KH ≥ 18 tuổi theo CCCD | Must Have | Dưới 18 tuổi → từ chối và thông báo rõ |
| FR-04-04 | Kiểm tra trùng hồ sơ | Tránh tạo trùng hồ sơ cùng một CCCD | Must Have | Một CCCD chỉ được có 1 hồ sơ đang chờ duyệt |

### FR-05: Module Cấp số tài khoản

| Mã | Tên yêu cầu | Mô tả | Ưu tiên | Acceptance Criteria |
|----|-------------|-------|---------|---------------------|
| FR-05-01 | Tự động tạo tài khoản | Tích hợp Core Banking để tạo tài khoản thanh toán | Must Have | Thời gian cấp số ≤ 5 giây sau khi duyệt |
| FR-05-02 | Cấp số tài khoản duy nhất | Số tài khoản 16 số, không trùng lặp | Must Have | Đảm bảo uniqueness trong toàn hệ thống |
| FR-05-03 | Kích hoạt tức thì | Tài khoản kích hoạt ngay sau khi cấp số | Must Have | Có thể giao dịch trong 5 phút sau khi mở |

### FR-06: Module Thông báo

| Mã | Tên yêu cầu | Mô tả | Ưu tiên | Acceptance Criteria |
|----|-------------|-------|---------|---------------------|
| FR-06-01 | SMS xác nhận tài khoản | Gửi SMS thông báo số tài khoản sau khi mở thành công | Must Have | SMS đến trong vòng 60 giây |
| FR-06-02 | Email chào mừng | Gửi email với thông tin tài khoản và hướng dẫn sử dụng | Should Have | Email đến trong vòng 5 phút |
| FR-06-03 | Push Notification | Thông báo đẩy trên app ở các bước quan trọng | Should Have | Notification đến ≤ 3 giây sau sự kiện |
| FR-06-04 | Thông báo từ chối | Thông báo rõ lý do khi hồ sơ bị từ chối | Must Have | Mô tả lý do cụ thể, có hướng xử lý |

---

## PHẦN D - NON-FUNCTIONAL REQUIREMENTS (Yêu cầu phi chức năng)

### NFR-01: Bảo mật (Security)

| Mã | Tiêu chí | Chỉ số đo lường | Tiêu chuẩn áp dụng |
|----|---------|----------------|---------------------|
| NFR-01-01 | Mã hóa dữ liệu truyền tải | TLS 1.3 bắt buộc; TLS 1.2 tối thiểu | OWASP, PCI-DSS v4.0 |
| NFR-01-02 | Mã hóa dữ liệu lưu trữ | AES-256 cho dữ liệu sinh trắc học | ISO/IEC 27001 |
| NFR-01-03 | Xác thực đa yếu tố | MFA bắt buộc cho toàn bộ API quản trị | NIST SP 800-63B |
| NFR-01-04 | Quản lý phiên | Session timeout 15 phút không tương tác | OWASP Session Mgmt |
| NFR-01-05 | Chống tấn công Brute Force | Khóa sau 5 lần nhập OTP sai; CAPTCHA sau 3 lần thất bại | - |
| NFR-01-06 | Bảo vệ dữ liệu cá nhân | Tuân thủ Nghị định 13/2023/NĐ-CP về BVDLCN | Luật BVDLCN VN |
| NFR-01-07 | Certificate Pinning | Triển khai SSL Pinning trên Mobile App | OWASP Mobile Top 10 |
| NFR-01-08 | Penetration Testing | Pentest tối thiểu 1 lần/năm; scan SAST/DAST mỗi release | ISO 27001 |
| NFR-01-09 | Lưu trữ dữ liệu sinh trắc | Không lưu raw biometric; chỉ lưu template đã hash | Thông tư NHNN 35/2016 |
| NFR-01-10 | Audit Log | Log mọi thao tác với dữ liệu KH; bảo quản 5 năm | Quy định NHNN |

### NFR-02: Hiệu năng (Performance)

| Mã | Tiêu chí | Chỉ số đo lường |
|----|---------|----------------|
| NFR-02-01 | Thời gian phản hồi API | API validation: ≤ 200ms (P95) |
| NFR-02-02 | Thời gian OCR | Xử lý ảnh CCCD: ≤ 3 giây |
| NFR-02-03 | Thời gian Face Matching | Kết quả đối chiếu: ≤ 5 giây |
| NFR-02-04 | Thời gian xác minh CSDL Quốc gia | Nhận phản hồi: ≤ 5 giây (timeout 10 giây) |
| NFR-02-05 | Tổng thời gian quy trình | Toàn bộ eKYC hoàn thành ≤ 5 phút (kịch bản lý tưởng) |
| NFR-02-06 | Throughput | Hệ thống xử lý ≥ 500 đăng ký đồng thời |
| NFR-02-07 | Kích thước ảnh upload | Tối đa 5MB/ảnh; nén tự động trước khi gửi |

### NFR-03: Tính sẵn sàng (Availability & Reliability)

| Mã | Tiêu chí | Chỉ số đo lường |
|----|---------|----------------|
| NFR-03-01 | Uptime SLA | ≥ 99.95% (cho phép downtime ≤ 4.38 giờ/năm) |
| NFR-03-02 | RTO (Recovery Time Objective) | ≤ 4 giờ sau sự cố nghiêm trọng |
| NFR-03-03 | RPO (Recovery Point Objective) | Mất dữ liệu tối đa ≤ 1 giờ |
| NFR-03-04 | MTTR (Mean Time to Recover) | ≤ 2 giờ cho các sự cố cấp độ Critical |
| NFR-03-05 | Backup | Backup dữ liệu full hàng ngày; incremental mỗi 1 giờ |
| NFR-03-06 | Geo-redundancy | Triển khai ít nhất 2 data center (Active-Active hoặc Active-Passive) |

### NFR-04: Khả năng mở rộng (Scalability)

| Mã | Tiêu chí | Chỉ số đo lường |
|----|---------|----------------|
| NFR-04-01 | Horizontal Scaling | Auto-scaling khi CPU > 70% trong 3 phút liên tục |
| NFR-04-02 | Tăng trưởng dữ liệu | Hệ thống xử lý được 1 triệu KH trong năm đầu |
| NFR-04-03 | Database scaling | Hỗ trợ sharding / read replica khi cần |
| NFR-04-04 | Peak load handling | Chịu tải gấp 3x so với load trung bình |

### NFR-05: Tuân thủ pháp lý (Compliance)

| Mã | Tiêu chí | Văn bản pháp lý |
|----|---------|----------------|
| NFR-05-01 | eKYC theo quy định NHNN | Tuân thủ Thông tư 16/2020/TT-NHNN về eKYC | 
| NFR-05-02 | Bảo vệ dữ liệu cá nhân | Nghị định 13/2023/NĐ-CP |
| NFR-05-03 | Chống rửa tiền (AML) | Luật Phòng chống rửa tiền 2022 |
| NFR-05-04 | Lưu trữ hồ sơ KYC | Lưu trữ tối thiểu 5 năm sau khi đóng tài khoản |
| NFR-05-05 | Báo cáo giao dịch đáng ngờ (STR) | Báo cáo NHNN trong vòng 24h khi phát hiện |

---

## PHẦN E - ASSUMPTIONS & BUSINESS RULES

### E.1. Assumptions (Giả định nghiệp vụ)

| Mã | Giả định |
|----|---------|
| ASM-001 | Khách hàng sử dụng CCCD (12 số) mới nhất, không phải CMND 9 số cũ |
| ASM-002 | Khách hàng có smartphone iOS 13+ hoặc Android 8.0+ với camera ≥ 8MP |
| ASM-003 | Kết nối Internet của khách hàng ổn định ≥ 5Mbps trong quá trình eKYC |
| ASM-004 | API CSDL Quốc gia của Bộ Công an đã sẵn sàng và có SLA được cam kết |
| ASM-005 | Core Banking hỗ trợ API real-time để cấp số tài khoản tức thì |
| ASM-006 | Dịch vụ OCR và Face Recognition được mua/phát triển sẵn sàng tích hợp |
| ASM-007 | Hệ thống AML/Blacklist được đồng bộ hàng ngày từ NHNN và Bộ Công an |
| ASM-008 | Ngân hàng đã có giấy phép và đăng ký triển khai eKYC với NHNN |

### E.2. Business Rules (Quy tắc nghiệp vụ)

| Mã | Quy tắc | Chi tiết |
|----|---------|---------|
| BR-001 | Tuổi tối thiểu | Khách hàng phải đủ 18 tuổi (tính theo ngày sinh trên CCCD) |
| BR-002 | CCCD còn hiệu lực | CCCD không được hết hạn tại thời điểm đăng ký |
| BR-003 | Định dạng CCCD | CCCD bắt buộc phải là 12 số (CCCD mới); CMND 9 số không được chấp nhận |
| BR-004 | Unique CCCD | Một số CCCD chỉ được mở 1 tài khoản; trùng lặp cần review thủ công |
| BR-005 | OTP timeout | OTP hết hiệu lực sau chính xác 5 phút kể từ khi phát sinh |
| BR-006 | Giới hạn gửi lại OTP | Tối đa 3 lần/phiên; nếu quá 3 lần, khóa 30 phút |
| BR-007 | Retry chụp ảnh CCCD | Tối đa 5 lần chụp lại; nếu quá 5 lần, hướng dẫn sang kênh NFC hoặc quầy |
| BR-008 | Ngưỡng Face Matching | Tỷ lệ khớp khuôn mặt phải ≥ 85% để tự động duyệt |
| BR-009 | Retry Liveness/Face | Tối đa 3 lần thử; sau 3 lần → trạng thái MANUAL_REVIEW |
| BR-010 | Thời hạn hồ sơ PENDING | Hồ sơ MANUAL_REVIEW phải được duyệt/từ chối trong 24 giờ làm việc |
| BR-011 | Blacklist tức thì | Nếu CCCD trong danh sách đen, từ chối ngay, không cho thử lại |
| BR-012 | Thời gian kích hoạt | Tài khoản kích hoạt ngay lập tức sau khi được duyệt tự động |
| BR-013 | Giới hạn giao dịch ban đầu | Tài khoản mới qua eKYC có hạn mức giao dịch 20 triệu/ngày (6 tháng đầu) |
| BR-014 | Lưu trữ sinh trắc học | Dữ liệu biometric chỉ được lưu dưới dạng template (hash), không lưu ảnh gốc sau khi xử lý xong |
| BR-015 | Ngôn ngữ hỗ trợ | Giao diện hỗ trợ Tiếng Việt (mặc định) và Tiếng Anh |

---

## PHẦN F - USER STORIES

### Epic: Mở tài khoản qua eKYC

---

**US-001: Cài đặt và khởi tạo ứng dụng**
```
As a: New Customer (Khách hàng tiềm năng)
I want to: Tải và mở ứng dụng ABC Bank, sau đó chọn "Mở tài khoản mới"
So that: Tôi có thể bắt đầu quy trình mở tài khoản ngân hàng hoàn toàn online

Acceptance Criteria:
- Given: Tôi chưa có tài khoản ABC Bank
- When: Tôi mở app và chọn "Mở tài khoản mới"
- Then: Hệ thống hiển thị màn hình chào mừng với hướng dẫn 6 bước rõ ràng

Priority: Must Have | Story Points: 2
```

**US-002: Nhập thông tin cá nhân cơ bản**
```
As a: New Customer
I want to: Nhập họ tên đầy đủ, số điện thoại, địa chỉ email và ngày sinh
So that: Hệ thống có thông tin cơ bản để bắt đầu hồ sơ của tôi

Acceptance Criteria:
- Given: Tôi đang ở màn hình nhập thông tin cơ bản
- When: Tôi nhập họ tên, SĐT đầu số VN, email hợp lệ
- Then: Hệ thống validate và cho phép tiếp tục sang bước tiếp theo
- And: Nếu SĐT đã tồn tại, hiển thị thông báo lỗi cụ thể

Priority: Must Have | Story Points: 3
```

**US-003: Xác thực số điện thoại bằng OTP**
```
As a: New Customer
I want to: Nhận mã OTP qua SMS và xác thực số điện thoại của mình
So that: Hệ thống xác nhận số điện thoại thật và thuộc về tôi

Acceptance Criteria:
- Given: Tôi đã nhập SĐT hợp lệ
- When: Tôi yêu cầu gửi OTP
- Then: Tôi nhận được SMS chứa mã OTP 6 số trong vòng 60 giây
- And: OTP chỉ có hiệu lực trong 5 phút
- And: Nếu nhập sai 3 lần, phiên bị tạm khóa 30 phút

Priority: Must Have | Story Points: 3
```

**US-004: Chụp ảnh mặt trước CCCD**
```
As a: New Customer
I want to: Chụp ảnh mặt trước CCCD theo hướng dẫn của ứng dụng
So that: Hệ thống có thể đọc thông tin cá nhân từ giấy tờ của tôi

Acceptance Criteria:
- Given: Tôi đã xác thực OTP thành công
- When: Tôi đặt CCCD vào khung hướng dẫn và chụp ảnh
- Then: App tự động phát hiện và crop CCCD, preview ảnh cho tôi xem
- And: Nếu ảnh không rõ, app thông báo lý do cụ thể (quá tối, bị che...)
- And: Cho phép chụp lại tối đa 5 lần

Priority: Must Have | Story Points: 5
```

**US-005: Chụp ảnh mặt sau CCCD**
```
As a: New Customer
I want to: Chụp ảnh mặt sau CCCD để hệ thống xác minh thêm thông tin
So that: Hồ sơ CCCD của tôi đầy đủ cả 2 mặt

Acceptance Criteria:
- Given: Tôi đã chụp mặt trước thành công
- When: Tôi lật CCCD và chụp mặt sau theo hướng dẫn
- Then: Hệ thống xác nhận đây là mặt sau của cùng 1 CCCD (QR code match)

Priority: Must Have | Story Points: 3
```

**US-006: Xem lại và xác nhận thông tin OCR**
```
As a: New Customer
I want to: Xem lại thông tin được trích xuất tự động từ ảnh CCCD của mình
So that: Tôi có thể xác nhận hoặc chỉnh sửa nếu hệ thống nhận sai

Acceptance Criteria:
- Given: OCR đã xử lý xong ảnh CCCD
- When: Hệ thống hiển thị màn hình xác nhận thông tin
- Then: Tôi thấy đầy đủ: Số CCCD, Họ tên, Ngày sinh, Địa chỉ, Ngày cấp, Ngày hết hạn
- And: Tôi có thể chỉnh sửa các trường bị nhận sai (với lý do ghi chú)

Priority: Must Have | Story Points: 3
```

**US-007: Thực hiện Liveness Check**
```
As a: New Customer
I want to: Thực hiện kiểm tra khuôn mặt thật (Liveness Check) theo hướng dẫn
So that: Hệ thống xác nhận tôi là người thật, không phải ảnh hoặc video giả

Acceptance Criteria:
- Given: Tôi đã xác nhận thông tin CCCD
- When: Tôi thực hiện Liveness Check (nhìn thẳng camera, chớp mắt...)
- Then: Hệ thống phân tích và xác nhận khuôn mặt thật trong ≤ 5 giây
- And: Nếu thất bại, thông báo lý do và cho thử lại (tối đa 3 lần)

Priority: Must Have | Story Points: 8
```

**US-008: Đối chiếu khuôn mặt với ảnh CCCD**
```
As a: New Customer
I want to: Hệ thống tự động đối chiếu khuôn mặt của tôi với ảnh trên CCCD
So that: Xác nhận rằng người đang đăng ký chính là chủ sở hữu CCCD đó

Acceptance Criteria:
- Given: Tôi đã hoàn thành Liveness Check
- When: Hệ thống chạy Face Matching
- Then: Kết quả trả về trong ≤ 5 giây
- And: Tỷ lệ ≥ 85% → Duyệt tự động; < 85% → MANUAL_REVIEW hoặc retry

Priority: Must Have | Story Points: 8
```

**US-009: Xác minh thông tin với CSDL Quốc gia**
```
As a: New Customer
I want to: Hệ thống tự động xác minh CCCD của tôi với cơ sở dữ liệu Bộ Công an
So that: Đảm bảo CCCD của tôi là hợp lệ và chưa bị làm giả

Acceptance Criteria:
- Given: Face Matching thành công
- When: Hệ thống gọi API CSDL Quốc gia
- Then: Nhận kết quả trong ≤ 5 giây
- And: CCCD hợp lệ → Tiếp tục; CCCD không hợp lệ → Từ chối với thông báo rõ ràng

Priority: Must Have | Story Points: 5
```

**US-010: Kiểm tra danh sách đen (Blacklist)**
```
As a: eKYC System
I want to: Tự động kiểm tra thông tin KH với danh sách AML và Blacklist
So that: Ngân hàng không mở tài khoản cho các đối tượng bị cấm

Acceptance Criteria:
- Given: Thông tin KH đã được xác minh
- When: Hệ thống tra cứu AML/Blacklist
- Then: Kết quả trả về trong ≤ 2 giây
- And: Nếu có trong danh sách đen → Từ chối ngay và tạo báo cáo tự động

Priority: Must Have | Story Points: 5
```

**US-011: Nhận số tài khoản tự động**
```
As a: New Customer
I want to: Nhận số tài khoản ngân hàng ngay sau khi thông tin được xác minh
So that: Tôi có thể sử dụng dịch vụ ngân hàng ngay lập tức, không cần chờ đợi

Acceptance Criteria:
- Given: Tất cả các bước xác minh đã thành công
- When: Hệ thống tích hợp với Core Banking để cấp số tài khoản
- Then: Số tài khoản được cấp trong ≤ 5 giây
- And: Toàn bộ quy trình hoàn thành trong ≤ 5 phút

Priority: Must Have | Story Points: 5
```

**US-012: Nhận thông báo xác nhận mở tài khoản thành công**
```
As a: New Customer
I want to: Nhận SMS và email xác nhận khi tài khoản được mở thành công
So that: Tôi biết chính xác số tài khoản và có thể bắt đầu sử dụng

Acceptance Criteria:
- Given: Tài khoản vừa được cấp
- When: Hệ thống gửi thông báo
- Then: SMS đến trong ≤ 60 giây chứa số tài khoản
- And: Email đến trong ≤ 5 phút chứa hướng dẫn đầy đủ

Priority: Must Have | Story Points: 2
```

**US-013: Nhận thông báo khi hồ sơ bị từ chối**
```
As a: New Customer
I want to: Biết lý do tại sao hồ sơ của tôi bị từ chối
So that: Tôi có thể sửa lỗi và thực hiện lại hoặc đến quầy để được hỗ trợ

Acceptance Criteria:
- Given: Hồ sơ bị từ chối vì một lý do cụ thể
- When: Hệ thống gửi thông báo từ chối
- Then: Thông báo rõ lý do từ chối và hướng giải quyết tiếp theo

Priority: Must Have | Story Points: 2
```

**US-014: Tiếp tục quy trình sau khi gián đoạn**
```
As a: New Customer
I want to: Quay lại ứng dụng và tiếp tục từ bước tôi đang làm dở
So that: Tôi không phải bắt đầu lại từ đầu nếu bị mất kết nối hoặc thoát app

Acceptance Criteria:
- Given: Tôi đang ở giữa quy trình và đột ngột thoát/mất mạng
- When: Tôi mở lại app trong vòng 24 giờ
- Then: Hệ thống hiển thị tiến trình đã lưu và cho tiếp tục từ bước dở

Priority: Should Have | Story Points: 5
```

**US-015: Hồ sơ chờ xét duyệt thủ công**
```
As a: KYC Review Officer (Nhân viên thẩm định)
I want to: Xem danh sách hồ sơ cần duyệt thủ công và thông tin chi tiết
So that: Tôi có thể ra quyết định duyệt hoặc từ chối trong vòng 24 giờ

Acceptance Criteria:
- Given: Có hồ sơ ở trạng thái MANUAL_REVIEW
- When: Tôi truy cập màn hình Review
- Then: Hệ thống hiển thị đầy đủ: ảnh CCCD, ảnh selfie, điểm matching, lý do flagged
- And: Tôi có thể Approve hoặc Reject với ghi chú lý do

Priority: Must Have | Story Points: 8
```

**US-016: Báo cáo thống kê eKYC**
```
As a: Admin / Business Manager
I want to: Xem báo cáo tỷ lệ thành công/thất bại của quy trình eKYC theo ngày/tuần/tháng
So that: Tôi có thể theo dõi hiệu quả và cải thiện quy trình

Acceptance Criteria:
- Given: Tôi truy cập màn hình Reports với quyền Admin
- When: Tôi chọn khoảng thời gian cần xem
- Then: Hiển thị dashboard với: Tổng đăng ký, Tỷ lệ auto-approve, Tỷ lệ thất bại, Thời gian TB

Priority: Should Have | Story Points: 5
```

---

## PHẦN G - USE CASES

### UC-001: Đăng ký tài khoản và xác thực OTP

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-001** | Đăng ký tài khoản và xác thực OTP |
| **Actor(s)** | New Customer, SMS Gateway, eKYC Platform |
| **Pre-conditions** | Khách hàng có app ABC Bank, SĐT chưa đăng ký trong hệ thống |
| **Main Success Scenario** | 1. KH mở app và chọn "Mở tài khoản mới" <br>2. KH nhập họ tên, SĐT, email, ngày sinh <br>3. Hệ thống validate dữ liệu <br>4. Hệ thống gửi OTP qua SMS <br>5. KH nhập OTP <br>6. Hệ thống xác thực OTP thành công <br>7. Hệ thống chuyển sang bước chụp CCCD |
| **Alternative Flows** | ALT-1: OTP hết hạn → Cho gửi lại (max 3 lần) <br>ALT-2: SĐT đã tồn tại → Thông báo và redirect sang đăng nhập |
| **Exception Flows** | EXC-1: Nhập OTP sai 5 lần → Khóa phiên 30 phút <br>EXC-2: SMS Gateway không phản hồi → Retry 2 lần, sau đó thông báo lỗi |
| **Post-conditions** | Phiên eKYC được tạo với SĐT đã xác thực; KH chuyển sang bước 2 |
| **Related US** | US-002, US-003 |

### UC-002: Thu thập và OCR CCCD

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-002** | Thu thập và OCR CCCD |
| **Actor(s)** | New Customer, OCR Engine, eKYC Platform |
| **Pre-conditions** | Phiên eKYC đang hoạt động, KH đã xác thực OTP, KH có CCCD hợp lệ |
| **Main Success Scenario** | 1. App hiển thị hướng dẫn chụp mặt trước CCCD <br>2. KH đặt CCCD vào khung và chụp <br>3. App auto-detect và crop ảnh <br>4. Tương tự với mặt sau <br>5. Upload ảnh lên server <br>6. OCR Engine phân tích và trích xuất dữ liệu <br>7. Hiển thị dữ liệu trích xuất cho KH xác nhận |
| **Alternative Flows** | ALT-1: Ảnh không rõ → Thông báo lý do cụ thể, yêu cầu chụp lại (max 5 lần) <br>ALT-2: KH sửa thông tin OCR sai → Ghi log điều chỉnh |
| **Exception Flows** | EXC-1: Upload thất bại do mạng → Retry tự động 3 lần <br>EXC-2: OCR timeout → Hiển thị lỗi, hướng dẫn thử lại |
| **Post-conditions** | Thông tin CCCD được lưu vào hồ sơ eKYC (trạng thái: OCR_COMPLETED) |
| **Related US** | US-004, US-005, US-006 |

### UC-003: Xác thực khuôn mặt (Biometric Verification)

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-003** | Xác thực khuôn mặt (Biometric Verification) |
| **Actor(s)** | New Customer, Face Recognition System, eKYC Platform |
| **Pre-conditions** | UC-002 hoàn thành thành công; Có ảnh khuôn mặt từ CCCD |
| **Main Success Scenario** | 1. App hướng dẫn KH thực hiện Liveness Check <br>2. Thu thập video/ảnh selfie <br>3. Liveness Engine phân tích: phát hiện mặt thật/giả <br>4. Chụp ảnh selfie chất lượng cao <br>5. Face Matching: So sánh selfie với ảnh CCCD <br>6. Điểm matching ≥ 85% → Xác thực thành công |
| **Alternative Flows** | ALT-1: Điểm matching 70-84% → Cho thử lại 1 lần <br>ALT-2: Điều kiện ánh sáng kém → Hiển thị gợi ý cải thiện điều kiện |
| **Exception Flows** | EXC-1: Liveness phát hiện gian lận → Từ chối ngay, alert security team <br>EXC-2: Điểm matching < 70% sau 3 lần → MANUAL_REVIEW |
| **Post-conditions** | Biometric verification hoàn thành; Trạng thái: BIOMETRIC_VERIFIED hoặc MANUAL_REVIEW |
| **Related US** | US-007, US-008 |

### UC-004: Xác minh dữ liệu với CSDL Quốc gia

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-004** | Xác minh dữ liệu với CSDL Quốc gia |
| **Actor(s)** | eKYC Platform, Cổng CSDL Quốc gia (API Bộ Công an) |
| **Pre-conditions** | UC-003 thành công; Có số CCCD và thông tin cá nhân từ OCR |
| **Main Success Scenario** | 1. eKYC Platform gọi API CSDL Quốc gia <br>2. Truyền: Số CCCD, Họ tên, Ngày sinh <br>3. CSDL Quốc gia trả về kết quả xác minh <br>4. Thông tin khớp → Xác minh thành công |
| **Alternative Flows** | ALT-1: Thông tin lệch nhỏ (dấu, chính tả) → So sánh fuzzy, alert để review |
| **Exception Flows** | EXC-1: API timeout → Retry 3 lần; Nếu vẫn thất bại → Queue để xử lý sau <br>EXC-2: CCCD không tồn tại trong CSDL → Từ chối ngay |
| **Post-conditions** | CCCD được xác minh là hợp lệ; Trạng thái: GOVERNMENT_VERIFIED |
| **Related US** | US-009 |

### UC-005: Kiểm tra AML và Blacklist

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-005** | Kiểm tra AML và Blacklist |
| **Actor(s)** | eKYC Platform, AML System |
| **Pre-conditions** | UC-004 thành công |
| **Main Success Scenario** | 1. eKYC Platform gửi thông tin KH đến AML System <br>2. AML System tra cứu các danh sách: Blacklist NHNN, FATF, UN Sanctions <br>3. KH không có trong bất kỳ danh sách nào → Cho phép tiếp tục |
| **Exception Flows** | EXC-1: KH có trong danh sách đen → Từ chối ngay, tạo báo cáo STR, alert Compliance team <br>EXC-2: AML System không phản hồi → Tạm giữ hồ sơ, alert kỹ thuật |
| **Post-conditions** | KH được xác nhận không trong danh sách đen; Trạng thái: AML_CLEARED |
| **Related US** | US-010 |

### UC-006: Cấp số tài khoản tự động

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-006** | Cấp số tài khoản tự động |
| **Actor(s)** | eKYC Platform, Core Banking System |
| **Pre-conditions** | UC-004 và UC-005 đều thành công; Hồ sơ ở trạng thái READY_TO_ACTIVATE |
| **Main Success Scenario** | 1. eKYC Platform gọi API Core Banking <br>2. Truyền đầy đủ thông tin KH <br>3. Core Banking tạo hồ sơ khách hàng (CIF) <br>4. Core Banking cấp số tài khoản 16 số duy nhất <br>5. Trả về: accountId, accountNumber, status=ACTIVE |
| **Exception Flows** | EXC-1: Core Banking không phản hồi → Retry 3 lần, sau đó Queue bất đồng bộ <br>EXC-2: Trùng số tài khoản → Core Banking tự generate số mới |
| **Post-conditions** | Tài khoản được tạo với trạng thái ACTIVE; Số dư ban đầu = 0 |
| **Related US** | US-011 |

### UC-007: Gửi thông báo xác nhận

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-007** | Gửi thông báo xác nhận |
| **Actor(s)** | eKYC Platform, SMS Gateway, Email Service, Notification Service |
| **Pre-conditions** | UC-006 thành công; Có số tài khoản đã được cấp |
| **Main Success Scenario** | 1. Gửi SMS với số tài khoản <br>2. Gửi email chào mừng với thông tin đầy đủ <br>3. Gửi push notification trên app <br>4. Cập nhật trạng thái trên màn hình app |
| **Exception Flows** | EXC-1: SMS Gateway lỗi → Retry sau 60 giây, tối đa 3 lần |
| **Post-conditions** | KH đã nhận thông báo; Màn hình app hiển thị "Chúc mừng! Tài khoản đã được mở thành công" |
| **Related US** | US-012 |

### UC-008: Duyệt thủ công hồ sơ (Manual Review)

| Thuộc tính | Chi tiết |
|-----------|---------|
| **UC-008** | Duyệt thủ công hồ sơ (Manual Review) |
| **Actor(s)** | KYC Review Officer, eKYC Platform, Core Banking |
| **Pre-conditions** | Có hồ sơ ở trạng thái MANUAL_REVIEW |
| **Main Success Scenario** | 1. Officer đăng nhập vào hệ thống Review <br>2. Xem danh sách hồ sơ cần duyệt <br>3. Mở chi tiết hồ sơ: ảnh CCCD, ảnh selfie, điểm matching, lý do flagged <br>4. Officer ra quyết định APPROVE hoặc REJECT <br>5. Nếu APPROVE → Tiến hành UC-006 <br>6. Nếu REJECT → Gửi thông báo từ chối cho KH |
| **Exception Flows** | EXC-1: Hồ sơ không được duyệt trong 24h → Hệ thống tự động reject và thông báo |
| **Post-conditions** | Hồ sơ được xử lý (APPROVED hoặc REJECTED); Lịch sử thao tác được ghi log |
| **Related US** | US-015 |

---

## PHẦN H - EXECUTIVE SUMMARY

### Tóm tắt điều hành

**Dự án:** ABC Bank eKYC Platform  
**Mục tiêu:** Số hóa hoàn toàn quy trình mở tài khoản, đạt "Zero Manual Operation"

**Điểm nổi bật:**
- Hệ thống xử lý **8 Use Cases** và **16 User Stories** với **28 Functional Requirements** và **22 Non-Functional Requirements**
- Quy trình eKYC hoàn thành trong **≤ 5 phút** cho trường hợp tốt nhất
- Đảm bảo tuân thủ **Thông tư 16/2020/TT-NHNN** và **Nghị định 13/2023/NĐ-CP**

**Top 5 Rủi ro kỹ thuật và nghiệp vụ:**

| # | Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|--------|--------|---------------------|
| 1 | API CSDL Quốc gia không ổn định | Cao | Implement circuit breaker, queue bất đồng bộ |
| 2 | Tấn công deepfake vượt qua Liveness | Cao | Áp dụng passive + active liveness, cập nhật model định kỳ |
| 3 | Core Banking downtime khi cao điểm | Trung bình | Load testing, auto-scaling, fallback queue |
| 4 | Rò rỉ dữ liệu sinh trắc học | Cao | Không lưu raw biometric, mã hóa AES-256 |
| 5 | Tỷ lệ từ chối tự động cao (False Negative) | Trung bình | Tinh chỉnh ngưỡng matching, cải thiện UX hướng dẫn chụp ảnh |

**Đề xuất lộ trình triển khai:**
- **Phase 1 (3 tháng):** Core eKYC Flow - Đăng ký, OCR, Liveness, Cấp tài khoản
- **Phase 2 (2 tháng):** Tích hợp CSDL Quốc gia, AML nâng cao, Manual Review Portal
- **Phase 3 (2 tháng):** NFC chip reading, Analytics Dashboard, AI model cải tiến

---

*Tài liệu này được tạo với sự hỗ trợ của AI Assistant (Antigravity) đóng vai Senior Business Analyst.*  
*Phiên bản: 1.0 | Ngày: 2026-07-16*
