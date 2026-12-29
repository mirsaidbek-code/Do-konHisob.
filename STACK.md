# STACK — Do'konHisob

Bu stack loyihaning grill javoblariga qarab tavsiya qilingan va 2026-12-29da tasdiqlangan.
O'zgartirish kerak bo'lsa — avval DECISIONS.md'ga sababi bilan yozing.

## Loyiha talablari (stackni nima belgiladi)

- **Platforma** — Telegram ichida (Telegram Mini App), alohida ilova o'rnatmasdan mobil ekranda ishlaydi.
- **Quruvchi tajribasi** — Foydalanuvchi Antigravity bilan birgalikda quradi; bitta til va eng kam sozlash talab qiladigan texnologiyalar kerak.
- **Byudjet** — Mutlaqo bepul ($0), tashqi pullik servislarga pul to'lanmaydi.
- **Ma'lumot tabiati** — Do'konlar, tovarlar, sotuvlar, xarajatlar, qarzlar va tahrirlash tarixi o'zaro bog'langan moliyaviy ma'lumot; tranzaksiyali relyatsion baza kerak.
- **Integratsiyalar** — Faqat Telegram (kirish, taklif havolasi va kunlik hisobot xabari).
- **Yuklama** — Hozircha ochiq savol; dastlabki 3 oyda 5-10 ta minimarket, keyinchalik o'sish imkoni bilan.

## Stack

| Qatlam | Texnologiya | Nega aynan shu |
|--------|-------------|----------------|
| Frontend + Backend/API | Next.js (App Router, TypeScript) | Bitta tilda (TypeScript) ham Telegram Mini App interfeysi, ham API yo'llari va bot webhook ishlaydi; Antigravity bilan tez va xatosiz quriladi |
| Dizayn / UI | Tailwind CSS | Telegram Mini App (390px mobil ekran) uchun yengil, tez moslashadigan interfeys |
| Ma'lumotlar bazasi | PostgreSQL (Neon bepul tarifi) | Moliyaviy operatsiyalar, qarzlar va tahrirlash tarixi uchun ishonchli relyatsion baza; bepul tarifda $0 |
| ORM | Prisma | TypeScript bilan to'liq tiplangan sxema va xavfsiz migratsiyalar |
| Autentifikatsiya | Telegram Mini App `initData` + HTTP-only sessiya cookie | Blok 2 va 6: Telegram orqali bepul tasdiqlash, pullik SMS yoki tashqi Auth xizmatisiz |
| Telegram integratsiya | Telegram Bot API (grammY) | Taklif havolasi bilan sotuvchi qo'shish va do'kon egasiga kunlik hisobot yuborish; serverless webhook rejimida bepul |
| Hosting va deploy | Vercel (bepul Hobby tarifi) | Telegram Mini App uchun majburiy HTTPS avtomatik beriladi, $0 byudjetga mos |
| CI/CD | GitHub + Vercel avtomatik deploy | Qo'shimcha sozlashsiz har yangilanishda avtomatik deploy |

## Arxitektura

**Bitta ilova (Next.js monolith)** — V1'da faqat bitta mijoz (Telegram Mini App) bor va byudjet $0; alohida backend server va ikki hosting yuritish ortiqcha murakkablik.

Amaliy qoida (API-first tamoyiliga tayyorlik): barcha ma'lumot amallari Next.js API yo'llari (`/api/...`) orqali bajariladi, sahifalar bazaga to'g'ridan-to'g'ri emas, shu API orqali murojaat qiladi. Kelajakda (v2+) alohida mobil ilova yoki veb-kabinet qo'shilsa, mavjud API'dan foydalanish mumkin.

## Ko'rib chiqilgan muqobillar

| Muqobil | Nega tanlanmadi |
|---------|-----------------|
| Supabase (PostgreSQL + Auth) | Bepul tarifda uzoq faolsizlikda baza uxlab qolishi mumkin (taxminiy, tekshirish kerak) va Telegram `initData` autentifikatsiyasi baribir alohida yoziladi |
| Python (FastAPI + aiogram) + React | Ikki xil til va ikki alohida hosting talab qiladi; $0 byudjet va bitta quruvchi + AI uchun murakkabroq |
| SQLite (lokal fayl) | Serverless hostingda (Vercel) fayl tizimi doimiy emas, real vaqtda bir nechta qurilmadan (ega + sotuvchi) kirish uchun yaroqsiz |

## Nima QO'SHILMAYDI (v1)

- **Mikroservislar va Docker/Kubernetes** — bitta kichik ilova uchun ortiqcha murakkablik.
- **Redis / kesh / xabar navbati (queue)** — 5-10 ta minimarket yuklamasida PostgreSQL o'zi yetarli.
- **GraphQL** — oddiy REST API yo'llari tezroq va tushunarliroq.
- **Pullik SMS / Auth / Monitoring servislari** — $0 byudjet talabiga zid.
- **Alohida fayl ombori (S3 / R2)** — V1'da rasm yoki hujjat yuklash talab qilinmagan.

## Ishga tushirish (lokal)

Loyihani kompyuterda ishga tushirish uchun kerak bo'ladigan dasturlar:
- Node.js (LTS)
- Git
- PostgreSQL (yoki bepul Neon baza havolasi)
- Telegram BotFather orqali yaratilgan bepul bot tokeni

Tafsilotlarini S1'da agent o'zi sozlaydi.

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
