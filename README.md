# Skill Downloader — مهارة لكلود كود

مهارة تخلي Claude Code يقدر ينزّل المهارات اللي محتاجها بنفسه، يراجعها، ويثبّتها عنده على طول ويستخدمها في أي وقت.

A Claude Code skill that lets Claude find, review, download, and permanently install the skills it needs — and keep using them in every future session.

## التثبيت / Install

```bash
mkdir -p ~/.claude/skills/skill-downloader
curl -L https://raw.githubusercontent.com/noureldeenibrahim27-hash/claude-skill-downloader/main/SKILL.md \
  -o ~/.claude/skills/skill-downloader/SKILL.md
```

أو انسخ ملف `SKILL.md` يدويًا إلى `~/.claude/skills/skill-downloader/SKILL.md`

## بتعمل إيه؟

- تدور على المهارة المناسبة (رسمية الأول، بعدين GitHub)
- تراجعها قبل التثبيت وتوقف لو فيها حاجة مشبوهة
- تثبّتها في `~/.claude/skills/` عشان تفضل موجودة في كل الجلسات
- تسجّل مصدرها في `INSTALLED.md` للتحديث أو الحذف بعدين
- لو مفيش مهارة جاهزة، تكتب واحدة بنفسها وتحفظها
