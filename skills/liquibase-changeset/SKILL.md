---
name: liquibase-changeset
description: Liquibase changeset yaratadi (XML, JSON, YAML yoki YML, --format flagi bilan) - jadval, ustun, indeks, constraint, sequence, ma'lumot yuklash. Master changelogdagi type/author propertylarini ishlatadi, lock_timeout qo'yadi, PostgreSQL nomlash qoidalariga rioya qiladi. "migratsiya", "changeset", "changelog", "jadval qo'sh", "ustun qo'sh" deyilganda ishlatiladi.
argument-hint: "[--format=xml|json|yaml|yml] <nima o'zgaradi>"
---

# liquibase-changeset

## 0. Format flagi

`--format=<xml|json|yaml|yml>` yangi changelog faylining formati va kengaytmasini belgilaydi.
Misol: `/liquibase-changeset --format=xml product jadvaliga price ustunini qo'sh`.

Format shu tartibda tanlanadi:
1. Flag berilgan bo'lsa, o'sha format. Loyihadagi fayllar boshqa formatda bo'lsa ham flag ustun turadi.
2. Flag yo'q bo'lsa, loyihadagi mavjud changelog fayllarining formati.
3. Mavjud fayl ham yo'q bo'lsa, `yaml`.

Ro'yxatda yo'q format berilsa, fayl yaratilmaydi va foydalanuvchiga mumkin bo'lgan qiymatlar aytiladi.
`yaml` va `yml` mazmunan bir xil, faqat fayl kengaytmasi farq qiladi.

## 1. Loyihani aniqlash

1. **Master changelog**: `spring.liquibase.change-log` qiymati yoki `src/main/resources/**/changelog-master*`,
   `**/db/master.*`, `**/liquibase/db/master.*` (`.xml`, `.json`, `.yaml` yoki `.yml`).
   Master yo'q bo'lsa, `db/master.<format>` yaratiladi.
2. **Ulanish usuli**: har changelog fayli master'ga alohida `include` bilan ulanadi. `includeAll` ishlatilmaydi.
   Bajarilish tartibini fayl nomi yoki sanasi emas, master'dagi `include` lar ketma-ketligi belgilaydi.
   Loyihada `includeAll` turgan bo'lsa, uni o'zing almashtirma: foydalanuvchiga ayt.
3. **Propertylar**:
   - `type.*` (masalan `type.id`, `type.varchar64`, `type.instant.tz`);
   - author property: qiymati `git config user.name` ga mos keladigani;
   - `${schema}`.
4. **Fayl nomi naqshi**: mavjud fayllarga qara. Sukut: `<changelogs>/<yyyy>/<MM>/<yyyyMMdd>_<NNN>_<verb>_<object>.<format>`.
   - `NNN` shu kun fayllari ichida 10 qadam bilan o'sadi: `010`, `020`... U faqat nomni farqlaydi, tartibni belgilamaydi.
   - `verb` quyidagilardan biri: `create`, `add`, `alter`, `drop`, `rename`, `load`.

## 2. Changeset shabloni

YAML (`--format=yaml` yoki `--format=yml`):
```yaml
databaseChangeLog:
  - changeSet:
      id: "<yyyy-MM-dd HH:mm> <English description>"
      author: "${<author-property>}"
      changes:
        - sql:
            sql: SET LOCAL lock_timeout = '3s'
        - createSequence:
            schemaName: "${schema}"
            sequenceName: "<table>_seq"
            incrementBy: 50
        - createTable:
            schemaName: "${schema}"
            tableName: "<table>"
            columns:
              - column:
                  name: "id"
                  type: "${type.id}"
                  constraints:
                    primaryKey: true
                    primaryKeyName: "pk_<table>"
```

XML (`--format=xml`):
```xml
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
                                       http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd">
    <changeSet id="<yyyy-MM-dd HH:mm> <English description>" author="${<author-property>}">
        <sql>SET LOCAL lock_timeout = '3s'</sql>
        <createSequence schemaName="${schema}" sequenceName="<table>_seq" incrementBy="50"/>
        <createTable schemaName="${schema}" tableName="<table>">
            <column name="id" type="${type.id}">
                <constraints primaryKey="true" primaryKeyName="pk_<table>"/>
            </column>
        </createTable>
    </changeSet>
</databaseChangeLog>
```

JSON (`--format=json`):
```json
{
  "databaseChangeLog": [
    {
      "changeSet": {
        "id": "<yyyy-MM-dd HH:mm> <English description>",
        "author": "${<author-property>}",
        "changes": [
          { "sql": { "sql": "SET LOCAL lock_timeout = '3s'" } },
          { "createSequence": { "schemaName": "${schema}", "sequenceName": "<table>_seq", "incrementBy": 50 } },
          {
            "createTable": {
              "schemaName": "${schema}",
              "tableName": "<table>",
              "columns": [
                {
                  "column": {
                    "name": "id",
                    "type": "${type.id}",
                    "constraints": { "primaryKey": true, "primaryKeyName": "pk_<table>" }
                  }
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```

Shablondagi `<...>` joylari haqiqiy qiymatga almashtiriladi.

### Master'ga ulash
Fayl yaratilgandan keyin master'dagi ro'yxat oxiriga bitta `include` qo'shiladi (master o'z formatida qoladi):
```yaml
  - include:
      file: "db/changelogs/<yyyy>/<MM>/<file>"
```
```xml
    <include file="db/changelogs/<yyyy>/<MM>/<file>"/>
```
```json
    { "include": { "file": "db/changelogs/<yyyy>/<MM>/<file>" } }
```

Auditli entity jadvali quyidagi ustunlarni oladi:
- `created_by` va `last_modified_by`: `${type.varchar255}`;
- `created_date` va `last_modified_date`: `${type.instant}`;
- `version`: `${type.int}`, `defaultValueNumeric: 0`. Faqat entity'da `@Version` bo'lsa qo'shiladi.

## 3. Qoidalar

Misollar YAML ko'rinishida, XML va JSON'da shu nomli atributlarga ham tegishli.

- **Turlar faqat property orqali yoziladi**: `type: "${type.varchar64}"`. `VARCHAR(64)` to'g'ridan yozilmaydi.
- **Master'da property soni imkon qadar kam bo'ladi.** Avval mavjud propertylardan mosi tanlanadi:
  - uzunlik talabi mavjud `type.varcharNN` ga sig'sa, o'sha ishlatiladi. Masalan 128 belgi uchun `type.varchar129` yoki `type.varchar255`,
    250 belgi uchun `type.varchar255`. Aniq chegara ilovada DTO'dagi `@Size(max = ...)` bilan tekshiriladi;
  - DB ustunida aniq uzunlik majburiy bo'lsa (masalan tashqi tizim formati), yangi property qo'shiladi.
  - Yangi property faqat mos tur umuman yo'q bo'lganda qo'shiladi (masalan `DATE`, `BOOLEAN`, `NUMERIC(p,s)`).
    Uning nomi `type.<nom>`, qiymati PostgreSQL turi bo'ladi.
  - Hisobotda qaysi mavjud property tanlangani va nega yangisi qo'shilgani (yoki qo'shilmagani) aytiladi.
- **Sukut (default) qiymatli teglar yozilmaydi.** Teg qiymati Liquibase sukutiga teng bo'lsa va uni o'zgartirish
  kerak bo'lmasa, teg umuman yozilmaydi. Misollar:
  - `startValue: 1`;
  - `nullable: true`, shuningdek `primaryKey: true` yonidagi `nullable: false` (PK baribir NOT NULL);
  - `unique: false`, `deferrable: false`, `initiallyDeferred: false`;
  - `onDelete`/`onUpdate: NO ACTION`;
  - `runInTransaction: true`, `failOnError: true`;
  - `relativeToChangelogFile: false`, `errorIfMissingOrEmpty: true`.
  Faqat sukutdan farq qiladigan qiymat yoziladi: `incrementBy: 50`, `nullable: false`, `runInTransaction: false`.
- **Author** ham propertydan olinadi. Joriy dasturchi uchun property bo'lmasa, masterga qo'shiladi.
- Har changeset `SET LOCAL lock_timeout = '3s'` bilan boshlanadi.
- `schemaName: "${schema}"` har amalda qo'yiladi.
- **Ishlab bo'lgan changeset o'zgartirilmaydi.** Tuzatish uchun yangi changeset yoziladi.
  Istisno: `runOnChange: true` qo'yilgan ma'lumot yuklash changeseti.
- Bitta changeset = bitta mantiqiy o'zgarish. Bitta faylda bir nechta bog'liq changeset bo'lishi mumkin.
- `NOT NULL` ustun to'ldirilgan jadvalga qo'shilsa, `defaultValue` beriladi yoki ish uch bosqichda bajariladi:
  avval nullable ustun qo'shiladi, keyin ma'lumot to'ldiriladi, oxirida `addNotNullConstraint`.
- Katta jadvalda indeks yaratish: `sql` + `CREATE INDEX CONCURRENTLY`, changeset'da `runInTransaction: false`.

## 4. PostgreSQL nomlash

Hamma nom kichik harf, `snake_case`, qo'shtirnoqsiz, 63 belgidan oshmaydi.

| Ob'ekt | Naqsh | Misol |
|---|---|---|
| Jadval | birlik, `snake_case` | `order_item` |
| Ustun | `snake_case`; FK `<ref>_id` | `product_id`, `created_date` |
| Sequence | `<table>_seq` | `product_seq` |
| Primary key | `pk_<table>` | `pk_product` |
| Foreign key | `fk_<table>_<ref_table>` | `fk_order_item_product` |
| Unique | `uq_<table>_<col>[_<col>]` | `uq_product_code` |
| Check | `ck_<table>_<rule>` | `ck_product_price_positive` |
| Indeks | `ix_<table>_<col>[_<col>]` | `ix_order_item_created_date` |
| Unique indeks | `ux_<table>_<col>` | `ux_customer_email` |
| Funksiya | `fn_<verb>_<object>` | `fn_calc_total` |
| Procedure | `pr_<verb>_<object>` | `pr_close_month` |
| Trigger | `trg_<table>_<before/after>_<event>` | `trg_product_before_update` |
| Trigger funksiyasi | `fn_trg_<table>_<action>` | `fn_trg_product_set_status` |
| View / Mat. view | `v_<name>` / `mv_<name>` | `v_active_product` |
| Enum turi | `<name>_type` | `payment_type` |

## 5. Yakun
Faylni yaratgandan keyin tanlangan format sintaksisi to'g'riligini tekshir: hamma property master'da e'lon qilingan bo'lishi,
yangi fayl esa master'ga `include` qilingan bo'lishi kerak.
Hisobotda fayl yo'lini va yangi qo'shilgan propertylarni ko'rsat.
