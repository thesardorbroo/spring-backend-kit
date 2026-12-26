---
name: javadoc-writer
description: Java kodiga qisqa (1-2 qatorli), sodda va tushunarli javadoc yozadi yoki mavjudini qisqartiradi. Har qanday loyihada ishlaydi. "javadoc yoz", "hujjatlashtir", "javadocni qisqartir" deyilganda ishlatiladi.
---

# javadoc-writer

Javadoc faqat shu skill chaqirilganda yoki foydalanuvchi so'raganda yoziladi.
Uslub global `javadoc` rule'ida berilgan va shu skill unga to'liq bo'ysunadi.

## 1. Qamrov
Qamrov foydalanuvchi aytgan fayl, klass, paket yoki joriy diff (`git diff --name-only`).
Aytilmagan bo'lsa, so'ra.

**Javadoc yoziladi:**
- public va protected klass, interfeys, enum;
- public metodlar (avvalo interfeysdagilar);
- public konstantalar;
- enum qiymatlari, agar nomidan ma'nosi aniq bo'lmasa.

**Javadoc yozilmaydi:**
- private a'zolar;
- Lombok generatsiya qiladigan getter, setter, konstruktor;
- MapStruct generatsiya qiladigan kod;
- `@Override` metod, agar xulqi interfeysdagidan farq qilmasa (javadoc interfeysda turadi);
- test klasslari.

## 2. Til
Fayl yoki qo'shni fayllardagi mavjud javadoc tilida yoziladi.
Loyihada javadoc umuman bo'lmasa, foydalanuvchidan so'raladi.

## 3. Yozish tartibi
1. Kodni o'qi: metod **nima** qaytaradi yoki qiladi, va **nega** mavjud.
2. 1 yoki 2 qatorli jumla yoz. "Nima" va muhim shart yoki cheklov yoziladi, "qanday" yozilmaydi.
3. Teglar `@param`, `@return`, `@throws` faqat ikki holatda qo'yiladi:
   - nomdan anglashilmaydigan ma'no bo'lsa (masalan `null` nimani bildiradi, birlik, chegara);
   - build `-Xdoclint` bilan ularni talab qilsa.
   Har teg bitta qatordan oshmaydi.
4. Mavjud uzun javadoc ma'nosi saqlangan holda 1–2 qatorga qisqartiriladi.

## 4. Misollar
```java
/** Mahsulotni kod bo'yicha qidiradi; topilmasa {@code PRODUCT_NOT_FOUND}. */
Result<ProductDTO> findByCode(String code);

/** Mijozning oxirgi buyurtmasi; buyurtma bermagan bo'lsa bo'sh. */
Optional<OrderDTO> findLastByCustomerId(Long customerId);
```
Yomon misollar: nomni takrorlash ("Gets the id"), algoritmni qadam-baqadam yozish,
HTML ro'yxatlar, 3 qatordan uzun matn.

## 5. Yakun
Faqat javadoc o'zgaradi, kodga tegilmaydi. Doclint bor bo'lsa, `javadoc` vazifasi yoki kompilyatsiya ishga tushiriladi.
