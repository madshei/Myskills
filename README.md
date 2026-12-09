# multiagent-task

**English** | [فارسی](#فارسی)

A manager-style skill for [opencode](https://opencode.ai). One main agent takes a project from architecture to reviewed code, and spawns sub-agents **only when it is clearly worth the tokens**.

## What it does

1. **Triage** - classifies the work as `new` or `existing`, and as size S / M / L.
2. **Architecture** - designs it (new project) or audits and minimally improves it (existing codebase), using `codebase-design`. Writes a short `docs/architecture.md`.
3. **Approval gate** - stops and shows a summary of at most 15 lines. Continues only after you approve (say "auto" to disable the gate).
4. **Implementation** - module by module with `tdd`; tests, type-check and lint run after each module.
5. **Review loop** - `code-review` classifies findings as critical / major / minor. Critical and major are fixed, with a maximum of 2 rounds, then it escalates to you.
6. **Docs** (size M/L) - short and non-redundant, using `perfect-docs`.

## Sub-agent policy

The manager does the work itself by default. A sub-agent is created only if the task is self-contained **and** at least one of these applies:

| Reason | Example |
|--------|---------|
| Parallel | Independent modules with stable interfaces |
| Noisy | Scanning a large codebase or heavy research |
| Fresh eyes | Independent code review |

Sub-agents receive a short brief (goal, file paths, constraints, deliverable) and must reply with a summary of at most 10 lines. No history is forwarded, there are no nested sub-agents, and if the environment has no sub-agent tool everything runs inline.

## Requirements

- opencode with sub-agent (Task) support (optional; falls back to inline work)
- Installed skills: `codebase-design`, `tdd`, `code-review`, `perfect-docs`

## Installation

The `.skill` file is a zip archive. Extract it so the layout is:

```
.opencode/skill/multiagent-task/
├── SKILL.md
└── references/
    └── templates.md
```

(Use your global skills folder instead if you want it available in every project.)

## Usage

```
/skill multiagent-task

Build a REST API for task management with auth and role-based access.
Budget: about 200k tokens.
```

Other examples:

- "Audit this codebase and improve its structure, then add missing tests."
- "Add a notifications module to the existing project."

If you give a token budget, the manager splits it roughly 10% architecture, 50% implementation, 25% review, 5% docs, 10% reserve, and warns you if it is projected to overrun.

## Escalation

The manager stops and asks you when: the same task fails twice, critical findings remain after review round 2, a change would break public interfaces, the budget would be exceeded, or requirements are ambiguous in a way that changes the design.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Workflow and rules (loaded when the skill triggers) |
| `references/templates.md` | Architecture doc, sub-agent brief, reviewer brief, plan, decisions log, final report (loaded only when needed) |

For size M/L projects the manager keeps `.multiagent/plan.md` and `.multiagent/decisions.md` in the project.

## Tips

- Test first on one small and one medium task, and check that the manager correctly avoids sub-agents on the small one.
- Tune the sub-agent gate in `SKILL.md` if you want more or less delegation.

---

<a id="فارسی"></a>

<div dir="rtl">

# multiagent-task (فارسی)

[English](#multiagent-task) | **فارسی**

یک اسکیل مدیر پروژه برای [opencode](https://opencode.ai). یک ایجنت اصلی پروژه را از معماری تا کد بررسی‌شده جلو می‌برد و **فقط وقتی از نظر مصرف توکن واقعاً می‌ارزد** ساب‌ایجنت می‌سازد.

## چه کاری می‌کند

۱. **ارزیابی اولیه:** نوع کار (`new` یا `existing`) و اندازه آن (S / M / L) را مشخص می‌کند.

۲. **معماری:** در پروژه جدید طراحی می‌کند و در کدبیس موجود ابتدا audit انجام می‌دهد و کمترین بهبود لازم را پیشنهاد می‌دهد (با اسکیل `codebase-design`). خروجی یک فایل کوتاه `docs/architecture.md` است.

۳. **دروازه تأیید:** می‌ایستد و خلاصه‌ای حداکثر ۱۵ خطی نشان می‌دهد. فقط بعد از تأیید شما ادامه می‌دهد (با نوشتن «auto» این توقف غیرفعال می‌شود).

۴. **پیاده‌سازی:** ماژول به ماژول با `tdd`. تست، type-check و lint بعد از هر ماژول اجرا می‌شود.

۵. **حلقه ریویو:** `code-review` ایرادها را به بحرانی، مهم و جزئی دسته‌بندی می‌کند. بحرانی و مهم رفع می‌شود، حداکثر ۲ دور، و بعد از آن موضوع به شما ارجاع می‌شود.

۶. **مستندات** (برای اندازه M/L): کوتاه و بدون تکرار، با `perfect-docs`.

## سیاست ساب‌ایجنت

مدیر به‌طور پیش‌فرض خودش کار را انجام می‌دهد. ساب‌ایجنت فقط وقتی ساخته می‌شود که کار مستقل و خودبسنده باشد **و** حداقل یکی از این دلایل برقرار باشد:

| دلیل | مثال |
|------|------|
| موازی‌سازی | ماژول‌های مستقل با رابط‌های پایدار |
| کاوش پرنویز | اسکن کدبیس بزرگ یا تحقیق سنگین |
| نگاه تازه | کد ریویو مستقل |

ساب‌ایجنت یک بریف کوتاه (هدف، مسیر فایل‌ها، محدودیت‌ها، خروجی) می‌گیرد و باید با خلاصه‌ای حداکثر ۱۰ خطی جواب بدهد. تاریخچه گفتگو منتقل نمی‌شود، ساب‌ایجنت تودرتو وجود ندارد، و اگر محیط ابزار ساب‌ایجنت نداشته باشد همه‌چیز درون‌خطی انجام می‌شود.

## پیش‌نیازها

- opencode با پشتیبانی از ساب‌ایجنت (Task)؛ اختیاری است و در غیاب آن کار درون‌خطی انجام می‌شود
- اسکیل‌های نصب‌شده: `codebase-design`، `tdd`، `code-review`، `perfect-docs`

## نصب

فایل `.skill` در واقع یک آرشیو zip است. آن را طوری استخراج کنید که ساختار زیر ساخته شود:

</div>

```
.opencode/skill/multiagent-task/
├── SKILL.md
└── references/
    └── templates.md
```

<div dir="rtl">

(اگر می‌خواهید در همه پروژه‌ها در دسترس باشد، پوشه سراسری اسکیل‌ها را به‌جای آن به‌کار ببرید.)

## نحوه استفاده

</div>

```
/skill multiagent-task

یک REST API برای مدیریت تسک‌ها با احراز هویت و دسترسی مبتنی بر نقش بساز.
بودجه: حدود ۲۰۰ هزار توکن.
```

<div dir="rtl">

نمونه‌های دیگر:

- «این کدبیس را audit کن، ساختارش را بهبود بده و تست‌های ناقص را اضافه کن.»
- «یک ماژول اعلان‌ها به پروژه موجود اضافه کن.»

اگر بودجه توکن بدهید، مدیر آن را تقریباً این‌طور تقسیم می‌کند: ۱۰٪ معماری، ۵۰٪ پیاده‌سازی، ۲۵٪ ریویو، ۵٪ مستندات، ۱۰٪ ذخیره، و اگر پیش‌بینی کند از بودجه می‌گذرد به شما هشدار می‌دهد.

## ارجاع به کاربر

مدیر متوقف می‌شود و از شما می‌پرسد وقتی: یک کار دو بار پشت‌سرهم شکست بخورد، بعد از دور دوم ریویو هنوز ایراد بحرانی باشد، تغییری رابط‌های عمومی را بشکند، بودجه رو به اتمام باشد، یا نیازمندی‌ها مبهم باشند و روی طراحی اثر بگذارند.

## فایل‌ها

| فایل | کاربرد |
|------|--------|
| `SKILL.md` | گردش‌کار و قوانین (با فعال شدن اسکیل لود می‌شود) |
| `references/templates.md` | قالب‌های سند معماری، بریف ساب‌ایجنت، بریف ریویوئر، پلن، لاگ تصمیم‌ها و گزارش نهایی (فقط در صورت نیاز خوانده می‌شود) |

برای پروژه‌های M/L مدیر دو فایل `.multiagent/plan.md` و `.multiagent/decisions.md` را داخل پروژه نگه می‌دارد.

## نکات

- اول روی یک کار کوچک و یک کار متوسط تست کنید و ببینید مدیر در کار کوچک درست از ساخت ساب‌ایجنت خودداری می‌کند.
- اگر ساب‌ایجنت بیشتر یا کمتر می‌خواهید، بخش «دروازه ساب‌ایجنت» را در `SKILL.md` تنظیم کنید.

</div>
