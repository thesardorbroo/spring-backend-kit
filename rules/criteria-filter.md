---
paths:
  - "**/src/main/java/**/*.java"
---
# Criteria va filtrlar

## Maydonlar
- Ro'yxat filtri `service/criteria/<Entity>Criteria` klassida turadi va `BaseCriteria<Entity>` (loyihangizdagi asos klass) dan meros oladi.
  Klassga `@Getter @Setter` qo'yiladi.
- Criteria'da entitining **hamma filtrlanadigan maydoni** bo'ladi. Audit maydonlari, `version` va katta matn/blob filtrga kirmaydi.
  Har maydon filtrda qanday ishlashi turiga bog'liq:

| Entity maydoni | Criteria maydoni | Spec |
|---|---|---|
| `String` | shu nomli `String` | `containsSpec` (qismini qidirish, katta-kichik harf farqsiz) |
| enum, `Boolean`, id, FK id (`customerId`) | shu nomli maydon | `equalsSpec` |
| bir nechta qiymatdan biri | `List<...> <nom>s` | `inSpec` |
| son, sana, vaqt | `<nom>From`, `<nom>To` | oraliq spec'i (`betweenSpec` yoki `greaterOrEqualSpec`/`lessOrEqualSpec`) |

- Bundan tashqari universal **`q`** maydoni bo'ladi. U entitining hamma qidiruvga mos matn maydoni bo'yicha bir vaqtda qidiradi.
  Masalan entity'da `name` va `code` bo'lsa, `q` ikkalasidan ham qidiradi: `anyOf(containsSpec("name", q), containsSpec("code", q))`.
  Bog'langan entitining matn maydonlari ham kirishi mumkin (`"customer.name"`).

## Specification yig'ish
- `getSpecification()` faqat `SpecificationUtils` (yoki loyihada shu vazifadagi `SpecificationUtil`) yordamchilaridan yig'iladi.
  Specification qo'lda lambda bilan yozilmaydi.
- Yordamchilar: `combine` (AND), `anyOf` (OR), `equalsSpec`, `inSpec`, `isNullSpec`, `containsSpec`.
  Kerakli tur yo'q bo'lsa (masalan oraliq), avval `SpecificationUtils` ga qo'shiladi.
- Tuzilish: hamma maydon filtri `combine(...)` ichida, `q` qidiruvi esa alohida `search()` metodida `anyOf(...)` bilan:
  ```java
  @Override
  public Specification<ParkingLot> getSpecification() {
      return combine(
              search(),
              containsSpec("name", name),
              containsSpec("address", address),
              equalsSpec("active", active),
              greaterOrEqualSpec("capacity", capacityFrom),
              lessOrEqualSpec("capacity", capacityTo)
      );
  }

  private Specification<ParkingLot> search() {
      return anyOf(
              containsSpec("name", q),
              containsSpec("address", q)
      );
  }
  ```
- Repository shu spec bilan chaqiriladi: `repository.findAll(criteria.getSpecification(), pageable)`.
  Servisda criteria maydonlari bo'yicha alohida `findBy...` metodlari yozilmaydi.

## Bo'sh qiymatlar
- Bo'sh qiymat (`null`, bo'sh qator) filtrni o'chiradi: yordamchi `null` qaytaradi, `combine`/`anyOf` uni tashlab ketadi.
- Bo'sh kolleksiya hech narsa topmaydi: `inSpec` buni `disjunction` bilan qiladi.
- Normalizatsiya talab qiladigan qiymat (masalan telefon raqami) filtrga berilishidan oldin `util` orqali normallashtiriladi
  (`PhoneNumberUtils`).
