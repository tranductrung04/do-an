# Mô tả biểu đồ trạng thái (13 Module)

## 1. Manage Health Profile (Quản lý hồ sơ sức khỏe)

Từ giao diện chính của người dùng, nếu chọn tab Hồ sơ cá nhân (Profile), hệ thống tải hồ sơ sức khỏe, tính toán chỉ số BMI, BMR, TDEE và lượng calo mục tiêu hằng ngày rồi chuyển sang giao diện Hồ sơ sức khỏe.
Tại giao diện Hồ sơ sức khỏe, nếu click Sửa thể chất thì chuyển sang giao diện Chỉnh sửa thể chất & Mục tiêu. Nếu click Dị ứng thì chuyển sang giao diện Quản lý dị ứng. Nếu click Chỉ số sức khỏe thì chuyển sang giao diện Chỉ số sức khỏe (hiển thị BMI, BMR, TDEE và mục tiêu nước). Nếu click Tuỳ chỉnh mục tiêu thì chuyển sang giao diện Tuỳ chỉnh mục tiêu dinh dưỡng. Nếu click Áp dụng trên biểu ngữ đề xuất tính lại thì hệ thống tính lại TDEE và calo mục tiêu rồi giữ nguyên giao diện Hồ sơ sức khỏe. Nếu chuyển sang tab khác thì kết thúc.
Tại giao diện Chỉnh sửa thể chất & Mục tiêu, sau khi cập nhật các chỉ số cơ thể hoặc mục tiêu cân nặng rồi click Lưu hồ sơ thể chất (hoặc click Đóng), hệ thống tính lại BMI, TDEE, calo mục tiêu và quay về giao diện Hồ sơ sức khỏe.
Tại giao diện Quản lý dị ứng, sau khi chọn hoặc bỏ chọn các dị ứng rồi click Lưu danh sách dị ứng (hoặc click Đóng), hệ thống quay về giao diện Hồ sơ sức khỏe.
Tại giao diện Chỉ số sức khỏe, sau khi xem BMI, BMR, TDEE và click Đóng thì quay về giao diện Hồ sơ sức khỏe.
Tại giao diện Tuỳ chỉnh mục tiêu dinh dưỡng, sau khi điều chỉnh lượng calo mục tiêu hoặc tỷ lệ đa lượng rồi click Lưu mục tiêu (hoặc click Đóng), hệ thống quay về giao diện Hồ sơ sức khỏe.

## 2. Log Meals (Ghi nhật ký bữa ăn)

Từ giao diện chính của người dùng, nếu chọn tab Nhật ký (Diary), hệ thống chuyển sang giao diện Nhật ký bữa ăn hằng ngày.
Tại giao diện Nhật ký bữa ăn hằng ngày, nếu click Thêm (+) tại một khung giờ/bữa ăn (chọn loại bữa: Sáng/Trưa/Tối/Bữa phụ) thì chuyển sang giao diện Tìm kiếm món ăn. Nếu chọn một món ăn đã ghi thì chuyển sang giao diện Chi tiết món ăn. Nếu click Xóa (×) trên một món đã ghi thì hệ thống xóa món đó, cập nhật tổng hợp dinh dưỡng trong ngày (calo, macro) và giữ nguyên giao diện Nhật ký bữa ăn hằng ngày. Nếu chuyển sang tab khác thì kết thúc.
Tại giao diện Tìm kiếm món ăn, nếu tìm kiếm và chọn một món ăn thì chuyển sang giao diện Chi tiết món ăn. Nếu chọn Quét AI (AI Meal Scan) thì chuyển sang giao diện Chụp ảnh nhận diện món ăn. Nếu chọn Quét mã vạch thì chuyển sang giao diện Quét mã vạch. Nếu chọn Tạo món ăn tùy chỉnh thì chuyển sang giao diện Tạo món ăn tùy chỉnh. Nếu click Quay lại thì quay về giao diện Nhật ký bữa ăn hằng ngày.
Tại giao diện Chi tiết món ăn, sau khi chọn buổi ăn, khẩu phần và click Lưu vào nhật ký (hoặc Cập nhật nhật ký), hệ thống lưu bản ghi, cập nhật tổng hợp dinh dưỡng trong ngày (calo, macro) và quay về giao diện Nhật ký bữa ăn hằng ngày.
Tại giao diện Chụp ảnh nhận diện món ăn, sau khi chụp hoặc chọn ảnh món ăn thì chuyển sang giao diện Kết quả nhận diện món ăn. Nếu click Quay lại thì quay về giao diện Tìm kiếm món ăn.
Tại giao diện Kết quả nhận diện món ăn, nếu chọn buổi ăn và click Lưu vào nhật ký thì hệ thống ghi nhận món ăn, cập nhật tổng hợp dinh dưỡng trong ngày (calo, macro) và quay về giao diện Nhật ký bữa ăn hằng ngày. Nếu click Chụp lại thì quay về giao diện Chụp ảnh nhận diện món ăn. Nếu chọn Tìm kiếm thủ công thì chuyển sang giao diện Tìm kiếm món ăn.
Tại giao diện Quét mã vạch, nếu quét thành công sản phẩm khớp thì chuyển sang giao diện Chi tiết món ăn. Nếu không tìm thấy sản phẩm và chọn Nhập thủ công thì chuyển sang giao diện Tạo món ăn tùy chỉnh. Nếu click Quay lại thì quay về giao diện Tìm kiếm món ăn.
Tại giao diện Tạo món ăn tùy chỉnh, sau khi nhập thông tin món ăn và click Lưu và ghi thì hệ thống tạo món mới, cập nhật tổng hợp dinh dưỡng trong ngày (calo, macro) và quay về giao diện Nhật ký bữa ăn hằng ngày.

## 3. Manage Custom Foods (Quản lý món ăn tùy chỉnh)

Từ giao diện chính của người dùng, nếu chọn chức năng Tìm kiếm món ăn thì chuyển sang giao diện Tìm kiếm món ăn.
Tại giao diện Tìm kiếm món ăn, nếu chọn tab Tạo bởi tôi thì chuyển sang giao diện Danh sách món ăn tùy chỉnh.
Tại giao diện Danh sách món ăn tùy chỉnh, nếu click Tạo thực phẩm thì chuyển sang giao diện Nhập thông tin món ăn tùy chỉnh (Bước 1). Nếu chọn một món ăn tùy chỉnh trong danh sách thì chuyển sang giao diện Chi tiết món ăn tùy chỉnh. Nếu click Quay lại thì kết thúc.
Tại giao diện Chi tiết món ăn tùy chỉnh, nếu click Sửa món tùy chỉnh thì chuyển sang giao diện Nhập thông tin món ăn tùy chỉnh (Bước 1). Nếu click Xóa món tùy chỉnh thì chuyển sang hộp thoại Xác nhận xóa. Nếu click Quay lại thì quay về giao diện Danh sách món ăn tùy chỉnh.
Tại giao diện Nhập thông tin món ăn tùy chỉnh (Bước 1), sau khi nhập thông tin cơ bản và click Tiếp tục thì chuyển sang giao diện Nhập dinh dưỡng món ăn tùy chỉnh (Bước 2). Nếu click Quay lại thì quay về giao diện Danh sách món ăn tùy chỉnh (hoặc quay về giao diện Chi tiết món ăn tùy chỉnh khi đang sửa).
Tại giao diện Nhập dinh dưỡng món ăn tùy chỉnh (Bước 2), nếu click Lưu thực phẩm thì hệ thống lưu món ăn và quay về giao diện Danh sách món ăn tùy chỉnh. Nếu click Lưu và ghi thì hệ thống lưu món ăn, ghi vào nhật ký bữa ăn và kết thúc. Nếu click Quay lại thì quay về giao diện Nhập thông tin món ăn tùy chỉnh (Bước 1).
Tại hộp thoại Xác nhận xóa, nếu click Xóa thì hệ thống xóa món ăn và quay về giao diện Danh sách món ăn tùy chỉnh. Nếu click Hủy thì quay về giao diện Chi tiết món ăn tùy chỉnh.

## 4. View Personalized Meal Plan Suggestions (Xem gợi ý thực đơn cá nhân hóa)

Từ giao diện chính của người dùng, nếu chọn tab Thực đơn (Meal Plan), hệ thống chuyển sang giao diện Tổng quan thực đơn.
Tại giao diện Tổng quan thực đơn, nếu click Tạo thực đơn AI thì chuyển sang giao diện Chọn thời gian & Mục tiêu calo (Bước 1). Nếu chọn một thực đơn hoặc click Xem chi tiết thì chuyển sang giao diện Chi tiết thực đơn. Nếu click Áp dụng vào Nhật ký hôm nay thì hệ thống thêm các món gợi ý vào nhật ký bữa ăn và kết thúc. Nếu chuyển sang tab khác thì kết thúc.
Tại giao diện Chọn thời gian & Mục tiêu calo (Bước 1), sau khi chọn số ngày và calo mục tiêu rồi click Tiếp tục thì chuyển sang giao diện Chọn ngân sách (Bước 2). Nếu click Quay lại thì quay về giao diện Tổng quan thực đơn.
Tại giao diện Chọn ngân sách (Bước 2), sau khi chọn mức ngân sách hằng ngày và click Tiếp tục thì chuyển sang giao diện Chọn dị ứng & Tạo thực đơn (Bước 3). Nếu click Quay lại thì quay về giao diện Chọn thời gian & Mục tiêu calo (Bước 1).
Tại giao diện Chọn dị ứng & Tạo thực đơn (Bước 3), sau khi chọn các thành phần dị ứng cần loại trừ và click Tạo thực đơn AI, hệ thống sinh thực đơn cá nhân hóa theo calo, dị ứng, ngân sách rồi chuyển sang giao diện Chi tiết thực đơn. Nếu click Quay lại thì quay về giao diện Chọn ngân sách (Bước 2).
Tại giao diện Chi tiết thực đơn, nếu click Đổi món thì chuyển sang giao diện Chọn món thay thế. Nếu click Áp dụng vào Nhật ký ngày thì hệ thống thêm các món gợi ý vào nhật ký bữa ăn và kết thúc. Nếu click Quay lại thì quay về giao diện Tổng quan thực đơn.
Tại giao diện Chọn món thay thế, sau khi chọn món thay thế (hoặc click Đóng) thì quay về giao diện Chi tiết thực đơn.

## 5. Chat with Nutrition Chatbot (Trò chuyện với Chatbot dinh dưỡng)

Từ giao diện chính của người dùng, nếu chọn Trợ lý Kallo AI (Chatbot dinh dưỡng), hệ thống bắt đầu cuộc trò chuyện mới và chuyển sang giao diện Trò chuyện dinh dưỡng.
Tại giao diện Trò chuyện dinh dưỡng, nếu nhập tin nhắn (hoặc chọn câu hỏi gợi ý) và click Gửi thì hệ thống gửi tin nhắn, hiển thị phản hồi từ AI và giữ nguyên giao diện Trò chuyện dinh dưỡng. Nếu click biểu tượng Lịch sử trò chuyện thì chuyển sang giao diện Lịch sử trò chuyện. Nếu click Quay lại thì kết thúc.
Tại giao diện Lịch sử trò chuyện, nếu chọn một cuộc trò chuyện cũ thì hệ thống tải lại nội dung và chuyển sang giao diện Trò chuyện dinh dưỡng. Nếu click Xóa (×) trên một cuộc trò chuyện thì chuyển sang hộp thoại Xác nhận xóa cuộc trò chuyện. Nếu click Quay lại thì quay về giao diện Trò chuyện dinh dưỡng.
Tại hộp thoại Xác nhận xóa cuộc trò chuyện, nếu click Xác nhận thì hệ thống xóa cuộc trò chuyện và quay về giao diện Lịch sử trò chuyện. Nếu click Hủy thì quay về giao diện Lịch sử trò chuyện.

## 6. View Dashboard Overview (Xem tổng quan Dashboard)

Từ giao diện chính của người dùng, nếu chọn tab Trang chủ (Home), hệ thống chuyển sang giao diện Tổng quan Dashboard.
Tại giao diện Tổng quan Dashboard, nếu chọn một ngày trên thanh tuần thì hệ thống cập nhật tổng hợp calo và macro theo ngày đó và giữ nguyên giao diện Tổng quan Dashboard. Nếu click tiêu đề Lịch tháng thì chuyển sang giao diện Lịch tháng. Nếu click Xem báo cáo thì chuyển sang giao diện Báo cáo thống kê dinh dưỡng. Nếu click thẻ Cân nặng gần nhất thì chuyển sang giao diện Thống kê cân nặng. Nếu chuyển sang tab khác thì kết thúc.
Tại giao diện Lịch tháng, sau khi chọn ngày (hoặc click Đóng) thì quay về giao diện Tổng quan Dashboard.
Tại giao diện Báo cáo thống kê dinh dưỡng, nếu chọn bộ lọc Ngày hoặc Tuần (hoặc chuyển kỳ trước/sau) thì hệ thống cập nhật biểu đồ calo, macro, xu hướng cân nặng và giữ nguyên giao diện Báo cáo thống kê dinh dưỡng. Nếu click Quay lại thì quay về giao diện Tổng quan Dashboard.
Tại giao diện Thống kê cân nặng, nếu chọn bộ lọc 1 tháng, 6 tháng hoặc 12 tháng (hoặc chuyển kỳ trước/sau) thì hệ thống cập nhật biểu đồ tiến độ cân nặng và giữ nguyên giao diện Thống kê cân nặng. Nếu click Quay lại thì quay về giao diện Tổng quan Dashboard.

## 7. Manage Friends (Quản lý bạn bè)

Từ giao diện chính của người dùng, nếu chọn Game Hub thì chuyển sang giao diện Game Hub.
Tại giao diện Game Hub, nếu chọn Danh sách bạn bè thì chuyển sang giao diện Danh sách bạn bè.
Tại giao diện Danh sách bạn bè, nếu click Thêm bạn thì chuyển sang giao diện Tìm kiếm bạn bè. Nếu click biểu tượng Lời mời kết bạn thì chuyển sang giao diện Lời mời kết bạn. Nếu chọn một người bạn trong danh sách thì chuyển sang giao diện Hồ sơ bạn bè. Nếu click Tùy chọn và chọn Hủy kết bạn thì chuyển sang hộp thoại Xác nhận hủy kết bạn. Nếu click Quay lại thì kết thúc.
Tại giao diện Tìm kiếm bạn bè, nếu nhập tên hoặc mã kết bạn thì hệ thống tìm kiếm người dùng và giữ nguyên giao diện Tìm kiếm bạn bè. Nếu click + Kết bạn thì hệ thống gửi lời mời kết bạn và giữ nguyên giao diện Tìm kiếm bạn bè. Nếu click Quay lại thì quay về giao diện Danh sách bạn bè.
Tại giao diện Lời mời kết bạn, nếu click Chấp nhận thì hệ thống chấp nhận lời mời và giữ nguyên giao diện Lời mời kết bạn. Nếu click Từ chối thì chuyển sang hộp thoại Xác nhận từ chối lời mời. Nếu click Quay lại thì quay về giao diện Danh sách bạn bè.
Tại hộp thoại Xác nhận từ chối lời mời, nếu click Từ chối (hoặc click Hủy) thì quay về giao diện Lời mời kết bạn.
Tại giao diện Hồ sơ bạn bè, nếu click Hủy kết bạn thì chuyển sang hộp thoại Xác nhận hủy kết bạn. Nếu click Quay lại thì quay về giao diện Danh sách bạn bè.
Tại hộp thoại Xác nhận hủy kết bạn, nếu click Đồng ý hủy thì hệ thống xóa bạn bè và quay về giao diện Danh sách bạn bè. Nếu click Hủy thì quay về giao diện Danh sách bạn bè (hoặc quay về giao diện Hồ sơ bạn bè).

## 8. Manage Users (Quản lý người dùng - Admin)

Từ giao diện chính của Quản trị viên, nếu chọn Quản lý người dùng thì chuyển sang giao diện Danh sách người dùng.
Tại giao diện Danh sách người dùng, nếu nhập từ khóa tìm kiếm hoặc chọn bộ lọc Vai trò/Trạng thái thì hệ thống lọc danh sách và giữ nguyên giao diện Danh sách người dùng. Nếu mở menu thao tác và click Khóa/Mở khóa hoặc Phân quyền thì hệ thống cập nhật trực tiếp và giữ nguyên giao diện Danh sách người dùng. Nếu click tên người dùng hoặc Xem chi tiết thì chuyển sang giao diện Chi tiết người dùng. Nếu thoát khỏi Quản lý người dùng thì kết thúc.
Tại giao diện Chi tiết người dùng, nếu click Khóa tài khoản (khi đang hoạt động) thì chuyển sang hộp thoại Xác nhận khóa tài khoản. Nếu click Mở khóa tài khoản (khi đang bị khóa) thì hệ thống mở khóa trực tiếp và giữ nguyên giao diện Chi tiết người dùng. Nếu click Phân quyền thì chuyển sang hộp thoại Phân quyền. Nếu click Quay lại thì quay về giao diện Danh sách người dùng.
Tại hộp thoại Xác nhận khóa tài khoản, nếu click Khóa tài khoản thì hệ thống khóa tài khoản và quay về giao diện Chi tiết người dùng. Nếu click Hủy thì quay về giao diện Chi tiết người dùng.
Tại hộp thoại Phân quyền, nếu chọn vai trò (USER hoặc ADMIN) và click Lưu phân quyền thì hệ thống cập nhật vai trò và quay về giao diện Chi tiết người dùng. Nếu click Hủy thì quay về giao diện Chi tiết người dùng.

## 9. Manage Foods (Quản lý món ăn - Admin)

Từ giao diện chính của Quản trị viên, nếu chọn Quản lý món ăn thì chuyển sang giao diện Danh sách món ăn.
Tại giao diện Danh sách món ăn, nếu click Thêm món ăn thì chuyển sang giao diện Biểu mẫu món ăn. Nếu click tên món ăn hoặc Sửa thì chuyển sang giao diện Biểu mẫu món ăn. Nếu click Ẩn/Hiện món ăn thì hệ thống đổi trạng thái hiển thị trực tiếp và giữ nguyên giao diện Danh sách món ăn. Nếu click Duyệt món người dùng gửi thì chuyển sang giao diện Hàng đợi duyệt món ăn. Nếu thoát khỏi Quản lý món ăn thì kết thúc.
Tại giao diện Biểu mẫu món ăn, nếu click Lưu món ăn hoặc Lưu nháp thì hệ thống lưu và quay về giao diện Danh sách món ăn. Nếu click Hủy hoặc Quay lại thì quay về giao diện Danh sách món ăn (hoặc quay về giao diện Hàng đợi duyệt món ăn khi mở từ thao tác Sửa rồi duyệt).
Tại giao diện Hàng đợi duyệt món ăn, nếu click Duyệt hoặc Từ chối thì hệ thống xử lý và giữ nguyên giao diện Hàng đợi duyệt món ăn. Nếu click Sửa rồi duyệt thì chuyển sang giao diện Biểu mẫu món ăn. Nếu click Xem so sánh trùng lặp thì chuyển sang hộp thoại So sánh trùng lặp. Nếu click Quay lại thì quay về giao diện Danh sách món ăn.
Tại hộp thoại So sánh trùng lặp, nếu click Đóng hoặc Đã hiểu thì quay về giao diện Hàng đợi duyệt món ăn.

## 10. Manage Ingredients (Quản lý nguyên liệu - Admin)

Từ giao diện chính của Quản trị viên, nếu chọn Quản lý nguyên liệu thì chuyển sang giao diện Danh sách nguyên liệu.
Tại giao diện Danh sách nguyên liệu, nếu click Thêm nguyên liệu thì chuyển sang giao diện Ngăn nhập nguyên liệu. Nếu click Sửa thì chuyển sang giao diện Ngăn nhập nguyên liệu. Nếu gạt nút Kích hoạt/Vô hiệu hóa thì hệ thống cập nhật trạng thái và giữ nguyên giao diện Danh sách nguyên liệu. Nếu thoát khỏi Quản lý nguyên liệu thì kết thúc.
Tại giao diện Ngăn nhập nguyên liệu, nếu gạt nút Đánh dấu dị ứng và chọn thẻ dị ứng thì giữ nguyên giao diện Ngăn nhập nguyên liệu. Nếu click Lưu thì hệ thống lưu nguyên liệu và quay về giao diện Danh sách nguyên liệu. Nếu click Hủy thì quay về giao diện Danh sách nguyên liệu.

## 11. Manage Badges (Quản lý huy hiệu - Admin)

Từ giao diện chính của Quản trị viên, nếu chọn Quản lý huy hiệu thì chuyển sang giao diện Danh sách huy hiệu.
Tại giao diện Danh sách huy hiệu, nếu click Tạo huy hiệu thì chuyển sang giao diện Ngăn nhập huy hiệu. Nếu click Sửa thì chuyển sang giao diện Ngăn nhập huy hiệu. Nếu gạt nút Kích hoạt/Vô hiệu hóa thì hệ thống cập nhật trạng thái và giữ nguyên giao diện Danh sách huy hiệu. Nếu thoát khỏi Quản lý huy hiệu thì kết thúc.
Tại giao diện Ngăn nhập huy hiệu, sau khi nhập hoặc chỉnh sửa thông tin huy hiệu rồi click Lưu thì hệ thống lưu huy hiệu và quay về giao diện Danh sách huy hiệu. Nếu click Hủy thì quay về giao diện Danh sách huy hiệu.

## 12. Manage Challenges (Quản lý thử thách - Admin)

Từ giao diện chính của Quản trị viên, nếu chọn Quản lý thử thách thì chuyển sang giao diện Danh sách thử thách.
Tại giao diện Danh sách thử thách, nếu click Tạo thử thách thì chuyển sang giao diện Ngăn nhập thử thách. Nếu click Sửa thì chuyển sang giao diện Ngăn nhập thử thách. Nếu gạt nút Kích hoạt/Vô hiệu hóa thì hệ thống cập nhật trạng thái và giữ nguyên giao diện Danh sách thử thách. Nếu thoát khỏi Quản lý thử thách thì kết thúc.
Tại giao diện Ngăn nhập thử thách, sau khi nhập hoặc chỉnh sửa thông tin thử thách rồi click Lưu thì hệ thống lưu thử thách và quay về giao diện Danh sách thử thách. Nếu click Hủy thì quay về giao diện Danh sách thử thách.

## 13. Manage Notifications (Quản lý thông báo - Admin)

Từ giao diện chính của Quản trị viên, nếu chọn Quản lý thông báo thì chuyển sang giao diện Lịch sử thông báo.
Tại giao diện Lịch sử thông báo, nếu click Tạo thông báo thì chuyển sang giao diện Tạo thông báo. Nếu click Xem chi tiết thì chuyển sang hộp thoại Chi tiết thông báo. Nếu thay đổi bộ lọc hoặc click Hủy lịch gửi thì hệ thống cập nhật danh sách và giữ nguyên giao diện Lịch sử thông báo. Nếu thoát khỏi Quản lý thông báo thì kết thúc.
Tại giao diện Tạo thông báo, sau khi nhập nội dung và chọn đối tượng nhận, nếu click Gửi ngay thì hệ thống gửi thông báo và quay về giao diện Lịch sử thông báo. Nếu chọn Hẹn giờ gửi, chọn ngày giờ và click Lên lịch gửi thì hệ thống lên lịch và quay về giao diện Lịch sử thông báo. Nếu click Lưu nháp thì hệ thống lưu nháp và quay về giao diện Lịch sử thông báo. Nếu click Hủy thì quay về giao diện Lịch sử thông báo.
Tại hộp thoại Chi tiết thông báo, nếu click Đóng thì quay về giao diện Lịch sử thông báo.
