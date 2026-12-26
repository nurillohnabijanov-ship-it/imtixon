# NARGIZA ATELYE — Premium Tikuvchilik va Parda Dizayn Studiyasi

**"Nafislik har bir chokda!"**

Bu loyiha ayollar ko‘ylaklari tikish, individual o‘lcham asosida kiyim tayyorlash, zamonaviy va klassik pardalar tikish hamda interyer uchun parda dizaynlarini taqdim etuvchi to‘liq ishlaydigan, premium darajadagi veb-saytdir.

---

## ✨ Asosiy Imkoniyatlar

- **Premium Luxury Fashion dizayn:** Oq, fil suyagi (ivory), krem, bej, shampan-oltin va to‘q jigarrang ranglar palitrasi, `Cormorant Garamond` serif shrifti, yumshoq soyalar, preloader va silliq animatsiyalar.
- **Hero Slayder:** 3 ta yuqori sifatli atelye va interyer banneri.
- **104 ta Ayollar ko‘ylaklari katalogi:** 8 ta kategoriya (*Kundalik, Bayram, Klassik, Zamonaviy, Milliy, To‘y, Atlas va adras, Premium*) — qidiruv, saralash, filtr va sevimlilar.
- **Individual o‘lcham olish:** Standart (`XS–XXL`) yoki santimetrda individual o‘lchamlar (*Ko‘krak, Bel, Son, Yelka, Yeng, Ko‘ylak uzunligi, Bo‘y*).
- **63 ta Pardalar katalogi:** 9 ta kategoriya (*Klassik, Zamonaviy, Tul, Blackout, Mehmonxona, Yotoqxona, Oshxona, Bolalar xonasi, Premium*).
- **Interaktiv parda kalkulyatori:** Deraza kengligi, balandligi, soni, mato, model (burama koeffitsiyenti) va rang asosida avtomatik narx hisoblash. Formula va narxlar admin paneldan o‘zgartiriladi!
- **To‘liq ishlaydigan savatcha va buyurtma tizimi:** Miqdorni o‘zgartirish, o‘chirish, buyurtma shakli va tasdiqlash kodi.
- **Galereya + Lightbox:** 6 ta filtrlanuvchi bo‘lim va kattalashtirib ko‘rish oynasi.
- **Mijozlar fikri karuseli:** Aniq *"Namuna fikr (Demo)"* belgisi bilan.
- **To‘liq Admin Panel:** Statistika va diagramma, Ko‘ylak/Parda qo‘shish-tahrirlash-o‘chirish, Rasm yuklash, Kategoriyalar, Buyurtmalar va ularning holati, Galereya boshqaruvi, Parda kalkulyatori narx/koeffitsiyentlari, Sayt ma’lumotlari.
- **Telegram Bot integratsiyasi:** Buyurtma tushganda server (`.env`) orqali Telegram botga avtomatik xabar yuboradi. Bot tokeni va chat ID **hech qachon frontend kodida saqlanmaydi**.

---

## 📁 Loyiha Tuzilishi

```text
nargiza-atelye/
├── index.html          # Asosiy sahifa (SEO optimallashtirilgan)
├── css/
│   ├── styles.css      # Premium dizayn tizimi va responsive stillar
│   └── admin.css       # Admin panel stillari
├── js/
│   ├── utils.js        # Narx formatlash, toast, yordamchi funksiyalar
│   ├── data.js         # 104 ko‘ylak, 63 parda, galereya va demo ma’lumotlar
│   ├── store.js        # API / localStorage ma’lumotlar ombori
│   ├── calculator.js   # Interaktiv parda narx hisoblagichi
│   ├── admin.js        # Admin boshqaruv paneli
│   └── app.js          # Asosiy ilova mantiqi
├── assets/images/      # 25 ta mahalliy yuqori sifatli fotosurat (offline ham ishlaydi)
├── server/
│   └── index.js        # Node.js + Express backend + Telegram bot integratsiyasi
├── package.json
├── .env.example        # Maxfiy sozlamalar namunasi
└── README.md
```

---

## 🚀 Ishga Tushirish (VS Code)

### 1-usul: Tezkor Demo rejim (build yoki Node.js shart emas!)
1. Loyiha papkasini **Visual Studio Code** da oching.
2. `index.html` faylini **Live Server** kengaytmasi bilan oching (yoki shunchaki brauzerda ikki marta bosing).
3. Barcha o‘zgarishlar (savatcha, sevimlilar, buyurtmalar, admin panel tahrirlari) `localStorage` da saqlanadi.

**Demo Admin Panel kirish:**
- Sayt pastki qismidagi **Admin panel** havolasini bosing.
- **Login:** `Andijon`
- **Parol:** `0088`

### 2-usul: To‘liq Backend + Telegram Bot rejimi (Tavsiya etiladi)
1. Kompyuteringizda **Node.js** (18+) o‘rnatilganiga ishonch hosil qiling.
2. Terminalda loyiha papkasiga kirib, kutubxonalarni o‘rnating:
   ```bash
   npm install
   ```
3. `.env.example` faylini `.env` deb nusxalang va ichini to‘ldiring:
   ```env
   PORT=3000
   ADMIN_LOGIN=Andijon
   ADMIN_PASSWORD=kuchli_parol_qoying
   TELEGRAM_BOT_TOKEN=123456789:ABCDEF...
   TELEGRAM_CHAT_ID=987654321
   ```
   > Bot tokenni **@BotFather** dan, Chat ID ni esa **@userinfobot** yoki guruh ID si orqali olishingiz mumkin.
4. Serverni ishga tushiring:
   ```bash
   npm start
   ```
5. Brauzerda **`http://localhost:3000`** manzilini oching!

---

## ⚠️ Xavfsizlik Eslatmasi

- `.env` faylini **hech qachon** GitHub yoki ommaviy joylarga yuklamang.
- Haqiqiy ishlab chiqarish (production) muhitida `ADMIN_PASSWORD` ni kuchli parolga almashtiring, HTTPS (SSL) yoqing va ma’lumotlar bazasi sifatida PostgreSQL/MongoDB dan foydalanish tavsiya etiladi.
