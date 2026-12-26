# SQL / JPQL

Repository so'rovlari va ularning natija turlari uchun qoidalar. Qoida yangi va o'zgartirilayotgan so'rovlarga tegishli.
Mavjud so'rovlar va proyeksiyalar foydalanuvchi buyrug'isiz o'zgartirilmaydi.

## Query style (`@Query`)

### So'rov matni
- So'rov text block (`"""`) ichida yoziladi. Qatorlarni `+` bilan ulash ishlatilmaydi.
- Kalit so'zlar **katta harf** bilan yoziladi: `SELECT`, `FROM`, `WHERE`, `AND`, `OR`, `EXISTS`, `BETWEEN`, `IS NULL`,
  `JOIN`, `ORDER BY`, `GROUP BY`, `NEW`.
- `SELECT ... FROM ...` bitta qatorda, `WHERE` keyingi qatorda boshlanadi.
- Har bir shart alohida qatorda turadi. `AND`/`OR` qator boshida yoziladi va `WHERE` dan 12 bo'sh joy ichkarida turadi.
- Ichki so'rov (`EXISTS (SELECT ...)`) ham shu tartibda yoziladi: ichki `WHERE` ichki `SELECT` ostida turadi,
  uning shartlari yana 12 bo'sh joy ichkarida.
- Bitta qisqa guruh (`(a.assignedTo IS NULL OR a.assignedTo > i.issuedAt)`) bitta qatorda qolishi mumkin.
- Yopuvchi `"""` alohida qatorda, metod darajasidagi chekinish bilan turadi.

### Metod imzosi
- Parametrlar ikki yoki undan ko'p bo'lsa, har biri alohida qatorda, birinchi parametr ostida tekislanadi.
- Har bir so'rov parametri `@Param("nom")` bilan nomlanadi.

### Oraliq shartlari
- `BETWEEN :from AND :to` **ikki chegarani ham** kiritadi. U faqat yopiq oraliq `[from, to]` kerak bo'lganda ishlatiladi.
- Yarim ochiq oraliq `[from, to)` (kun, sahifalash oynalari) uchun `>= :from` va `< :to` ikki alohida qatorda yoziladi.
  Bitta servis ichidagi so'rovlar bir xil chegara semantikasini ishlatadi (`InvoiceCriteria` dagi `lessThanSpec` bilan mos).

### Namuna
```java
@Query("""
        SELECT i FROM Invoice i
        WHERE i.customerId = :customerId
                    AND i.issuedAt BETWEEN :from AND :to
                    AND EXISTS (SELECT a.id FROM CustomerManagerAssignment a
                                WHERE a.customerId = i.customerId
                                            AND a.managerId = :managerId
                                            AND a.assignedFrom <= i.issuedAt
                                            AND (a.assignedTo IS NULL OR a.assignedTo > i.issuedAt))
""")
Page<Invoice> findManagedBy(@Param("customerId") long customerId,
                            @Param("from") Instant from,
                            @Param("to") Instant to,
                            @Param("managerId") long managerId,
                            Pageable pageable);
```

## Proyeksiyalar
- So'rov entitining bir qismini qaytarsa, **interface based projection** ishlatiladi.
  **Class based projection** (`SELECT NEW ...Dto(...)`, record yoki klass konstruktori) ishlatilmaydi.
  Sabab: konstruktor maydonlar tartibiga bog'langan. Yangi maydon qo'shilsa, konstruktor chaqirilgan
  hamma so'rov va joy yangilanishi kerak bo'ladi. Interfeysga esa faqat yangi getter qo'shiladi.
- Proyeksiya interfeysi `repository/projection/` paketida turadi. Nomi `<Entity><Maqsad>` bo'ladi (`InvoiceSummary`, `CustomerTurnover`).
  Ichida faqat getterlar: `Long getId();`, `Instant getIssuedAt();`.
- JPQL'da har bir ustunga getter nomiga mos alias beriladi (`AS id`, `AS issuedAt`). Spring alias bo'yicha moslaydi, tartib bo'yicha emas.
- Derived query ham proyeksiya qaytarishi mumkin: `List<InvoiceSummary> findByCustomerId(Long customerId)`.

### Namuna
```java
public interface InvoiceSummary {
    Long getId();
    Long getCustomerId();
    Instant getIssuedAt();
    BigDecimal getTotalAmount();
}

@Query("""
        SELECT i.id AS id, i.customerId AS customerId, i.issuedAt AS issuedAt, i.totalAmount AS totalAmount
        FROM Invoice i
        WHERE i.issuedAt >= :from
                    AND i.issuedAt < :to
""")
List<InvoiceSummary> findIssuedBetween(@Param("from") Instant from,
                                       @Param("to") Instant to);
```
