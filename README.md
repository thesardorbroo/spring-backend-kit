# spring-backend-kit

Java / Spring Boot backend loyihalari uchun Claude Code qoidalari (`rules/`) va skill'lari (`skills/`).

## O'rnatish

```bash
claude plugin marketplace add thesardorbroo/spring-backend-kit
claude plugin install spring-backend-kit@spring-backend-kit
```

Skill'lar shundan keyin ishlaydi. Rule'lar plugin bilan o'zi yuklanmaydi, ularni loyihangizga nusxalash uchun
Claude Code ichida yozing:

```
/spring-backend-kit:install-rules                 # hamma rule'lar, joriy loyihaga
/spring-backend-kit:install-rules sql database    # faqat tanlanganlari
/spring-backend-kit:install-rules --global        # hamma loyihalar uchun (~/.claude/rules/)
```

Pluginsiz o'rnatish: `rules/*.md` ni `.claude/rules/` ga, `skills/<nom>/` ni `.claude/skills/` ga nusxalang.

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
