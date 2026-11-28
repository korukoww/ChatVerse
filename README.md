# ChatVerse — Safe AI Starter

Ye **backend-ready starter** hai, live/deployed game nahi. Browser app `/api/chat` ko call karta hai; AI provider ki secret key sirf server par rehti hai.

## Public launch se pehle zaroori baat

- ChatVerse public hoga aur under-18 users bhi aa sakte hain. Isliye parent/legal guardian ya adult project owner provider terms, developer account, billing, hosting secrets, privacy policy aur required consent ko manage/review kare.
- Gemini API ko is audience ke liye use nahi kiya gaya; uski current terms under-18 users ke liye directed/likely-accessed apps ko restrict karti hain.
- App ke characters ko friendship, classmate, family, gaming friend jaise non-romantic roles mein rakha gaya hai.
- Ye starter legal review, published Privacy Policy/Terms, persistent report + human-review workflow, bot protection, account/session controls aur production monitoring ka replacement nahi hai.

## Local run (adult project owner ke saath)

1. Computer par Node.js 20+ install hona chahiye.
2. Is folder mein terminal khol kar `npm install` run karo.
3. `.env.example` ki copy bana kar uska naam `.env` rakho.
4. Adult project owner provider key ko local `.env` ya hosting ke secret manager mein add kare. **API key mujhe chat mein mat bhejna; HTML, GitHub ya public files mein kabhi mat rakhna.**
5. `npm start` run karo.
6. Browser mein `http://localhost:3000` kholo. `index.html` ko seedha `file://` se kholne par backend connect nahi hoga.

## Public hosting checklist

- Node server aur `public/` folder ko ek saath deploy karo.
- `OPENAI_API_KEY` ko hosting dashboard ke server-side secret mein set karo.
- HTTPS enable karo; project spend limits/alerts aur key rotation set karo.
- Persistent abuse reporting + human review, suitable bot protection, and user account/session limits add karo before public launch.
- Server chat transcripts save nahi karta. Browser chat history usi device ke local storage mein rehti hai; users ko ye clearly batana aur clear/delete option dena zaroori hai.
- Abhi ka per-IP rate limit basic starter protection hai, complete anti-abuse solution nahi.
