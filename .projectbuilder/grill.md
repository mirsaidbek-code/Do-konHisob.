# Grill xulosasi

**Sana:** 2026-12-29
**Fokuslangan g'oya:** O'zbekistondagi oddiy minimarket egalari va sotuvchilari uchun daftarda yuritish sababli kun oxirida kassa, kirim-chiqim va sof foyda chalkashib ketish muammosini hal qiladigan, tovarlar kelish va sotish narxi asosida har sotuv hamda xarajatni bir necha bosishda yozib, kassa va sof foydani avtomatik hisoblaydigan bepul hisob-kitob dasturi.

---

## 1. Mahsulot mohiyati
- **Motor amal:** Kirim-chiqim yozish (sotuv, xarajat hamda qo'shimcha qarz/nasiya hisobi bilan qog'oz daftardan to'liq voz kechish).
- **Asosiy ustunlik:** Haddan tashqari soddalik (o'qitmasdan 5 daqiqada tushunib ishlatib ketish) va mutlaqo bepullik (tashqi pullik servislarsiz).
- **Hozirgi muqobil:** Qog'oz daftar.
- **Muvaffaqiyat mezoni (3 oy):** Kamida 5-10 ta minimarket har kuni daftarsiz shu dasturda hisob yuritishi.
- **Birinchi 10 ta foydalanuvchi:** Mahalla va tanish minimarket egalariga shaxsan olib borib ko'rsatish orqali.

## 2. Foydalanuvchilar va rollar
- **Rollar (2 ta):** Do'kon egasi va Sotuvchi (kassir).
- **Huquqlar:** Do'kon egasi faqat nazorat va hisobotlarni ko'radi (sotuv kiritmaydi); kelish narxini faqat ega o'zgartira oladi. Sotuvchi hamma narsani ko'radi, tovar/sotuv/xarajat/qarz kiritadi, eski yozuvlarni o'chira olmaydi, lekin xato yozuvni tahrirlay oladi (tagida "tahrirlangan" belgisi chiqadi).
- **Kirish va qo'shilish:** Telegram bot orqali bepul tasdiqlash. Do'kon egasi do'kon ochadi va sotuvchiga taklif havolasi/kodi berib qo'shadi.
- **Profil ma'lumotlari:** Faqat ism va Telegram raqami.

## 3. Asosiy oqim
- **5 qadamlik oqim:** Sotuvchi Telegram orqali kiradi va kunlik kassani ko'radi -> "Sotuv" / "Xarajat" / "Qarz" ni tanlaydi -> tovar/miqdor va to'lov turini (naqd/karta/nasiya) belgilaydi -> "Saqlash" bosilgach kassa va sof foyda darhol yangilanadi -> do'kon egasi real vaqtda hisobotni ko'radi.
- **Tovarlar qo'shilishi:** Tovarlar ro'yxatini sotuvchi kiritadi (nomi, kelish narxi, sotish narxi, o'lchov birligi).
- **Tasdiqlash:** Har operatsiya darhol kassa va foydaga yoziladi; ega keyin ko'rib nazorat qiladi.
- **Holatlar zanjiri:** Yozuv (`faol` -> `tahrirlangan`); Qarz (`ochiq` -> `qisman to'landi` -> `yopildi`); Kunlik hisob sanaga qarab avtomatik ajraladi.
- **To'qnashuv va qidiruv:** Har operatsiya alohida yoziladi va kassa jami avtomatik yig'iladi (bir vaqtda kiritilsa ham to'qnashmaydi). Qidiruv — tovar nomi bo'yicha.

## 4. Pul va qoidalar
- **Valyuta va birliklar:** Faqat so'm (UZS). O'lchov birliklari: `dona`, `kg`, `litr`, `pachka`, `blok`.
- **Sof foyda:** Har bir birlik bo'yicha `(sotish - kelish) * miqdor`dan kunlik xarajatlar ayirilib hisoblanadi.
- **Narx o'zgarishi:** Sotish narxini sotuvchi, kelish narxini faqat ega o'zgartira oladi.
- **Vozvrat va xato:** Xato yozuv "tahrirlangan" belgisi bilan tahrirlanadi; mijoz tovarni qaytarsa alohida "Qaytarish (vozvrat)" yozuvi kiritiladi.
- **To'lov turlari va qarz:** 3 ta tur — Naqd, Karta (terminal/Click/Payme) va Nasiya (qarz), kassada har biri alohida jami ko'rinadi (ilova ichida onlayn to'lov qabul qilinmaydi). Nasiyada mijoz ismi, telefoni va summa yoziladi; puli to'langanda kassaga kirim bo'ladi va qarz yopiladi/kamayadi.
- **Xarajatlar:** Summa, izoh va tur (tovar xaridi, ijara/kommunal, oylik, boshqa) bilan naqd yoki kartadan ayiriladi.

## 5. Chegaralar va xavflar
- **V1'ga KIRMAYDI:**
  - Soliq / onlayn-KKM (OFD) va chek printeri integratsiyasi
  - To'liq ombor qoldig'i, reviziya va yetkazib beruvchilar boshqaruvi
  - Shtrix-kod skaneri, ko'p filialli tarmoq va murakkab grafik-analitika
- **Eng katta xavflar:** Sotuvchilar erinib qog'oz daftarga qaytib ketishi (kiritish sekin bo'lsa) va do'kon egalarining ma'lumotlar maxfiyligidan xavotirlanishi ("soliq ko'rib qoladimi?").
- **Hujjat va maxfiylik:** Do'kon ma'lumotlari bo'yicha maxfiylik kelishuvi (oferta) kerak. Barcha moliyaviy raqamlar (kelish narxlari, tushum, sof foyda) va qarz ro'yxati qat'iy maxfiy — faqat shu do'kon ko'radi.
- **Nizo va zaxira:** Nizoni do'kon egasi yozuv tarixi va "tahrirlangan" iziga qarab o'zi hal qiladi. Internet/server vaqtincha o'chsa, vaqtincha qog'oz/Telegramga yozib turib, keyin kiritiladi.

## 6. Platforma va sharoit
- **Platforma:** Telegram ichida (Telegram Mini App) — alohida ilova o'rnatmasdan, kirish ham shu yerda.
- **Quruvchi:** Foydalanuvchi Antigravity bilan birgalikda quradi.
- **Byudjet:** Mutlaqo bepul ($0), tashqi pullik servislarga pul to'lanmaydi.
- **Tashqi bog'lanishlar:** Faqat Telegram (kirish + kunlik hisobot/bildirishnoma xabari), boshqa tashqi xizmat yo'q.

## Ochiq savollar (keyin hal qilamiz)
- Birinchi yilda kutilayotgan minimarketlar va foydalanuvchilar soni — *mo'ljal: `prd`da bepul hosting limitlarini tanlashda va S6 (ishga tushirish) sprintida*.
