# DECISIONS — Do'konHisob

Loyiha bo'yicha qabul qilingan qarorlar jurnali. Format: `sana · qaror · sabab`.

- 2026-12-29 · Loyiha nomi `Do'konHisob` deb belgilandi · PRD bosqichida foydalanuvchi tanladi.
- 2026-12-29 · Stack: Next.js (App Router, TypeScript) + Tailwind CSS + Prisma + PostgreSQL (Neon bepul) + grammY + Vercel (bepul) · Telegram Mini App, $0 byudjet, bitta tilda Antigravity bilan tez qurish va moliyaviy ma'lumotlar uchun relyatsion baza talabi (batafsil: STACK.md).
- 2026-12-29 · Arxitektura: bitta ilova (Next.js monolith), barcha ma'lumot amallari API yo'llari orqali · V1'da faqat bitta mijoz (Telegram Mini App) bor va $0 byudjetda alohida backend server ortiqcha.
- 2026-12-29 · S5 = `telegram`, S6 = `ishga-tushirish` sprintlari tanlandi · Mahsulot Telegram Mini App + bot hisoboti bilan ishlaydi va birinchi 5-10 ta real minimarketga bepul hostingda chiqariladi.
- 2026-12-29 · Motor amal: kirim-chiqim yozish (sotuv, xarajat, qarz) · Qog'oz daftardan to'liq voz kechib, kunlik kassa va sof foydani avtomatik chiqarish uchun.
- 2026-12-29 · Rollar 2 ta: Do'kon egasi (faqat nazorat, hisobot, kelish narxini o'zgartirish) va Sotuvchi (tovar va operatsiya kiritish, sotish narxini o'zgartirish, o'chirmasdan tahrirlash) · Blok 2 va 4 javoblari asosida mas'uliyatni aniq ajratish va shaffoflik uchun.
- 2026-12-29 · Autentifikatsiya: Telegram orqali bepul tasdiqlash, sotuvchi taklif havolasi/kodi bilan qo'shiladi · Pullik SMS xizmatisiz $0 talabini bajarish va 5 daqiqada ishga tushirish uchun.
- 2026-12-29 · Eski yozuvlar o'chirilmaydi; xato yozuv "tahrirlangan" belgisi bilan tahrirlanadi, mijoz qaytarishi alohida vozvrat yozuvi bo'ladi · Kassa bo'yicha nizolarda to'liq shaffoflikni saqlash uchun.
- 2026-12-29 · V1 chegaralari: OFD/soliq, chek printeri, to'liq ombor/reviziya, shtrix-kod skaneri, ko'p filiallik va offline rejim kiritilmaydi · Birinchi versiyani maksimal sodda saqlash va tezda 5-10 ta minimarketda sinash uchun.
- 2026-12-29 · Tezkor kiritish (TOP-15-20 eng ko'p sotiladigan tovarlar 1-2 bosishda) V1'ga kiritiladi · Critic raundida shtrix-kodsiz navbatdagi tezlik xavfini yopish uchun.
- 2026-12-29 · Tahrirlangan yozuvda faqat belgi emas, eski -> yangi qiymat (masalan, 100 000 -> 10 000) ochiq ko'rsatiladi · Critic raundida do'kon egasining nazorat va ishonch e'tirozini yopish uchun.
- 2026-12-29 · 1-kuni bosqichma-bosqich ishga tushirish (yuzlab tovarni birdan emas, TOP tovarlar va qarz/kassadan boshlash) · Critic raundida birinchi kun operatsion yukini yengillashtirish uchun.
- 2026-12-29 · \$0 byudjet validatsiya bosqichi uchun; v2+ da ko'p nuqta va kengaytirilgan nazorat orqali monetizatsiyaga o'tiladi · Critic raundida barqaror biznes yo'lini belgilash uchun.

## OCHIQ SAVOLLAR

- Birinchi yilda kutilayotgan minimarketlar va foydalanuvchilar soni — *qachon hal qilamiz: S6 (ishga tushirish) sprintida, Neon va Vercel bepul tarif limitlarini tekshirishda*.

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
