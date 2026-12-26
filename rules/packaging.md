# Paketlash (domen bo'yicha)

Servislar qayerda turishi domendagi servislar soniga bog'liq.
Sabab: bitta servis uchun alohida paket ochish ortiqcha. Servislar ko'paysa esa, ular bir joyda turgani qulay
va `service/` yuzlab fayllik umumiy papkaga aylanmaydi.

## Asosiy qoida

| Domendagi servislar | Interfeys | Implementatsiya |
|---|---|---|
| Bir juft (1 interfeys + 1 implementatsiya) | `service/` | `service/impl/` |
| Ikki yoki undan ko'p juft | `service/<domen>/` | `service/<domen>/impl/` |

Domen nomi entity nomidan olinadi: kichik harf, birlik shaklda (`order`, `invoice`, `customer`).

### Namuna
`order` domenida bitta servis, `invoice` domenida ikkita servis bor:
```
service/
  OrderService.java
  impl/
    OrderServiceImpl.java
  invoice/
    InvoiceService.java
    InvoicePaymentService.java
    impl/
      InvoiceServiceImpl.java
      InvoicePaymentServiceImpl.java
```

## Domen o'sganda
- Domenga ikkinchi servis qo'shilsa, `service/<domen>/` paketi ochiladi va yangi servis shu yerga yoziladi.
- Birinchi juft ham shu paketga ko'chirilishi kerak, chunki bitta domen ikki joyga bo'linib qolmaydi.
  Mavjud fayllar foydalanuvchi buyrug'isiz ko'chirilmaydi, shuning uchun ko'chirishdan oldin undan so'raladi.

## Nima qaysi domenga kiradi
- **Entitining o'z servisi** (`<Entity>Service`) shu entity domeniga kiradi.
- **Connector servis** (domen entitysi + boshqa entity yoki tashqi tizim) servis asosan qaytaradigan ma'lumotning
  domeniga kiradi. Bu odatda nomdagi birinchi so'z (`InvoicePaymentService` → `invoice`).
- **DTO**:
  - domenning o'z paketi bo'lsa va DTO'ni faqat shu domen ishlatsa, `service/<domen>/dto/` ga tushadi;
  - boshqa hamma holatda umumiy `service/dto/` da turadi.
- Criteria, mapper va repository o'z umumiy paketlarida qoladi (`service/criteria/`, `service/mapper/`, `repository/`).
- Test klassi testlanayotgan klass bilan bir paketda turadi.
- Tashqi tizim integratsiyasi bu qoidaga kirmaydi: u doim o'z paketida turadi (`external-integration.md`).

## Ko'chirish tartibi
1. Fayl `git mv` bilan ko'chiriladi, shunda tarix saqlanadi.
2. `package` qatori yangilanadi.
3. Butun loyihadagi (`main` va `test`) importlar yangilanadi.
4. Eski paketdagi klasslar oldin importsiz ishlatilgan bo'lsa, ularga import qo'shiladi.
5. Javadoc dagi `{@link}` havolalari tekshiriladi.
6. Oxirida kompilyatsiya ishga tushiriladi.

Wildcard import (`import ...dto.*`) ko'chirishni yashiradi va buzadi, shuning uchun ishlatilmaydi (`code-style.md`).
