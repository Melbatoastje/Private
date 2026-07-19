# DSO tariefdata (grootverbruik elektriciteit, 2026)

Genormaliseerde extractie uit de officiële tarievenbladen. Brondocumenten staan
niet in git (aangeleverd via chat-upload); dit zijn de geparste datasets.

## Status

| Netbeheerder | Status | Bestand |
|---|---|---|
| Enexis (DSO) | compleet | `enexis_2026_grootverbruik.json` |
| Liander (DSO) | compleet | `liander_2026_grootverbruik.json` |
| Stedin (DSO) | compleet | `stedin_2026_grootverbruik.json` |
| TenneT (TSO) | compleet, **actieve tweede route** (zie hieronder) | `tennet_2026.json` |

## Belangrijk: periode-eenheden verschillen per DSO

- **Enexis**: aansluitvergoeding + vastrecht transport zijn **per jaar**.
- **Liander**: aansluitvergoeding + vastrecht transport + kW-tarieven zijn **per maand**.
- **Stedin**: publiceert aansluitvergoeding expliciet in zowel jaar- als maandbedrag, en transport expliciet per maand.

Elk bedrag heeft een `period` veld (`"year"` of `"month"`). De rekenmotor moet
hierop normaliseren (aanbevolen: alles naar jaarbasis, aangezien GTV-contracten
en energiebelasting ook jaarbasis zijn) — **niet** blind optellen.

Kruiscontrole voor de eerder onzekere Enexis-eenheid (`gtv_tariff_per_kw`,
aangenomen als €/kW/jaar): Enexis MS/LS = €49,26/kW/jaar vs. Liander MS/LS
€3,74/mnd × 12 = €44,88/jaar en Stedin Trafo MS/LS €3,9308/mnd × 12 = €47,17/jaar
— zelfde orde van grootte voor een vergelijkbare categorie. Dit ondersteunt de
aanname dat Enexis' variabele kW-tarieven inderdaad jaarbedragen zijn, al blijft
het geen 100%-garantie zonder expliciete bevestiging in de brontabel zelf.

## TenneT: geverifieerd, en actief als tweede aansluitroute

De TenneT-toelichting (bestandsnaam noemt "2025" maar betreft het tarief**voorstel
voor 2026**) en de bijbehorende ACM-rekenmodule zijn gecheckt. De rekenmodule
bevestigt expliciet: "Zijn de tarieven conform voorstel TenneT? **ja**" — dit
zijn dus de definitieve 2026-tarieven, geen voorlopig cijfer dat nog kan wijzigen.

Deze TenneT-tarieven gelden alléén voor afnemers met een *rechtstreekse*
aansluiting op het TenneT-net (EHS 220-380kV of HS 110-150kV) — grote
fabrieken/energiebedrijven (staal-, chemie-, aluminium-industrie, grote
datacenters, grote centrales/windparken) die te groot zijn voor een
regionale DSO-aansluiting. Grootverbruikers op het net van Enexis, Liander
of Stedin hebben geen contract met TenneT; hun DSO verwerkt TenneT's kosten
al in de eigen tarieven.

**Besluit:** de rekenmotor ondersteunt daarom twee parallelle aansluitroutes,
gekozen door de gebruiker vooraf:

1. **DSO-route** — Enexis/Liander/Stedin-tarieven (aansluitvergoeding +
   transportdienst), zoals hierboven beschreven.
2. **TenneT-directe route** — geen DSO-netbeheerkosten, in plaats daarvan
   TenneT's eigen vastrecht + kW-contract (jaar) + kWmax-gewogen (maand/week,
   afhankelijk van normaal/reserve-categorie).

Beide routes monden uit in dezelfde energiebelasting-stap (en straks dezelfde
ENTSO-E-leveringsprijs) — alleen de netkosten-berekening verschilt.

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

1. Provincie → netbeheerder mapping opzetten (Enexis/Liander/Stedin-gebieden).
2. ENTSO-E day-ahead koppeling voor het leveringstarief.
3. Rekenmotor bouwen die deze drie DSO-tabellen + energiebelasting combineert
   tot een totale jaarkostenberekening (excl. btw, excl. blindenergie).
