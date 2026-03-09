# 🎓 Hệ Thống Đăng Ký Học (Course Registration System)

![Thang Long University](https://img.shields.io/badge/University-Thang_Long-red?style=flat-square)
![Course](https://img.shields.io/badge/Course-OOAD-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

[cite_start]Đồ án môn học **Phân tích và thiết kế hệ thống hướng đối tượng (OOAD)**[cite: 1078]. 
[cite_start]Hệ thống đăng ký học trực tuyến được thiết kế nhằm mục đích kết nối sinh viên với các môn học một cách tiện lợi và hiệu quả, đồng thời hỗ trợ giảng viên và Admin quản lý đào tạo dễ dàng hơn[cite: 1298, 1317].

---

## 👥 Nhóm phát triển (Nhóm sinh viên)

**Giảng viên hướng dẫn:** TS. [cite_start]Vũ Lê Quỳnh Giang [cite: 1084]

| STT | Mã Sinh Viên | Họ và Tên | Nhiệm vụ chính |
| :---: | :---: | :--- | :--- |
| 1 | `A44446` | **Vũ Anh Quân** | [cite_start]Thiết kế biểu đồ hoạt động, biểu đồ tuần tự, tổng kết [cite: 1292] |
| 2 | `A44645` | **Cung Việt Anh** | [cite_start]Thiết kế giao diện, tìm hiểu cơ sở lý thuyết [cite: 1292] |
| 3 | `A46694` | **Cung Hồng Phúc** | [cite_start]Thiết kế giao diện, tìm hiểu cơ sở lý thuyết [cite: 1292] |
| 4 | `A44233` | **Nguyễn Tuấn Anh** | [cite_start]Thiết kế biểu đồ Usecase, phân rã Usecase, biểu đồ lớp và biểu đồ ERD [cite: 1292] |

---

## 🚀 Các chức năng chính (Key Features)

Hệ thống được thiết kế hướng tới 3 đối tượng người dùng chính với các phân quyền riêng biệt:

### 👨‍🎓 1. Phía Sinh Viên
* [cite_start]**Quản lý đăng ký học:** Cho phép đăng ký môn học, chọn lớp, và hủy môn học đã đăng ký trong thời hạn[cite: 1406, 1407, 1408].
* [cite_start]**Thời khóa biểu:** Xem và in thời khóa biểu lịch học cá nhân[cite: 1413, 1414].
* [cite_start]**Hỗ trợ:** Gửi yêu cầu ép cứng môn hoặc mở thêm lớp học trực tiếp tới giảng viên/khoa[cite: 1416, 1417].
* [cite_start]**Tài khoản:** Quản lý, cập nhật thông tin cá nhân và kiểm tra trạng thái tài khoản[cite: 1400, 1402, 1403].

### 👨‍🏫 2. Phía Giảng Viên
* [cite_start]**Quản lý lịch dạy:** Đăng ký lịch giảng dạy theo chuyên ngành hoặc hủy lịch khi cần thiết[cite: 1385, 1386].
* [cite_start]**Quản lý lớp học:** Xem danh sách sinh viên theo từng lớp đảm nhiệm và in lịch giảng dạy[cite: 1393, 1394].
* [cite_start]**Xử lý hỗ trợ:** Tiếp nhận đơn hỗ trợ từ sinh viên và chuyển tiếp yêu cầu lên Admin[cite: 1396, 1397].

### 👨‍💻 3. Phía Admin
* [cite_start]**Quản lý môn học & Lớp học:** Tạo mới, cập nhật, xóa môn học; mở thêm hoặc hủy lớp học[cite: 1365, 1366, 1370, 1371].
* [cite_start]**Quản lý người dùng:** Xem, cấp mới, xóa tài khoản sinh viên/giảng viên và cấp quyền truy cập[cite: 1360, 1361, 1362, 1363].
* [cite_start]**Xử lý yêu cầu:** Tiếp nhận và giải quyết các đơn hỗ trợ từ hệ thống[cite: 1376, 1377].

---

## 🛠 Tài liệu Thiết kế Hệ thống (System Design)

[cite_start]Hệ thống được thiết kế dựa trên chuẩn UML với cấu trúc rõ ràng, linh hoạt và dễ bảo trì[cite: 1351, 1353]:
* [cite_start]**Biểu đồ Use Case:** Mô tả luồng tương tác của các tác nhân (Actors) với hệ thống[cite: 1420].
* [cite_start]**Biểu đồ Lớp (Class Diagram) & ERD:** Cấu trúc dữ liệu và mối quan hệ giữa các thực thể[cite: 1497, 1547].
* [cite_start]**Biểu đồ Hoạt động (Activity Diagram):** Mô tả luồng xử lý chi tiết của từng nghiệp vụ (Đăng nhập, Đăng ký học, Hủy môn, v.v.)[cite: 1552].
* [cite_start]**Biểu đồ Tuần tự (Sequence Diagram):** Trình tự tương tác giữa các đối tượng theo thời gian thực[cite: 1606].

[cite_start]🔗 **[Xem chi tiết toàn bộ file thiết kế Diagram tại Google Drive](https://drive.google.com/drive/folders/1lRTx9KINJuO66vJA7jiAar9kk-BPYCMO?usp=sharing)** [cite: 1294]

---

## 💻 Giao diện hệ thống (UI Screenshots)

*(Lưu ý: Thay thế `link_anh_...` bằng đường dẫn tới file ảnh trong thư mục repository của bạn để ảnh hiển thị)*

<details>
  <summary><b>1. Giao diện Đăng nhập & Đăng ký</b></summary>
  <br>
  <img src="link_anh_dang_nhap" alt="Đăng nhập" width="600"/>
  <br>
  <img src="link_anh_quen_mat_khau" alt="Quên mật khẩu" width="600"/>
</details>

<details>
  <summary><b>2. Giao diện Sinh viên</b></summary>
  <br>
  <img src="link_anh_dk_mon_sv" alt="Đăng ký môn học" width="600"/>
  <br>
  <img src="link_anh_tkb_sv" alt="Thời khóa biểu" width="600"/>
</details>

<details>
  <summary><b>3. Giao diện Giảng viên</b></summary>
  <br>
  <img src="link_anh_dk_lich_day" alt="Đăng ký lịch dạy" width="600"/>
</details>

<details>
  <summary><b>4. Giao diện Admin</b></summary>
  <br>
  <img src="link_anh_admin_ql_mon" alt="Quản lý môn học" width="600"/>
</details>

---

## 🔮 Kế hoạch tương lai (Future Scope)

[cite_start]Để hoàn thiện và nâng cao chất lượng hệ thống, nhóm đề xuất các hướng phát triển sau[cite: 1757]:
1.  [cite_start]**Tối ưu hóa hệ thống:** Nâng cấp cơ sở hạ tầng để chịu tải tốt hơn trong các đợt đăng ký tín chỉ cao điểm[cite: 1758].
2.  [cite_start]**Đồng bộ dữ liệu thời gian thực:** Tự động cập nhật số lượng sinh viên đăng ký để tránh tình trạng lớp bị đầy ảo[cite: 1760].
3.  [cite_start]**Tăng trải nghiệm người dùng:** Cho phép sinh viên tùy chỉnh giao diện xem lịch học trực quan hơn[cite: 1759].
4.  [cite_start]**Tăng cường bảo mật:** Củng cố quyền riêng tư để bảo vệ an toàn tuyệt đối cho dữ liệu cá nhân của sinh viên và giảng viên[cite: 1761].
