# CryptoAI-Pro-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

> **Ikke finansiell rådgivning.** All data i koden er faste eksempler. Ingenting her er et investeringsgrunnlag, og ingen ekte handel utføres.

## Hva repoet er ment å bli

AI-powered crypto portfolio optimizer & signal generator - Freemium SaaS ready for 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`app.py` har klassen `CryptoAI` med `get_signals()` (faste signaler, avhengig av et `premium`-flagg) og `optimize_portfolio()` (en fast tekst om fordeling). Når filen kjøres, skrives begge resultatene. `pricing.md` beskriver planlagte prisnivåer.

## Kjente mangler

- Signalene og porteføljeforslaget er faste tekster uten analyse. De er ikke investeringsråd.
- Pakkene i requirements.txt (blant annet streamlit) brukes ikke ennå.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python app.py
```

Nåværende kode importerer ingen eksterne pakker, så `pip install -r requirements.txt` er ikke nødvendig for å kjøre den. Pakkene er listet for planlagt videreutvikling.

## Struktur

```
├── app.py
├── pricing.md
├── requirements.txt
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Hente ekte prisdata via ccxt
- [ ] Lage et enkelt Streamlit-dashboard
- [ ] Fjerne eller dokumentere «premium»-logikken
- [ ] Legge til tester

## Lisens

MIT. Se `LICENSE`.
