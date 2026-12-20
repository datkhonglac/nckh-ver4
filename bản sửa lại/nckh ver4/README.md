# TaxRAG VN · MVP cho Streamlit Cloud

Ứng dụng hỏi đáp thuế GTGT, hóa đơn điện tử và thủ tục khai, nộp thuế cho doanh nghiệp nhỏ và vừa. Nhóm quản trị tự đưa văn bản vào thư viện chung. Gói triển khai không chứa kho thuế, dữ liệu giả lập, tệp tải lên của người dùng hoặc khóa truy cập.

## 1. Chuẩn bị kho Supabase

1. Dùng dự án Supabase dành cho TaxRAG. Nếu đang dùng cơ sở dữ liệu cũ, sao lưu và đối chiếu lược đồ trước khi cập nhật. Với dự án đã chạy bản v4, có thể giữ nguyên dữ liệu và cấu hình mô hình đã dùng.
2. Mở **SQL Editor**, dán toàn bộ [supabase/schema.sql](supabase/schema.sql) và chạy trong một lần. Tệp chuẩn bị bốn bảng, chỉ mục pgvector, hàm tìm kiếm và quyền cho máy chủ. Kiểm tra Data API đã bật và có schema `public`.
3. Lấy **Project URL** và **Secret key** của dự án. URL gốc có dạng `https://<project-ref>.supabase.co`. Dùng khóa máy chủ `sb_secret_...` hoặc khóa máy chủ `service_role` cũ. Xem [hướng dẫn khóa Supabase](https://supabase.com/docs/guides/api/api-keys) và [phân quyền Data API](https://supabase.com/docs/guides/database/data-api). Giữ khóa trong Secrets của ứng dụng.

Nếu chỉ muốn thử ứng dụng trước khi kết nối cơ sở dữ liệu, bạn có thể mở **Tài liệu riêng** và tải tệp vào phiên hiện tại. Cần kết nối Supabase để chia sẻ thư viện giữa nhiều người và giữ dữ liệu qua các lần khởi động lại.

## 2. Đưa mã lên Streamlit Community Cloud

1. Giải nén gói MVP. Đưa **nội dung bên trong** vào thư mục gốc của một repo hoặc nhánh GitHub dành cho bản triển khai. Kiểm tra có `app.py`, `requirements.txt`, `packages.txt`, `.streamlit/config.toml` và các thư mục `assets`, `taxrag`, `views`. Nếu dùng GitHub trên trình duyệt, nhớ kiểm tra cả thư mục bắt đầu bằng dấu chấm.
2. Mở [Streamlit Community Cloud](https://share.streamlit.io/), tạo ứng dụng từ GitHub. Chọn repo, nhánh chứa MVP và **Main file path** là `app.py`. Trong **Advanced settings**, chọn **Python 3.12**. Nếu cập nhật ứng dụng có sẵn, dùng đúng nhánh và đường dẫn mà ứng dụng đang theo dõi. Xem [hướng dẫn triển khai](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy) và [cài thư viện](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/app-dependencies).
3. Trong [Secrets của Streamlit](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/secrets-management), giữ các khóa đã có và chỉ thêm dòng còn thiếu. Điền giá trị thật trong màn hình Secrets. Không đưa tệp chứa giá trị thật lên GitHub.

```toml
GEMINI_API_KEY = ""
SUPABASE_URL = ""
SUPABASE_KEY = ""
ADMIN_PASSWORD = ""
```

Chọn mật khẩu quản trị dài, riêng biệt. Mẫu đầy đủ nằm ở [.streamlit/secrets.example.toml](.streamlit/secrets.example.toml). Nếu tài khoản dùng mô hình Gemini khác, đặt `GEMINI_MODEL` theo tài khoản. Mặc định ứng dụng dùng [Gemini 3.6 Flash](https://aistudio.google.com/docs/models/gemini-3.6-flash) và [gemini-embedding-001](https://ai.google.dev/gemini-api/docs/embeddings) với 768 chiều. Giữ cùng một mô hình embedding cho văn bản và câu hỏi. Nếu đổi mô hình embedding, cần tạo lại toàn bộ vector trong kho.

4. Bấm **Deploy**. Nếu đã có ứng dụng và vừa sửa Secrets, khởi động lại ứng dụng khi cần để nạp lại cấu hình. Khi chưa có dữ liệu, trang đầu gợi ý mở tài liệu riêng. Không có ô nhập khóa Gemini trên giao diện người dùng.

## 3. Nạp tài liệu của nhóm

- Mở **Quản trị** ở thanh bên và đăng nhập bằng `ADMIN_PASSWORD`. Trong **Công việc**, chọn **Nạp văn bản**. Kho trống tự mở mục này.
- Tải PDF, HTML, HTM hoặc TXT, tối đa 50 MB mỗi tệp. Với Word, xuất PDF có lớp chữ. PDF scan dùng Tesseract tiếng Việt, tối đa 80 trang OCR mỗi tệp. Hãy chia nhỏ tệp dài và kiểm tra những trang báo thiếu nội dung.
- Điền số hiệu, tên, loại, cơ quan ban hành, **ngày có hiệu lực**, tình trạng đã kiểm tra, chủ đề và liên kết gốc. Ngày hết hiệu lực là ngày đầu tiên văn bản không còn áp dụng. Không tự điền ngày nếu chưa có căn cứ. Tài liệu thiếu ngày hoặc chưa xác minh sẽ nằm ngoài tìm kiếm mặc định. Công văn và hỏi đáp là nguồn tham khảo.
- Bấm **Xem trước phân đoạn**, kiểm tra văn bản và bấm **Lưu vào kho**. Chỉ cho phép thay thế khi đã đối chiếu số hiệu. Ứng dụng lưu văn bản trích xuất, cấu trúc điều khoản, metadata và vector nếu có. Nhóm cần tự lưu bản gốc.
- Khi nạp nhiều tệp, dùng **Nạp hàng loạt** và tải mẫu CSV tại đó. Lưu ở UTF-8, khớp tên tệp, ngày theo `YYYY-MM-DD`, nhiều chủ đề ngăn cách bằng dấu chấm phẩy. Thay dòng minh họa bằng dữ liệu của nhóm.
- Khi chưa tạo được embedding, văn bản vẫn tìm được theo từ khóa. Vào **Bảo trì → Kiểm tra và tạo embedding** để làm tiếp. Với văn bản có quan hệ sửa đổi, thay thế, khai báo tại **Quan hệ văn bản**.

## 4. Kiểm tra trước khi chia sẻ

1. Mở **Thư viện văn bản**, tìm theo số hiệu và đối chiếu điều khoản với nguồn chính thức.
2. Sang **Hỏi đáp thuế**, thử **Chỉ tra cứu** với một cụm từ trong văn bản vừa tải. Sau đó thử **Gemini** với câu hỏi cùng nội dung và kiểm tra từng trích dẫn.
3. Thử một ngày trước khi văn bản có hiệu lực. Kiểm tra văn bản đó đã bị loại khỏi các nguồn.
4. Mở cửa sổ riêng tư. Kiểm tra thư viện vẫn có dữ liệu, các mục quản trị và thực nghiệm bị ẩn. Chỉ chia sẻ bản công khai khi đã thiết lập hạn mức chi phí bên nhà cung cấp. MVP dùng mật khẩu quản trị chung, chưa có tài khoản và hạn mức riêng cho từng người.
5. Mặc định hệ thống không ghi nhật ký câu hỏi vào Supabase. Dữ liệu gửi AI phụ thuộc vào chế độ người dùng chọn. Không đưa thông tin nhận diện khách hàng vào kho chung. Trước khi kê khai, đối chiếu kết quả với văn bản gốc.

## 5. Bật Hybrid khi đã có Qwen

Gemini chạy độc lập khi chưa cấu hình Qwen. Nếu dùng Kaggle, nhập [notebook Qwen 7B](notebooks/TaxRAG_Qwen_Kaggle.ipynb) vào notebook riêng, bật GPU và Internet. Tạo khóa Qwen ngẫu nhiên riêng dài ít nhất 32 ký tự ASCII trong Kaggle Secrets. Chạy các ô theo thứ tự. Chỉ mở đường hầm trong buổi thử với dữ liệu công khai khi môi trường cho phép. Không đưa khóa Gemini hay Supabase lên Kaggle.

Thêm các dòng sau vào Streamlit Secrets, thay chuỗi rỗng bằng địa chỉ HTTPS có đuôi `/v1` và khóa máy chủ Qwen tương ứng.

```toml
QWEN_BASE_URL = ""
QWEN_API_KEY = ""
QWEN_MODEL = "Qwen/Qwen2.5-7B-Instruct"
QWEN_TIMEOUT = 75
QWEN_EXTRACTIVE = false
```

Mở **Phòng thực nghiệm → Gemini và Qwen** để kiểm tra kết nối, rồi thử riêng Qwen và Hybrid. Với cấu hình 7B, Gemini hỗ trợ tìm và xếp hạng nguồn, Qwen soạn câu trả lời. Nếu Qwen gặp lỗi kỹ thuật, Hybrid có thể dùng Gemini dự phòng. Khi phiên Kaggle dừng, chọn Gemini hoặc cập nhật URL trong Secrets sau khi khởi động lại notebook. Địa chỉ 127.0.0.1 trên máy cá nhân không dùng được từ Streamlit Cloud.

## Xử lý nhanh

| Hiện tượng | Kiểm tra |
|---|---|
| Không đăng nhập được quản trị | Kiểm tra ADMIN_PASSWORD và khởi động lại sau khi thay Secrets. |
| Báo không kết nối được thư viện | Kiểm tra URL gốc Supabase, khóa máy chủ, Data API và tệp SQL. Bấm Tải lại thư viện. |
| Đã lưu nhưng không thấy nguồn | Kiểm tra ngày hiệu lực, tình trạng, loại văn bản, bộ lọc chủ đề và ngày tra cứu. |
| Có trích đoạn nhưng chưa có câu trả lời AI | Kiểm tra khóa, mô hình và hạn mức Gemini. Dùng Chỉ tra cứu để kiểm tra nguồn độc lập. |
| Không thấy Hybrid | Điền đủ ba biến QWEN_BASE_URL, QWEN_MODEL, QWEN_API_KEY cùng khóa Gemini. Kiểm tra phiên máy chủ và URL. |
