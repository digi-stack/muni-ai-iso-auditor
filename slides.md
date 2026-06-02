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

Auditný asistent pre interné ISO audity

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

# 40-60 %

<div class="text-3xl mt-8 opacity-90">
  času interného audítora<br>
  pohltí <span class="text-orange-500 font-bold">mechanická práca</span>
</div>

<div class="mt-8 text-xs opacity-50">
  zdroj: Phillips, ISO 9001 Internal Audits Made Easy (ASQ 2015) + AI simulované rozhovory
</div>

<!--
HOOK slide. Hovorené:

"Stretol som troch interných ISO audítorov. Všetci traja
mi povedali rovnakú vec: tri týždne po večeroch len preto,
aby mali pripravený 45-minútový audit. Phillips dokumentuje,
že 40 až 60 percent času audítora je mechanická práca - bez
hodnoty pre audit aj pre auditovaného. To je problém, ktorý
som sa rozhodol riešiť."
-->

---
layout: two-cols-header
---

# Tri persony, tri insighty

::left::

### Oliver
*Interný ISMS audítor, paralelne 42001*

> *„Najpracnejšie sú checklisty. Stiahnem šablónu z internetu a každý rok ju oprášim."*

**Insight:** Tvorba checklistu a príprava na audit = univerzálna bolesť (3/3 respondenti)

::right::

### Lukáš
*ZIMS + interný PM, malá SW firma 25 ľudí*

> *„Všetko ISMS-kové prejde cez moje ruky. Mám rolu projekťáka, audítora, sekretárky systému. To nie je udržateľné."*

**Insight:** V malej firme je audítor úzke hrdlo ISMS — potrebuje AI ako náhradu chýbajúcich rúk

<div class="absolute bottom-8 left-0 right-0 text-center text-sm opacity-70">
  Samo, skúsený audítor 9001+14001: <em>„Audit ma baví. Ale dva týždne pred ním som otrávený manuálnou prácou."</em>
</div>

<!--
Hovorené:

"AI simulované rozhovory mi dali tri zistenia: 1) Bolesť
nie je v jednej fáze, je v celom audit workflow. 2) Generická
AI sklamala. 3) Najsilnejší triangulačný signál: bez ohľadu na to,
či audítor audit nenávidí, je ním zavalený alebo ho miluje —
mechanická časť ich okráda o najhodnotnejšiu časť práce."
-->

---
layout: center
---

# AI ISO Auditor — 5 fáz

<div class="grid grid-cols-5 gap-3 mt-12">

<div class="border rounded-lg p-3 bg-blue-50">
<div class="text-2xl">1️⃣</div>
<div class="font-bold mt-2 text-sm">Vyžiadanie<br>dokumentácie</div>
<div class="text-xs opacity-70 mt-2">Agent identifikuje, čo treba</div>
</div>

<div class="border rounded-lg p-3 bg-blue-50">
<div class="text-2xl">2️⃣</div>
<div class="font-bold mt-2 text-sm">Kontextový<br>checklist</div>
<div class="text-xs opacity-70 mt-2">Otázky proporcionálne</div>
</div>

<div class="border rounded-lg p-3 bg-blue-50">
<div class="text-2xl">3️⃣</div>
<div class="font-bold mt-2 text-sm">Návrh<br>odpovedí + flagy</div>
<div class="text-xs opacity-70 mt-2">Z dokumentácie + gapy</div>
</div>

<div class="border rounded-lg p-3 bg-blue-50">
<div class="text-2xl">4️⃣</div>
<div class="font-bold mt-2 text-sm">Draft<br>auditnej správy</div>
<div class="text-xs opacity-70 mt-2">Po dokončení checklistu</div>
</div>

<div class="border rounded-lg p-3 bg-orange-50">
<div class="text-2xl">5️⃣</div>
<div class="font-bold mt-2 text-sm">CAPA + mesačné<br>pripomienky</div>
<div class="text-xs opacity-70 mt-2">Lifecycle podpora</div>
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

"Riešenie: AI ISO Auditor v 5 fázach. Prvé štyri pokrývajú audit,
piata pokrýva lifecycle po audite - agent navrhne CAPA z findings,
posiela mesačné pripomienky assignees a v ďalšom auditom kole
pripomenie otvorené opatrenia. Uzatvára kruh.

Žiadnu klasifikáciu nezhody AI nerobí - to je vždy audítor."
-->

---
layout: center
---

# Anti vendor lock-in

<div class="text-xl mt-8 opacity-90 text-center">
  Rovnaký 5-fázový princíp — dve implementácie podľa veľkosti klienta
</div>

<div class="grid grid-cols-2 gap-8 mt-16">

<div class="border rounded-lg p-6">
<div class="text-3xl">🏢</div>
<div class="font-bold mt-3 text-lg">Enterprise</div>
<div class="text-sm opacity-70 mt-3">M365 Copilot Studio<br>+ SharePoint<br>+ Azure OpenAI v EU</div>
<div class="text-xs mt-4 opacity-60">Cloud-native, audit trail v Purview, DPA s Microsoftom</div>
</div>

<div class="border rounded-lg p-6 bg-orange-50">
<div class="text-3xl">🏠</div>
<div class="font-bold mt-3 text-lg">SME / malá firma</div>
<div class="text-sm opacity-70 mt-3"><strong>Claude Code + Obsidian</strong><br>+ lokálne MD súbory<br>+ MCP server</div>
<div class="text-xs mt-4 opacity-60">Local-first, dáta zostávajú u klienta, žiadne licenčné enterprise náklady</div>
</div>

</div>

<div class="mt-12 text-center text-sm opacity-70">
  Demo dnes: <strong>Claude Code + Obsidian</strong> — autonómne, lokálne, replikovateľné u malého klienta.
</div>

<!--
Hovorené:

"Anti vendor lock-in. Rovnaký 5-fázový princíp - dve cesty.
Pre enterprise klientov M365 Copilot Studio s Azure OpenAI v EU.
Pre malé firmy Claude Code s Obsidianom - lokálne, GDPR-friendly,
bez enterprise licencií. To je to, čo vám idem ukázať."

POZNÁMKA: Po tomto slide nasleduje LIVE DEMO v Claude Code + Obsidian (~1:30 min)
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

### Po iteráciách
- ✅ Confidence score pri každom návrhu
- ✅ Anti-rubber-stamp v 3 fázach
- ✅ Proporcionalita počtu otázok
- ✅ Glosár + MVP highlight
- ✅ Error state pri chýbajúcej dokumentácii

</div>

</div>

<!--
Hovorené:

"Testovanie odhalilo niekoľko kritických zmien. Anti-rubber-stamp
checkboxy v 3 fázach - audítor musí explicitne odsúhlasiť AI návrh
pred uložením. Confidence score - audítor vidí, či má AI 1 alebo 5
zdrojov. Proporcionalita - žiadne fixné 12 otázok, agent vysvetľuje,
prečo daný počet zodpovedá rozsahu auditu."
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

<div class="text-2xl mt-8 leading-loose italic opacity-90">
  „AI mi <span class="text-orange-500 font-bold not-italic">zrýchlila generovanie výstupov</span>,<br>
  ale ma aj prinútila <span class="text-orange-500 font-bold not-italic">kontrolovať každú jej halucináciu</span>."
</div>

<div class="text-xl mt-12 opacity-90">
  Doménová expertíza je nenahraditeľná.<br>
  AI nedosadí kontext, ktorý nemá v tréningových dátach.
</div>

<div class="mt-16 text-sm opacity-50">
  Ďakujem Mgr. Bc. Kateřine Švidrnochovej a kolegom kurzu.<br>
  <strong>Michal Marko</strong> · marko@digicompliance.eu<br>
  <a href="https://github.com/digi-stack/muni-ai-iso-auditor" class="text-blue-500">github.com/digi-stack/muni-ai-iso-auditor</a>
</div>

<!--
Hovorené:

"Najväčšie poučenie z kurzu? AI mi zrýchlila generovanie výstupov,
ale rovnako ma prinútila kontrolovať každú halucináciu. A druhé
poučenie, ktoré ma kurz priamo nepovedal, ale prax áno: AI nedosadí
doménový kontext, ktorý nemá v tréningových dátach. Rozšírený scope
prišiel z mojej 5-ročnej praxe v ISO konzultingu, nie z AI
brainstormingu. Ďakujem."
-->
