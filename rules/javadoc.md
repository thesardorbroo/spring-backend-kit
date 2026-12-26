---
paths:
  - "**/*.java"
---
# Javadoc

- Javadoc faqat ikki holatda yoziladi: foydalanuvchi so'raganda yoki `javadoc-writer` skill'i chaqirilganda.
  Oddiy vazifada yangi kodga javadoc qo'shilmaydi. Mavjud javadoc o'chirilmaydi.
- Javadoc **qisqa va sodda** bo'ladi: asosiy matn **1–2 qator**dan oshmaydi.
- Matnda metod yoki klass **nima** qilishi va **nega** mavjudligi yoziladi. **Qanday** ishlashi yozilmaydi.
  Nomni takrorlash ("Gets the id") taqiqlanadi.
- `@param`, `@return`, `@throws` faqat ikki holatda qo'yiladi: nomdan anglashilmaydigan ma'no bo'lsa
  (`null` nimani bildiradi, birlik, chegara) yoki build doclint bilan talab qilsa. Har teg bitta qator.
- HTML ro'yxat, uzun misol va qadam-baqadam algoritm yozilmaydi.
- Til: fayldagi yoki qo'shni fayllardagi mavjud javadoc tilida.
- Javadoc yozilmaydigan joylar: private a'zolar, Lombok va MapStruct generatsiya qiladigan kod,
  xulqi o'zgarmagan `@Override` metodlar.
