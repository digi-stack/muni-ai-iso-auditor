---
theme: default
title: AI ISO Auditor
info: |
  ## AI ISO Auditor
  Kurzový projekt MUNI: CŽV AI v praxi - od nápadu k prototypu

  Autor: Ing. Michal Marko (jaro 2026)
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: 'Inter'
  serif: 'Inter'
  mono: 'JetBrains Mono'
colorSchema: light
---

# AI ISO Auditor

Demo prototyp auditného asistenta v Microsoft 365

<div class="pt-12">
  <span class="text-xl opacity-70">
    Ing. Michal Marko · CŽV AI v praxi · MUNI 2026
  </span>
</div>

<div class="abs-br m-6 text-xs opacity-50">
  Stlačte medzerník pre ďalší slide →
</div>

---
layout: center
class: text-center
---

# 80 %

<div class="text-3xl mt-8 opacity-90">
  času interného audítora<br>
  pohltí <span class="text-orange-500 font-bold">mechanická práca</span>
</div>

<div class="mt-16 text-lg opacity-70">
  Tri týždne po večeroch.<br>
  Pre 45 minút rozhovoru s auditovaným.
</div>

<!--
HOOK slide. Hovorené:

"Stretol som troch interných ISO audítorov. Všetci traja
mi povedali rovnakú vec: tri týždne po večeroch len preto,
aby mali pripravený 45-minútový audit. To je problém,
ktorý som sa rozhodol riešiť."
-->

---
layout: two-cols-header
---

# Tri persony, tri insighty

::left::

### Oliver
*Interný ISMS audítor*

> *„Najhoršie sú tie checklisty. Stiahnem šablónu z internetu a každý rok ju preklepávam."*

**Insight:** Tvorba checklistu = univerzálna bolesť (3/3 respondenti)

::right::

### Lukáš
*Externý ISO konzultant*

> *„AI? Skúšal som ChatGPT. Výstupy sú generické. Audítori chcú kontextovú AI."*

**Insight:** Generická AI sklamala — chcú kontextovú s referenciami

<div class="absolute bottom-8 left-0 right-0 text-center text-sm opacity-70">
  Samo, CIO + audítor: <em>„Audit ako daňové priznanie. Musím to spraviť. Žiadny ChatGPT."</em>
</div>

<!--
Hovorené:

"AI simulované rozhovory mi dali tri zistenia: 1) bolesť
nie je v jednej fáze, je v celom audit workflow. 2) Generická
AI sklamala. 3) Najprekvapivejšie: písanie audit správ
NEbolí, lebo majú šablóny. Bolí príprava."
-->

---
layout: center
---

# AI ISO Auditor — 4 fázy

<div class="grid grid-cols-4 gap-4 mt-12">

<div class="border rounded-lg p-4 bg-blue-50">
<div class="text-3xl">1️⃣</div>
<div class="font-bold mt-2">Vyžiadanie<br>dokumentácie</div>
<div class="text-sm opacity-70 mt-2">Agent identifikuje, čo treba, pripraví draft e-mailu</div>
</div>

<div class="border rounded-lg p-4 bg-blue-50">
<div class="text-3xl">2️⃣</div>
<div class="font-bold mt-2">Kontextový<br>checklist</div>
<div class="text-sm opacity-70 mt-2">Otázky proporcionálne k normám a dokumentácii</div>
</div>

<div class="border rounded-lg p-4 bg-blue-50">
<div class="text-3xl">3️⃣</div>
<div class="font-bold mt-2">Návrh odpovedí<br>+ flagy</div>
<div class="text-sm opacity-70 mt-2">Z dokumentácie + pozornosť na gapy</div>
</div>

<div class="border rounded-lg p-4 bg-blue-50">
<div class="text-3xl">4️⃣</div>
<div class="font-bold mt-2">Draft<br>auditnej správy</div>
<div class="text-sm opacity-70 mt-2">Po dokončení checklistu audítorom</div>
</div>

</div>

<div class="mt-12 text-center text-xl opacity-90">
  <span class="font-bold text-orange-500">Agent navrhuje. Audítor rozhoduje.</span>
</div>

<div class="mt-4 text-center text-sm opacity-70">
  Žiadnu klasifikáciu nezhody AI nerobí.
</div>

<!--
Hovorené:

"Riešenie: AI ISO Auditor. Copilot Studio agent v Teams,
ktorý sprevádza audítora štyrmi fázami. Žiadnu klasifikáciu
nezhody AI nerobí - to je vždy audítor. Dáta nikdy
neopúšťajú M365 tenant. Replikovateľné u každého klienta
za 4-8 hodín."

POZNÁMKA: Po tomto slide nasleduje LIVE DEMO v Claude Project (~1:30 minúty)
-->

---
layout: center
---

# Iterácia po testovaní

<div class="grid grid-cols-2 gap-8 mt-8 text-left">

<div>

### Pred testovaním
- Generický checklist
- Žiadna kontrola nad emailmi
- Audítor manuálne píše report
- Riziko rubber-stampingu

</div>

<div>

### Po 7 iteráciách
- ✅ Confidence score pri každom návrhu
- ✅ Anti-rubber-stamp v 3 fázach
- ✅ Proporcionalita počtu otázok
- ✅ DRAFT vodoznak na správe
- ✅ Deployment models (3 varianty)

</div>

</div>

<div class="mt-12 text-center text-sm opacity-70">
  Najsilnejší insight zo Samu: <em>„Nech sa náhodou nezamení DRAFT s finálom."</em>
</div>

<!--
Hovorené:

"Testovanie odhalilo 7 kritických zmien. Anti-rubber-stamp
checkboxy v 3 fázach. Confidence score pri každom návrhu.
DRAFT vodoznak na auditnej správe. Samo mi to povedal
najsilnejšie: musí byť jasné, že je to DRAFT."
-->

---
layout: center
---

# Etika v dizajne

<div class="grid grid-cols-3 gap-6 mt-8">

<div class="border rounded-lg p-4">
<div class="text-2xl">🛡️</div>
<div class="font-bold mt-2">Žiadna klasifikácia</div>
<div class="text-sm opacity-70 mt-2">AI navrhuje. Audítor klasifikuje. ISO 19011 nezávislosť.</div>
</div>

<div class="border rounded-lg p-4">
<div class="text-2xl">🔍</div>
<div class="font-bold mt-2">Transparentnosť</div>
<div class="text-sm opacity-70 mt-2">Každý výstup má referenciu na zdroj. Žiadne halucinácie bez kontroly.</div>
</div>

<div class="border rounded-lg p-4">
<div class="text-2xl">🇪🇺</div>
<div class="font-bold mt-2">EU AI Act</div>
<div class="text-sm opacity-70 mt-2">Limited risk. AI literacy training od 2/2026.</div>
</div>

</div>

<div class="mt-12 text-center text-lg opacity-90">
  Halucinácie sú reálne. <span class="font-bold">Audítor musí byť strážny pes pravdy.</span>
</div>

<!--
Hovorené:

"Etický záväzok: agent nikdy negeneruje klasifikáciu nezhody.
ISO 19011 nezávislosť zachovaná. EU AI Act compliance.
Pri vývoji som videl 3 z 17 generovaných otázok ako vágne.
AI je asistent, nie autorita."
-->

---
layout: center
class: text-center
---

# Najväčšie poučenie

<div class="text-2xl mt-8 leading-loose">
  AI mi <span class="text-orange-500 font-bold">zrýchlila myslenie 10×</span>,<br>
  ale rovnako ma prinútila <span class="text-orange-500 font-bold">kontrolovať každú halucináciu 10×</span>.
</div>

<div class="text-xl mt-12 opacity-90">
  Doménová expertíza je nenahraditeľná.<br>
  AI nedosadí kontext, ktorý nemá v tréningových dátach.
</div>

<div class="mt-16 text-sm opacity-50">
  Ďakujem Mgr. Bc. Kateřine Švidrnochovej a kolegom kurzu.<br>
  <strong>Michal Marko</strong> · marko@digicompliance.eu
</div>

<!--
Hovorené:

"Najväčšie poučenie? AI mi zrýchlila myslenie 10x, ale rovnako
ma prinútila kontrolovať každú halucináciu. Čistý zisk je
3x rýchlosť a 10x disciplína. A druhé poučenie: AI nedosadí
doménový kontext. Rozšírený scope prišiel z mojej 5-ročnej
praxe v ISO konzultingu, nie z AI brainstormingu. Ďakujem."
-->
