# DMP Legal AI v2

Soạn hợp đồng, kiểm tra rủi ro pháp lý và văn bản hành chính theo NĐ 30/2020.
**Không cần database, không cần đăng nhập, không cần biến môi trường.**

## Deploy lên Vercel

1. Upload toàn bộ code lên GitHub repo mới
2. Vào vercel.com → Import repo → Deploy (không cần điền gì thêm)
3. Truy cập URL → vào **Cài đặt API Key** → nhập key → dùng ngay

## Chạy local

```bash
npm install
npm run dev
```

## API Key

Key được lưu trong localStorage của trình duyệt.
Không gửi lên server lưu trữ.

- Claude: https://console.anthropic.com/
- OpenAI: https://platform.openai.com/api-keys
- Gemini: https://aistudio.google.com/
