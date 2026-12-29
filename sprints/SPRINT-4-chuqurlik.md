# SPRINT 4 — chuqurlik

**Maqsad:** Holatlar zanjiri, tahrirlash izi, vozvrat, qarz to'lovi va kunlik sof foyda qoidalari haqiqiy minimarket ishida xatosiz ishlasin.

**Savol:** Haqiqiy hayotda chidaydimi?

## Tasklar

- [ ] Xato yozuvni tahrirlash (`PATCH /api/operatsiyalar/[id]`): yozuv holati `faol` -> `tahrirlangan` ga o'tadi va ekranda tagida "tahrirlangan" belgisi ko'rinadi
- [ ] Alohida "Qaytarish (vozvrat)" operatsiyasi (`POST /api/operatsiyalar/vozvrat`): asl sotuv o'chirilmasdan kassa va foyda to'g'ri kamayadi
- [ ] Nasiya to'lovi oqimi (`POST /api/qarzlar/[id]/tolov`): holat `ochiq` -> `qisman to'landi` -> `yopildi` ga o'tadi va to'langan summa kassaga (naqd/karta) kirim bo'ladi
- [ ] Kunlik hisob va sof foyda formulasi: sanaga qarab avtomatik ajralish, naqd/karta/nasiya alohida jami, narx o'zgarganda eski sotuvlar o'z narxida qolishi
- [ ] Chegaraviy holatlar: bo'sh ro'yxat, manfiy yoki nol summa/miqdor kiritilmasligi, ikki sotuvchi bir vaqtda kiritsa kassa jami aniq yig'ilishi

## Qabul mezoni

- Sotuvchi yozuvni tahrirlaganda do'kon egasi ekranida yozuv tagida "tahrirlangan" belgisi aniq ko'rinadi
- Mijoz qarzining bir qismini to'laganda holat "qisman to'landi"ga o'tadi, qolgan qarz kamayadi va to'langan pul kassaga qo'shiladi
- Tovarning sotish yoki kelish narxi o'zgartirilganda kechagi sotuvlar foydasi o'zgarmaydi

## Hisobot

<!-- reporter to'ldiradi -->

## Handoff

<!-- reporter to'ldiradi -->

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
