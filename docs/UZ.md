# Speed Test Graphite 2.6

[English](../README.md) · [Русский](RU.md)

Windows x64 uçun internet tezligi va trafik kuzatuvçisi. Pastga qaragan strelka yuklab olişni, yuqoriga qaragani yuborişni bildiradi.

![Asosiy oyna, namuna ma’lumotlari](images/dashboard-uz.png)

## Birinçi işga tuşiriş

1. **Releases** bölimidan [SpeedTest-Graphite-2.6-x64.exe](https://github.com/komilovravshan/SpeedTest-Graphite/releases/download/v2.6/SpeedTest-Graphite-2.6-x64.exe) faylini oling. Uni doimiy papkaga saqlang.
2. [SpeedTest-Graphite-2.6-x64.exe](https://github.com/komilovravshan/SpeedTest-Graphite/releases/download/v2.6/SpeedTest-Graphite-2.6-x64.exe) faylini işga tuşiring va **UZ** ni tanlang. Dastur raqamli imzo bilan imzolanmagan.
3. **Indikator sozlamalari** orqali joy va birlikni tanlang. Standart ölçam 210 × 30 piksel. Sozlamalarda namuna ikki marta kattalaştirib körsatiladi.
4. **Windows bilan işga tuşiriş** yoqilsa, dastur keyingi kirişda avtomatik işlaydi.
5. **×** faqat oynani yopadi. Qayta oçiş uçun soat yonidagi ikonkani bosing. Töxtatiş uçun ikonka ustida öng tugmani bosib **Töliq çiqiş** ni tanlang.

![Indikator sozlamalari](images/indicator-uz.png)

## Tezlikni öqiş

- Ölçov har 50 ms da, grafik har 100 ms da yangilanişga sozlangan. Raqamlar oxirgi 500 ms dagi örtaça tezlikni sekundiga ikki marta körsatadi.
- 2 MB/s taxminan 16 Mbps ga teng. Internet boş turganda tezlik nol bölişi tabiiy.
- Yaşil, sariq va qizil ulaniş sifatini bildiradi. Oq strelka tekşiruv öçirilganini yoki natija kutilayotganini bildiradi.
- **Tezlik testi** Cloudflare bilan taxminan 10 MB trafik işlatadi. Tarifingizda limit bölsa, buni hisobga oling.

## Ilovalar sarfi

**Hisobni yoqiş (Admin)** tugmasi Windows ruxsatini söraşi mumkin. **Limitlar** faqat yuboriş tezligiga ta’sir qiladi. Wi-Fi va Ethernet hisobiga mahalliy trafik ham kiradi. Ilovalar jami va adapterlar jami farq qilişi mumkin.

Sozlamalar va tarix `%LOCALAPPDATA%\TitaniumLite` papkasida saqlanadi. Bu fayllarni ommaga joylamang. Dasturdan voz keçsangiz, avval limitlarni va avtomatik işga tuşirişni öçiring, keyin **Töliq çiqiş** ni bosing. Tarix kerak bölsa, papkani saqlab qoling.

Avtomatik sinovlar ötdi. Windows’da haqiqiy CPU, RAM sarfi va tarmoq limitlari hali tasdiqlanmagan.
