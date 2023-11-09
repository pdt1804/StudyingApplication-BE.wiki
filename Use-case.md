## SƠ ĐỒ USECASE

### 1. Sơ đồ USECASE tổng quát
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/dadecc02-e64c-47d3-89bd-e6c208952dd1)

### 2. USECASE Quản lí tài khoản
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/45f630e8-8a8b-49bb-bb53-fa040a4d0eb5)

#### 2.1 Đăng nhập

| Mô tả | Cho phép người dùng xác thực và đăng nhập vào tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Truy cập vào ứng dụng<br> 2. Người dùng điền đầy đủ thông tin username và password sau đó ấn vào button đăng nhập <br> 3. Hệ thông kiểm tra tính hợp lý chính xác. <br> 4. Thông báo thành công khi xác thực người dùng thành công, ngược lại không thành công nếu không tồn tại người dùng và yêu cầu nhập lại thông tin.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Không có | 
| Post-condition | Thông báo thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 2.2 Đăng ký tài khoản

| Mô tả | Cho phép người dùng tạo tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Truy cập vào ứng dụng <br> 2. Người dùng chọn chức năng sau: • Đăng ký tài khoản <br> 3. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo tạo thành công khi được ghi vào CSDL hoặc tạo thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User ấn vào button "Đã có tài khoản", Quay trở lại màn hình đăng nhập | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Không có | 
| Post-condition | Thông báo tạo thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 2.3 Quên mật khẩu

| Mô tả | Cho phép người dùng lấy lại tài khoản bằng cách đổi mật khẩu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Truy cập vào ứng dụng<br> 2. Người dùng chọn chức năng sau: • Quên mật khẩu <br> 3. Chọn 1 trong 2 cách là nhập vào mã khôi phục hoặc gửi mã xác nhận qua email <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi xác nhận thành công và cho người dùng đổi mật khẩu, ngược lại nếu xác nhận không thành công thì thông báo mã khôi phục đã nhập không đúng và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy”, thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Không có | 
| Post-condition | Thông báo xác nhận thành công/ thất bại.|
| Điểm mở rộng | Không có |

### 3. USECASE Quản lý thông báo
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/5bfe31b9-847f-4a3b-9845-8b828e26e7c1)

#### 3.1 Thêm thông báo (Tạo và gửi thông báo)
| Mô tả | Cho phép người dùng thêm các đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập và mở nhóm học tập muốn gửi thông báo <br> 2. Người dùng chọn chức năng sau: • Soạn thông báo <br> 3. Người dùng nhập đầy đủ nội dung thông báo. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong soạn thông báo) thì tắt màn hình thêm/gửi hoặc thêm/gửi thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm/gửi bị thoát đi và bắt đầu lại dòng 1 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo thêm/gửi thành công/thất bại.|
| Điểm mở rộng | Không có |

#### 3.2 Xóa thông báo
| Mô tả | Cho phép người dùng xóa một đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Người dùng chọn chức năng sau: • Xoá thông báo <br> 3. Chọn đối tượng cần xóa và click vào checkbox để đánh dấu xoá <br> 4. Ấn vào Dutton xoá và ấn vào Button chắc chắn <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Nếu Click lại Button xoá thì sẽ trở lại bước 1 | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 3.3 Xem thông báo
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Người dùng chọn thông báo muốn mở ra xem <br> | 
| Dòng sự kiện phụ | Chọn “trở lại” để chấm dứt thao tác xem trở về dòng sự kiện 1.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 3.4 Lấy tất cả thông báo của user
| Mô tả | Cho phép người dùng lấy tất cả đối tượng thông báo của user| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Hệ thống thực hiện tra cứu thông tin thông báo tương ứng với người dùng tài khoản. <br> 3. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.5 Tìm kiếm thông báo
| Mô tả | Cho phép người dùng tìm kiếm đối tượng thông báo | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý thông báo <br> 2. Gõ vào thanh tìm kiếm nội dung cần tìm kiếm, hệ thống sẽ lọc các header có nội dung tương ứng. <br> 3. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |


### 4. USECASE Quản lý thông tin cá nhân
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/0f6b1444-2420-4bed-b15a-a9aa37060bee)

#### 4.1 Xem thông tin cá nhân
| Mô tả | Cho phép người dùng lấy tất cả thông tin của tài khoản| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Thông tin người dùng <br> 2. Hệ thống thực hiện tra cứu thông tin tương ứng với người dùng tài khoản. <br> 3. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 4.2 Sửa thông tin cá nhân
| Mô tả | Cho phép người dùng chỉnh sửa thông tin cá nhân| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Thông tin người dùng, chọn button chỉnh sửa thông tin cá nhân <br> 2. Chọn mục cần sửa <br> 3. Thay đổi thông tin mục cần chỉnh sửa. <br> 4. Ấn vào button lưu để hệ thống kiểm tra tính hợp lệ của thông tin. <br> 5. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 1. | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 4.3 Đổi mật khẩu
| Mô tả | Cho phép người dùng đổi mật khẩu tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Thông tin người dùng, chọn button đổi mật khẩu <br> 2. Nhập vào đó các thông tin yêu cầu của hệ thống <br> 3. Hệ thống thực hiện xác thực các thông tin đã nhập có đúng hay không. <br> 4. Thông báo thành công khi cập nhật ở CSDL còn thông báo thất bại khi gặp thất bại do lỗi xác thực thông tin không hợp lệ| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 1.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 5. USECASE Quản lý bạn bè
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/6c9090f1-7cde-43c8-9b4b-82fdca73f746)

#### 5.1 Thêm bạn bè
| Mô tả | Cho phép người dùng thêm bạn bè | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè <br> 2. Vào bạn bè chúng ta muốn kết bạn <br> 3. Ấn vào kết bạn
| Dòng sự kiện phụ | Có thể bấm lại vào button kết bạn sau khi đã bấm kết bạn để thu hồi lời mời kết bạn |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 5.2 Xoá bạn bè
| Mô tả | Cho phép người dùng xoá bạn bè | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè <br> 2. Vào bạn bè chúng ta muốn xoá kết bạn <br> 3. Ấn vào xoá kết bạn
| Dòng sự kiện phụ | Không có |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 5.3 Tìm kiếm bạn bè
| Mô tả | Cho phép người dùng tìm kiếm bạn bè theo ID | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè, chọn mục tìm kiếm <br> 2. Chọn phương thức tìm kiếm trong 3 phương thức trên <br> 3. Hệ thống sẽ lọc ra (những) người phù hợp gửi đến bạn để bạn chọn và kết bạn.
| Dòng sự kiện phụ | Nếu ấn vào button "trở lại" ở bước 3 thì sẽ quay về bước 2 để thực hiện tìm kiếm mới, Nếu ấn vào button "trở lại" ở bước 2 thì sẽ quay về bước 1 để thực hiện chọn cách tìm kiếm khác|
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 5.4 Quản lí danh sách kết bạn chờ xác nhận
##### 5.4.1 Xác nhận kết bạn
| Mô tả | Cho phép người dùng xác nhận 1 lời mời kết bạn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè <br> 2. Chọn mục Lời mời kết bạn <br> 3. Hệ thống sẽ lọc và hiển thị danh sách. <br> 4. Ấn vào button xác nhận nếu bạn muốn kết bạn với người dùng đã gửi.
| Dòng sự kiện phụ | Không có|
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.4.2 Từ chối kết bạn
| Mô tả | Cho phép người dùng từ chối 1 lời mời kết bạn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè <br> 2. Chọn mục Lời mời kết bạn <br> 3. Hệ thống sẽ lọc và hiển thị danh sách. <br> 4. Ấn vào button từ chối nếu bạn muốn từ chối lời mời kết bạn với người dùng đã gửi.
| Dòng sự kiện phụ | Không có|
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 5.5 Lấy danh sách bạn bè của user
| Mô tả | Hiển thị danh sách người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè, chọn mục tìm kiếm <br> 2. Hệ thống sẽ load dữ liệu để hiển thị danh sách bạn bè của user|
| Dòng sự kiện phụ | Không có|
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 5.6 Xem thông tin user
| Mô tả | Hiển thị thông tin người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí bạn bè, chọn mục tìm kiếm hoặc gõ vào thanh tìm kiếm nội dung tìm kiếm <br> 2. Chọn user muốn xem thông tin <br> 3. Hệ thống sẽ load thông tin user đó lên để hiển thị ra|
| Dòng sự kiện phụ | Không có|
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### 6. USECASE Quản lý nhóm học tập
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/bdf2529f-40ca-4b7a-96f3-b508e45a3e15)

#### 6.1 Thêm nhóm học tập
| Mô tả | Cho phép người dùng thêm các nhóm học tập | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Người dùng chọn chức năng sau: • Tạo nhóm học tập <br> 3. Chọn thêm các thành viên và nhập tên nhóm <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo thành công khi được ghi vào CSDL, hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm nhóm bị thoát đi và bắt đầu lại dòng 1 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 6.2 Xóa nhóm học tập
| Mô tả | Cho phép người dùng xóa một đối tượng nhóm học tập (rời nhóm)| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Mở nhóm cần rời khỏi ra, chọn phần cài đặt và ấn vào button rời nhóm <br> 3. Hệ thống sẽ kiểm tra để xoá nhóm <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 6.3 Sửa thông tin nhóm học tập
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng nhóm học tập | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Mở nhóm cần chỉnh sửa ra, chọn phần cài đặt <br> 3. Ấn vào button chỉnh sửa, thay đổi thông tin đối tượng cần chỉnh sửa. <br> 4. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 5. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 2.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 6.4 Tìm kiếm nhóm học tập
| Mô tả | Cho phép người dùng tìm kiếm một nhóm học tập | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Người dùng chọn chức năng sau: • tìm kiếm (icon kính lúp) <br> 3. Nhập vào khung tìm kiếm ID của nhóm học tập (Không tìm kiếm theo tên hay bất kì gì khác để bảo mật tính riêng tư cho nhóm học tập) <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Có thể ấn button huỷ để quay lại sự kiện 1| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 6.5 Xem nhóm học tập
| Mô tả | Cho phép người dùng xem thông tin một nhóm học tập | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Người dùng có thể chọn nhóm học tập được load lên hoặc những nhóm học tập được tìm kiếm <br> 3. Hệ thống sẽ load và hiển thị thông tin nhóm| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 6.6 Tham gia nhóm học tập
| Mô tả | Cho phép người dùng tham gia một nhóm học tập | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Người dùng chọn chức năng sau: • tìm kiếm (icon kính lúp) <br> 3. Nhập vào khung tìm kiếm ID của nhóm học tập (Không tìm kiếm theo tên hay bất kì gì khác để bảo mật tính riêng tư cho nhóm học tập) <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện. <br> 6. Người dùng có thể click vào nhóm tham gia để xem thông tin nhóm và ấn tham gia nhóm để tham gia| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 6.7 Hiển thị tất cả các nhóm của user
| Mô tả | Cho phép hiển thị tất cả các nhóm đã tham gia của người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhóm học tập <br> 2. Hệ thống sẽ load danh sách nhóm đã tham gia của user và hiển thị nó ra giao diện| 
| Dòng sự kiện phụ | Có thể ấn button huỷ để quay lại sự kiện 1| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 7. USECASE Quản lý tài liệu (PDF, Word,...)
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/c1271a95-daa8-4ee5-b814-fc082c0e90d0)

#### 7.1 Thêm tài liệu
| Mô tả | Cho phép người dùng thêm tài liệu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập, chọn nhóm học tập, bấm vào mục tại liệu <br> 2. Bấm vào thêm tài liệu <br> 3. Chọn tài liệu muốn thêm và ấn xác nhận <br> 4. Hệ thống sẽ load lại danh sách tài liệu sau khi đã thêm thành công.| 
| Dòng sự kiện phụ | Ở sự kiện 3, bấm vào button huỷ thì sẽ quay lại sự kiện 1| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 7.2 Xoá tài liệu
| Mô tả | Cho phép người dùng xoá tài liệu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập, chọn nhóm học tập, bấm vào mục tại liệu <br> 2. Bấm vào button xoá ở tài liệu muốn xoá <br> 3. Ấn vào button chắc chắn xoá <br> 4. Hệ thống sẽ load lại danh sách tài liệu sau khi đã xoá thành công.| 
| Dòng sự kiện phụ | Ở sự kiện 3, nếu click vào button huỷ sẽ quay lại sự kiện 1| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 7.3 Xem tài liệu
| Mô tả | Cho phép người dùng xem tài liệu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập, chọn nhóm học tập, bấm vào mục tại liệu <br> 2. Click vào tài liệu bạn muốn mở ra xem <br> | 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 7.4 Hiển thị tất cả tài liệu của nhóm
| Mô tả | Cho phép người dùng xem tất cả tài liệu của nhóm | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập <br> 2. Chọn nhóm học tập <br> 3. Bấm vào mục tại liệu| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 8. USECASE Nhắn tin, trao đổi (cho bạn bè hoặc nhóm học tập)
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/f4d0e5c9-0648-400f-870c-154583e499a7)

#### 8.1 Soạn và gửi tin nhắn
| Mô tả | Cho phép người dùng gửi tin nhắn cho người dùng khác hoặc gửi trong nhóm học tập | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập muốn nhắn hoặc vào quản lí bạn bè -> chọn bạn bè muốn nhắn <br> 2. Soạn nội dung muốn nhắn ở thanh tin nhắn <br> 3. Ấn vào gửi tin nhắn <br> | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 8.2 Load cuộc trò chuyện
| Mô tả | Hiển thị cuộc trò chuyện | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập muốn nhắn hoặc vào quản lí bạn bè -> chọn bạn bè muốn nhắn <br> 2. Hệ thống sẽ tự động load cuộc trò chuyên và hiển thị lên giao diện | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### 9. USECASE Quản lí chủ đề thảo luận
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/2fcae51b-0c04-482e-9f09-5103785342d1)

#### 9.1 Thêm đề tài thảo luận
| Mô tả | Thêm đề tài thảo luận | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập muốn thêm <br> 2. Chọn mục thảo luận <br> 3. Chọn Đề tài <br> 4. Bấm vào thêm đề tài <br> 5. Nhập tên đề tài mới và ấn thêm | 
| Dòng sự kiện phụ | Tại bước 5, nếu bấm huỷ sẽ quay lại bước 3 là hiển thị các đề tài đang có trong nhóm | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 9.2 Sửa đề tài thảo luận
| Mô tả | Sửa đề tài thảo luận | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn Đề tài <br> 4. Bấm vào đề tài muốn sửa <br> 5. Nhập tên đề tài mới và ấn sửa| 
| Dòng sự kiện phụ | Tại bước 5, nếu bấm huỷ sẽ quay lại bước 3 là hiển thị các đề tài đang có trong nhóm | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 9.3 Xoá đề tài thảo luận
| Mô tả | Xoá đề tài thảo luận | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn Đề tài <br> 4. Bấm vào đề tài muốn xoá <br> 5. Ấn xoá đề tài| 
| Dòng sự kiện phụ | Tại bước 5, nếu bấm huỷ sẽ quay lại bước 3 là hiển thị các đề tài đang có trong nhóm | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 9.4 Tìm kiếm đề tài thảo luận
| Mô tả | Tìm kiếm đề tài thảo luận | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập  <br> 2. Chọn mục thảo luận <br> 3. Chọn Đề tài <br> 4. Gõ vào thành tìm kiếm tên đề tài bạn muốn <br> 5. Hệ thống sẽ lọc ra và hiển thị| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 9.5 Hiển thị tất cả đề tài trong nhóm
| Mô tả | Hiển thị tất cả đề tài trong nhóm | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học <br> 2. Chọn mục thảo luận <br> 3. Chọn Đề tài <br> 4. Hệ thống sẽ load và hiển thị ra cho ngời dùng| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### 10. USECASE Quản lí bài đăng thảo luận và trao đổi
![image](https://github.com/pdt1804/SE121.O11.PMCL/assets/128351905/d09ca5e8-6264-4e79-b57f-4285f5c78405)

#### 10.1 Tạo bài đăng
| Mô tả | Tạo bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Click tạo bài đăng <br> 4. Điền đầy đủ nội dung bài đăng và ấn đăng bài| 
| Dòng sự kiện phụ | Ở bước 4, nếu bấm quay lai sẽ quay lại bước 2 | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.2 Sửa bài đăng
| Mô tả | Sửa bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Click bài đăng muốn sửa <br> 4. Chỉnh sửa thông tin và bấm xác nhận| 
| Dòng sự kiện phụ | Ở bước 4, nếu bấm quay lai sẽ quay lại bước 2 | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.3 Xoá bài đăng
| Mô tả | Xoá bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Click bài đăng muốn xoá <br> 4. Bấm Xoá| 
| Dòng sự kiện phụ | Ở bước 4, nếu bấm quay lai sẽ quay lại bước 2 | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.4 Tìm kiếm bài đăng
| Mô tả | Tìm kiếm bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Nhập vào thanh tìm kiếm nội dung muốn tìm kiếm hoặc ấn lọc theo chủ đề <br> 4. Hệ thống sẽ lọc và hiển thị ra cho user| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.4 Hiển thị tất cả bài đăng
| Mô tả | Hiển thị tất cả bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Hệ thống sẽ hiển thị ra cho user tất cả bài đăng trong nhóm| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.6 Xem các comment trong bài đăng
| Mô tả | Xem các comment trong bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn xem comment của bài đăng bạn muốn xem <br> 4. Hệ thống sẽ load các comment và hiển thị ra cho user| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.7 Tạo comment bài đăng
| Mô tả | tạo comment bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn bài đăng bạn muốn comment<br> 4. Nhập nội dung comment và ấn gửi| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.8 Sửa comment bài đăng
| Mô tả | Sửa comment bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn bài đăng bạn đã comment và muốn sửa comment<br> 4. Tìm comment của bạn và bấm chỉnh sửa <br> 5. Nhập nội dung mới và bấm sửa| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.9 Xoá comment bài đăng
| Mô tả | Xoá comment bài đăng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn bài đăng bạn đã comment và muốn sửa comment<br> 4. Tìm comment của bạn và bấm Xoá | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.10 Xem các reply của comment 
| Mô tả | Xem các reply của comment  | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn xem comment của bài đăng<br> 4. Chọn xem các reply của comment <br> 5. Hệ thống sẽ lọc và hiển thị ra reply của comment và hiển thị ra cho user | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.11 Viết reply cho comment 
| Mô tả | Viết reply cho comment   | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn xem comment của bài đăng<br> 4. Chọn comment bạn muốn viết reply <br> 5. viết reply và ấn gửi | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.12 Sửa reply cho comment 
| Mô tả | Sửa reply cho comment   | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn xem comment của bài đăng<br> 4. Chọn xem reply của comment <br> 5. Tìm kiếm reply của bạn và bấm chỉnh sửa <br> 6. Nhập nội dung chỉnh sửa và ấn sửa | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

#### 10.13 Xoá reply cho comment 
| Mô tả | Xoá reply cho comment   | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng quản lí nhóm học tập -> chọn nhóm học tập <br> 2. Chọn mục thảo luận <br> 3. Chọn xem comment của bài đăng<br> 4. Chọn xem reply của comment <br> 5. Tìm kiếm reply của bạn và bấm xoá | 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |


### Lưu trữ hình ảnh các diagram
[Lưu trữ các Diagram (Use Case Diagram, Activity Diagram, Class Diagram)](https://drive.google.com/drive/folders/1WJBpY1g_x8K4IgFvEt2So4-D8xuk2_Xi?usp=drive_link)