---
paths:
  - "**/src/main/java/**/*.java"
  - "**/src/main/resources/application*.yml"
---
# Sinxronlash va rejalashtirilgan vazifalar

## Sync servis
- Joylashuvi `service/sync/`: interfeys `<Entity>SyncService` yoki `<Entity>StateSyncService`,
  implementatsiyasi `service/sync/impl/`, DTO'lari `service/sync/dto/`.
- Sync faqat servislar orqali ishlaydi: tashqi `<Tizim>Service`, so'ng domen servislari. Repository chaqirilmaydi.
- Har element alohida qayta ishlanadi. Bitta element xatosi butun sync'ni to'xtatmaydi:
  muvaffaqiyatsiz element `warn` log bilan o'tkazib yuboriladi.
- Natija `Result<...>` bo'lib qaytadi. Unda sinxronlangan elementlar soni (va kerak bo'lsa bog'lanmaganlar ro'yxati)
  bo'ladi. Hisoblagich aynan muvaffaqiyatli elementlarni sanaydi.
- Sync tranzaksiya ichida bajarilmaydi, chunki tashqi chaqiruv bor. Yozish domen servisining o'z tranzaksiyasida bo'ladi.

## Schedule
- Joylashuvi `schedule/`: interfeys `<Entity>Schedule`, implementatsiyasi `schedule/impl/<Entity>ScheduleImpl`.
- Schedule faqat sync yoki servisni chaqiradi, o'zida logika bo'lmaydi.
- Majburiy annotatsiyalar:
  ```java
  @ConditionalOnProperty(prefix = "<app>.<tizim>.<vazifa>", name = "enabled", havingValue = "true")
  ...
  @Scheduled(cron = "${<app>.<tizim>.<vazifa>.cron}")
  @SchedulerLock(name = "<vazifaNomi>", lockAtMostFor = "PT10M")
  ```
- Cron va `enabled` qiymatlari `application.yml` da turadi, kodda qattiq yozilmaydi.
- `lockAtMostFor` vazifaning eng uzun kutilgan vaqtidan katta bo'ladi.
- Har ishga tushish boshida `info` log yoziladi.
