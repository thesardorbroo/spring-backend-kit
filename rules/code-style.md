---
paths:
  - "**/src/main/java/**/*.java"
---
# Kod uslubi

- Wildcard import (`import ...dto.*`) ishlatilmaydi: har klass alohida import qilinadi.
- Konstantalar `static final` bo'ladi. Testda kerak bo'lsa package-private,
  tashqariga kerak bo'lmasa `private`. Sehrli son va qatorlar konstantaga chiqariladi.
- Kod ichidagi izohlar (`//`) o'zbekcha bo'ladi va faqat **nega** degan savolga javob beradi.
  Kod nima qilayotganini takrorlovchi izoh yozilmaydi.
- `null` va bo'shlik tekshiruvi qo'lda yozilmaydi, tayyor yordamchi funksiyalar ishlatiladi.
  Sabab: ular o'qilishi oson, sodda, sinalgan va allaqachon yozilgan, velosiped ixtiro qilish shart emas.

  | Qo'lda yozilmaydi | Ishlatiladi |
  |---|---|
  | `list == null \|\| list.isEmpty()`, `list.isEmpty()` | `CollectionUtils.isEmpty` / `isNotEmpty` (commons-collections4): `null` ni ham tekshiradi |
  | `obj == null`, `obj != null` | `Objects.isNull` / `Objects.nonNull` |
  | `str != null && str.length() > 0`, `str.trim().isEmpty()` | `StringUtils.isBlank` / `isNotBlank` (commons-lang3) |

  `Optional` maydon yoki parametr sifatida ishlatilmaydi.
- Kod bir qarashda tushunarli bo'ladi. Bitta ifodada bir nechta ish qilinsa (chaqiruv natijasi, uning tekshiruvi,
  stream, `collect`), oraliq natijalar ma'noli nomli o'zgaruvchilarga olinadi.
  Sabab: zich qatorni o'qish qiyin, ertaga uni o'zgartirish ham qiyinlashadi.
  ```java
  // Yomon
  Map<Long, OrderDTO> orders = dataOr(orderService.getByCustomerIds(ids), List.<OrderDTO>of()).stream()
          .collect(Collectors.toMap(OrderDTO::getCustomerId, Function.identity(), (first, second) -> first));

  // Yaxshi
  Result<List<OrderDTO>> ordersResult = orderService.getByCustomerIds(ids);
  List<OrderDTO> orderList = List.of();
  if (Boolean.TRUE.equals(ordersResult.getSuccess())) {
      orderList = ordersResult.getData();
  } else {
      log.warn("Orders of customers not fetched! Error: {}", ordersResult.getError());
  }
  Map<Long, OrderDTO> orders = orderList.stream()
          .collect(Collectors.toMap(OrderDTO::getCustomerId, Function.identity(), (first, second) -> first));
  ```
- Aniq biznes qoidani bajarmaydigan bir qatorli yordamchi metod yozilmaydi
  (masalan `private Instant startOf(LocalDate day) { return day.atStartOfDay(zone).toInstant(); }`).
  Bunday amal yoki o'z joyida yoziladi, yoki shu turdagi umumiy komponentga qo'shiladi:
  vaqt uchun `TimeProvider` (`time.startOfDay(day)`), umumiy amallar uchun `util` klasslari,
  qiymat obyektiga tegishli bo'lsa o'sha klassga (`DateRange.periodOf`).
- `Result` natijasini "muvaffaqiyatsiz bo'lsa zaxira qiymat" qilib o'raydigan umumiy yordamchi
  (`dataOr(result, fallback)`) yozilmaydi. Natija chaqirilgan joyda o'z `if` i bilan tekshiriladi.
  Sabab: umumiy yordamchi o'z xatosini qaytara yoki ota olmaydi, aniq log yoza olmaydi va logdan qaysi
  chaqiruv singanini bilib bo'lmaydi. `Result` umumiy javob klassi, unga meros orqali metod qo'shilmaydi.
- Kod Sonar talablariga mos yoziladi:
  - metod qisqa bo'ladi;
  - bitta metodda chuqur ichma-ich `if` bo'lmaydi;
  - ishlatilmaydigan import va o'zgaruvchi qolmaydi;
  - bo'sh `catch` bo'lmaydi.
- Yangi kod qo'shni kod uslubiga (nomlash, joylashuv, bo'sh qatorlar) ergashadi.
