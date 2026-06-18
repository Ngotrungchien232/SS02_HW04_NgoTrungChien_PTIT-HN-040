# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án lựa chọn

**Phương án B**

---

## Phân tích lý do lựa chọn

Phương án B thể hiện đúng trách nhiệm học thuật và vai trò của người học khi sử dụng AI.

AI chỉ là công cụ hỗ trợ, không thay thế trách nhiệm kiểm tra và xác minh kết quả của lập trình viên. Khi AI sinh ra mã nguồn sử dụng kiểu dữ liệu `double` cho bài toán tài chính, người học cần nhận ra rằng:

- Kiểu `double` sử dụng biểu diễn số thực theo chuẩn nhị phân.
- Một số giá trị thập phân không thể biểu diễn chính xác.
- Sai số làm tròn có thể tích lũy qua nhiều lần tính lãi.
- Trong các hệ thống tài chính thực tế, sai số dù rất nhỏ cũng có thể gây ảnh hưởng lớn.

Vì vậy, người học cần:

1. Kiểm tra lại kết quả do AI tạo ra.
2. Tra cứu tài liệu Java chính thức.
3. Tìm hiểu giải pháp phù hợp là sử dụng `BigDecimal`.
4. Yêu cầu AI cải tiến mã nguồn theo tiêu chuẩn kỹ thuật tốt hơn.
5. Tự xây dựng các trường hợp kiểm thử để xác minh kết quả.

Cách làm này thể hiện:

- Tư duy phản biện.
- Khả năng kiểm chứng đầu ra của AI.
- Tinh thần liêm chính học thuật.
- Năng lực làm việc theo tiêu chuẩn kỹ thuật thực tế.

---

## Nhược điểm của phương án A

### Sao chép nguyên văn mã nguồn của AI

Nhược điểm:

- Tin tưởng hoàn toàn vào kết quả do AI sinh ra.
- Không kiểm tra tính chính xác của giải pháp.
- Không đánh giá rủi ro sai số số học trong lĩnh vực tài chính.
- Vi phạm tinh thần học tập chủ động và kiểm chứng kiến thức.

Mặc dù chương trình có thể vượt qua các bộ kiểm thử đơn giản, nhưng vẫn tồn tại lỗi thiết kế khi áp dụng vào thực tế.

=> Đây là hành vi phụ thuộc quá mức vào AI và thiếu trách nhiệm kỹ thuật.

---

## Nhược điểm của phương án C

### Thay double bằng float

Nhược điểm:

- `float` có độ chính xác thấp hơn `double`.
- Sai số làm tròn còn lớn hơn.
- Không giải quyết được bản chất của vấn đề.
- Không thực hiện bất kỳ hoạt động kiểm chứng hoặc tra cứu tài liệu nào.

Trong các ứng dụng tài chính:

- `float` gần như không được sử dụng.
- `BigDecimal` mới là lựa chọn tiêu chuẩn.

=> Đây là giải pháp kỹ thuật không phù hợp và có thể làm kết quả kém chính xác hơn.

---

## Kết luận

Phương án B là lựa chọn đúng đắn nhất vì người học không chấp nhận kết quả của AI một cách thụ động mà chủ động kiểm tra, tra cứu tài liệu và xác minh lại bằng các trường hợp kiểm thử thực tế. Điều này phù hợp với nguyên tắc liêm chính học thuật và vai trò "kiểm duyệt viên" của con người khi sử dụng AI trong lập trình.
