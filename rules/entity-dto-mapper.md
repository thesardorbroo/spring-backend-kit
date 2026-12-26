---
paths:
  - "**/src/main/java/**/*.java"
---
# Entity, DTO va Mapper

## Umumiy
- `AbstractAuditingEntity`, `AbstractAuditingDTO` va `EntityMapper` loyihangizdagi asos klasslar.
  Loyihada ular boshqacha nomlangan bo'lsa, o'sha nom ishlatiladi.
- **`record` ishlatilmaydi.** DTO, value obyekt, ichki yordamchi tur hammasi `class` bo'ladi.
  Lombok annotatsiyalari: `@Data` yoki `@Getter`/`@Setter`, `@Builder`, `@NoArgsConstructor`,
  `@AllArgsConstructor(access = AccessLevel.PRIVATE)`.
  Mavjud recordlar foydalanuvchi buyrug'isiz o'zgartirilmaydi.
- DTO klass nomi `DTO` bilan tugaydi.
- Konstruktor qo'lda yozilmaydi (Lombok). Biznes logika entityda emas, servisda bo'ladi.

## Entity
- Asos klassi `AbstractAuditingEntity`. Annotatsiyalar: `@Getter @Setter @Builder @NoArgsConstructor`
  va `@AllArgsConstructor(access = PRIVATE)`.
- `id` maydoni:
  - `GenerationType.SEQUENCE`, sequence nomi `<table>_seq`, `allocationSize = 50`;
  - `@Setter(AccessLevel.NONE)`.
- `@Version` maydoni bo'lsa, unga ham `@Setter(AccessLevel.NONE)` qo'yiladi.
- Enum maydon `@Enumerated(EnumType.STRING)` bilan saqlanadi. `@Column` da `length` aniq beriladi.
- Ustunlar uchun `@Column(nullable = ..., length = ...)` changeset'dagi ta'rifga mos bo'ladi.

## DTO
- Asos klassi `AbstractAuditingDTO` (auditli entity uchun).
- Majburiy annotatsiyalar:
  - `@EqualsAndHashCode(callSuper = false)`;
  - `@SuppressWarnings("doclint:missing")`;
  - `@JsonIgnoreProperties(value = {audit maydonlari}, allowGetters = true)`.
- Faqat javobda bo'ladigan maydonlarga (`id`, hisoblanadigan `code`) `@JsonProperty(access = READ_ONLY)` qo'yiladi.
- Kiruvchi maydonlar Bean Validation bilan tekshiriladi: `@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Max`, ichki obyektga `@Valid`.

## Mapper (MapStruct)
- `@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.ERROR,
  builder = @Builder(disableBuilder = true))`.
- Abstract klass bo'ladi va `EntityMapper<...>` ni implement qiladi.
  - `fromCreate`: yangi entity yaratadi va `copyToEntity` ni chaqiradi.
  - `fromUpdate`: `UnsupportedOperationException` otadi.
  - `copyToEntity(dto, @MappingTarget entity)`: maydonlarni ko'chiradi.
- Audit maydonlari va servis hisoblaydigan maydonlar `@Mapping(target = ..., ignore = true)` bilan o'tkazib yuboriladi.
- Mapperda biznes qoida tekshirilmaydi.
