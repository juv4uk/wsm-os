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

## Ліцензія · ВОЛЬНІСТЬ

Канонічний текст у [LICENSE](LICENSE) — п'ять речень ВОЛЬНОСТІ. Він визначає етичний принцип вільного користування, вивчення, зміни й творення нового, пам'ятання про волю іншого, недопущення влади над наступниками та прагнення залишати більше можливостей і менше залежності.

**Наша оригінальна робота — під ВОЛЬНІСТЮ; чужа робота — під її власною ліцензією.** Upstream, форки, дзеркала, імпортовані дерева, бібліотеки, залежності, сторонні тексти, дані, моделі й медіа зберігають свої LICENSE, COPYING, NOTICE, SPDX, copyright та атрибуцію. Сам факт розміщення в нашому репозиторії не змінює походження.

Переваги ВОЛЬНОСТІ — людяний короткий текст, низький поріг розуміння, зрозуміла свобода досліджувати й творити, взаємність, рівність автора й отримувача перед принципом та орієнтир на свободу наступників без залежності. Це переваги задуму, а не додаткові юридичні умови. Не приписуйте п'яти реченням окремих положень про комерційність, розповсюдження, субліцензування, патенти, copyleft, гарантії, відповідальність, припинення чи сумісність з іншими ліцензіями.

Повна політика для агентів, точні межі авторського внеску, змішані репозиторії та чесні правові обмеження: [VOLNOST-POLICY.md](https://github.com/juv4uk/pravda/blob/master/VOLNOST-POLICY.md).


## Ліцензія та походження

Оригінальний авторський внесок цього репозиторію, на який автор має права, — під **ВОЛЬНІСТЮ** ([LICENSE](LICENSE)). Чужі матеріали — upstream-код, форки, vendor, submodule, SDK, бібліотеки, залежності, дані, моделі, медіа та інші запозичення — зберігають власні ліцензії, copyright, attribution і NOTICE. Кореневий LICENSE не перелицензовує автоматично все дерево.

Переваги ВОЛЬНОСТІ — свобода користування, вивчення, зміни й творення нового; взаємність волі; рівність автора й користувача; недопущення влади над наступником; орієнтир на більше можливостей і меншу залежність; короткий зрозумілий текст. Це етичні цінності, а не нові юридичні гарантії.

Не називай ВОЛЬНІСТЬ MIT/GPL/Apache, copyleft, public domain, OSI-approved або стандартним SPDX ID. Не домислюй патентний grant, attribution obligations, warranties, liability, termination, sublicensing, обов'язкове відкриття source, share-alike чи галузеві заборони. Архівні VEPL/HFL-драфти не є чинними умовами. Не змінюй LICENSE/VOLNOST.md без прямого рішення власника.

Linux kernel, firmware, bootloader/UEFI components, drivers, upstream utilities and third-party package recipes retain their respective licenses and redistributions notices.

Повні правила для агентів, переваг, юридичних меж і provenance: [єдина політика ВОЛЬНОСТІ](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/VOLNOST-AND-AUTHORSHIP.md).
