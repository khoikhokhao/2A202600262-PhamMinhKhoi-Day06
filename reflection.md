# Individual Reflection — Phạm Minh Khôi (MSSV: 2A202600262)

## 1. Role (Vai trò trong nhóm)
Vai trò của tôi là **quản lí tiến độ kiêm AI Engineer**. Tôi quản lý tiến độ, định hướng kỹ thuật cho toàn nhóm và trực tiếp tham gia code cùng team sản phẩm AI Agent (Working Prototype) để Demo.

## 2. Đóng góp cụ thể của bản thân
- **Lập trình hệ thống Agent:** Thiết kế file `app.py` bằng Streamlit, tích hợp `GPT-4o-mini` và sử dụng **Native Function Calling** để xây dựng luồng đặt lịch tự động (`book_service`) và cảnh báo an toàn (`escalate_to_human`).
- **Xây dựng hệ thống RAG nội bộ:** code file `vinfast_kb.py` với thuật toán **Weighted Scoring** (chấm điểm trọng số) và **Intent Mapping** (Dịch ý định) để khắc phục lỗi lệch ngữ nghĩa (Semantic Gap).
- **Tài liệu:** Viết file `prototype-readme.md` và hoàn thiện phần Kỹ thuật (Mini Spec) trong bản `spec-final.md`.

## 3. Đánh giá bản SPEC của nhóm
- **Phần mạnh nhất:** Thiết kế "Failure Modes & Mitigation". Thay vì cố làm cho AI thông minh lên, nhóm tập trung thiết kế điểm rơi an toàn (Safety Fallback). Quyết định chọn "Augmentation" thay vì Automation hoàn toàn ở khâu báo lỗi xe là thiết kế thực tế và bảo vệ tính mạng người dùng.
- **Phần yếu nhất:** "ROI 3 kịch bản" vẫn phụ thuộc nhiều vào các biến số giả định (Assumptions). Nếu có data thật từ phòng CSKH của VinFast về lương nhân sự và số lượt gọi mỗi ngày, con số Net ROI sẽ thuyết phục hơn.

## 4. Đóng góp khác (ngoài việc chuyên môn)
- Khởi tạo Repo GitHub cho nhóm, quản lý file `.gitignore` để bảo mật API Key.
- Review và chuẩn hóa lại Markdown cho file SPEC của các thành viên khác.
- Tạo kịch bản Test (Test cases) để stress-test con Bot trước giờ Demo.

## 5. Một điều học được trong Hackathon
"Code AI không khó, nhưng kiểm soát sự không chắc chắn (Uncertainty) mới khó". Ban đầu, RAG của tôi quét trượt dữ liệu chỉ vì trong DB dùng chữ "range" còn khách gõ "bao xa". Tôi nhận ra thiết kế AI Product giỏi là phải xử lý được "Semantic Gap" (khoảng cách ngữ nghĩa) và thiết lập Guardrails để AI biết nói "Tôi không biết" thay vì ảo giác bịa ra thông số.

## 6. Nếu được làm lại, tôi sẽ thay đổi điều gì?
Tôi sẽ không dùng in-memory JSON mà sẽ thiết lập một Vector Database thực thụ (như ChromaDB) và tạo một luồng Data Pipeline tự động thu thập thông tin từ trang chủ VinFast mỗi đêm. Điều này giúp hệ thống RAG tự động scale (mở rộng) khi có thêm hàng ngàn sản phẩm mới.

## 7. AI đã giúp tôi thế nào & Mislead ở đâu?
- **AI giúp:** Hỗ trợ tôi debug các lỗi hiển thị UI của Streamlit cực kỳ nhanh và tóm tắt thông số kỹ thuật xe VinFast thành chuẩn JSON để đưa vào database.
- **AI mislead:** Ban đầu GPT tự động ép kiểu biến thời gian (VD: Sáng mai) thành format chuỗi ISO khô khan của máy tính (VD: `2026-04-11T09:00:00`). Tôi đã bị mislead rằng hệ thống chạy đúng. Rất may sau khi test kỹ UX, tôi đã phải viết lại Prompt description ép AI giữ nguyên văn phong tự nhiên.