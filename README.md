# 🎙️ VoiceAI - Trợ Lý Giọng Nói Thông Minh Tiếng Việt

![VoiceAI Banner](https://via.placeholder.com/1200x400/0F172A/22D3EE?text=VOICEAI)

**VoiceAI** là dự án trợ lý giọng nói (Voice Assistant) tiếng Việt sử dụng trí tuệ nhân tạo. Dự án có khả năng nghe, hiểu và thực hiện lệnh bằng giọng nói tự nhiên, hỗ trợ nhiều tính năng thực tế như điều khiển nhà thông minh, trả lời câu hỏi, quản lý công việc, và hơn thế nữa.

## ✨ Tính năng chính

- Nhận diện giọng nói tiếng Việt chính xác (Speech-to-Text)
- Tổng hợp giọng nói tiếng Việt tự nhiên (Text-to-Speech)
- Hiểu ý định và xử lý câu lệnh phức tạp (Natural Language Understanding)
- Trả lời câu hỏi chung (kiến thức, thời tiết, tin tức…)
- Điều khiển thiết bị nhà thông minh (đèn, quạt, điều hòa…)
- Quản lý nhắc nhở, lịch trình, todo list
- Chế độ hội thoại liên tục (Conversational AI)
- Hỗ trợ nhiều giọng nói (Nam/Nữ, giọng miền Bắc, miền Nam)
- Chạy được cả **offline** và **online**
- Giao diện web + ứng dụng desktop/mobile

## 🛠️ Công nghệ sử dụng

### Core AI
- **Speech-to-Text**: Whisper (OpenAI) hoặc Vosk / Faster-Whisper (offline)
- **Text-to-Speech**: VITS, Piper TTS, Coqui TTS hoặc Google TTS / VietTTS
- **Large Language Model**: 
  - Grok, GPT-4o, Claude, Gemini (online)
  - Llama 3, Qwen2, Gemma 2 (local)
- **Framework**: LangChain / LlamaIndex

### Backend
- Python + FastAPI
- WebSocket cho streaming giọng nói

### Frontend
- React.js + TypeScript + TailwindCSS
- Electron (Desktop app)
- React Native (Mobile - tùy chọn)

### Khác
- Docker
- Redis (cache & session)
- PostgreSQL (lưu lịch sử hội thoại)

## 📁 Cấu trúc dự án

## 🚀 Hướng dẫn cài đặt & chạy

### 1. Clone dự án
```bash
git clone https://github.com/tonight386/VoiceAI.git
cd VoiceAI
cd backend
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Chạy backend
uvicorn app.main:app --reload

# Chạy frontend (mở terminal khác)
cd frontend
npm install
npm run dev
