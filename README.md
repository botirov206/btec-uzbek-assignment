# BTEC Uzbek Assignment

Pearson BTEC topshiriqlarini **lotin o'zbekida** yozish uchun agent skill.

Brief PDF yoki markdown bo'lsa, **LO / P / M / D** mezonlariga mos yozuv, **Harvard** manbalar va **Pandoc** orqali Word/PDF ga chiqarish kerak bo'lsa — shu skill yordam beradi.

**GitHub:** https://github.com/botirov206/btec-uzbek-assignment

---

## Mundarija

1. [Bu skill nima qiladi?](#bu-skill-nima-qiladi)
2. [Oldindan nima kerak?](#oldindan-nima-kerak)
3. [Tez o'rnatish (tavsiya etiladi)](#tez-ornatish-tavsiya-etiladi)
4. [IDE bo'yicha o'rnatish](#ide-boyicha-ornatish)
5. [Qo'lda o'rnatish](#qolda-ornatish)
6. [Qanday ishlatiladi?](#qanday-ishlatiladi)
7. [Papkalar qanday bo'ladi?](#papkalar-qanday-boladi)
8. [Muammo bo'lsa](#muammo-bolsa)
9. [Foydali havolalar](#foydali-havolalar)

---

## Bu skill nima qiladi?

| Vazifa | Natija |
| --- | --- |
| Brief tahlil | `brief.md` — barcha LO, P, M, D va qoidalar |
| Reja | `outline.md` — bo'limlar mezonlarga bog'langan |
| Matn yozish | Tabiiy lotin o'zbeki, kerak bo'lsa inglizcha atamalar |
| Rasmlar va jadvallar | Raqamlash qoidalari (1.1, D1.2 va hokazo) |
| Manbalar | Harvard format |
| Eksport | Pandoc uchun tayyor markdown |

Ichida tayyor shablonlar ham bor: brief, outline, draft, pandoc sozlamalari.

---

## Oldindan nima kerak?

1. **Node.js 18 yoki undan yuqori** — avtomatik o'rnatish uchun (`npx` ishlaydi).
2. **Agent qo'llab-quvvatlashi** — Cursor, Claude Code, Antigravity, Windsurf, Codex va boshqalar `SKILL.md` formatini o'qiydi.

Node yo'q bo'lsa ham bo'ladi — pastdagi [qo'lda o'rnatish](#qolda-ornatish) bo'limiga o'ting.

---

## Tez o'rnatish (tavsiya etiladi)

Eng oson yo'l — [Skills CLI](https://github.com/vercel-labs/skills). U skillni to'g'ri papkaga o'zi qo'yadi.

### 1-qadam: terminalni oching

Windows, macOS yoki Linux — farqi yo'q.

### 2-qadam: buyruqni yozing

**Barcha loyihalarda ishlashi uchun (global):**

```bash
npx skills add botirov206/btec-uzbek-assignment -g -y
```

**Faqat joriy loyiha uchun:**

```bash
npx skills add botirov206/btec-uzbek-assignment -y
```

### 3-qadam: IDE ni qayta ishga tushiring

Yangi chat yoki agent sessiyasi oching — skill ko'rinishi kerak.

### Tayyor

Shu bilan o'rnatish tugadi.

---

## IDE bo'yicha o'rnatish

Faqat bitta dastur uchun o'rnatmoqchi bo'lsangiz, quyidagi buyruqlardan birini ishlating.

| Dastur | Buyruq |
| --- | --- |
| **Cursor** | `npx skills add botirov206/btec-uzbek-assignment -g -a cursor -y` |
| **Claude Code** | `npx skills add botirov206/btec-uzbek-assignment -g -a claude-code -y` |
| **Antigravity** | `npx skills add botirov206/btec-uzbek-assignment -g -a antigravity -y` |
| **OpenAI Codex** | `npx skills add botirov206/btec-uzbek-assignment -g -a codex -y` |
| **Windsurf** | `npx skills add botirov206/btec-uzbek-assignment -g -a windsurf -y` |
| **GitHub Copilot** | `npx skills add botirov206/btec-uzbek-assignment -g -a github-copilot -y` |
| **Gemini CLI** | `npx skills add botirov206/btec-uzbek-assignment -g -a gemini-cli -y` |
| **OpenCode** | `npx skills add botirov206/btec-uzbek-assignment -g -a opencode -y` |

**Bir nechta dastur birdan:**

```bash
npx skills add botirov206/btec-uzbek-assignment -g -a cursor -a claude-code -a antigravity -y
```

### Foydali buyruqlar

```bash
npx skills list
# O'rnatilgan skilllarni ko'rsatadi

npx skills update btec-uzbek-assignment -g -y
# Yangi versiyaga yangilaydi

npx skills remove btec-uzbek-assignment -g -y
# O'chirib tashlaydi
```

Boshqa skilllarni qidirish: [skills.sh](https://skills.sh)

---

## Qo'lda o'rnatish

CLI ishlamasa yoki o'zingiz nusxa ko'chirmoqchi bo'lsangiz — uch qadam.

### Qadam 1 — repozitoriyni yuklab oling

```bash
git clone https://github.com/botirov206/btec-uzbek-assignment.git
```

Papka nomi `btec-uzbek-assignment` bo'lishi kerak. Ichida `SKILL.md` borligini tekshiring.

### Qadam 2 — dasturingiz papkasiga qo'ying

**Global** — barcha loyihalarda ishlaydi.  
**Loyiha** — faqat shu repoda, jamoa bilan bo'lishish mumkin.

| Dastur | Global (butun kompyuter) | Loyiha ichida |
| --- | --- | --- |
| Cursor | `~/.cursor/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| Claude Code | `~/.claude/skills/btec-uzbek-assignment/` | `.claude/skills/btec-uzbek-assignment/` |
| Antigravity | `~/.gemini/antigravity/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| Codex | `~/.codex/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| Windsurf | `~/.codeium/windsurf/skills/btec-uzbek-assignment/` | `.windsurf/skills/btec-uzbek-assignment/` |
| GitHub Copilot | `~/.copilot/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| Gemini CLI | `~/.gemini/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| OpenCode | `~/.config/opencode/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| Cline / Warp | `~/.agents/skills/btec-uzbek-assignment/` | `.agents/skills/btec-uzbek-assignment/` |
| Roo Code | `~/.roo/skills/btec-uzbek-assignment/` | `.roo/skills/btec-uzbek-assignment/` |

> **Windows da** `~` degani foydalanuvchi papkasi — masalan `C:\Users\Ismingiz\`

**Cursor misoli (Windows):**

```bash
git clone https://github.com/botirov206/btec-uzbek-assignment.git "%USERPROFILE%\.cursor\skills\btec-uzbek-assignment"
```

**Claude Code misoli (Mac/Linux):**

```bash
git clone https://github.com/botirov206/btec-uzbek-assignment.git ~/.claude/skills/btec-uzbek-assignment
```

**Antigravity misoli:**

```bash
git clone https://github.com/botirov206/btec-uzbek-assignment.git ~/.gemini/antigravity/skills/btec-uzbek-assignment
```

### Qadam 3 — dasturni qayta oching

Yangi agent sessiyasi oching. Skill endi ishlashi kerak.

---

## Qanday ishlatiladi?

### 1. Skillni yoqing

Har bir dasturda biroz boshqacha:

- **Cursor** — Sozlamalar → Skills
- **Claude Code** — `~/.claude/skills/` dagi skilllar odatda avtomatik yuklanadi
- **Antigravity** — [rasmiy hujjat](https://antigravity.google/docs/skills)

### 2. Agentga aniq ayting

Skill avtomatik yoqilmaydi — chatda nomini yoki vazifani yozing.

**Misol promptlar:**

```
btec-uzbek-assignment skillidan foydalanib, shu PDF briefni brief.md ga ajrat.
```

```
LO2 bo'limini yoz — P3 va M2 qoplangan bo'lsin, lotin o'zbekida.
```

```
BTEC topshiriq uchun outline tuz, barcha LO va D mezonlari ko'rinsin.
```

Kalit so'zlar: BTEC, Pearson, assignment brief, learning outcomes, pass, merit, distinction, Pandoc.

### 3. Fayllarni shu tartibda saqlang

```text
Assignments/<Unit nomi>/
├── English/
├── Uzbek/
│   ├── brief.md          ← brief tahlili
│   ├── outline.md        ← reja
│   ├── draft.md          ← asosiy matn
│   ├── references.md     ← manbalar
│   └── img/              ← rasmlar
└── _export/
    └── pandoc-defaults.yaml
```

### 4. Tekshiring va eksport qiling

`SKILL.md` ichidagi checklist bo'yicha tekshiring (barcha P/M/D, raqamlash, Harvard). Keyin Pandoc bilan Word yoki PDF ga chiqaring.

---

## Papkalar qanday bo'ladi?

Repozitoriy ichidagi fayllar:

```text
btec-uzbek-assignment/
├── SKILL.md                 ← asosiy ko'rsatmalar
├── reference.md             ← Harvard, o'zbek uslubi
├── examples.md              ← sarlavha va ohang namunalari
├── README.md                ← siz hozir o'qiyotgan fayl
├── prompts/
│   └── nano-banana-boilerplate.md
└── templates/
    ├── brief.md
    ├── outline.md
    ├── draft-frontmatter.md
    └── pandoc-defaults.yaml
```

---

## Muammo bo'lsa

| Nima bo'lyapti? | Nima qilish kerak? |
| --- | --- |
| Agent skillni ko'rmayapti | `SKILL.md` `btec-uzbek-assignment` papkasida ekanini va yo'l to'g'ri ekanini tekshiring. IDE ni qayta oching. |
| `npx skills` xato beradi | Node.js 18+ o'rnating yoki [qo'lda o'rnatish](#qolda-ornatish) qiling. |
| Skill o'zi ishga tushmayapti | Chatda `btec-uzbek-assignment` yoki BTEC topshiriq deb yozing — bu normal. |
| Ichki havolalar ishlamayapti | Skill o'rnatilgan papkadan foydalaning; `reference.md` va `templates/` shu yerda. |

---

## Foydali havolalar

| Mavzu | Havola |
| --- | --- |
| Skill formati | [agentskills.io](https://agentskills.io) |
| O'rnatish CLI | [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) |
| Skill katalogi | [skills.sh](https://skills.sh) |
| Cursor | [cursor.com/docs/context/skills](https://cursor.com/docs/context/skills) |
| Claude Code | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) |
| Antigravity | [antigravity.google/docs/skills](https://antigravity.google/docs/skills) |
| Codex | [developers.openai.com/codex/skills](https://developers.openai.com/codex/skills) |
| Gemini CLI | [geminicli.com/docs/cli/skills](https://geminicli.com/docs/cli/skills/) |

---

## Hissa qo'shish

Xato topsangiz yoki yaxshilash taklifi bo'lsa — [GitHub Issues](https://github.com/botirov206/btec-uzbek-assignment/issues) orqali yozing yoki Pull Request yuboring.
