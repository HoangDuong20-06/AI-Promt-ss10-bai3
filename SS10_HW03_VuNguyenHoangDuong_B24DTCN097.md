Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống
1. Prompt thiết kế cho Antigravity
Bạn là Senior System Analyst và Software Architect.

Hệ thống đã index toàn bộ source code của dự án Guai-api. Hãy phân tích class CartService, đặc biệt phương thức addToCart(Long userId, Long productId, int quantity).

Mục tiêu gồm hai phần:

PHẦN 1 - Phân tích mã nguồn

- Đọc toàn bộ ngữ cảnh của phương thức.
- Phân tích logic hiện tại.
- Xác định các lỗ hổng nghiệp vụ, điều kiện biên (edge cases), thiếu validate dữ liệu và các rủi ro có thể gây lỗi hệ thống.
- Giải thích nguyên nhân và hậu quả của từng lỗ hổng.
- Đánh giá mức độ nghiêm trọng (Critical/High/Medium/Low).
- Đề xuất hướng sửa tương ứng.

Đặc biệt hãy kiểm tra:

- quantity <= 0
- quantity âm
- quantity bằng 0
- quantity vượt quá tồn kho (Inventory)
- tổng số lượng sau khi cộng với số lượng đã có trong giỏ vượt quá tồn kho
- sản phẩm hết hàng
- sản phẩm không tồn tại
- overflow khi cộng quantity
- dữ liệu đồng thời (concurrent update)
- validate đầu vào còn thiếu

PHẦN 2 - Sinh tài liệu SRS

Từ kết quả phân tích, sinh mục "Business Rules" theo chuẩn IEEE 830 / SRS.

Yêu cầu:

- Đánh số BR-001, BR-002...
- Mỗi Business Rule gồm:
  - Rule ID
  - Rule Name
  - Description
  - Condition
  - System Response
  - Priority
- Chỉ mô tả nghiệp vụ, không viết code.
- Bao gồm đầy đủ các quy tắc cần thiết để vá toàn bộ lỗ hổng đã phát hiện.
- Nếu cần, bổ sung các quy tắc về tồn kho, kiểm tra dữ liệu đầu vào và xử lý lỗi.
- Kết quả trình bày dưới dạng bảng Markdown.
2. Business Rules (AI trả về sau khi phân tích)
Rule ID	Rule Name	Description	Condition	System Response	Priority
BR-001	Product Must Exist	Chỉ cho phép thêm sản phẩm còn tồn tại trong hệ thống.	Product không tồn tại.	Trả về lỗi "Product not found".	Critical
BR-002	Quantity Must Be Positive	Số lượng thêm vào giỏ phải lớn hơn 0.	quantity ≤ 0.	Từ chối yêu cầu, trả về lỗi "Quantity must be greater than zero".	Critical
BR-003	Quantity Cannot Be Negative	Không cho phép thêm số lượng âm để tránh làm giảm số lượng sản phẩm trong giỏ.	quantity < 0.	Từ chối yêu cầu.	Critical
BR-004	Product Must Be In Stock	Chỉ cho phép thêm sản phẩm còn hàng.	Inventory = 0.	Trả về lỗi "Product is out of stock".	Critical
BR-005	Requested Quantity Cannot Exceed Inventory	Số lượng yêu cầu không được vượt quá tồn kho hiện tại.	quantity > inventory.	Từ chối yêu cầu.	Critical
BR-006	Total Quantity Cannot Exceed Inventory	Nếu sản phẩm đã có trong giỏ, tổng số lượng sau khi cộng thêm không được vượt quá tồn kho.	existingQuantity + quantity > inventory.	Không cập nhật giỏ hàng và trả về lỗi phù hợp.	Critical
BR-007	Prevent Integer Overflow	Tổng số lượng sau khi cộng không được vượt giới hạn kiểu dữ liệu Integer.	existingQuantity + quantity vượt Integer.MAX_VALUE.	Từ chối cập nhật và ghi log lỗi.	High
BR-008	Validate Input Parameters	Tất cả tham số đầu vào phải hợp lệ trước khi xử lý.	userId hoặc productId null, quantity không hợp lệ.	Trả về lỗi Bad Request.	High
BR-009	Ensure Data Consistency	Cập nhật giỏ hàng phải đảm bảo tính nhất quán khi nhiều request đồng thời.	Có nhiều request thêm cùng sản phẩm cùng lúc.	Áp dụng transaction hoặc locking để tránh mất dữ liệu.	High
BR-010	Persist Updated Cart Item	Sau khi vượt qua toàn bộ kiểm tra nghiệp vụ, hệ thống mới được phép lưu CartItem.	Tất cả điều kiện hợp lệ.	Lưu hoặc cập nhật CartItem thành công.	Medium
BR-011	Audit Failed Requests	Các yêu cầu bị từ chối cần được ghi log để phục vụ kiểm toán và điều tra lỗi.	Xảy ra lỗi validate hoặc vi phạm Business Rule.	Ghi log đầy đủ thông tin request và nguyên nhân từ chối.	Medium
BR-012	Consistent Error Messages	Hệ thống phải trả về thông báo lỗi thống nhất cho tất cả trường hợp vi phạm Business Rule.	Phát sinh lỗi nghiệp vụ.	Trả về mã lỗi và thông điệp chuẩn hóa theo API Specification.	Medium
Các lỗ hổng logic được phát hiện
Không kiểm tra quantity <= 0.
Cho phép truyền quantity âm làm giảm số lượng trong giỏ hàng.
Không kiểm tra sản phẩm còn hàng hay đã hết hàng.
Không kiểm tra quantity vượt quá số lượng tồn kho.
Không kiểm tra tổng số lượng sau khi cộng vượt quá tồn kho.
Không kiểm tra tràn số nguyên (Integer Overflow) khi cộng số lượng.
Thiếu kiểm tra tham số đầu vào (userId, productId, quantity).
Thiếu cơ chế xử lý truy cập đồng thời (Concurrent Update), có thể gây mất dữ liệu khi nhiều người cùng cập nhật giỏ hàng.
Thiếu ghi log và chuẩn hóa thông báo lỗi cho các trường hợp vi phạm nghiệp vụ.