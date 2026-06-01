# MUNI AI ISO Auditor - prezentácia

Slidev prezentácia pre kurzový projekt **CŽV AI v praxi: od nápadu k prototypu** (MUNI, jaro 2026).

**Autor:** Ing. Michal Marko · marko@digicompliance.eu

## Live demo

Po deployi: `https://<vas-github-username>.github.io/muni-ai-iso-auditor/`

## Lokálny vývoj

```bash
npm install
npm run dev
```

Slidev sa otvorí v prehliadači na `http://localhost:3030`.

## Užitočné klávesy

- **Medzerník / →** - ďalší slide
- **←** - predchádzajúci slide
- **F** - fullscreen
- **O** - prehľad slidov
- **D** - dark mode toggle
- **G** - prejsť na konkrétny slide
- **R** - zapnúť recording (vstavané, ako alternatíva k Loom)

## Export do PDF

```bash
npm run export
```

Vytvorí `slides-export.pdf`.

## Deploy na GitHub Pages

Automatický deploy je nakonfigurovaný v `.github/workflows/deploy.yml`. Spustí sa pri pushi na branch `main`.

Detailný setup návod: viď súbor `DEPLOY-NAVOD.md`.

## Štruktúra projektu

```
slidev-prezentacia/
├── slides.md                  # Zdrojový kód prezentácie (markdown)
├── package.json               # NPM závislosti
├── .github/workflows/
│   └── deploy.yml             # GitHub Actions pre auto-deploy
├── DEPLOY-NAVOD.md            # Detailný návod na deploy
└── README.md                  # Tento súbor
```
