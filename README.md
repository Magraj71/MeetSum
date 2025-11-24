# 🎙️ AI Audio Analysis System  
### (Audio → Transcription → Summarization → Strength/Weakness Extraction → Sentiment Analysis → Charts)

This project is an end-to-end **AI Audio Processing System** built using **Next.js**, which takes an **audio file**, converts it into **text**, summarizes it, extracts **strengths & weaknesses**, performs **sentiment analysis**, and finally generates a **chart-based report** comparing past vs current analysis.

Fully powered by **API-based AI Models** — no model training is required.

---

## 🚀 Features

### 🎧 1. Audio to Text (Speech-to-Text)
- Upload an audio file (MP3, WAV, M4A)
- Automatic transcription using an external API  
  (Deepgram / AssemblyAI / Google / HuggingFace Whisper API)

### 🧠 2. AI Summarization
- HuggingFace / Gemini / OpenAI / BART / Pegasus-based summary
- Custom summary format:
  - **Strengths**
  - **Weaknesses**
  - **Key Points**

### 😊 3. Sentiment Analysis
- Classifies text into:  
  ✔ Positive  
  ✔ Neutral  
  ✔ Negative  
- Using **Hugging Face Inference API**

### 📊 4. Chart Generation
- Uses **past analysis + current analysis**
- Creates visual data using **Chart.js / Recharts**
- Shows emotion trend over time

### 🌐 5. Next.js Frontend + API Routes
- Client uploads audio  
- Server processes through multiple pipeline steps  
- Final dashboard displays results + chart comparison

---

## 🧱 Tech Stack

| Layer | Technology |
|------|------------|
| Framework | Next.js 14 (App Router) |
| API Routes | Next.js Server Functions |
| Audio → Text | Deepgram / AssemblyAI / Whisper API |
| Summarization | HuggingFace API / BART / Pegasus |
| Sentiment | HuggingFace Sentiment Model |
| Charts | Chart.js / Recharts |
| Storage | Local / Appwrite / Firebase (optional) |
| Language | JavaScript / TypeScript |

---

## 🧩 Complete Workflow (Architecture)
Audio File → /api/transcribe
→ Text → /api/summarize
→ Summary + Points → /api/sentiment
→ Sentiment Data → Chart Generator → UI Dashboard


---

## 📁 Folder Structure



project/
│
├── app/
│ ├── page.jsx
│ ├── dashboard/page.jsx
│ └── api/
│ ├── transcribe/route.js
│ ├── summarize/route.js
│ └── sentiment/route.js
│
├── components/
│ ├── UploadAudio.jsx
│ ├── SummaryCard.jsx
│ ├── SentimentChart.jsx
│ └── Loader.jsx
│
├── public/
│ └── placeholder-audio.mp3
│
├── .env.local
├── package.json
└── README.md


---

## ⚙️ Environment Variables

Create a `.env.local` file:


Speech To Text

TRANSCRIBE_API_KEY=your_api_key
TRANSCRIBE_API_URL=https://api.deepgram.com/v1/listen

HuggingFace API for Summarization

HF_SUMMARY_API_KEY=your_hf_api_key
HF_SUMMARY_MODEL=facebook/bart-large-cnn

HuggingFace API for Sentiment

HF_SENTIMENT_API_KEY=your_hf_api_key
HF_SENTIMENT_MODEL=distilbert-base-uncased-finetuned-sst-2-english



---
📌 Future Improvements

Speaker diarization

Emotion detection (anger, joy, sadness, surprise)

Auto-generated PDF reports

User login + history storage

Performance score computation

---
👨‍💻 Author

Magraj Jakhar
Full Stack Developer
