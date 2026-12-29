# ROADMAP — Do'konHisob

## 1. Magistral

| Sprint | Savol | Natija (Do'konHisob loyihasida) |
|--------|-------|----------------------------------|
| S1 — kesim | Ishlaydimi? | Next.js + Prisma + Neon bazada 4 ta seed tovar ko'rinadi, sotuvchi bitta sotuv yoki xarajat yozadi va kunlik kassa hamda sof foyda darhol yangilanadi |
| S2 — xotira | Eslab qoladimi? | To'liq ma'lumot modeli (do'kon, a'zolar, tovarlar, operatsiyalar, qarzlar), tovar qo'shish va nom bo'yicha qidiruv, xarajat turlari va nasiya yozuvlari bazada saqlanadi |
| S3 — auth | Kim kirdi? | Telegram `initData` orqali bepul kirish, do'kon ochish, taklif havolasi bilan sotuvchi qo'shish; Ega va Sotuvchi rollari hamda huquqlari (kelish narxini faqat ega o'zgartiradi, eski yozuv o'chirilmaydi) ishlaydi |
| S4 — chuqurlik | Haqiqiy hayotda chidaydimi? | Tahrirlash ("tahrirlangan" belgisi), alohida vozvrat yozuvi, nasiya holatlari (`ochiq -> qisman to'landi -> yopildi`), naqd/karta/nasiya alohida kassa va sof foyda formulasi to'liq ishlaydi |
| S5 — telegram | Qo'lda turadimi? | Telegram Mini App sifatida bot ichida ochiladi, taklif havolasi bot orqali ishlaydi va do'kon egasiga har kuni Telegramda kunlik hisobot xabari boradi |
| S6 — ishga-tushirish | Odamlar foydalana oladimi? | Vercel + Neon bepul tarifida HTTPS bilan chiqariladi, maxfiylik kelishuvi (oferta) qo'shiladi, zaxira nusxa sozlanadi va birinchi 5-10 ta minimarketga ulanadi |

## 2. Tarmoqlar

- **Shaffof tahrirlash izi ("tahrirlangan" belgisi)** — sotuvchi eski yozuvni o'chirolmaydi, lekin xatoni tahrirlasa tagida "tahrirlangan" belgisi chiqadi.
  *Sabab:* Blok 2 va 5'da nizo chiqsa do'kon egasi yozuv tarixi va tahrirlash iziga qarab hal qilishi aytilgan.
- **Alohida qaytarish (vozvrat) yozuvi** — mijoz tovarni qaytarganda asl sotuv o'chirilmasdan alohida vozvrat operatsiyasi yoziladi.
  *Sabab:* Blok 4'da xato yozuv tahrirlanishi, mijoz qaytarishi esa alohida "Qaytarish (vozvrat)" sifatida qayd etilishi tanlangan.
- **Nasiya (qarz) va kassaga kirim bog'lanishi** — mijoz qarzni qisman yoki to'liq to'laganda qarz holati o'zgaradi va kassa kirimiga qo'shiladi.
  *Sabab:* Blok 1 va 4'da qog'oz daftardan to'liq voz kechish uchun qarz hisobi va puli to'langanda kassaga o'tishi so'ralgan.
- **Maxfiylik kelishuvi (oferta)** — birinchi kirishda do'kon egasiga ma'lumotlar faqat shu do'konga ko'rinishi haqida aniq oferta ko'rsatiladi.
  *Sabab:* Blok 5'da eng katta xavflardan biri do'kon egalarining maxfiylikdan xavotirlanishi va oferta kerakligi aytilgan.

## 3. Kelajak (v2+)

- **To'liq ombor qoldig'i va reviziya** — har sotuvda tovar soni avtomatik kamayishi va yetkazib beruvchilar bilan hisob-kitob (V1'ga kirmaydi).
- **Shtrix-kod skaneri** — telefon kamerasi orqali tovarni skanerlab tez kiritish (V1'ga kirmaydi).
- **Offline (internetsiz) rejim** — internet uzilganda telefonda saqlab, keyin sinxronlash (V1'da qog'oz/Telegram zaxira sifatida ishlatiladi).
- **Bildirishnoma va qarz eslatmalari (`bildirishnoma` sprinti)** — muddati o'tgan qarzlar yoki katta xarajatlar bo'yicha avtomatik Telegram ogohlantirishlari.
- **Ko'p filialli tarmoq va kengaytirilgan analitika** — bir nechta do'konni bitta egada birlashtirish va grafik hisobotlar (V1'ga kirmaydi).
- **Soliq / OFD va chek printeri integratsiyasi** — rasmiy kassa uskunalari bilan ulanish (V1'ga kirmaydi).

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
