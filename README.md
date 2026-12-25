# Python Academy — 4-boʻlim: Boshqaruv oqimi

Ikki rejim, bitta ilova (interfeys oʻzbekcha):

| Rejim | Tavsif |
|---|---|
| **Imtihon** | 3 qism × 60 daqiqa: 50 savol, 50 savol, 20 masala. Boshlash uchun Telegram bir martalik kodi. Qismdan qolgan vaqt keyingi qismga qoʻshiladi (davomli). Natija Telegramga yuboriladi. |
| **Namuna (mashq)** | Ochiq, vaqtsiz, cheksiz urinish. Har javobdan soʻng “Tekshirish” — toʻgʻri/notoʻgʻri + izoh. Masalalar barcha testlar bilan tekshiriladi. |

Savollar: 4.1–4.8 (+ takrorlash uchun 3.1–3.10). Imtihon banki 228 savol + 20 masala, namuna banki 60 savol + 6 masala (alohida, kesishmaydi).

## Ishga tushirish
```bash
npm ci
cp .env.example .env     # VITE_TG_BOT_TOKEN, VITE_TG_CHAT_ID
npm run dev              # yoki: npm run build
```

## Telegram
1. @BotFather orqali **alohida** bot yarating, tokenni oling.
2. Botga `/start` yuboring (yoki uni nazoratchi guruhiga qoʻshing), `chat_id` ni oling.
3. GitHub: Settings → Secrets and variables → Actions → `VITE_TG_BOT_TOKEN`, `VITE_TG_CHAT_ID`.

Oqim: talaba ism-familiya kiritadi → “Kod yuborish” → kod **nazoratchining** chatiga tushadi → nazoratchi talabaga aytadi → talaba kiritadi. Kod: 6 raqam, 10 daqiqa, 5 urinish, 30 s qayta yuborish oraligʻi, bir marta ishlatiladi (brauzerda faqat SHA-256 hash saqlanadi).

> ⚠️ **Xavfsizlik haqida halol eslatma.** Bu statik sayt: bot tokeni va yashirin testlar sahifa kodida koʻrinadi. Kod darvozasi “tezlik toʻsigʻi”, haqiqiy himoya emas — haqiqiy himoya uchun server kerak. Tokenni imtihondan soʻng BotFather → `/revoke` bilan bekor qiling.

## Sozlash
Hamma narsa `src/config/exam.config.ts` da (qismlar, vaqt, savollar soni, `carryOver`, `instantFeedback`). Banklar: `src/data/exam.json`, `src/data/sample.json` (`npm run validate:bank`).

## Deploy
`main` ga push → `.github/workflows/deploy.yml` GitHub Pages ga chiqaradi (Settings → Pages → Source: GitHub Actions).

## Savol turlari va oilalar (yangi)
`single_choice`, `multiple_choice`, `true_false`, `output`, `fill_blank` va yangilari:
- `order` — aralashib ketgan kod qatorlarini (chekinishlar bilan) toʻgʻri tartibga qoʻying (faqat bitta tartib ishlaydi — generator tekshiradi);
- `match` — 4 ta kod parchasini 4 ta natija bilan juftlang;
- `find_line` — xatoga olib keladigan qatorni toping.

Har bir savol — "oila": bir xil tuzilmadagi, lekin qiymatlari boshqacha variantlar (`family`, `variant`). Har bir talabaga oiladan bitta tasodifiy a'zo tushadi. Javoblar kodni ishga tushirib hisoblangan.

`main` dan boshqa shoxlarga push → `CI (tekshiruv)`: bank tekshiruvi, tur tekshiruvi, build va brauzerda toʻliq test (`e2e/e2e.py`).
