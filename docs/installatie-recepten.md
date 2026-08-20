# Installatie: twee recepten

Status: **concept (2026-08-20)** — door Martijn geschetst, nog niet uitgevoerd of getest

Geen p2-composite-truc nodig om de oude update-site-URL te laten doorverwijzen. De migratie mag een
handmatige actie zijn. Twee varianten, beide akkoord.

## Recept A: verse Eclipse

Voor wie toch al aan een nieuwe Eclipse begint.

1. Download **Eclipse 2026.12 for Java Developers**
2. Open Eclipse in een **lege** workspace
3. Importeer de `eclipse-202612.p2f` van `topicusonderwijs/topicusonderwijs`
   (`File > Import > Install > Install Software Items from File`)
4. ... *(nog aan te vullen)*
5. Zet deze instellingen door:
   - alle validators uit
   - native polling aan
   - console-limiet uit

Voordeel: geen resten van de oude JBoss Tools. Nadeel: nieuwe workspace opzetten.

## Recept B: bestaande Eclipse ombouwen

1. Verwijder alle JBoss Tools features
2. Verwijder JBoss Tools uit je marketplaces en update sites
3. Voeg onze update site toe
4. Importeer deze plugins: *(lijst nog vast te stellen)*

Voordeel: je houdt je workspace. Nadeel: de-installeren moet compleet zijn, want de kernbundles zijn
`singleton:=true` en een half verwijderde installatie geeft rare conflicten.

## Openstaand

- Recept A stap 4 aanvullen.
- De pluginlijst voor recept B vaststellen. Volgt uit `features-inventaris.md` zodra de lean feature er is.
- De drie instellingen preciezer opschrijven. Alleen "native polling" is nu vastgelegd: het gaat om
  Eclipse' *refresh using native hooks or polling*, nodig omdat door Maven gegenereerde bronnen
  (antlr4, metamodel) anders spookfouten geven. Zie de memory `eclipse-workspace-native-refresh`.
  Van "alle validators uit" en "console-limiet uit" ken ik de exacte preference-paden nog niet.
- Of dit recept in het nieuwe productrepo hoort (README) of bij de p2f in `topicusonderwijs`.
  Waarschijnlijk beide: de p2f-kant hoort bij de p2f.
