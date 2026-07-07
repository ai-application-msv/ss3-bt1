Đáp án lựa chọn: Phương án B.

Phân tích chi tiết Phương án B (Tối ưu nhất)
Phương án B là một Prompt hoàn hảo vì nó áp dụng đầy đủ và chính xác cấu trúc 5 thành phần cốt lõi. Việc cung cấp thông tin chi tiết và có cấu trúc giúp AI hiểu rõ toàn bộ bối cảnh và yêu cầu kỹ thuật, từ đó sinh ra mã nguồn chuẩn xác ngay từ lần đầu tiên.

Sự hiện diện và vai trò của từng thành phần trong Phương án B:

Role (Vai trò): "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

Vai trò: Định hướng cho AI sử dụng văn phong kỹ thuật chuẩn mực, tư duy giải quyết vấn đề theo hướng đối tượng (OOP) và áp dụng các nguyên tắc Clean Code của một kỹ sư có kinh nghiệm.

Goal (Mục tiêu): "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

Vai trò: Xác định rõ ràng hành động AI cần làm và kết quả cuối cùng mong muốn là một class Service cụ thể.

Context (Ngữ cảnh): "Dự án sử dụng Spring Boot 3.x và Java 17."

Vai trò: Rất quan trọng để tránh "ảo giác" (hallucination) công nghệ. AI sẽ sử dụng đúng các tính năng của Java 17 và tương thích với hệ sinh thái Spring Boot 3 (ví dụ: dùng Jakarta EE thay vì Javax EE).

Constraint (Ràng buộc): "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."

Vai trò: Khóa chặt các luồng logic nghiệp vụ. AI bắt buộc phải sử dụng đúng tên hàm của Repository, đúng loại Exception tùy chỉnh và tuân thủ nguyên tắc bảo mật. Điều này ngăn chặn việc AI tự "bịa" ra các logic kiểm tra không phù hợp với dự án.

Format (Định dạng): "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

Vai trò: Giúp người dùng có thể copy và sử dụng ngay lập tức đoạn mã, đồng thời dễ dàng đọc hiểu luồng xử lý thông qua các chú thích tiếng Việt đúng như yêu cầu ban đầu.

Phân tích các phương án chưa đạt chuẩn
Phương án A: "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Thành phần bị thiếu: Thiếu hoàn toàn Role, Context, Constraint (cụ thể) và Format.

Hệ quả (Garbage In, Garbage Out):

AI không biết bạn dùng phiên bản Java/Spring nào nên có thể sinh ra mã nguồn cũ (như Java 8).

Do thiếu ràng buộc cụ thể, AI có thể tự viết hàm kiểm tra email bằng cách lôi toàn bộ danh sách người dùng lên bộ nhớ (List) rồi mới duyệt qua, gây giảm hiệu năng nghiêm trọng, thay vì dùng truy vấn thẳng dưới DB như existsByEmail().

AI có thể ném ra một lỗi chung chung như RuntimeException thay vì DuplicateEmailException, làm hỏng luồng bắt lỗi toàn cục của hệ thống.

Không có định dạng rõ ràng, AI có thể viết mã lộn xộn hoặc giải thích bằng tiếng Anh.

Phương án C: "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Thành phần bị thiếu: Thiếu Role, Context (phiên bản cụ thể), Constraint (thiếu yêu cầu mã hóa mật khẩu và hàm truy vấn), Format (thiếu yêu cầu chú thích tiếng Việt và Clean Code).

Hệ quả:

Lỗ hổng bảo mật nghiêm trọng: Do thiếu ràng buộc mã hóa, AI có thể sinh mã lưu trực tiếp mật khẩu dưới dạng văn bản thô (plain text) vào cơ sở dữ liệu.

Thiếu Context phiên bản có thể dẫn đến việc dùng sai cấu hình hoặc Annotation.

Định dạng quá sơ sài, người lập trình sẽ mất thêm thời gian để tự viết lại comment giải thích cho đội nhóm hoặc phải tiếp tục "chat" qua lại với AI để nắn nót lại đoạn mã.