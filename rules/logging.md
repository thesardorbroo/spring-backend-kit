---
paths:
  - "**/src/main/java/**/*.java"
---
# Loglash

Qayerda log yoziladi:
- Spring beanlarining (controller, servis, connector, sync, schedule, tashqi client o'rami) har bir **public metodi**
  **kirishda** va **chiqishda** log yozadi.
- Lombok/MapStruct generatsiya qiladigan kod (getter, setter, mapper) va sof `util` funksiyalari bundan mustasno.

Daraja:

| Holat | Daraja |
|---|---|
| Ko'p chaqiriladigan metod: o'qish metodlari (`getById`, `getAll`, `existsById`, `findBy...`, `getLast`, `counts`), boshqa servislar sikl ichida chaqiradigan metod, har xabarda yoki har so'rovda ishlaydigan metod, kesh | `debug` |
| Oddiy metod: yozish (`create`, `update`, `delete`), holat o'zgartirish (`close`, `approve`), sync va schedule ishga tushishi | `info` |
| Xavfli yoki kutilmagan holat: topilmadi, rad etildi, `Result.fail`, tashqi tizim xatosi, o'tkazib yuborilgan element | `warn` |
| `try-catch` ning har bir `catch` bloki | `error` (istisno obyekti oxirgi argument sifatida beriladi) |

Format:
- Klassga `@Slf4j` qo'yiladi. Xabarda faqat `{}` placeholder ishlatiladi, qator birlashtirish (`+`) ishlatilmaydi.
- Kirish logi: `"<Amal>. <Kalit>: {}"`. Misol: `log.info("Get order stats by ID. OrderID: {}", orderId);`
- Chiqish logi: `"<Obyekt> has/have <amal> successfully. Result: {}"`.
  Katta ro'yxat yoki sahifa uchun natijaning o'zi emas, soni yoziladi.
- Ogohlantirish: `log.warn("<Obyekt> not found by <kalit>! <Kalit>: {}", value);`
- Xato: `log.error("<Amal> failed. <Kalit>: {}", value, e);`

Logga yozilmaydi:
- parol, token, `pan` (karta raqami) va shaxsiy hujjat raqamlari;
- to'liq so'rov yoki javob tanasi, agar unda shunday maydonlar bo'lsa.
