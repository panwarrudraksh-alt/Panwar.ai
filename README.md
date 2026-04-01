# Panwar.ai — Deployment Guide

## 🚀 Run Locally

```bash
# 1. Install dependency
pip install streamlit

# 2. Run the app
streamlit run app.py
```

App opens at: http://localhost:8501

Demo login: demo@panwar.ai / demo123

---

## ☁️ Deploy to Streamlit Community Cloud (Free)

### Step 1 — Push to GitHub
```bash
git init
git add app.py requirements.txt
git commit -m "Panwar.ai prototype"
git remote add origin https://github.com/YOUR_USERNAME/panwar-ai.git
git push -u origin main
```

### Step 2 — Deploy on Streamlit Cloud
1. Go to https://share.streamlit.io
2. Sign in with GitHub
3. Click **New app**
4. Select your repo → Branch: `main` → Main file: `app.py`
5. Click **Deploy**

Your app will be live at:
`https://YOUR_USERNAME-panwar-ai-app-XXXX.streamlit.app`

---

## 📁 File Structure

```
panwar-ai/
├── app.py            # Full application
└── requirements.txt  # streamlit>=1.32.0
```

---

## ✦ Features

| Feature | Status |
|---|---|
| Login / Sign Up | ✅ Mock auth (in-memory) |
| Chat interface | ✅ ChatGPT-style |
| Typing delay simulation | ✅ 1.2–4.4s random |
| Deep Thinking Mode | ✅ UI toggle + longer delay |
| Free plan (10 msg limit) | ✅ With progress bar |
| Pro plan (unlimited) | ✅ Upgrade button |
| Sidebar with history | ✅ |
| Export chat | ✅ .txt download |
| Clear chat | ✅ |
| Dark mode UI | ✅ |

---

## 🔑 Demo Credentials

| Email | Password |
|---|---|
| demo@panwar.ai | demo123 |

Or create any new account via Sign Up.
