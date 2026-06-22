1. Nội dung Prompt sau khi tối ưu
Vai trò: Hãy đóng vai trò là một Kiến trúc sư phần mềm (Software Architect) kiêm Chuyên gia tối ưu hệ thống phân tán.

Ngữ cảnh: Tôi đang thiết kế một dịch vụ gửi thông báo (Notification Service) qua Email và SMS cho hệ thống có quy mô 1 triệu người dùng khi có sự kiện khuyến mãi lớn. Nếu xử lý đồng bộ (Synchronous), hệ thống chắc chắn sẽ bị quá tải và nghẽn mạng (Timeout). Tôi cần chuyển dịch sang kiến trúc xử lý bất đồng bộ (Asynchronous processing).

Mục tiêu & Yêu cầu kỹ thuật (Multiple Options & Trade-offs):
Đừng vội viết mã nguồn ngay. Hãy đề xuất ít nhất 3 phương án kiến trúc xử lý bất đồng bộ khác nhau trong hệ sinh thái Java/Spring Boot (ví dụ: giải pháp nội bộ Spring, giải pháp Message Broker, v.v.). Tổng hợp và so sánh 3 phương án này bằng một Bảng so sánh chi tiết bao gồm các tiêu chí: Cơ chế hoạt động, Ưu điểm, Nhược điểm, Khả năng mở rộng (Scalability), và Độ phức tạp khi triển khai.

Phân tích giả định (What-if Scenario):
Hãy phân tích kịch bản rủi ro: "Điều gì xảy ra nếu hệ thống đang gửi thông báo thì ứng dụng Spring Boot đột ngột bị sập (Crash) hoặc mất điện?". Khả năng bảo toàn dữ liệu (gửi bù, không làm mất thông báo của khách hàng) của từng phương án trên ra sao?

Định dạng: Trình bày bảng so sánh bằng định dạng Markdown và phân tích kịch bản giả định một cách súc tích.

2. Các phương án giải pháp kiến trúc (Mô phỏng đầu ra của AI)

Phương án 1: Spring @Async + ThreadPoolTaskExecutor

Cơ chế hoạt động: Hệ thống tạo một Thread mới trong bộ nhớ tạm (In-memory) từ Thread Pool được cấu hình sẵn để xử lý tác vụ gửi thông báo ẩn dưới nền.
Ưu điểm: Cực kỳ đơn giản, không yêu cầu cài đặt hay cấu hình thêm bất kỳ hạ tầng phụ trợ nào bên ngoài, giúp lập trình viên viết code và triển khai rất nhanh.
Nhược điểm: Tiêu tốn trực tiếp tài nguyên RAM của ứng dụng chính. Rất khó kiểm soát và quản lý hàng đợi nếu số lượng thông báo vượt quá giới hạn chịu tải của bộ nhớ.
Khả năng mở rộng: Rất kém. Hệ thống chỉ có thể mở rộng theo chiều dọc (Vertical Scale) bằng cách nâng cấp phần cứng (CPU, RAM) cho máy chủ chứa ứng dụng.

Phương án 2: Sử dụng Message Broker (RabbitMQ / Apache Kafka)

Cơ chế hoạt động: Ứng dụng chính đẩy toàn bộ yêu cầu thông báo vào một hàng đợi trung gian nằm ở một server độc lập. Các ứng dụng Worker phía sau sẽ tiến hành nhận (consume) tin nhắn từ hàng đợi này để xử lý gửi đi.
Ưu điểm: Khả năng mở rộng độc lập giữa bên gửi và bên nhận cực tốt. Hệ thống chịu tải rất cao và hỗ trợ sẵn các cơ chế xử lý lỗi mạnh mẽ như tự động thử lại (retry) hay trì hoãn (backoff).
Nhược điểm: Làm tăng chi phí vận hành hệ thống do phải duy trì, quản lý hạ tầng phần cứng riêng cho Message Broker. Đòi hỏi cấu hình phức tạp và lập trình viên phải có kiến thức sâu về hệ thống phân tán.
Khả năng mở rộng: Rất tốt. Hỗ trợ mở rộng theo chiều ngang (Horizontal Scale) dễ dàng bằng cách bật thêm nhiều máy chủ Worker chạy song song khi lượng thông báo tăng đột biến.

Phương án 3: Sử dụng Database làm Queue (Transactional Outbox Pattern)

Cơ chế hoạt động: Khi có sự kiện, thông báo sẽ được lưu trực tiếp vào một bảng log trong cơ sở dữ liệu (ví dụ: Notification_Log) với trạng thái chờ xử lý (PENDING). Một tiến trình chạy ngầm (Spring Scheduler) sẽ quét bảng này theo chu kỳ để tìm và gửi thông báo đi.
Ưu điểm: Đảm bảo tính toàn vẹn dữ liệu tuyệt đối (Atomicity) theo giao dịch của Database (nếu lưu thông tin nghiệp vụ thành công thì mới lưu thông báo). Quản trị viên rất dễ dàng truy vết và kiểm tra trạng thái của từng dòng dữ liệu.
Nhược điểm: Tạo ra áp lực đọc/ghi dữ liệu (I/O) liên tục và rất lớn lên Database chính, hoàn toàn không phù hợp cho các kịch bản cần gửi thông báo với tần suất lớn trong thời gian thực (Real-time).
Khả năng mở rộng: Trung bình. Năng lực xử lý của toàn bộ giải pháp này bị nghẽn và phụ thuộc hoàn toàn vào giới hạn chịu tải của hệ quản trị cơ sở dữ liệu chính.

3. Phân tích kịch bản giả định (What-if Scenario)
Kịch bản: Ứng dụng bị sập đột ngột (Crash) khi đang trong quá trình xử lý gửi 1 triệu thông báo.

Đối với Phương án 1 (Spring @Async): Rủi ro mất mát dữ liệu cao nhất. Vì hàng đợi công việc nằm hoàn toàn trong bộ nhớ (In-memory Queue). Khi ứng dụng sập, toàn bộ các tác vụ gửi thông báo đang xếp hàng chờ sẽ bị xóa sạch và không thể khôi phục để gửi bù.

Đối với Phương án 2 (Message Broker): An toàn cao. Nếu Broker được cấu hình lưu dữ liệu xuống đĩa cứng (Durable Queue) và Worker bật cơ chế xác nhận (Manual Acknowledgement), khi ứng dụng sập, các tin nhắn chưa xử lý xong vẫn nằm nguyên trên hàng đợi. Khi ứng dụng khởi động lại, Worker sẽ tiếp tục consume và gửi bù mà không mất dữ liệu.

Đối với Phương án 3 (Database Queue): An toàn nhất về mặt nghiệp vụ. Do trạng thái giao dịch được lưu trữ persistent dưới Database với trạng thái PENDING. Khi hệ thống sập và bật lại, tiến trình quét (Scheduler) sẽ tự động tìm các bản ghi chưa có trạng thái SUCCESS để thực hiện gửi lại từ điểm bị ngắt quãng.