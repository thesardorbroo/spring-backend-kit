# spring-backend-kit

Java / Spring Boot backend loyihalari uchun Claude Code qoidalari (`rules/`) va skill'lari (`skills/`).

## O'rnatish

Loyihangiz papkasida terminalda:

```bash
claude plugin marketplace add thesardorbroo/spring-backend-kit --scope project
claude plugin install spring-backend-kit@spring-backend-kit --scope project
```

`--scope` plugin kimga ishlashini belgilaydi:

| Variant | Kimga ishlaydi |
|---|---|
| `--scope project` | Shu loyihadagi hammaga: sozlama `.claude/settings.json` ga yoziladi, uni commit qiling |
| `--scope local` | Faqat sizga, faqat shu loyihada |
| yozilmasa (`user`) | Faqat sizga, hamma loyihalaringizda |

Skill'lar Claude Code qayta ochilgandan keyin ishlaydi. Rule'lar plugin bilan o'zi yuklanmaydi, ularni loyihangizga
nusxalash uchun Claude Code ichida yozing:

```
/spring-backend-kit:install-rules                 # hamma rule'lar, joriy loyihaga
/spring-backend-kit:install-rules sql database    # faqat tanlanganlari
/spring-backend-kit:install-rules --global        # hamma loyihalar uchun (~/.claude/rules/)
```

Pluginsiz o'rnatish: `rules/*.md` ni `.claude/rules/` ga, `skills/<nom>/` ni `.claude/skills/` ga nusxalang.

## Yangilash

```bash
claude plugin update spring-backend-kit@spring-backend-kit
```

Keyin Claude Code'ni qayta oching va `/spring-backend-kit:install-rules` ni yana ishga tushiring: nusxalangan rule'lar
o'zi yangilanmaydi. Farq qiladigan fayllar sizdan so'ramasdan almashtirilmaydi.

## Rules

| Fayl | Nima haqida |
|---|---|
| `code-style` | Kod uslubi |
| `sql` | SQL/JPQL so'rovlar va proyeksiyalar |
| `javadoc` | Javadoc yozish |
| `logging` | Log yozish |
| `project-structure` | Modullar, paketlar va resurslar tuzilishi |
| `packaging` | Servislarni domen bo'yicha paketlash |
| `criteria-filter` | Ro'yxat filtrlari |
| `sync-and-schedule` | Sinxronlash va rejalashtirilgan vazifalar |
| `database` | PostgreSQL va Liquibase |
| `entity-dto-mapper` | Entity, DTO, MapStruct |
| `service-boundaries` | Servis chegaralari |
| `external-integration` | Tashqi API integratsiyasi (Feign) |

## Skills

| Skill | Nima qiladi |
|---|---|
| `install-rules` | Rule'larni loyihaga nusxalaydi |
| `javadoc-writer` | Qisqa javadoc yozadi yoki mavjudini qisqartiradi |
| `liquibase-changeset` | Liquibase changeset yaratadi. Format: `--format=xml\|json\|yaml\|yml` |

`Result`, `AbstractAuditingEntity`, `BaseCriteria` kabi nomlar namuna: ularni loyihangizdagi klass nomlariga moslang.
