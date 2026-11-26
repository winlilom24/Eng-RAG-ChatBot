# Eng-RAG-ChatBot

**AI Gia Sư Tiếng Anh đa phương thức** ứng dụng mô hình ngôn ngữ thị giác **Qwen2.5-VL-7B (QLoRA)** kết hợp **Hybrid RAG**, hỗ trợ giải đề trắc nghiệm từ hình ảnh, phân tích ngữ pháp và hỏi đáp tiếng Anh tự nhiên.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Model](<https://img.shields.io/badge/Model-Qwen2.5--VL--7B%20(QLoRA)-navy>)
![RAG](https://img.shields.io/badge/Retrieval-Hybrid%20RAG-green)
![UI](https://img.shields.io/badge/UI-Gradio-orange)

---

## Tính năng nổi bật

- Cho phép tải lên ảnh chụp câu hỏi trắc nghiệm hoặc nhập trực tiếp câu hỏi bằng văn bản.
- Tự động trình bày lời giải rõ ràng theo từng bước: _Nội dung câu hỏi → Chủ điểm kiến thức → Phân tích & Loại trừ → Đáp án chuẩn xác_.
- Kết hợp truy xuất ngữ nghĩa và từ khóa giúp tăng độ chính xác khi giải thích ngữ pháp, từ vựng và hạn chế ảo giác (hallucination).
- Duy trì ngữ cảnh cuộc trò chuyện, cho phép người học hỏi đào sâu thêm về câu vừa giải.
- Xây dựng trên Gradio với tông màu xanh navy tối giản, dễ đọc và thân thiện với người học.
