<!-- vyshnia-logo -->
<h5 align="center"><samp>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,-.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;,'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.--'.-'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;.&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;'&nbsp;.&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`---'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;.-~~~~~~~~~~~~~~~~~~~~~-.<br>
&nbsp;(&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;)<br>
&nbsp;`-.__.-~~-.__.-~~-.__.--'<br>
&nbsp;|&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;|<br>
&nbsp;|=======================|<br>
&nbsp;|&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;|<br>
&nbsp;|_______________________|
</samp></h5>

# WSM-OS

**Автор · Author:** [AHAPXICT](https://github.com/juv4uk)

Апаратний майданчик виконання для [wsm](https://github.com/juv4uk/wsm).

`wsm` не успадковує історію Lisp/Rust. `wsm-os` теж не успадковує:
це не продовження старої лабораторії `wsm-os-lisp`, нічого звідти не
переноситься, окрім самої назви.

Обсяг поза цим ще не визначений. Те, що встановлює `wsm`, тут
доводиться на реальному залізі — нічого не обіцяється наперед.

## Правило, за яким працює цей репозиторій

**`wsm-os` не винаходить можливості. Він лише перевіряє можливості,
які вже сформульовані в `wsm`.** Ніякого scheduler, allocator,
SMP/interrupt framework, driver model, filesystem, heap, runtime чи
ABI — доки `wsm` не створить реальну семантичну потребу в цьому. Те,
що `x86` має якусь інструкцію, регістр чи механізм платформи, саме по
собі не є причиною будувати щось у цьому напрямку. Симетрична частина
цього правила живе в самому `wsm`: він не імпортує апаратне поняття
як семантику лише тому, що машина його має.

```text
wsm:      "нам потрібна операція X"
              ↓
wsm-os:   "ось чи можна її реалізувати і якою ціною"

НЕ:
x86 має ADD
    ↓
    => WSM має +
```

Усе, що зараз є в цьому репозиторії (структурний аналіз BIOS/firmware,
інструментарій QEMU/OVMF, проби handoff-state), існує, щоб відповісти
на питання "чи можна досягти й спостерегти цю можливість на реальному
залізі" — а не для того, щоб вирости в операційну систему раніше, ніж
`wsm` про це попросить.

## Current evidence (x86 arithmetic milestones)

| Milestone | Scope | CML commit | Evidence class |
|---|---|---|---|
| M4 | FIRST-QEMU-PARITY: UEFI boot, `(cons (quote A) (quote B))` -> `(A . B)` | -- | QEMU-BOOT-PARITY (GH run 33280152276) |
| M5A | Fixnum preflight, `cond` branching, truth/identity | a52b690 | oracle->CML->hosted/QEMU witness |
| M5B | Checked fixnum arithmetic (inline overflow) | b526cd6 | oracle->CML->hosted/QEMU witness |
| M5C | 100k-deep self-tail-call, bounded native stack | dd5382f | oracle->CML->hosted/QEMU witness |
| M5D | Definition capsule: stable definition ID, source digest, contract revisions, byte-identical regeneration | -- | QEMU (runs 33281082120, 33280964422) |

*Per Audit 2026-08-31: M5A/B/C have committed oracle->CML->hosted/QEMU witnesses. No additional unclosed non-closure obligation found; general closure gated by closure admission audit.*

---
## WSM-OS (English)

The hardware-execution counterpart to `wsm`. Carries no inherited
Lisp/Rust history — not a continuation of the old `wsm-os-lisp` lab,
nothing kept beyond the name.

**Standing rule**: `wsm-os` invents no capabilities; it only tests
capabilities `wsm` has already formulated (no scheduler, allocator,
SMP/interrupt framework, driver model, filesystem, heap, runtime, or
ABI ahead of an actual semantic need). Symmetrically, `wsm` never
imports a hardware concept as semantics just because `x86` happens to
have it. Everything in this repo exists to answer "can a given
capability be reached and observed on real hardware," not to grow into
an operating system ahead of `wsm` asking for one.

## Ліцензія · ВОЛЬНОСТІ

**Авторство.** Авторська робота в цьому репозиторії є виключно роботою AHAPXICT. Автор не дозволяє применшувати його внесок у розвиток наук і технологій або приписувати його роботу машині чи іншій людині.

**Authorship.** The authored work in this repository is solely the work of AHAPXICT. The author does not permit belittling this contribution to science and technology, or attributing the work to a machine or to another person.

Канонічний текст у [LICENSE](LICENSE) — п'ять речень ВОЛЬНОСТЕЙ. Він визначає принцип вільного користування, вивчення, зміни й творення нового, пам'ятання про волю іншого, недопущення влади над наступниками та прагнення залишати більше можливостей і менше залежності.

**Наша оригінальна робота — під ВОЛЬНОСТЯМИ; чужа робота — під її власною ліцензією.** Upstream, форки, дзеркала, імпортовані дерева, бібліотеки, залежності, сторонні тексти, дані, моделі й медіа зберігають свої LICENSE, COPYING, NOTICE, SPDX, copyright та атрибуцію. Сам факт розміщення в нашому репозиторії не змінює походження. Кореневий LICENSE визначає ВОЛЬНОСТІ лише для авторського обсягу; він не перелицензовує автоматично upstream, форки, імпортовані дерева, бібліотеки, SDK, дані чи інші сторонні матеріали.

Переваги ВОЛЬНОСТЕЙ — людяний короткий текст, низький поріг розуміння, зрозуміла свобода досліджувати й творити, взаємність, рівність автора й отримувача перед принципом та орієнтир на свободу наступників без залежності. Усе сказано в самому LICENSE; не приписуйте йому положень, яких у ньому немає.

Повна політика для агентів, точні межі авторського внеску й змішані репозиторії: [LICENSING-POLICY.md](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).

Невідоме походження або право — `BLOCKED / ASK-OWNER`; не копіюй, не коміть і не публікуй до рішення власника.
