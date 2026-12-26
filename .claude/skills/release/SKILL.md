---
name: release
description: spring-backend-kit plugin'ining yangi versiyasini chiqaradi - plugin.json dagi version ni oshiradi, tekshiradi, commit va git tag yaratadi, tasdiqdan keyin push qiladi. "versiyani ko'tar", "yangi versiya chiqar", "release qil" deyilganda ishlatiladi.
argument-hint: "[patch|minor|major]"
---

# release

Argument: `$ARGUMENTS`

## 1. Darajani tanlash

| Daraja | Qachon | Misol |
|---|---|---|
| `patch` | xato yoki matn tuzatildi, qoidaning ma'nosi o'zgarmadi | `1.0.0` → `1.0.1` |
| `minor` | yangi rule, skill yoki imkoniyat qo'shildi | `1.0.0` → `1.1.0` |
| `major` | rule yoki skill o'chirildi, nomi yoki ma'nosi o'zgardi | `1.0.0` → `2.0.0` |

Daraja berilmasa, oxirgi `v*` tegidan keyingi o'zgarishlarga (`git log`, `git diff`) qarab taklif qil va tasdiqlat.

## 2. Qadamlar
1. `git fetch --tags` qil. Lokal branch `origin/main` dan orqada bo'lsa, to'xta va ayt.
2. Oxirgi tegdan beri o'zgarish bo'lmasa, to'xta: chiqaradigan narsa yo'q.
3. `.claude-plugin/plugin.json` dagi `version` ni oshir. Versiya faqat shu yerda turadi, `marketplace.json` ga yozilmaydi.
4. README jadvallari `rules/` va `skills/` dagi fayllarga mosligini tekshir.
5. `claude plugin validate .` ni ishga tushir. Xato bo'lsa, to'xta.
6. Commit qilinmagan o'zgarishlarni ko'rsat. Relizga aloqasi yo'q fayl commit'ga qo'shilmaydi.
7. Commit: `Release <versiya>`. Teg: `git tag -a v<versiya> -m "Release <versiya>"`.
8. Versiya, o'zgarishlar ro'yxati va teg nomini ko'rsatib, push uchun tasdiq so'ra.
   Tasdiqdan keyin: `git push origin main v<versiya>`.

Mavjud teg o'zgartirilmaydi va qayta ishlatilmaydi. `--force` ishlatilmaydi.
