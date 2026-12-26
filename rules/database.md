---
paths:
  - "**/src/main/resources/db/**"
  - "**/src/main/java/**/domain/**/*.java"
  - "**/src/main/java/**/repository/**/*.java"
---
# Ma'lumotlar bazasi (PostgreSQL + Liquibase)

Yangi changeset `liquibase-changeset` skill'i bilan yaratiladi.

## Master changelog va turlar
- Ma'lumot turlari faqat master changelogda (`db/master.<format>`) e'lon qilinadi.
  Ular `property` sifatida yoziladi: `type.id`, `type.int`, `type.double`, `type.varcharNN`, `type.instant`, `type.instant.tz`...
- Changeset'larda tur faqat property orqali yoziladi: `type: "${type.varchar64}"`.
  `VARCHAR(64)`, `BIGINT` kabi turlar to'g'ridan yozilmaydi.
- Master'dagi property soni imkon qadar kam bo'ladi.
  - Avval mavjud propertylardan mosi tanlanadi. Masalan 128 belgi uchun mavjud `type.varchar129` yoki `type.varchar255`;
    aniq chegarani ilovada DTO'dagi `@Size(max = ...)` tekshiradi.
  - Yangi property faqat mos tur umuman yo'q bo'lganda qo'shiladi (`DATE`, `BOOLEAN`, `NUMERIC(p,s)`)
    yoki DB'da aniq uzunlik majburiy bo'lganda.
- Sukut (default) qiymatli teglar yozilmaydi: teg qiymati Liquibase sukutiga teng bo'lsa va uni o'zgartirish kerak
  bo'lmasa, teg tushirib qoldiriladi. Misollar:
  - `startValue: 1`;
  - `nullable: true`, PK yonidagi `nullable: false`;
  - `unique: false`, `deferrable: false`;
  - `onDelete: NO ACTION`;
  - `runInTransaction: true`, `relativeToChangelogFile: false`.
  Faqat sukutdan farq qiladigan qiymat yoziladi: `incrementBy: 50`, `nullable: false`.
- Author ham master'dagi propertydan olinadi: `${<author-property>}`.
- Har changelog fayli master'ga alohida `include` bilan ulanadi. `includeAll` ishlatilmaydi.
  Bajarilish tartibini fayl nomi yoki sanasi emas, master'dagi `include` lar ketma-ketligi belgilaydi.
  Yangi `include` ro'yxat oxiriga qo'shiladi.

## Changeset
- Har changeset `SET LOCAL lock_timeout = '3s'` bilan boshlanadi.
- Har amalda `schemaName: "${schema}"` qo'yiladi.
- Changeset `id` formati: `"yyyy-MM-dd HH:mm <English description>"`.
- Format: `xml`, `json`, `yaml` yoki `yml`. Foydalanuvchi formatni aytmasa, loyihada ishlatilayotgani olinadi.
  Quyidagi qoidalar hamma formatga tegishli.
- Fayl yo'li: `db/changelogs/<yyyy>/<MM>/<yyyyMMdd>_<NNN>_<verb>_<object>.<format>`.
- Ishlab bo'lgan changeset o'zgartirilmaydi. Tuzatish uchun yangi changeset yoziladi.
- Biznes qoida (masalan narx manfiy bo'lmasligi) ham servisda, ham DB'da `CHECK` constraint sifatida turadi.

## PostgreSQL nomlash
Hamma nom kichik harf, `snake_case`, qo'shtirnoqsiz, 63 belgigacha. Jadval nomi birlik shaklda.

| Ob'ekt | Naqsh |
|---|---|
| Sequence | `<table>_seq` |
| Primary key | `pk_<table>` |
| Foreign key | `fk_<table>_<ref_table>` |
| Unique | `uq_<table>_<col>[_<col>]` |
| Check | `ck_<table>_<rule>` |
| Indeks / unique indeks | `ix_<table>_<cols>` / `ux_<table>_<cols>` |
| Funksiya / procedure | `fn_<verb>_<object>` / `pr_<verb>_<object>` |
| Trigger / trigger funksiyasi | `trg_<table>_<before/after>_<event>` / `fn_trg_<table>_<action>` |
| View / materialized view | `v_<name>` / `mv_<name>` |
| Enum turi | `<name>_type` |
