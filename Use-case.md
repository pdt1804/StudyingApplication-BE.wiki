## II. SƠ ĐỒ USECASE

### 1. Sơ đồ USECASE tổng quát
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/ac7b2ba2-850e-4f17-9212-b2fbd02849ae)

### 2. USECASE Chức năng đăng nhập
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/9bef844f-217f-4626-9ab9-08098d2b2839)

### 2.1 đăng nhập

| Mô tả | Cho phép người dùng xác thực và đăng nhập vào tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Truy cập vào ứng dụng<br> 2. Người dùng điền đầy đủ thông tin username và password sau đó ấn vào button đăng nhập <br> 3. Hệ thông kiểm tra tính hợp lý chính xác. <br> 4. Thông báo thành công khi xác thực người dùng thành công, ngược lại không thành công nếu không tồn tại người dùng và yêu cầu nhập lại thông tin.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Không có | 
| Post-condition | Thông báo thành công/ thất bại.|
| Điểm mở rộng | Không có |

### 2.2 Đăng ký tài khoản

| Mô tả | Cho phép người dùng tạo tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Truy cập vào ứng dụng <br> 2. Người dùng chọn chức năng sau: • Đăng ký tài khoản <br> 3. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo tạo thành công khi được ghi vào CSDL hoặc tạo thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User ấn vào button "Đã có tài khoản", Quay trở lại màn hình đăng nhập | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Không có | 
| Post-condition | Thông báo tạo thành công/ thất bại.|
| Điểm mở rộng | Không có |

### 2.3 Quên mật khẩu

| Mô tả | Cho phép người dùng lấy lại tài khoản bằng cách đổi mật khẩu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Truy cập vào ứng dụng<br> 2. Người dùng chọn chức năng sau: • Quên mật khẩu <br> 3. Chọn 1 trong 2 cách là nhập vào mã khôi phục hoặc gửi mã xác nhận qua email <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi xác nhận thành công và cho người dùng đổi mật khẩu, ngược lại nếu xác nhận không thành công thì thông báo mã khôi phục đã nhập không đúng và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy”, thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Không có | 
| Post-condition | Thông báo xác nhận thành công/ thất bại.|
| Điểm mở rộng | Không có |

### 3. USECASE Quản lý thông báo
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/2679423f-7f94-411b-80cb-9a99ef38f38f)

#### 3.1 Thêm thông báo (Tạo và gửi thông báo)
| Mô tả | Cho phép người dùng thêm các đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Người dùng chọn chức năng sau: • Soạn thông báo <br> 3. Người dùng nhập đầy đủ thông tin đối tượng gửi đến (id) và nội dung thông báo. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong soạn thông báo) thì tắt màn hình thêm/gửi hoặc thêm/gửi thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm/gửi bị thoát đi và bắt đầu lại dòng 1 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là nhà tuyển dụng hoặc người lao động đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo thêm/gửi thành công/thất bại.|
| Điểm mở rộng | Không có |

#### 3.2 Xóa thông báo
| Mô tả | Cho phép người dùng xóa một đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Người dùng chọn chức năng sau: • Xoá thông báo <br> 3. Chọn đối tượng cần xóa và click vào checkbox để đánh dấu xoá <br> 4. Ấn vào Dutton xoá và ấn vào Button chắc chắn <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Nếu Click lại Button xoá thì sẽ trở lại bước 1 | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là nhà tuyển dụng hoặc người lao động đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 3.3 Xem thông báo
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Người dùng chọn thông báo muốn mở ra xem <br> | 
| Dòng sự kiện phụ | Chọn “trở lại” để chấm dứt thao tác xem trở về dòng sự kiện 1.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là nhà tuyển dụng hoặc người lao động đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 3.4 Lấy tất cả thông báo của user
| Mô tả | Cho phép người dùng lấy tất cả đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Hệ thống thực hiện tra cứu thông tin thông báo tương ứng với người dùng tài khoản. <br> 3. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là nhà tuyển dụng hoặc người lao động đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.5 Tìm kiếm thông báo
| Mô tả | Cho phép người dùng tìm kiếm đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Gõ vào thanh tìm kiếm nội dung cần tìm kiếm, hệ thống sẽ lọc các header có nội dung tương ứng. <br> 3. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là nhà tuyển dụng hoặc người lao động đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |


### 4. USECASE Quản lý tài khoản

![quản lý phiếu](https://github.com/pdt1804/CNPM/assets/93442902/09260c5d-a838-4429-a1bd-a6ebc3e7a270)

![quản lý mượn trả sách_nguoidung](https://github.com/pdt1804/CNPM/assets/93442902/24c5eff2-526d-46b9-bb5f-9691286981bf)

#### 4.1 Thêm phiếu mượn/trả
| Mô tả | Cho phép người dùng thêm phiếu mượn trả| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách <br> 2. Chọn thêm mới 1 đối tượng <br> 3. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 4.2 Sửa trạng thái phiếu
| Mô tả | Cho phép người dùng chỉnh sửa một trạng thái phiếu mượn trả| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả <br> 2. Chọn  đối tượng cần sửa <br> 3. Thay đổi thông tin đối tượng. <br> 4. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 5. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 4.3 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng phiếu mượn trả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả <br> 2. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 3. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 4. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 4.4 Xuất phiếu mượn trả

| Mô tả | Cho phép người dùng in phiếu mượn trả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu mượn trả <br> 2. Chọn  đối tượng cần in phiếu <br> 3. Xác nhận in phiếu. <br> 4. Hệ thống đưa ra phương án in đối tượng. <br> 5. Thông báo thành công khi in thành công hoặc thất bại khi in thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 2. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo in thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 4.5 Phiếu thu
##### 4.5.1 Thêm
| Mô tả | Cho phép người dùng thêm phiếu thu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu thu <br> 2. Chọn thêm mới 1 đối tượng <br> 3. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 2 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 4.5.2 In phiếu

| Mô tả | Cho phép người dùng in phiếu thu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu thu <br> 2. Chọn  đối tượng cần in phiếu thu <br> 3. Xác nhận in phiếu thu. <br> 4. Hệ thống đưa ra phương án in đối tượng. <br> 5. Thông báo thành công khi in thành công hoặc thất bại khi in thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 2. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo in thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 4.5.3 Tìm kiếm phiếu thu
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một phiếu phạt theo tên đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu thu. <br> 2. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 3. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 4. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |


### 5. USECASE Quản lý báo cáo

![quản lý báo cáo](https://github.com/pdt1804/CNPM/assets/93442902/2c0eae07-6cc4-4b3e-9abf-2aa993422045)

#### 5.1 Báo cáo sách trả trễ

##### 5.1.1 Thêm

| Mô tả | Cho phép người dùng thêm báo cáo sách trả trễ | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Sách trả trễ <br> 3. Chọn tạo báo cáo. | 
| Dòng sự kiện phụ | Không có |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.1.2 In

| Mô tả | Cho phép người dùng in báo cáo sách trả trễ | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Sách trả trễ <br> 3. Chọn tạo báo cáo. <br> 4. Xác nhận in báo cáo. <br> 5. Hệ thống đưa ra phương án in báo cáo. <br> 6. Thông báo thành công khi in thành công hoặc thất bại khi in báo cáo thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 3. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |


#### 5.2 Báo cáo sách mượn theo thể loại
##### 5.2.1 Thêm

| Mô tả | Cho phép người dùng thêm báo cáo sách mượn theo thể loại dựa theo ngày mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Mượn theo thể loại <br> 3. Chọn tạo báo cáo. | 
| Dòng sự kiện phụ | Không có |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.2.2 In

| Mô tả | Cho phép người dùng in báo cáo sách mượn theo thể loại dựa theo ngày mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Mượn theo thể loại <br> 3. Chọn tạo báo cáo. <br> 4. Xác nhận in báo cáo. <br> 5. Hệ thống đưa ra phương án in báo cáo. <br> 6. Thông báo thành công khi in thành công hoặc thất bại khi in báo cáo thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 3. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.2.3 Xóa
| Mô tả | Cho phép người dùng xóa báo cáo sách mượn theo thể loại. | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Mượn theo thể loại <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

### 6. USECASE Quản lý người dùng

![quản lý người dùng](https://github.com/pdt1804/CNPM/assets/93442902/d819fa35-fa9a-4aad-9f8b-509245b17eeb)
#### 6.1 Người dùng

##### 6.1.1 Thêm

| Mô tả | Cho phép người dùng thêm các người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 6.1.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.1.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.1.4 Tìm kiếm

| Mô tả | Cho phép người dùng tìm kiếm một đối tượng người dùng khác | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 6.2 Nhóm người dùng

##### 6.2.1 Thêm

| Mô tả | Cho phép người dùng thêm các nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 6.2.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.2.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Chọn đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.2.4 Tìm kiếm

| Mô tả | Cho phép người dùng tìm kiếm một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

##### 6.2.5 Phân quyền
| Mô tả | Cho phép người dùng phân quyền cho một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Click vào button edit của đối tượng mong muốn phân quyền <br> 4. Thay đổi thông tin quyền hạn của đối tượng đó. <br> 5. Xác nhận lưu quyền hạn của đối tượng. <br> 6. Hiển thị thông báo thành công lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 7. USECASE Quản lý quy định thư viện

![quy định](https://github.com/pdt1804/CNPM/assets/93442902/661d3f44-6624-4499-b5a2-59ca5621fa03)

| Mô tả | Cho phép người dùng thay đổi quy định của thư viện | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Thay đổi quy định <br> 2. Thay đổi quy định theo yêu cầu của người dùng <br> 3. Click vào button Lưu <br> 4. Hiển thị thông báo thành công lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 8. USECASE Quản lí thông tin tài khoản
![thông tin tài khoản](https://github.com/pdt1804/CNPM/assets/93442902/cfc2f485-8452-4a82-a2cd-a9b6f4bc1389)

#### 8.1 Đăng nhập
| Mô tả | Cho phép người dùng chỉnh đăng nhập vào tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Khởi động ứng dụng <br> 2. Nhập thông tin yêu cầu <br> 3. Bấm vào button Đăng nhập. <br> 4. Hệ thống kiểm tra thông tin nhập vào có đúng hay không <br> 5. Thông báo thành công khi đăng nhập thành công hoặc thất bại khi đăng nhập thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư | 
| Post-condition | Thông báo đổi mật khẩu thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 8.2 Đổi mật khẩu
| Mô tả | Cho phép người dùng chỉnh sửa mật khẩu của tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng tài khoản <br> 2. Người dùng chọn chức năng sau: • Đổi mật khẩu <br> 3. Nhập thông tin yêu cầu (mật khẩu hiện tại, mật khẩu mới và xác nhận lại mật khẩu mới) <br> 4. Bấm vào button Lưu thay đổi. <br> 5. Hệ thống kiểm tra thông tin nhập vào, mật khẩu hiện tại đúng hay không, mật khẩu mới và xác nhận lại mật khẩu mới có giống nhau không <br> 6. Thông báo thành công khi đổi thành công hoặc thất bại khi đổi thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác đổi mật khẩu và trả về màn hình giao diện thông tin tài khoản. Nếu thông tin không đúng thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo đổi mật khẩu thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 8.3 Quên mật khẩu
| Mô tả | Cho phép người dùng chỉnh cập nhật lại mật khẩu của tài khoản khi quên mật khẩu| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Khởi động ứng dụng <br> 2. Chọn chức năng "Quên mật khẩu" <br> 3. Nhập thông tin yêu cầu <br> 4. Bấm vào button Lưu thay đổi <br> 5. Hệ thống kiểm tra thông tin nhập vào cặp thông tin username và email có trùng khớp không <br> 6. Thông báo gửi mã thành công khi thực hiện thao tác chính xác và chuyển đến hộp thoại đổi mật khẩu. Thất bại chuyển đến kết thúc <br> 7. Nhập thông tin yêu cầu (mã xác nhận, mật khẩu mới và xác nhận lại mật khẩu mới) <br> 8. Bấm vào button Lưu thay đổi. <br> 9. Hệ thống kiểm tra thông tin nhập vào đúng hay không <br> 10. Thông báo thành công khi đổi thành công hoặc thất bại khi đổi thất bại.|
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác đổi mật khẩu và trả về màn hình giao diện thông tin tài khoản. Nếu thông tin không đúng thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư quên mật khẩu đăng nhập | 
| Post-condition | Thông báo đổi mật khẩu thành công / thất bại.|
| Điểm mở rộng | Không có |
