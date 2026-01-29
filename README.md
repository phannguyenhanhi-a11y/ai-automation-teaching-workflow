# AI Automation – Quy trình tạo kế hoạch bài dạy và bài tập đồng bộ hóa

Repository này chứa mã nguồn (workflow n8n) của một hệ thống tự động hóa ứng dụng trí tuệ nhân tạo
trong việc soạn kế hoạch bài dạy, xây dựng bài tập đồng bộ hóa và hỗ trợ ra đề kiểm tra
cho môn Toán phổ thông.

## 1. Mục tiêu của sản phẩm
Sản phẩm được xây dựng nhằm hỗ trợ giáo viên trong quá trình chuẩn bị dạy học, bao gồm:
- Tự động hóa việc soạn kế hoạch bài dạy dựa trên tài liệu đầu vào
- Xây dựng hệ thống bài tập đồng bộ với nội dung bài dạy
- Hỗ trợ tạo đề kiểm tra theo các mức độ nhận thức
- Giảm tải công việc hành chính cho giáo viên

## 2. Bối cảnh giáo dục
Workflow được thiết kế phù hợp với chương trình Giáo dục phổ thông 2018,
định hướng phát triển năng lực học sinh.
AI trong hệ thống đóng vai trò là công cụ hỗ trợ giáo viên,
không thay thế vai trò sư phạm của giáo viên trong dạy học.

## 3. Công nghệ sử dụng
- n8n: Nền tảng tự động hóa quy trình
- OpenAI: Mô hình ngôn ngữ hỗ trợ tạo nội dung bài dạy và bài tập
- Google Sheets: Thu thập dữ liệu đầu vào từ biểu mẫu
- Google Docs: Đọc tài liệu bài học
- Google Drive: Lưu trữ và quản lý sản phẩm đầu ra

## 4. Mô tả quy trình hoạt động
Quy trình bao gồm các bước chính:
1. Kích hoạt workflow khi có dữ liệu mới từ Google Sheets
2. Đọc tài liệu bài học từ Google Docs
3. AI tạo nội dung chính của bài dạy
4. Chuẩn hóa thành kế hoạch bài dạy hoàn chỉnh
5. Lập dàn ý và viết bài tập đồng bộ hóa theo nhiều mức độ
6. Xuất và lưu kế hoạch bài dạy, bài tập lên Google Drive

## 5. Mã nguồn
Mã nguồn của sản phẩm được cung cấp dưới dạng workflow n8n trong tệp JSON:
- Quy trình tạo kế hoạch bài dạy và bài tập đồng bộ hóa.json

Tệp này có thể được import trực tiếp vào n8n để tái sử dụng hoặc mở rộng hệ thống.

## 6. Ngữ cảnh học phần
Sản phẩm được xây dựng trong khuôn khổ học phần:
Trí tuệ nhân tạo trong Giáo dục  
Sinh viên ngành Sư phạm Toán – Trường Đại học Sư phạm TP. Hồ Chí Minh.

## 7. Ghi chú
Sản phẩm mang tính học thuật và thực nghiệm,
phục vụ mục đích học tập và nghiên cứu trong giáo dục.
