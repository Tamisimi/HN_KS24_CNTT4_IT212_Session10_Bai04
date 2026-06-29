# BÀI 4: XÂY DỰNG YÊU CẦU PHI CHỨC NĂNG (NFR)

## 1. Prompt thiết kế

```text
Hãy đóng vai trò là một System Architect kiêm Business Analyst có kinh nghiệm xây dựng tài liệu Software Requirements Specification (SRS).

Bối cảnh:
Dự án Guai-api là hệ thống thương mại điện tử (Shop AI) sử dụng Spring Boot, MySQL và JWT Authentication. Hệ thống cần chuẩn bị cho các đợt khuyến mãi lớn với lượng người dùng truy cập đồng thời cao.

Nhiệm vụ:
Hãy xây dựng phần Non-Functional Requirements (NFR) cho tài liệu SRS của hệ thống.

Yêu cầu bắt buộc:
1. Đưa ra chỉ tiêu kỹ thuật cụ thể về Response Time đối với các API tra cứu sản phẩm.
2. Phân tích hiệu năng cơ sở dữ liệu MySQL và đề xuất chiến lược Indexing phù hợp để tối ưu truy vấn.
3. Đặc tả yêu cầu về độ trễ và tính an toàn của cơ chế JWT Authentication, bao gồm quá trình cấp phát và xác thực Token.

Định dạng đầu ra:
Trình bày dưới dạng bảng Markdown gồm các cột:
- NFR ID
- Hạng mục
- Yêu cầu phi chức năng
- Chỉ tiêu kỹ thuật
- Ghi chú

Viết bằng tiếng Việt, ngắn gọn, rõ ràng và phù hợp để đưa trực tiếp vào tài liệu SRS.
```

---

# 2. Bảng Non-Functional Requirements (NFR)

| NFR ID | Hạng mục             | Yêu cầu phi chức năng                                                           | Chỉ tiêu kỹ thuật                                                                                                                                      | Ghi chú                                                                 |
| ------ | -------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| NFR-01 | Response Time        | Các API tra cứu sản phẩm phải phản hồi nhanh để đảm bảo trải nghiệm người dùng. | Thời gian phản hồi trung bình ≤ 500 ms, tối đa không vượt quá 2 giây với 95% số lượng request.                                                         | Áp dụng cho các API tìm kiếm, xem danh sách và xem chi tiết sản phẩm.   |
| NFR-02 | Database Performance | Tối ưu hiệu năng truy vấn dữ liệu trên MySQL.                                   | Tạo Index cho các cột thường xuyên tìm kiếm như product_name, category_id, brand_id, status và các khóa ngoại.                                         | Kiểm tra định kỳ bằng EXPLAIN để đánh giá hiệu quả Index.               |
| NFR-03 | JWT Authentication   | Quá trình cấp phát và xác thực JWT phải nhanh và an toàn.                       | Thời gian xác thực Token ≤ 100 ms. Access Token có thời gian sống phù hợp, sử dụng thuật toán ký an toàn và kiểm tra đầy đủ chữ ký, thời gian hết hạn. | Trả về HTTP 401 khi Token hết hạn hoặc không hợp lệ.                    |
| NFR-04 | Security             | Bảo vệ dữ liệu người dùng và hệ thống trước các truy cập trái phép.             | Toàn bộ API yêu cầu xác thực phải sử dụng HTTPS và JWT. Không lưu khóa bí mật trong mã nguồn.                                                          | Khóa bí mật nên được lưu bằng Environment Variable hoặc Secret Manager. |
| NFR-05 | Scalability          | Hệ thống phải đáp ứng khi lượng truy cập tăng cao trong các đợt khuyến mãi.     | Hỗ trợ mở rộng theo chiều ngang (Horizontal Scaling), kết hợp Load Balancer và Redis Cache.                                                            | Giảm tải cho Database khi số lượng người dùng tăng đột biến.            |
| NFR-06 | Availability         | Đảm bảo hệ thống luôn sẵn sàng phục vụ người dùng.                              | Thời gian hoạt động (Availability) tối thiểu đạt 99.9%.                                                                                                | Có cơ chế giám sát và khởi động lại dịch vụ khi xảy ra lỗi.             |
| NFR-07 | Logging & Monitoring | Ghi nhận đầy đủ các sự kiện quan trọng phục vụ kiểm tra và xử lý sự cố.         | Ghi log các sự kiện đăng nhập, lỗi hệ thống và truy cập API.                                                                                           | Không ghi log mật khẩu hoặc thông tin nhạy cảm của người dùng.          |

---

# 3. Nhận xét

Prompt trên đã được thiết kế đầy đủ theo cấu trúc gồm **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng đầu ra**.

Kết quả AI sinh ra không chỉ mô tả yêu cầu phi chức năng mà còn đưa ra các chỉ tiêu kỹ thuật cụ thể như thời gian phản hồi của API, chiến lược Indexing cho MySQL và các yêu cầu về bảo mật JWT. Điều này giúp tài liệu SRS đầy đủ hơn và có thể được nhóm phát triển sử dụng làm cơ sở triển khai cũng như kiểm thử hệ thống.
