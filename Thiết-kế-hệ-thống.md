## Hệ thống 3 lớp:

### Ảnh minh hoạ
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/74c0f948-d18d-49cb-892c-4f25e93e6b43)

### Frontend (Trí)
- Công nghệ là React Native
- Sử dụng máy ảo Android Studio để khởi chạy

### Backend (Thông)
- Sử dụng công nghệ là Springboot (Java), ORM (Hibernate + JPA Framework), Spring mail
- Trong kiến trúc Backend của dự án, xây dựng hệ thông xử lý 3 lớp khác:
  + Lớp ngoài cùng là Controller: Là nơi tiếp nhận request từ client và thực hiện chuyển request đến các lớp sau
  + Lớp thứ 2 là Service: Là nơi tiếp nhận xử lí các request, xử lí logic và trả lại thông tin mà client cần
  + Lớp cuối cùng là Repository: Là nơi chịu trách nhiệm giao tiếp với database để thực hiện các thao tác, quy trình như lấy dữ liệu lên, thêm. xoá, sửa dữ liệu trong database

### Database (Thông)
- Sử dụng database là mysql
- Chạy trên localhost, không deploy