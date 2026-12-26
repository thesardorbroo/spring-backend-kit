# Loyiha tuzilishi (Java / Spring backend)

## Qo'llash tartibi
- **Yangi loyiha yoki yangi modul**: tuzilish quyidagicha bo'ladi.
- **Mavjud loyiha boshqacha tuzilgan bo'lsa**: yangi paketlar shu rule bo'yicha ochiladi.
  Mavjud fayllar foydalanuvchi buyrug'isiz ko'chirilmaydi. Tuzilishdagi farq hisobotda aytiladi.
- Paketlar faqat kerak bo'lganda ochiladi, bo'sh paket yaratilmaydi.

## Modullar
Tuzilish ilovaning client plugini (boshqa servislar ulanadigan kutubxona) shu loyihada turishiga bog'liq.

**Client plugin shu loyihada tursa**, loyiha ikki modulga bo'linadi: `app/src/main` va `client/src/main`.
```
my-project/
├── app/                 # backend ilova moduli
│   └── src/
│       ├── main/java/
│       ├── main/resources/
│       └── test/java/
├── client/              # boshqa servislar uchun client plugin moduli
│   └── src/
│       ├── main/java/
│       └── test/java/
├── docs/                # README.md, ARCHITECTURE.md, GUIDES.md
├── docker/              # docker-compose.yml, Dockerfile
├── postman/             # Postman collection JSON
└── mockoon/             # mock server sozlamalari
```

**Client plugin loyihada bo'lmasa**, modul ochilmaydi, kod to'g'ridan `src/main` da turadi.
```
my-project/
├── src/
│   ├── main/java/
│   ├── main/resources/
│   └── test/java/
├── docs/
├── docker/
├── postman/
└── mockoon/
```

- `test/java/` tuzilishi `main/java/` ning aynan nusxasi bo'ladi.
- `client` moduli `app` ga bog'lanmaydi.
- Quyidagi paketlar tuzilishi ilova kodiga tegishli: `app/src/main` yoki `src/main`.

## `src/main/java/<base-package>/`
```
controller/              REST endpointlar (@RestController)
config/                  Spring @Configuration beanlari
  property/              @ConfigurationProperties klasslari
domain/                  entitylar
  enumeration/           domen enumlari
service/                 bitta servisli domenlarning interfeyslari
  impl/                  ularning implementatsiyalari
  <domen>/               ikki va undan ko'p servisli domen (packaging.md)
    impl/
    dto/                 faqat shu domen ishlatadigan DTO lar
  dto/                   umumiy DTO lar
    request/             kiruvchi DTO
    response/            chiquvchi DTO
  mapper/                Entity <-> DTO
  client/                tashqi tizim client interfeyslari: PaymentClient (external-integration.md)
    feign/               Feign implementatsiyalari: PaymentFeignClient
  integration/           hamma tashqi tizim uchun umumiy texnik kod
  criteria/              ro'yxat filtrlari (criteria-filter.md)
  sync/                  sinxronlash servislari (sync-and-schedule.md)
  strategy/              Strategy interfeyslari
    impl/
    client/
  factory/               Factory interfeyslari
    impl/
    client/
schedule/                rejalashtirilgan vazifalar
  impl/
repository/              ma'lumotlarga kirish
  projection/            so'rov proyeksiyalari (sql.md)
exception/               maxsus istisnolar va xato enumlari
util/                    yordamchi klasslar
constant/                konstantalar
annotation/              maxsus annotatsiyalar
  aop/                   aspectlar
```

## `src/main/resources/`
```
application.yml
application-dev.yml
application-prod.yml
application-test.yml
db/
  master.<format>        master changelog: hamma changelog shu yerga include qilinadi (database.md)
  changelogs/<yyyy>/<MM>/  alohida migratsiya fayllari
  init/                  boshlang'ich sxema (bir marta)
  faker/                 test ma'lumoti (shartli yuklanadi)
```

## Nomlash
- Interfeys `{Specifier}Service`, implementatsiya `{Specifier}ServiceImpl`.
- Bir interfeysning bir nechta implementatsiyasi farqlovchi prefiks oladi:
  `DbMessageSourceServiceImpl`, `RedisMessageSourceServiceImpl`.
- Strategy: interfeys `{Name}Strategy`, implementatsiya `{Variant}{Name}Strategy`.
  Bean nomi kebab-case: `@Component("credit-card")`.
- Factory: interfeys `{Name}Factory`, implementatsiya `factory/impl/` ichida.
- Test klassi testlanayotgan klass bilan bir xil paketda bo'ladi va nomi `{Class}Test` bo'ladi.
