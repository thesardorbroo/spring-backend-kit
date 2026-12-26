# Paketlash (domen bo'yicha)

Bitta domenga tegishli servislar, ularning implementatsiyalari va DTO lari bitta paketda turadi.
Sabab: domenni o'zgartirganda hamma kerakli fayl bir joyda bo'ladi. `service/`, `service/impl/` va
`service/dto/` yuzlab fayllik umumiy papkaga aylanmaydi.

## Tuzilish
```
service/<domen>/            servis interfeyslari
service/<domen>/impl/       ularning implementatsiyalari (*ServiceImpl)
service/<domen>/dto/        faqat shu domen ishlatadigan DTO lar
```
- Domen nomi entity nomidan olinadi: kichik harf, birlik shaklda (`order`, `customer`, `payment`).
- Namuna `service/order/`:
  ```
  service/order/
    OrderService.java, OrderAccessService.java, OrderHistoryService.java
    impl/  OrderServiceImpl.java, ...
    dto/   OrderDTO.java, OrderDetailsDTO.java, OrderHistoryDTO.java, ...
  ```

## Nima qaysi paketga kiradi
- **Connector servis** (domen entitysi + boshqa entity yoki tashqi tizim) shu domen paketiga kiradi.
  Domen sifatida servis asosan qaytaradigan ma'lumot olinadi: buyurtma tafsiloti, tarixi yoki ruxsati `order` ga tegishli.
  Bu odatda servis nomidagi birinchi so'z bilan bir xil bo'ladi.
- **Entitining o'z servisi** (`<Entity>Service`) ham domen paketida turadi (`service/order/OrderService`).
- **DTO** faqat bitta domen ishlatsa, `service/<domen>/dto/` ga tushadi.
  Bir nechta domen ishlatadigan DTO umumiy `service/dto/` da qoladi.
- Criteria, mapper va repository o'z umumiy paketlarida qoladi (`service/criteria/`, `service/mapper/`, `repository/`).
- Test klassi testlanayotgan klass bilan bir paketda turadi: `src/test/java/.../service/<domen>/`.

## Qo'llash tartibi
- Yangi servis va DTO darhol domen paketida ochiladi.
- Mavjud fayllar foydalanuvchi buyrug'isiz ko'chirilmaydi.
  Qoidaga mos kelmagan joy hisobotda aytiladi.
- Ko'chirishda:
  1. Fayl `git mv` bilan ko'chiriladi, shunda tarix saqlanadi.
  2. `package` qatori yangilanadi.
  3. Butun loyihadagi (`main` va `test`) importlar yangilanadi.
  4. Eski paketdagi klasslar oldin importsiz ishlatilgan bo'lsa, ularga import qo'shiladi.
  5. Javadoc dagi `{@link}` havolalari tekshiriladi.
  6. Oxirida `compileJava` ishga tushiriladi.
- Wildcard import (`import ...dto.*`) ko'chirishni yashiradi va buzadi, shuning uchun ishlatilmaydi (`code-style.md`).
