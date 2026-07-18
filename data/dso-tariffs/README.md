# DSO tariefdata (grootverbruik elektriciteit, 2026)

Genormaliseerde extractie uit de officiële tarievenbladen. Brondocumenten staan
niet in git (aangeleverd via chat-upload); dit zijn de geparste datasets.

## Status

| DSO | Status | Bestand |
|---|---|---|
| Enexis | compleet | `enexis_2026_grootverbruik.json` |
| Liander | compleet | `liander_2026_grootverbruik.json` |
| Stedin | **ontbreekt** | wacht op upload van het echte tarievenblad (niet de juridische TVE-regeling) via stedin.net/tarieven/download-tarieven |

## Belangrijk: periode-eenheden verschillen per DSO

- **Enexis**: aansluitvergoeding + vastrecht transport zijn **per jaar**.
- **Liander**: aansluitvergoeding + vastrecht transport + kW-tarieven zijn **per maand**.

Elk bedrag heeft een `period` veld (`"year"` of `"month"`). De rekenmotor moet
hierop normaliseren (aanbevolen: alles naar jaarbasis, aangezien GTV-contracten
en energiebelasting ook jaarbasis zijn) — **niet** blind optellen.

## Categorie-indelingen zijn DSO-specifiek

Enexis knipt zijn transportcategorieën bij 50 / 125 / 1.500 kW gecontracteerd
transportvermogen (GTV), met een aparte MS-D/MS-T-split en een "max. 600 uur"
reserve-variant boven 1.500 kW. Liander knipt bij 50 / 136 / 2.000 kW, zonder
die extra splitsingen. Er is dus geen gedeelde categorietabel — elke DSO-tabel
staat op zich en moet worden gekoppeld via het GTV (kW) van de gebruiker.

## Buiten scope voor v1

- **Blindenergie (kVArh)**: tarieven zijn bewaard in de data, maar de
  rekenmotor rekent dit voorlopig niet mee (aanname €0 — besluit gebruiker).
- **BTW**: alle bedragen zijn exclusief btw; de tool rekent bewust zonder btw.
- **Meerlengte aansluitkabel, eenmalige aansluitkosten, niet-gereguleerde
  diensten** (fraude, incasso, etc.): niet relevant voor een doorlopende
  jaarkostenberekening, alleen de periodieke tarieven zijn meegenomen.

## Nog te doen

1. Stedin-cijfers toevoegen zodra geüpload.
2. TenneT-tarief (landelijk) als aparte tabel toevoegen.
3. Bevestigen of Enexis' `gtv_tariff_per_kw` / `kwmax_tariff_per_kw` echt
   jaarbedragen zijn (aangenomen, niet expliciet vermeld in de brontabel).
