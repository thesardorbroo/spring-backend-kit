# Loyiha tuzilishi (Java / Spring backend)

## Qo'llash tartibi
- **Yangi loyiha yoki yangi modul**: tuzilish quyidagicha bo'ladi.
- **Mavjud loyiha boshqacha tuzilgan bo'lsa**: yangi paketlar shu rule bo'yicha ochiladi.
  Mavjud fayllar foydalanuvchi buyrug'isiz ko'chirilmaydi. Tuzilishdagi farq hisobotda aytiladi.
- Paketlar faqat kerak bo'lganda ochiladi, bo'sh paket yaratilmaydi.

## Modullar
```
my-project/
├── app/                 # backend ilova moduli
│   ├── docs/            # README.md, ARCHITECTURE.md, GUIDES.md
│   ├── docker/          # docker-compose.yml, Dockerfile
│   ├── postman/         # Postman collection JSON
│   ├── mockoon/         # mock server sozlamalari
│   └── src/
│       ├── main/java/
│       ├── main/resources/
│       └── test/java/   # tuzilishi main/java ning aynan nusxasi
└── client-plugin/       # boshqa servislar uchun client (alohida modul)
```

## `src/main/java/<base-package>/`
```
controller/              REST endpointlar (@RestController)
config/                  Spring @Configuration beanlari
  property/              @ConfigurationProperties klasslari
domain/                  entitylar
  enumeration/           domen enumlari
dto/                     umumiy DTO lar
  request/               kiruvchi DTO
  response/              chiquvchi DTO
mapper/                  Entity <-> DTO
service/                 bitta servisli domenlarning interfeyslari
  impl/                  ularning implementatsiyalari
  <domen>/               ikki va undan ko'p servisli domen (packaging.md)
    impl/
    dto/                 faqat shu domen ishlatadigan DTO lar
  <tizim>/               tashqi tizim integratsiyasi (external-integration.md)
  integration/           hamma tashqi tizim uchun umumiy texnik kod
  criteria/              ro'yxat filtrlari (criteria-filter.md)
  sync/                  sinxronlash servislari (sync-and-schedule.md)
  strategy/              Strategy interfeyslari
    impl/
  factory/               Factory interfeyslari
    impl/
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
