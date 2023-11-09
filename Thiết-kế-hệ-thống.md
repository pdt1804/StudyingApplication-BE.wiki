## Hệ thống: mô hình 3 lớp MVC

### Ảnh minh hoạ mô hình
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/ba13d86b-f6ca-4e8c-bf31-317ea324e9b0)

### View (Frontend) (Trí)
- Công nghệ là React Native
- Sử dụng máy ảo Android Studio để khởi chạy

### Controller (Backend) (Thông)
- Sử dụng công nghệ là Springboot (Java), ORM (Hibernate + JPA Framework), Spring mail
- Trong kiến trúc Backend của dự án, xây dựng hệ thông xử lý 3 lớp khác:
  + Lớp ngoài cùng là Controller: Là nơi tiếp nhận request từ client và thực hiện chuyển request đến các lớp sau
  + Lớp thứ 2 là Service: Là nơi tiếp nhận xử lí các request, xử lí logic và trả lại thông tin mà client cần
  + Lớp cuối cùng là Repository: Là nơi chịu trách nhiệm giao tiếp với database để thực hiện các thao tác, quy trình như lấy dữ liệu lên, thêm. xoá, sửa dữ liệu trong database
  + Ảnh minh hoạ kiến trúc: 

![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/76841eb8-55b4-4fef-977d-44ca45efce0c)

### Model (Database) (Thông)
- Sử dụng database là mysql
- Chạy trên localhost, không deploy