---
name: install-rules
description: spring-backend-kit plugin'idagi rule fayllarini loyihaning .claude/rules/ papkasiga (yoki --global bilan ~/.claude/rules/ ga) nusxalaydi. Mavjud fayllarni so'ramasdan almashtirmaydi.
argument-hint: "[--global] [rule nomlari]"
disable-model-invocation: true
---

# install-rules

Argumentlar: `$ARGUMENTS`

Rule'lar plugin bilan o'zi yuklanmaydi, shuning uchun ular nusxalanadi.

- **Manba**: `${CLAUDE_PLUGIN_ROOT}/rules/*.md`
- **Manzil**: joriy loyihaning `.claude/rules/` papkasi. `--global` berilsa, `~/.claude/rules/`.
- **Tanlash**: rule nomlari berilsa (`sql database`), faqat o'shalar. Berilmasa, hammasi.
  Manbada yo'q nom berilsa, mavjud nomlar ro'yxati aytiladi.

## Qadamlar
1. Manzil papkasi yo'q bo'lsa, yarat.
2. Har faylni manzildagi shu nomli fayl bilan solishtir:
   - manzilda yo'q: nusxala;
   - mazmuni bir xil: o'tkazib yubor;
   - mazmuni farq qiladi: **almashtirma**, ro'yxatga yoz.
3. Farq qiladigan fayllar bo'lsa, ularni ko'rsat va qaysilarini almashtirishni foydalanuvchidan so'ra.
   Faqat u tasdiqlagan fayllar almashtiriladi.
4. Hisobotda nusxalangan, o'tkazib yuborilgan va almashtirilgan fayllar aytiladi.
   Yangi rule'lar keyingi sessiyadan boshlab ishlashi eslatiladi.

Rule'lar mazmuni o'zgartirilmaydi, manzildagi boshqa fayllarga tegilmaydi.
