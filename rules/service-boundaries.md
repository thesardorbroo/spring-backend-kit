---
paths:
  - "**/src/main/java/**/*.java"
---
# Servis chegaralari, connector va yig'uvchi servislar

## Servis = bitta entity
- Har servis faqat o'z entitysi va o'z repositorysi bilan ishlaydi.
  Masalan `OrderService` faqat `Order` va `OrderRepository` ga tegadi.
- Servis boshqa entitining repositorysini chaqirmaydi. Unga kerakli ma'lumot shu entitining servisidan olinadi.
- Servisdan servisga faqat DTO o'tadi. Entity servis chegarasidan chiqmaydi:
  na argument sifatida, na qaytish qiymati sifatida.

## Connector servis (ikki entity yoki entity + tashqi tizim)
- Ikki entityni birga ishlatadigan logika connector servisga yoziladi.
  Nomi `<Boshqa>OrderService` yoki `Order<Boshqa>Service` bo'ladi
  (`PaymentOrderService`, `CustomerManagerService`, `OrderCustomerService`).
- Connectorning o'z repositorysi bo'lmaydi. U ikki tomon servisini (yoki tashqi client'ni) chaqiradi,
  DTO yig'adi va umumiy javob klassini (masalan `Result<T>`) qaytaradi.
- Joylashuvi domendagi servislar soniga bog'liq (`packaging.md`): bitta servis bo'lsa `service/`,
  ikki va undan ko'p bo'lsa `service/<domen>/`.

## Yig'uvchi (stats / monitoring) servis
- Bir nechta servisdan ma'lumot yig'adigan o'qish servisi quyidagicha ishlaydi:
  1. avval asosiy ro'yxatni (sahifani) oladi;
  2. keyin shu sahifa id'lari bo'yicha qolgan ma'lumotni boshqa servislardan **bir martada** oladi (`...ByIds`);
  3. natijani `Map` orqali birlashtiradi.
- Sahifadagi so'rovlar soni o'zgarmas bo'ladi: har qator uchun alohida so'rov (N+1) yuborilmaydi.
- Bunday servis tranzaksiya ochmaydi, ayniqsa tashqi tizim chaqirilsa.
- Nomi `<Domen>StatsService` yoki `<Domen>Service` (`OrderStatsService`, `MonitoringService`).
  Uning DTO'lari joylashuvi ham `packaging.md` bo'yicha.
