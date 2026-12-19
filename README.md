# ALISOT — Akbarali Sottorov

ALISOT — React + Vite asosidagi ko‘p tilli shaxsiy sayt.

## Texnologiyalar

- React 18
- Vite 6
- Framer Motion
- Lucide React
- FastAPI backend
- SQLAlchemy va SQLite/PostgreSQL

## Frontendni ishga tushirish

```bash
npm install
cp .env.example .env
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

Frontend uchun `VITE_API_URL` qiymati FastAPI server manziliga teng bo‘lishi kerak. Lokal backend odatda `http://localhost:8000`.

## Backendni ishga tushirish

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Backend konfiguratsiyasi:

- `DATABASE_URL` — SQLite yoki PostgreSQL ulanish satri.
- `CORS_ORIGINS` — frontend domenlari vergul bilan ajratilgan ro‘yxati.

Aloqa endpointi: `POST /api/contact`.
Sog‘liq tekshiruvi: `GET /api/health`.

## Asosiy papkalar

- `src/App.jsx` — frontend sahifalari va interaktiv UI.
- `src/styles.css` — dizayn va responsive stillar.
- `public/images/` — sayt rasmlari.
- `backend/app/main.py` — FastAPI ilovasi.
- `backend/requirements.txt` — Python bog‘liqliklari.

## Hozirgi holat

- Uzbek / Russian / English til tanlash.
- Light / dark rejim.
- Mobil navigatsiya va responsive layout.
- Aloqa formasi backend manzili sozlanguncha vaqtincha o‘chirilgan.
- CV PDF hali tayyorlanmagan va yuklash tugmasi faol emas.
- Profil rasmi GitHub’dagi tasdiqlangan akkaunt avataridan olinadi.
- Telegram, Instagram va LinkedIn uchun shaxsiy URL’lar taqdim etilmagani sababli noto‘g‘ri umumiy havolalar ko‘rsatilmaydi.

## Deployment

Frontend Vercel’da, backend esa alohida FastAPI hosting muhitida ishlashi kerak. Hozirgi Vercel loyihasida `VITE_API_URL` environment variable mavjud emas va backend deployment manzili tasdiqlanmagan. Aloqa formasini ishga tushirish uchun FastAPI backendni joylashtiring, `VITE_API_URL` ni Vercel Production va Preview muhitlariga kiriting, hamda backend `CORS_ORIGINS` ichida production frontend domenini ko‘rsating.

Haqiqiy domen va ijtimoiy profil havolalarini faqat tekshirilgan manzillar bilan kiriting.
