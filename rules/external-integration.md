---
paths:
  - "**/src/main/java/**/*.java"
  - "**/src/main/resources/application*.yml"
---
# Tashqi API integratsiyasi (Feign)

Har tashqi tizim o'z paketida turadi: `service/<tizim>/`. Namuna: `service/payment/`.

```
service/<tizim>/
  <Tizim>Service.java            domen uchun ochiq servis (DTO qaytaradi)
  impl/<Tizim>ServiceImpl.java
  client/<Tizim>Client.java      client interfeysi (Feign'ga bog'liq emas)
  client/feign/<Tizim>FeignClient.java
  client/dto/                    tashqi API modellari (class, nomi DTO bilan tugaydi)
  auth/                          token provider, interceptor, error decoder, properties
  config/<Tizim>FeignConfiguration.java
  mapper/<Tizim>Mapper.java      tashqi DTO -> ichki DTO
  dto/                           ichki DTO (domen ishlatadi)
```

Hamma tashqi tizim uchun umumiy texnik kod **bir marta** yoziladi va bitta paketda turadi:

```
service/integration/
  CallGuard.java                 himoya qatlami (circuit breaker, bulkhead), tizim nomi parametr bo'lib keladi
  AbstractTokenProvider.java     tokenni keshlash va yangilash
  annotation/                    @LenientInstant, @LenientBigDecimal
  deserializer/                  shu annotatsiyalarning deserializerlari (epoch, string son va h.k.)
```

## Qoidalar
- Bitta g'oya har tizim uchun qayta yozilmaydi: `PaymentCallGuard`, `@PaymentInstant` kabi nusxalar ochilmaydi.
  Tizimga xos paketda faqat shu tizimning o'ziga xos kodi (client, DTO, mapper, login so'rovi, sozlama) turadi.
- Feign client `@FeignClient(name, contextId, url = "${<tizim>.base-url}", configuration = ...)` bilan e'lon qilinadi.
  Timeoutlar `spring.cloud.openfeign.client.config.<tizim>` da sozlanadi.
- Tashqi DTO domenga chiqmaydi: mapper ularni ichki DTO'ga o'giradi.
  Domen servislari faqat `<Tizim>Service` ni chaqiradi.
- Token:
  - umumiy `AbstractTokenProvider` tokenni `synchronized` holda keshlaydi, `<Tizim>TokenProvider` faqat
    login va refresh so'rovini beradi;
  - muddati tugashidan `EXPIRY_MARGIN` oldin yangilaydi;
  - refresh muvaffaqiyatsiz bo'lsa qayta login qiladi;
  - vaqtni `Clock` dan oladi.
- Login ma'lumotlari `@ConfigurationProperties` (`<Tizim>Properties`) orqali o'qiladi.
  Bo'sh bo'lsa, aniq xabar bilan `IllegalStateException` otiladi.
- Javobdagi `null` ro'yxat `orEmpty` bilan bo'sh ro'yxatga almashtiriladi. `id` si `null` elementlar filtrlanadi.
- Sahifalash `PAGE_SIZE` bilan, `MAX_PAGES` chegarasi bilan qilinadi. Chegaradan oshsa, `IllegalStateException`.
- Chaqiruvlar umumiy `CallGuard` orqali o'tadi: `callGuard.call("payment", () -> client.getInvoices(...))`.
- **Tashqi chaqiruv tranzaksiya ichida qilinmaydi** (buni ArchUnit testi bilan tekshirish mumkin).
- Tashqi API'ning maxsus formati umumiy annotatsiyalar bilan o'qiladi
  (`@LenientInstant`, `@LenientBigDecimal`). Noto'g'ri qiymat `null` bo'ladi, istisno otilmaydi.
