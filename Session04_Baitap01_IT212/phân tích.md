Đáp án: Phương án B
1. Vì sao phương án B là prompt tối ưu nhất?

Phương án B chứa đầy đủ 5 thành phần của một Prompt chất lượng:

Thành phần	Có trong Prompt B?	Minh chứng
Vai trò (Role)	✅	"Hãy đóng vai trò là một Java Senior Developer"
Mục tiêu (Goal)	✅	"tái cấu trúc logic rẽ nhánh lồng nhau phức tạp thành guard clauses / return sớm"
Ngữ cảnh (Context)	✅	Đề cập rõ class DiscountService có logic rẽ nhánh lồng nhau cần refactor
Ràng buộc (Constraints)	✅	"Giữ nguyên logic nghiệp vụ", "không thay đổi kiểu dữ liệu đầu vào/đầu ra", "sử dụng Java 11"
Định dạng đầu ra (Format)	✅	"Trình bày dưới dạng mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt"
Phân tích chi tiết
1. Vai trò (Role)

Prompt yêu cầu AI đóng vai Java Senior Developer.

Điều này giúp AI:

Ưu tiên các nguyên tắc Clean Code.
Hiểu đúng khái niệm Guard Clause.
Refactor theo tư duy kỹ sư phần mềm thay vì chỉ chỉnh sửa cú pháp.
2. Mục tiêu (Goal)

Prompt nêu rõ:

"tái cấu trúc logic rẽ nhánh lồng nhau phức tạp thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)"

AI biết chính xác:

Không phải tối ưu hiệu năng.
Không phải đổi thuật toán.
Không phải viết lại hoàn toàn.
Chỉ tập trung vào chuyển nested if-else thành guard clauses.
3. Ngữ cảnh (Context)

Ngữ cảnh cho biết:

Đang làm việc với lớp DiscountService.
Logic hiện tại nhiều nhánh lồng nhau.
Mục tiêu là refactor để dễ đọc và dễ bảo trì.

Điều này giúp AI hiểu bài toán thực tế thay vì đoán ý người dùng.

4. Ràng buộc (Constraints)

Đây là phần quan trọng nhất.

Prompt yêu cầu:

Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu

Nếu không có ràng buộc này, AI có thể:

Đổi cách tính.
Tự "cải tiến" nghiệp vụ.
Gây lỗi trong hệ thống thật.

Ngoài ra:

Không thay đổi kiểu dữ liệu đầu vào/đầu ra

Giúp đảm bảo:

public double calculateDiscount(...)

vẫn giữ nguyên signature.

5. Định dạng (Format)

Prompt yêu cầu:

Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.

Lợi ích:

Nhận được code có thể copy chạy ngay.
Có giải thích để kiểm tra AI đã hiểu đúng chưa.
Dễ review hơn.
2. Tại sao loại phương án A?
   Prompt A

"Tái cấu trúc code Java trên để nó đẹp hơn."

Ưu điểm
Ngắn gọn.
Dễ viết.
Nhược điểm
Thiếu Vai trò (Role)

AI không biết cần suy nghĩ như:

Senior Developer
Architect
Junior Developer
Thiếu Mục tiêu cụ thể

"đẹp hơn" là khái niệm rất mơ hồ.

AI có thể:

Đổi tên biến.
Thêm comment.
Format lại code.
Tách method.

Nhưng không chắc sẽ dùng Guard Clause.

Thiếu Ràng buộc

AI có thể:

switch(type)

hoặc

Map<String, Function<...>>

thậm chí thay đổi luôn logic nghiệp vụ.

Thiếu Định dạng

Không biết cần:

Chỉ code
Chỉ giải thích
Hay cả hai

=> Kết quả khó kiểm soát.

Đánh giá

Prompt A quá chung chung, không đảm bảo AI thực hiện đúng yêu cầu Guard Clause và bảo toàn nghiệp vụ.

3. Tại sao loại phương án C?
   Prompt C

"Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Vấn đề lớn nhất: Sai kỹ thuật

Bài toán yêu cầu:

Refactor sang Guard Clauses

Nhưng Prompt C lại yêu cầu:

Sử dụng Stream API

Trong khi Stream API phù hợp cho:

List
Set
Collection

Ví dụ:

users.stream()
.filter(...)
.map(...)
Không phù hợp với bài toán điều kiện nghiệp vụ

Logic hiện tại là:

if (...)
if (...)
if (...)

Đây là:

Business rules
Branching logic

Không phải:

Data processing pipeline

Việc ép dùng Stream API có thể khiến code:

Khó hiểu hơn.
Phức tạp hơn.
Không đúng mục tiêu Clean Code.
Nguy cơ thay đổi logic

Do yêu cầu:

"viết ngắn gọn nhất có thể"

AI có thể:

Gộp điều kiện.
Viết ternary operator lồng nhau.
Biến code thành one-liner.

Ví dụ:

return type.equals("VIP")
? amount > 1000
? isHoliday ? amount*0.25 : amount*0.20
: amount*0.15
: amount > 500
? isHoliday ? amount*0.10 : amount*0.05
: 0;

Code ngắn hơn nhưng:

Khó đọc.
Không phải Guard Clause.
Vi phạm tinh thần Clean Code.
Thiếu ràng buộc bảo toàn nghiệp vụ

Prompt không yêu cầu:

Giữ nguyên business logic

=> AI có thể vô tình thay đổi kết quả tính toán.

Kết luận
Phương án	Đánh giá
A	❌ Quá mơ hồ, thiếu mục tiêu và ràng buộc
B	✅ Tốt nhất, đầy đủ 5 thành phần Prompt (Role, Goal, Context, Constraints, Format)
C	❌ Chọn sai kỹ thuật (Stream API), có nguy cơ làm phức tạp và thay đổi logic
Đáp án cuối cùng: B

Vì đây là phương án duy nhất xác định rõ vai trò, mục tiêu, ngữ cảnh, ràng buộc và định dạng đầu ra, đồng thời chỉ đích danh kỹ thuật cần áp dụng là Guard Clauses (return sớm) và yêu cầu giữ nguyên nghiệp vụ, nên cho kết quả chính xác và đáng tin cậy nhất.