# Coördinaten, versies en branding voor "Topicus Server Tools for WildFly"

Status: **naamgeving BESLOTEN; coördinaten en versies = advies + 2 open punten (2026-08-14)**

Vervangt de sectie *Packaging & distribution plan → Coordinates* in `plan.md`, die nog uitging van
"bundle-namen `org.jboss.*` behouden" als vaststaand. Dat is heropend op verzoek van Martijn
("publiceren onder de jboss-coördinaten vind ik meh") en hieronder opnieuw afgewogen — mét metingen.

Context: dit gaat over het **afgeslankte product** uit `lean-fork.md` (26 bundles, eigen feature),
niet over de patch-feature die nu live staat.

## 1. Naamgeving — BESLOTEN

```
feature id : nl.topicus.eclipse.jbosstools.wildfly.feature
label      : Topicus Server Tools for WildFly
             (unofficial fork of JBoss AS Tools)
provider   : Topicus Onderwijs
Bundle-Vendor (gepatchte bundles) : Topicus (fork of JBoss Tools)
```

Grondslag (Martijn): descriptief/nominatief merkgebruik — "… **for** WildFly" — in plaats van een
merknaam in de producttitel ("Topicus WildFly Tools"). Dat is in lijn met hoe Apache's branding
guidelines merkgebruik toestaan. Afgewezen alternatieven: `Topicus WildFly Tools` (leest als
merknaam-product) en een volledig merkloze naam (niet vindbaar voor wie "WildFly" zoekt).

## 2. Versienummers — advies, 1 open sub-keuze

**Advies bundles: `3.10.4.v<ts>-topicus`** (dus upstreams nummer met onze qualifier; `3.10.4` omdat we
op Robs lijn zitten, zie `lean-fork.md` § Lineage-besluit). **Niet** naar `3.11.0`.

Onderbouwing 1 — de Eclipse-conventie (`major.minor.service.qualifier`): minor = binair compatibele
API-*toevoeging*, service = bugfix, qualifier = wijziging zonder code. Onze wijzigingen zijn:

| Wijziging | Zwaarte onder de conventie |
| --- | --- |
| `as.ui` NLS-literal inlinen (intern) | service, hoogstens |
| `as.core/plugin.xml` facetlijsten (connector 2.1, java→26) | service, hoogstens |
| `Bundle-Vendor`/`Bundle-Name` rebranden | qualifier |
| bundles uit de feature laten | n/a — het is een **nieuwe** feature-id |

Een nieuwe vendor is pure metadata: geen API, geen code. Dat rechtvaardigt niet eens een service-bump.

Onderbouwing 2 — wat upstream zélf deed (gemeten over 454 commits historie van
`as.core/META-INF/MANIFEST.MF`):

| Commit | Transitie | Aanleiding |
| --- | --- | --- |
| `55153d1c` | 3.7.0 → 3.8.0 | "upversion **after change in as.ui**" |
| `d025ded5` | 3.8.0 → 3.9.0 | "Remove Tech Preview from WF12 description and **bump up as**" |
| `8eec1bfc` | 3.9.501 → 3.10.0 | "Upversion as to 3.10.0" — geen verdere reden |
| **`7f4e56fb`** | **3.9.0 → 3.9.1** | **"Add support for wf19"** ← nieuwe WildFly-versie = *micro* |
| `009c4d21` | 3.9.500 → 3.9.501 | "Get server building" |
| `fdf57c35` | 3.9.103 → 3.9.104 | "Upversion so we dont get versioning errors" |
| `f82cfcb` | 3.10.3 → 3.10.4 | "Upversion for bugfix release" |

Conclusie: minor-bumps waren **release-train-markeringen**, geen semantische uitspraken, en een deel
van de bumps bestaat puur om `tycho-p2-extras:compare-version-with-baselines` tevreden te houden —
dezelfde mojo die wij hebben uitgezet omdat hij klaagde over "Only qualifier changed". Upstream is dus
een zwakke gids; de conventie en onze eigen behoefte beslissen.

Onderbouwing 3 — praktisch: voor singleton-resolutie (zie §3) moeten onze bundles **boven** upstream
sorteren. Qualifier-vergelijking is string-compare, dus `3.10.4.v20260814-…-topicus` verslaat Robs
`3.10.4.v2026080…`. Daar is geen minor-bump voor nodig. Een hypothetische echte upstream `3.10.5` zou
ons overrulen — bij een dood project geen risico, en eigenlijk het gewenste gedrag.

> **OPEN:** de **feature**-versie. De feature is nieuw en bevat 26 van de 40 bundles, dus een andere
> samenstelling dan upstreams feature. Twee opties: `3.10.4.v<ts>-topicus` (alles één nummer, maximaal
> leesbaar als "rebuild van upstream 3.10.4") óf `1.0.0` (eerlijk dat het ons product met eigen
> levensloop is, suggereert niet dat we upstreams feature zijn). Agent-advies: **gesplitst** —
> bundles `3.10.4.v<ts>-topicus`, feature `1.0.0`. Nog niet bevestigd.

## 3. Bundle-coördinaten — advies B, met één te bewijzen aanname

Drie samenhangende pakketten:

| | Coördinaten | Migratie voor ons | Coëxistentie met JBoss Tools |
| --- | --- | --- | --- |
| **A** | `org.jboss.*` behouden | geen | p2 lost het deterministisch af |
| **B** | BSN's → `nl.topicus.*`, extension-ids behouden | geen | mogelijk maar kapot — tenzij `p2.inf` |
| **C** | alles om, incl. server-type-ids | **iedereen servers + launch-configs opnieuw** | schoon |

### Gemeten kosten van B

- **18 bundles** omdopen: directory-rename + `pom.xml` artifactId (Tycho eist artifactId == BSN) + BSN
  in het manifest
- **201 manifest-verwijzingen** (Require-Bundle / Import-Package / 18× `x-friends`)
- **19** `<extension point="ons…">`-verwijzingen; de adapter declareert zelf **28** extension points
  (met korte ids als `publishers`, `pollers`, `serverSubsystem` — die krijgen de BSN als prefix)
- Eén scriptbare pass, verifieerbaar met de bestaande build. Orde van grootte: halve dag.

### Waarom B haalbaar is: geen base-bundle hoeft mee

Gemeten wie **buiten** onze 18 bundles bijdraagt aan onze extension points:

| Externe bijdrager | Punten | Zit die in de lean set? |
| --- | --- | --- |
| `archives.jdt.integration` | 2 | nee — gedropt |
| `as.jmx.integration` | 5 | nee — gedropt |
| `as.rse.core` / `as.rse.ui` | 2 / 4 | nee — gedropt (en onbouwbaar op 4.40) |
| `jmx.jolokia` / `jmx.local` | 2 / 2 | nee — gedropt |

**Geen van de 12 ongewijzigde `jbosstools-base`-bundles die we herdistribueren draagt bij aan onze
punten.** Omdopen dwingt ons dus niet om die te gaan patchen — dat was het hoofdbezwaar en het valt weg.

### De scherpe kant van B, en de mogelijke oplossing

`as.core`, `as.ui`, `as.wtp.core`, `as.wtp.ui`, `as.classpath.core` en `as.dmr` zijn **`singleton:=true`**.

- Bij **A** kan p2 beide daarom niet naast elkaar zetten: conflict wordt bij install deterministisch
  opgelost, hoogste versie wint, onze feature is een schone drop-in vervanging, geen kapotte
  tussentoestand mogelijk.
- Bij **B** verdwijnt dat vangnet: beide *kunnen* geïnstalleerd staan, en registreren dan **dezelfde
  server-type-ids** bij `org.eclipse.wst.server.core.serverTypes`. Eclipse kiest niet-deterministisch
  en logt een conflict → stille kapotte staat. "De-installeer JBoss Tools eerst" is dan documentatie,
  geen mechanisme.

**Voorgestelde oplossing, nog te bewijzen:** p2 kent negatieve requirements (`min=0 max=0`), aan een
feature te hangen via `META-INF/p2.inf`. Daarmee **weigert p2 de installatie** zolang
`org.jboss.ide.eclipse.as.feature.feature.group` aanwezig is, en wordt "die gebruik je niet meer" een
harde eis. Dit patroon is bij de agent bekend als werkend maar **hier niet geverifieerd**.

> **OPEN / voorwaarde:** eerst met de p2-director aantonen dat het `p2.inf`-conflict daadwerkelijk
> weigert. Lukt dat niet, dan is de keuze tussen **A** (vangnet, upstream-coördinaten) en
> **B-met-alleen-documentatie** een echte afweging voor Martijn.

**C afgeraden:** kost iedere developer zijn WildFly-server én launch-config (incl. `EDUARTE_*`-vars en
heap-instellingen) voor puur cosmetische winst — de Java-packages blijven toch JBoss (zie §4).

## 4. Package-rename — AFGEWEZEN (beide routes)

Vraag was: kunnen we niet álles onder Topicus publiceren, desnoods met shade-relocations?

### Route 1: bytecode-relocation (shade/jarjar) — afgewezen

Gemeten wat er **buiten** de class-files staat en dus niet meegaat:

| | aantal |
| --- | --- |
| `class="org.jboss…"` in `plugin.xml` | **346** |
| `Bundle-Activator: org.jboss…` in manifests | **30** |
| `.properties`-bestanden waarvan het pad de packagenaam is (NLS) | **95** |
| reflectie: `Class.forName` / `loadClass(` / `.class.getName()` | 6 / 7 / 19 |

Relocation rewrite't bytecode, niet willekeurige XML en properties-paden. Je zou een eigen
post-processor moeten bouwen, en **elke misser is een runtime-fout** — precies de categorie die dit
initiatief juist probeert te verkleinen.

### Route 2: source-level rename met JDT + PDE — technisch kansrijk, alsnog afgewezen

Martijns idee was refactoring-ondersteuning. Correctie op de tooling: dat zit in **JDT + PDE in de
Eclipse IDE** (die hij al heeft), niet in de Java *language server* — `jdt.ls` doet rename, maar zonder
de PDE-participanten en zonder dezelfde non-Java-fidelity. JDT's "Rename Package" kán wél:

- *"update fully qualified names in non-Java text files"* met bestandsfilter (`*.xml`, `*.properties`)
  → pakt die 346 en 95;
- PDE-participanten werken `MANIFEST.MF` en `plugin.xml` bij (`Export-Package`, `Bundle-Activator`).

Toch afgewezen, en het beslissende argument is **niet moeite maar herkomst**:

1. Er staat dan **~231k regels EPL-code van Red Hat** onder `nl.topicus.*`. Dat leest als ons werk.
   EPL staat herdistributie en wijziging toe, maar herkomst versluieren is het tegendeel van wat onze
   eigen disclaimer ("unofficial fork of JBoss AS Tools") zegt. De packages zijn geen branding maar een
   **herkomstmarkering**, en die hoort te blijven staan.
2. We verliezen het vermogen om tegen upstream te **diffen**. Dat is een echt bezit: daarmee is
   aangetoond dat onze `as.core` letterlijk stock is plus twee regels, en dat Robs cherry-pick
   byte-identiek was aan de onze. Na een package-rename verschilt elk bestand en is dat bewijs weg.
3. Het levert niets op voor coëxistentie (dat is BSN-niveau, §3) en niets zichtbaars voor gebruikers
   (§5) — alleen stacktraces.

Als dit ooit heropend wordt: pas ná de runtime-verify, zodat er een werkend product is om tegen te
vergelijken.

## 5. Migratie-wizard voor de extension-ids — AFGEWEZEN

Vraag was of een migratie-wizard het behoud van server-type-ids overbodig maakt. Technisch kan het: een
`org.eclipse.ui.startup`-extensie die bij eerste start via de **WTP-API** de bestaande servers en
runtimes omzet (mét backup), in plaats van XML poken terwijl Eclipse loopt. Netter dan een custom
p2-touchpoint en gewoon testbaar.

Maar hij lost iets op dat niemand ziet: **server-type-ids zijn onzichtbaar voor gebruikers.** Wat in de
New Server-wizard staat is het *label*, uit `plugin.properties`:

```
jboss.version.wildfly27.name=WildFly 27+
jboss.version.wildfly27.description=WildFly Application Server 27+
jboss.version.wildfly27.runtime.name=WildFly 27+ Runtime
```

Die mogen we vrij herschrijven zonder één id aan te raken en zonder migratie. De wizard zou dus kosten
en risico toevoegen voor nul zichtbaar verschil.

## 6. Wat er na B nog JBoss is — en waarom dat goed is

| Blijft JBoss | Zichtbaar waar | Waarom correct |
| --- | --- | --- |
| Java-packages (`org.jboss.ide.eclipse.as.*`) | stacktraces, `Export-Package` | herkomstmarkering van EPL-code die niet van ons is |
| extension-/server-/runtime-/launch-type-ids | nergens voor gebruikers | behoudt ieders `servers.xml` en `.launch` |

Wat de gebruiker wél ziet, is dan overal Topicus: update-site, feature-naam en -provider,
`Bundle-Vendor`, `Bundle-Name`, en de servertype-labels in de wizard.

## Openstaande beslissingen

1. **Feature-versie**: `1.0.0` (advies) of `3.10.4.v<ts>-topicus`. §2.
2. **A of B**, afhankelijk van of het `p2.inf`-conflict aantoonbaar weigert. §3.
3. Volgorde-advies: eerst het `p2.inf`-experiment + de BSN-rename scripten, daarna de runtime-verify uit
   `lean-fork.md` — die valideert dan meteen de nieuwe coördinaten.
