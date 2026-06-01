# Návod na GitHub Pages deploy - krok za krokom

> **Časový odhad:** 15-25 minút (prvýkrát), 2 minúty (pri ďalších aktualizáciach)
> **Predpoklady:** GitHub účet, Node.js 18+ nainštalovaný, terminál (macOS Terminal.app)

---

## Krok 1: Vytvorte GitHub repozitár (3 min)

1. Choďte na https://github.com/new
2. Repository name: **`muni-ai-iso-auditor`**
3. Description: *"Prezentácia kurzu MUNI CŽV AI v praxi - jaro 2026"*
4. Public (musí byť public, aby fungoval GitHub Pages na free tier)
5. **NEZA**škrtnite žiadne "Initialize with README" - urobíme to z lokálu
6. Kliknite **Create repository**

Po vytvorení vidíte URL repa, niečo ako:
```
https://github.com/<vase-username>/muni-ai-iso-auditor.git
```

Skopírujte si tento odkaz - bude treba o chvíľu.

---

## Krok 2: Lokálny terminál - inicializácia (5 min)

Otvorte terminál a presuňte sa do zložky `slidev-prezentacia/`:

```bash
cd "/Users/michalmarko/Claude Code/Projects/Interné/MUNI kurz AI v praxi_od nápadu k prototypu/slidev-prezentacia"
```

Inicializujte git repozitár:

```bash
git init
git branch -M main
```

Vytvorte `.gitignore`:

```bash
cat > .gitignore << 'EOF'
node_modules/
dist/
.DS_Store
*.log
.slidev/
EOF
```

Pridajte súbory:

```bash
git add .
git commit -m "Initial commit: AI ISO Auditor prezentácia"
```

Pripojte sa k remote (nahradťte `<vase-username>`):

```bash
git remote add origin https://github.com/<vase-username>/muni-ai-iso-auditor.git
git push -u origin main
```

Ak git pýta autentifikáciu - na macOS sa automaticky otvorí GitHub login okno cez Keychain. Pre HTTPS odporúčam vytvorenie **Personal Access Token** (https://github.com/settings/tokens) ak nemáte SSH key.

---

## Krok 3: Inštalácia závislostí (3 min)

V tej istej zložke (`slidev-prezentacia/`):

```bash
npm install
```

Toto stiahne všetky Slidev závislosti (cca 100 MB - pôjde to do `node_modules/`, ktoré sme dali do `.gitignore`).

---

## Krok 4: Lokálny test (2 min)

Pred deployom otestujte:

```bash
npm run dev
```

Slidev sa otvorí v prehliadači na `http://localhost:3030`. Prejdite si všetkých 7 slidov klávesami **šípka vpravo** alebo **medzerník**.

Ak vyzerá OK, **zastavte server** (Ctrl+C) a pokračujte.

Ak chcete niečo upraviť, otvorte `slides.md` v editore a zmeny sa zobrazia automaticky bez reštartu.

---

## Krok 5: Zapnutie GitHub Pages (3 min)

1. Na GitHube otvorte váš repozitár `muni-ai-iso-auditor`
2. Kliknite **Settings** (vpravo hore)
3. V ľavom menu kliknite **Pages**
4. V sekcii "Build and deployment":
   - **Source:** vyberte **GitHub Actions** (NIE "Deploy from a branch")
5. Uložiť netreba - výber sa uloží automaticky

---

## Krok 6: Spustenie deploy workflow (3 min)

Workflow sa spustí automaticky pri push. Skontrolujte:

1. Na GitHube otvorte tab **Actions**
2. Mali by ste vidieť bežiaci workflow **"Deploy Slidev to GitHub Pages"**
3. Počkajte ~2-3 minúty, kým sa dokončí (zelená fajka)

Ak zlyhá, kliknite na workflow, pozrite logy. Najčastejšia chyba: nesprávne meno repozitára v `package.json`. V `slides-prezentacia/package.json` skontrolujte, že `--base /muni-ai-iso-auditor/` zodpovedá názvu repa.

---

## Krok 7: Overenie deploy URL (1 min)

Po úspešnom deployi:

1. Settings → Pages
2. Vrchu uvidíte: *"Your site is live at: `https://<vase-username>.github.io/muni-ai-iso-auditor/`"*
3. Kliknite na URL - mali by ste vidieť svoju prezentáciu

**Toto URL pôjde do MUNI Word šablóny ako odkaz na prezentáciu.**

---

## Aktualizácie prezentácie (po prvotnom setupe)

Keď upravíte `slides.md`:

```bash
git add slides.md
git commit -m "Aktualizácia slidu X"
git push
```

GitHub Actions automaticky redeployuje (cca 2 min). URL ostáva rovnaké.

---

## Troubleshooting

### Problém: GitHub Pages URL vráti 404

**Riešenie:** Skontrolujte, že **Source = GitHub Actions** (nie Branch). Workflow musel dobehnúť so zelenou fajkou v Actions.

### Problém: Slidy načítané, ale CSS rozbité

**Riešenie:** V `package.json` musí byť `--base /muni-ai-iso-auditor/` zhodný s názvom repa. Ak ste repo nazval inak, upravte.

### Problém: npm install zlyhá

**Riešenie:** Skontrolujte Node.js verziu (`node -v` musí byť 18+). Ak je nižšia, nainštalujte z https://nodejs.org.

### Problém: Niektorý slide vyzerá inak v dev a produkcii

**Riešenie:** Vyčistite cache: `rm -rf node_modules dist && npm install && npm run dev`

---

## Rýchla referencia príkazov

```bash
# Lokálny vývoj (auto-reload)
npm run dev

# Build pred manuálnym deployom (zriedka treba - GitHub Actions to robí)
npm run build

# Export do PDF (pre zálohu)
npm run export

# Push zmien
git add slides.md && git commit -m "Aktualizácia" && git push
```

---

## Backup plán - PDF export

Ak GitHub Pages z akéhokoľvek dôvodu nefunguje pred prezentáciou:

```bash
npm run export
```

Vytvorí sa `slides-export.pdf` v root zložke. Tento PDF môžete:
- Nahrať priamo do MS Teams
- Uložiť na Google Drive a zdieľať link
- Otvoriť počas videa fullscreen ako náhradu za HTML prezentáciu

PDF má všetky farby a layout zachované.
