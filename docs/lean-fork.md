# Topicus WildFly Tools — afslanken tot alleen de server connector

Status: **build-poort GROEN + lineage gekozen (3.10.4) — 2026-08-14. Volgende: runtime-verify**

Werkbranch: `tycho-4.40-on-4.5.1` in `workspaces/jboss-tools-fork/jbosstools-server`
(op upstream tag `jbosstools-server-4.5.1`), gepusht naar `topicusonderwijs/jbosstools-server`.
Aanleiding: Martijn + Emond willen dat de server connector blijft werken op nieuwe Eclipse-releases,
zonder de rest van de JBoss Tools-suite (JSF/EL-validators, project templates, maven-integratie, …)
die we niet gebruiken.

Vervolg op `plan.md` (root cause, patch-feature, publicatie). Dit doc gaat over **scope-afslanking en
duurzaamheid**, niet over de NLS-crash.

## Uitgangspositie — gemeten, niet geschat

Alle cijfers hieronder komen uit de echte install
(`workspaces/jboss-tools-fork/build/scratch-eclipse/Eclipse`) door OSGi-manifests te parsen en de
`Require-Bundle`/`Import-Package`-graaf te lopen, en uit de source-fork
(`workspaces/jboss-tools-server`, module `as/`, `archives/`, `jmx/`, `wtp/`).
Reproduceerbaar: zie **Meetmethode** onderaan.

| Niveau | Bundles | Omvang | Wat het kost |
| --- | --- | --- | --- |
| Nu geïnstalleerd (`org.jboss.*`) | 68 | 43,0 MB | — |
| **1.** p2f opschonen (install-level) | 40 | 22,9 MB | p2f-edit, geen build |
| **2.** Eigen self-contained feature (mirror, geen recompile) | 28 | 14,5 MB | feature + mirror + verify |
| **3.** Tycho-build uit source (manifest-edits mogelijk) | 26 | 11,1 MB | retarget + eigen build |

### Correctie op de aanname: CDI en JPA-validator zitten er niet in

`topicusonderwijs/topicusonderwijs` `eclipse/eclipse-202506.p2f` (18 IU's) installeert **geen**
`jbosstools-javaee` en **geen** `jbosstools-hibernate`. Er is dus geen CDI-tooling en geen
JPA-validator om weg te halen. Wat er wél in zit en ongebruikt is (28 bundles / 20,1 MB):

| Ongebruikt | Omvang |
| --- | --- |
| `common.projecttemplates` | 11,2 MB |
| `jst.web` + `jst.web.kb` + `jst.web.ui` (JSF/EL-validatie — dít voelt als "de validators") | 4,5 MB |
| `common.model` + `common.model.ui` (+ `.capabilities`) | 2,7 MB |
| `maven.core/ui/conversion.ui/sourcelookup.*` (achterhaald door m2e) | 0,5 MB |
| `common.el.*`, `common.validation`, `common.text.*`, `common.jdt.ui`, `common.resref.*` | ~1,0 MB |
| `openshift.egit.*`, `common.launcher.*`, `jmx.jolokia`, `jmx.local`, `archives.jdt.integration` | ~0,6 MB |

De p2f-features die hiervoor zorgen: `jst.feature`, `common.launcher.feature`, `maven.feature`,
`maven.sourcelookup.feature`, `openshift.egit.integration.feature`, `usage.feature`,
`common.jdt.feature` (verifiëren) — zie workstream 3 in `plan.md`.

## Niveau 2 — wat er zonder recompile af kan

Deze zitten wél in de adapter-feature maar zijn **leaves**: alleen genoemd in een `feature.xml`,
door geen enkele bundle via `Require-Bundle`/`Import-Package` opgevraagd. Weglaten uit een eigen
feature kan dus zonder manifest-surgery.

- `as.management.as7`, `as.management.wildfly9`, `as.management.eap61plus` — **4,5 MB**.
  Verified: `Wildfly11PlusExtendedProperties.getManagerServiceId()` → `IJBoss7ManagerService.WILDFLY_VERSION_110`,
  dus WildFly 11+ (incl. de 27+ die wij draaien) gebruikt **uitsluitend** `as.management.wf11`.
  De impls zijn OSGi Declarative Services-componenten (`OSGI-INF/*.xml`, property `as.version`),
  geselecteerd op versie — een niet-gebruikte impl weglaten is inert.
- `as.catalog` — 2,8 MB gejard (21 MB XSD's in source): XML-catalogus voor `standalone.xml`-editing.
- `as.rse.core` + `as.rse.ui` — remote deploy via RSE; wij deployen lokaal.
- `jmx.jvmmonitor.*` (core/tools/ui) — ~1 MB, hangt aan `as.jmx.integration.feature`.

**De echte winst van niveau 2 is niet de MB's** maar dat de installatie niet langer afhangt van
`download.jboss.org` (het `photon/stable/composite/4.25.0`-adres in de p2f). De patch-feature van
niveau 0 heeft die afhankelijkheid structureel wél — zie de trade-off in `plan.md`.

## Niveau 3 — wat alleen uit source kan

- **Telemetrie eruit.** `org.jboss.tools.usage` (3,2 MB, Red Hat usage reporting) is een **HARD**
  `Require-Bundle` van `as.core`, `as.ui`, `as.wtp.core`, `as.runtimes.integration` en `jmx.ui`
  (optioneel bij `archives.core` en `jmx.core`). Install-level niet te verwijderen. Gunstig: precies
  **6 java-files** raken het, allemaal via `UsageEventType` / `UsageReporter`:
  - `as/plugins/org.jboss.tools.as.runtimes.integration/.../ServerRuntimesIntegrationActivator.java`
  - `as/plugins/org.jboss.ide.eclipse.as.wtp.core/.../ASWTPToolsPlugin.java`
  - `jmx/plugins/org.jboss.tools.jmx.ui/.../MBeanServerConnectAction.java`
  - `as/plugins/org.jboss.tools.as.rsp.ui/…` (3 files — bundle installeren we niet)
- `org.jboss.tools.stacks.core` — haalt runtime-"stacks" van jboss.org; hangt alleen aan
  `as.runtimes.integration` (HARD).
- `BREE: JavaSE-1.8` → 17/21 bumpen (nu op alle `as.*`-bundles).
- Belangrijkste: **verwijderde Eclipse-API komt compile-time boven** in plaats van als runtime-crash
  bij de eerste gebruiker.

## Blijft het werken? — de fragiliteit is gemeten

In de te behouden plugins staan **184 imports van Eclipse-interne API**. Die splitsen scherp:

| Component | Imports | Volatiliteit |
| --- | --- | --- |
| `org.eclipse.wst.server.*.internal` | 88 | laag — WTP is bevroren (`jst.server_ui` = build jan 2024) |
| `org.eclipse.wst.common.*.internal` | 39 | laag |
| `org.eclipse.jst.*` internal | 14 | laag |
| **`org.eclipse.jdt.internal.*`** | **18** | **hoog — hier brak het** |
| `org.eclipse.debug/ui/core/pde/jface.internal` | ~20 | hoog |

Conclusie: ~150 van de 184 leunen op bevroren WTP-internals — dát is waarom een EOL-adapter uit 2023
nog draait. De ~33 volatiele zitten in JDT/Platform, en bijna alles daarvan in **`as.ui` (64 van de
184)**, concreet in `JavaMainTabClone` — een kopie van JDT's interne launch-tab. `LauncherMessages`
(3 refs) was de eerste die brak. Overige risicoposten in diezelfde hoek: `SharedJavaMainTab`,
`MainMethodSearchEngine`, `DebugTypeSelectionDialog`, `JREsPreferencePage`,
`ExecutionEnvironmentsPreferencePage`, `AddVMInstallWizard`, `JDIDebugUIPlugin`, `SWTFactory`,
`JavaPluginImages`, `HTML2TextReader`, `StringVariableManager`.

Per-plugin (behoudset):

| Plugin | Internal imports |
| --- | --- |
| `as.wtp.core` | 71 |
| `as.ui` | 64 |
| `as.wtp.ui` | 24 |
| `as.core` | 18 |
| `classpath.ui` / `classpath.core` / `runtimes.integration` | 5 / 1 / 1 |
| `management.core`, `management.wf11`, `dmr` | 0 |

**Betekenis voor onderhoud:** afslanken verkleint de oppervlakte flink, maar haalt de kern niet weg.
De structurele kwetsbaarheid is één klasse in één bundle, en die beweegt mee met JDT. Dat is
te dragen — het is een bekende, benoemde plek, geen diffuus risico.

## Technische blokkers — nagelopen

1. **Parent pom is nog bootstrapbaar.** `org.jboss.tools:parent:4.30.0.Final-SNAPSHOT` resolvet nog
   (`4.30.0.Final-20240612.152428-5`, lastUpdated 2024-06-12) via
   `repository.jboss.org/nexus/content/groups/public` (301 → `/nexus/repository/public`).
   **Actie: vendoren in de fork** — het is een SNAPSHOT op infra die gaat verdwijnen.
2. **Target platform is by design verwisselbaar.** Het `target-platform`-profiel in de parent pom
   activeert op `!no-target-platform` en resolvet een `.target` als Maven-artifact
   (`${tpc.groupId}:${tpc.group}-${tpc.targetKind}:${tpc.version}`, nu `4.29.0.Final-SNAPSHOT`).
   Met `-Dno-target-platform` + een eigen `.target` richt je de build op
   `https://download.eclipse.org/releases/2026-06`. Geen hack; dit is de sleutel-enabler.
   Tycho-versie is `4.0.4`.
3. **12 van de 28 bundles komen uit een ánder repo** (`jbosstools-base`, niet `jbosstools-server`):
   `tools.common`, `common.core`, `common.jdt`, `common.jdt.debug`, `common.jdt.debug.ui`,
   `foundation.checkup`, `foundation.core`, `foundation.ui`, `runtime.core`, `runtime.ui`,
   `stacks.core`, `usage`. Voor volledig eigenaarschap: binaries mirroren **of** dat repo ook forken.
   **Dit is het echte scope-besluit** — niet de rebranding.
4. De fork bevat 35 plugins over `as/` (21), `archives/` (4), `jmx/` (8), `wtp/` (2);
   ~231k regels java in `as+archives+jmx`. De behoudset is ~10 plugins.

## Besluit

1. **Niveau 1 nu** — p2f opschonen. Grootste ergernis (JSF/EL-validators, project templates) weg voor
   nul risico en zonder build.
2. ~~**Daarna de build-poort**~~ → **GEDAAN 2026-08-14, GROEN.** Zie § "De build-poort" hieronder:
   16 bundles compileren schoon tegen Eclipse 4.40, 0 errors/warnings, en bewezen dát het 4.40 is.
   Uitkomst = het "compileert schoon"-scenario, dus **niveau 3 is reëel**.
3. **Volgende horde is de runtime-verify**, niet de compiler: feature + p2-site van de afgeslankte set
   bouwen, via p2 director in een kopie installeren, WildFly starten + deployen. De weggelaten
   `management.*`/`jmx.integration`/`as.catalog` zijn DS/extension-point-lookups die compile-time
   onzichtbaar zijn.
4. **Nog steeds niet doen**: `jbosstools-base` forken en de rebranding/naamgeving uitwerken (verpakking).
   Het echte onderhoudswerk blijkt **bundle-herkomst**: Orbit-renames, verdwenen RSE, `jbosstools-base`.

Naamgeving/branding en licentie liggen al vast in `plan.md` (EPL-1.0, `org.jboss.*`-namespaces
behouden, eigen feature-id, `-topicus`-qualifier, geen JBoss/Red Hat-branding).

## De build-poort — GROEN (2026-08-14)

Eerst gedaan op de 3.10.3-lijn (`tycho-eclipse-4.40`, `273d55d`), daarna gerebased op Robs 3.10.4-lijn
→ **`tycho-4.40-on-4.5.1`** (`74335ce` retarget, `3d7be54` parent-refs, `0778126` connector 2.1).
Beide lijnen bouwden groen; zie § Lineage-besluit voor waarom 3.10.4.

```
mvn -Dno-target-platform -DjbossTychoPluginsVersion=4.0.7 \
    -DskipBaselineComparison=true -Dlegacy.orbit.mirror.url=<url> \
    -DskipTests clean verify
```

**Resultaat: BUILD SUCCESS — 16 bundles, 0 compile-errors, 0 warnings.** Inclusief de zware:
`as.core` (938 KB jar), `as.ui` (572 KB), `as.wtp.core` (354 KB), `as.wtp.ui`, `classpath.core`
(2,9 MB), `runtimes.integration`, `management.wf11` (3,4 MB), `jmx.core`/`jmx.ui`, `archives.*`.

**Dat het écht tegen 4.40 bouwt, is bewezen, niet aangenomen**: de NLS-fix teruggedraaid naar de
upstream-referentie → build faalt met
`JavaMainTabClone.java:[107] JavaMainTab_St_op_in_main_1 cannot be resolved or is not a field`.
Deze build had de 2026-06-breuk dus **compile-time** gepakt, vóórdat een gebruiker erop stuitte.
Daarna fix terug, build weer schoon.

### Wat er onderweg geregeld moest worden

1. **Parent pom** — de Topicus-mirror (`topicus-repo`, `mirrorOf: !jakarta-releases-local,*`) onderschept
   ook `jboss-public-repository-group`, dus `org.jboss.tools:parent:4.30.0.Final-SNAPSHOT` is niet te
   halen. Handmatig `install:install-file` in de lokale repo. **Bevestigt de aanbeveling: vendoren.**
2. **`repository-utils`** — `4.0.5-SNAPSHOT` (uit de parent pom) is onbereikbaar; **`4.0.7` is een
   release** en werkt. Overriden met `-DjbossTychoPluginsVersion=4.0.7`.
3. **Baseline-comparator** — `tycho-p2-extras:compare-version-with-baselines` faalt op "Only qualifier
   changed"; dat is upstream *release-policy*, niet van toepassing op onze `-topicus`-qualifiers.
   Uit met `-DskipBaselineComparison=true`.
4. **Orbit-renames — nieuwe, concrete forward-compat-breuk.** Exact twee legacy-BSN's die onze
   manifests via `Require-Bundle` eisen bestaan niet meer in Orbit 4.40 / SimRel 2026-06:
   - `org.apache.commons.exec` — **helemaal verdwenen** (geen vervanger onder enige naam)
   - `org.apache.commons.io` — **omgedoopt** naar `org.apache.commons.commons-io`

   `org.apache.httpcomponents.httpclient`/`httpcore` en `org.apache.ant` bestaan nog wél.
   Overbrugd met een eigen mini-p2-repo (`FeaturesAndBundlesPublisher` over de twee jars uit de live
   install — Apache-2.0, herdistribueerbaar). **Productiewerk:** manifest bijwerken naar
   `commons-io`'s nieuwe BSN, en `commons-exec` structureel mirroren op onze eigen p2-site.
5. **`as.rse.core` / `as.rse.ui` zijn niet meer te bouwen** — `org.eclipse.rse.*` is uit SimRel 2026-06
   verdwenen (Target Management gearchiveerd). Deze twee waren "veilig te droppen"; ze blijken
   **verplicht** te droppen. Voor ons kosteloos (we deployen lokaal).

### Wat de poort niet dekt

- **Runtime is niet getest.** Compileren ≠ werken. De DS-lookups en extension points (weggelaten
  `management.*`, `jmx.integration`, `as.catalog`) breken niet compile-time. Volgende stap = feature +
  p2-site bouwen, met p2 director in een kopie installeren, en een WildFly starten/deployen —
  hetzelfde (a)+(b)-verify-patroon dat de patch-feature al doorstond (zie `plan.md` § State).
- Tests/itests zijn niet gebouwd (vragen `reddeer`, niet in dit target platform).
- `BREE: JavaSE-1.8` staat nog overal; niet aangeraakt (bouwt prima op JDK 21 + Tycho 4.0.4/ECJ 3.35).

### Bijgestelde conclusie

Niveau 3 is **reëel**: de code zelf is gezond tegen 4.40 en het onderhoudswerk zit niet in Java maar
in **bundle-herkomst** (Orbit-renames, `jbosstools-base`, verdwenen RSE). Dat is beheerswerk, geen
port. De volgende horde is dus niet de compiler maar de **runtime-verify** van de afgeslankte set.

## Lineage-besluit: 3.10.4 (2026-08-14)

Upstream is op **3 augustus 2026** alsnog bewogen, tijdens de vakantie — maar niet zoals het lijkt.
Rob Stryker heeft **niet gemerged en niet naar `main` gepusht** (`main` staat nog op `8a3731b`,
juni 2024). Wat hij deed:

1. onze fix **cherry-picked** → `6c07f5a`, met **ons auteurschap intact** (author `Martijn Dashorst`,
   committer `Rob Stryker`), code byte-identiek aan de onze — en zonder `Signed-off-by`, want via een
   tag komt de DCO-bot er niet aan te pas;
2. alles opgeversied naar **3.10.4** (`f82cfcb`, `08d324f`);
3. tag **`jbosstools-server-4.5.1`** gezet — *de enige plek waar dit bestaat*;
4. een gebouwde site als release-asset gepubliceerd: `server.site-4.5.1-SNAPSHOT.zip`, 25 MB.

Zijn eerdere comment (21 jul) legt de reden uit: hij mag nergens meer naartoe deployen, het project is
organisatorisch onbeheerd. PR #806 staat nog steeds open.

**Besluit: we rebasen op de 3.10.4-lijn.** Werkbranch **`tycho-4.40-on-4.5.1`**; de 3.10.3-branch
`tycho-eclipse-4.40` is verwijderd.

Redenen:

- **Versie-ordening, en dat is de doorslag.** Onze bundles worden `3.10.4.v<ts>-topicus`, boven het
  hoogste dat ergens bestaat. Bleven we op 3.10.3, dan staat onze `3.10.3.v2026…-topicus` *onder*
  Robs `3.10.4.*` en wint zijn build bij elke p2-resolutie die beide ziet — terwijl die geen lean set,
  geen connector 2.1 en geen gehoste site heeft. `plan.md` voorspelde dit exact ("een echte upstream
  `3.10.4.*` wint automatisch"); dat was prima toen 3.10.4 niet bestond, nu bestaat het.
- **Kosten ≈ nul, en al betaald.** Rebase schoon; enige 3.10.4-specifieke werk was drie parent-refs
  (zie hieronder). Al het overige fixwerk (parent pom vendoren, Orbit-renames, RSE eruit) is identiek
  op beide lijnen.
- **Eerlijke herkomst.** Historie leest als: Martijns fix → Robs cherry-pick → onze retarget.

Tegenargument dat niet weegt: "de live patch-feature blijft geldig op 3.10.3". De lean fork is een
*vervangende* levering met eigen feature-id, dus die migratie komt er in beide gevallen.

### Robs tag is niet te bouwen (upstream-bug)

`08d324f` bumpte root pom + `site/pom.xml` naar `4.5.1-SNAPSHOT`, maar `archives/`, `as/`, `jmx/` en
`wtp/` verwijzen nog naar parent `org.jboss.tools:server.all:4.5.0-SNAPSHOT`. Een verse clone van de
tag faalt vóór er iets compileert — zijn release is dus gebouwd vóór de root-pom-bump en de tag
reproduceert die niet. Gefixt op onze branch (`3d7be54`); **nog te melden aan Rob** (één regel per pom).

### Twee correcties op de eerdere analyse

- **Rob mist onze connector-fix niet.** Eerdere bewering ("zijn `as.core` staat op 1.6") kwam uit een
  grep op de verkeerde declaratie (`moduleType` i.p.v. het `<facet>`-blok) die één van ~36 voorkomens
  ophaalde. Zijn `as.core/plugin.xml` is op dit punt **identiek aan de onze**.
- **`jst.connector` 2.1 bestond nergens als source-commit** — in geen enkele branch of tag. Het leefde
  uitsluitend als een op regelnummer gepinde edit in `patch-feature/build.sh`
  (`… if $. == 3244`), tegen de uitgepakte jar. Die no-opt stil zodra het bestand één regel opschuift,
  en shipt dan een ongepatchte `as.core` zonder dat iets faalt. Nu een echte source-commit
  (`0778126`), geanchord op het WildFly 27.0 `<supported>`-blok. `build.sh` blijft bestaan omdat het
  exact reproduceert wat er nú live staat, maar de gepinde perl is vervangen door een anchored
  substitutie **plus harde assertie** — geverifieerd bit-identiek aan de gepubliceerde jar.

## Hoe Martijn en Sven de adapter écht gebruiken (2026-08-14) — en wat dat betekent

Vastgesteld in gesprek, want dit stond nergens en het herijkt de scope:

- **Bouwmechanisme is Maven via m2e.** Er wordt gecompileerd tegen de Maven-artifacts voor
  JPA/CDI/…, niet tegen Eclipse' JEE-tooling. Er is nooit een server-runtime-classpath-container in
  het spel.
- **De adapter is een launcher + debugger.** WildFly wordt zelf gestart met eigen deployments;
  **hotswap** wel, **hot-redeploy niet** (loopt snel op OOM/perm). Hotswap is JVM-niveau en staat
  volledig buiten de adapter.
- Let op: `eduarte/AGENTS.md` beschrijft EAR-kopiëren naar `standalone/deployments/` — dat is een
  **agent**-instructie, geen beschrijving van de menselijke workflow. Niet als bron hiervoor gebruiken.

### Gevolg voor de facet-matrix — bijgesteld

Eerste lezing was "de matrix wordt nooit geraadpleegd, dus cosmetisch". **Dat was te sterk.** Martijn
meldt in het verleden veel last te hebben gehad van "een facet dat niet aan stond", en dat is bewijs
dat facets wél meedoen. Twee verschillende mechanismen kunnen daaraan ten grondslag liggen:

1. **m2e-wtp maakt het facet niet aan** (packaging/config) — staat los van de adapter. Gemeten:
   eduarte heeft **13 war/ear-modules** en m2e-wtp zit in de p2f, dus facets wórden bij import
   aangemaakt, ook zonder dat iemand bewust JEE-tooling gebruikt.
2. **een facetversie wordt geblokkeerd omdat de targeted runtime hem niet ondersteunt** — dát is onze
   `<supported>`-matrix.

Welke van de twee het was, is niet uit de repo te halen: eduarte gitignoret `.settings`, `.project` en
`.classpath` (regels 6/16/17), en er is nul facet-config gecommit. Facets én targeted runtimes zijn
per-developer. Te checken in één bestand in de eigen workspace:
`<workspace>/dev-ear/.settings/org.eclipse.wst.common.project.facet.core.xml` → staat daar een
`<runtime name="WildFly 27+…"/>`, dan is mechanisme 2 in het spel.

**Daarom niet geparkeerd maar gefixt:** de Java-cap (zie hieronder). Bij mechanisme 2 is die een actieve
landmijn.

### Gemeten facet-matrix: WTP 2026-06 vs de adapter (WildFly 27+)

| Facet | WTP 2026-06 definieert | Adapter declareerde | EE11 nodig | |
| --- | --- | --- | --- | --- |
| `java` (alias `jst.java`) | 1.3 … **26** | … **17** | 21+ | **gat → gefixt (`e9cae8d`)** |
| `jst.web` | … 6.1 | 5.0, 6.0, 6.1 | 6.1 | ok |
| `jst.webfragment` | … 6.1 | 4.0 … 6.1 | 6.1 | ok |
| `jst.ejb` | … 4.0 | … 4.0 | 4.0 | ok |
| `jst.connector` | … 2.1 | … 1.7 | 2.1 | **gat → gefixt (`0778126`)** |
| `jst.ear` | … **10.0** | … 10.0 | 11.0 | **gat in WTP zelf, niet in de adapter** |
| `jst.appclient` | … **10.0** | … 10.0 | 11.0 | **gat in WTP zelf** |

- `jst.java` is géén dode letter: `org.eclipse.jst.common.project.facet.core` declareert
  `<facet-alias facet="java" alias="jst.java"/>`.
- De cap-op-17 was intern inconsistent: `Wildfly11PlusExtendedProperties.getMaximumExecutionEnvironment()`
  geeft `null` (bewust geen maximum-JVM) en het runtime-component is open-ended "27+"
  (`ServerBeanTypeWildfly10Plus.isMyResponsibility()`: de nieuwste gedeclareerde claimt alles nieuwer).
  De facetlijst was de enige plek die tóch capte. Nu tot 26 = WTP's plafond, niet tot de huidige LTS —
  cappen is juist wat dit veroorzaakte.
- `jst.ear`/`jst.appclient` 11.0 bestaan **niet** in Eclipse 2026-06 (gemeten: WTP stopt bij 10.0).
  Daar kan de adapter niets aan doen; een EE11-EAR blijft in Eclipse als 10.0 gedeclareerd. Dat EE11's
  applicatiespec 11.0 is, is specificatiekennis; dat WTP bij 10.0 stopt is gemeten.

### Het "Real goal" in `plan.md` is bevestigd — met een precedent

Tussenconclusie in dit gesprek was dat de matrix "cosmetisch" zou zijn (Maven/m2e-workflow, geen
JEE-tooling). **Die is tweemaal bijgesteld en uiteindelijk weerlegd**, door twee dingen die Martijn
aandroeg:

1. hij heeft in het verleden veel last gehad van "een facet dat niet aan stond";
2. **hij heeft specifiek de JBoss-Tools *dev-builds* p2-repository moeten pakken om een nieuwere
   adapter te krijgen zodat hij war 6 / ear 6 kón gebruiken.**

Punt 2 is beslissend: als een nieuwere adapter-build facetversies ontsluit, dan wordt de
`<supported>`-matrix bij hem geraadpleegd, en staat er dus wél een targeted runtime op minstens één
project. De matrix is geen decoratie maar een poort waar hij al eens tegenaan is gelopen.

Gemeten bewijs voor datzelfde verhaal: de org-`p2f` pint `org.jboss.ide.eclipse.as.feature`
**`3.9.500.v20220706-1609`** uit `photon/stable/composite/4.25.0`, terwijl de werkende install
**`3.10.3.v20230714-1629`** heeft — een 4.30-era build die met de hand buiten de p2f om is
geïnstalleerd. Dat is precies het patroon "ga zelf de nightly zoeken".

**Gevolg:** `plan.md`'s *real goal* ("own the fork so we can extend the WTP facet/runtime matrix as
Jakarta EE evolves") klopt. Nuance: de matrix bleek al bijna compleet — de EE11-modulefacets waren
gedekt, en de twee echte gaten (java-cap, connector 2.1) zijn elk één regel en nu gefixt. Het is dus
periodiek één-regel-onderhoud, geen programma. En het extra argument voor een eigen **gehoste** site is
hiermee hard: de org krijgt een onderhouden, geversioneerde bron in plaats van hand-geïnstalleerde
dev-builds.

Daarnaast, even sterk en onafhankelijk: **de launcher en debugger overeind houden bij Eclipse-upgrades.**
Dat is wat brak (`JavaMainTabClone` sloopte de launch-config-editor) en waar de fragiliteit zit — 33
van de 184 internal-API-imports zitten in het volatiele JDT/Platform-deel, vrijwel alle in `as.ui`,
dus in de launch-config-hoek.

### Gevolg voor de runtime-verify

Facet-assertie degradeert van kern naar bijzaak. De vier die overblijven, in volgorde van belang:

1. **`JavaMainTabClone` construeert** — de launch-config-editor bouwt op zonder `NoSuchFieldError`.
   Dé regressietest, en de enige die bij élke Eclipse-upgrade terugkomt.
2. **Servertype + runtimetype geregistreerd**, geen ongeresolveerde bundles in de lean set.
3. **DS-lookup naar `wf11`** met `as7`/`wildfly9`/`eap61plus` afwezig = start/stop/shutdown-detectie.
4. **`ServerBeanLoader` op de geprovisionde WildFly 41** — zie de detectie-voorspelling hieronder.

### WildFly voor tier 2 staat klaar — plus een voorspelling om te weerleggen

`workspaces/jboss-tools-fork/eduarte` = worktree op `origin/main` (`b4868fa8c35`, branch
`jboss-verify-wildfly`), geprovisioneerd met `./mvnw -pl dev-wildfly -Pinit-wildfly wildfly:package
package` → **WildFly 41.0.0.Final** (EE10, Galleon-slim), 1,0 GB, startbaar
(`bin/standalone.sh` + `standalone.xml`). Versie-mapping is goed: 41 → `410`, en omdat `WILDFLY_270`
de hoogste gedeclareerde is claimt "WildFly 27+" hem.

**Voorspelling (code + bestandssysteem gemeten, NIET uitgevoerd):** auto-detectie van deze server
faalt. `ServerBeanTypeWildfly10PlusCondition.getFullVersion()` leest `JBoss-Product-Release-Version`
uit manifest-*bestanden* in `modules/system/layers/base/org/jboss/as/product/main/dir/META-INF/`.
Die map bestaat niet in een Galleon-server; de waarde zit ín
`wildfly-feature-pack-product-conf-41.0.0.Final.jar` (bevat wél
`JBoss-Product-Release-Version: 41.0.0.Final`). `getFilesForModule` gebruikt een gewone `FileFilter`
en `getManifestProperty` leest het bestand als tekst — nergens jar-ondersteuning. Dus `null`.
Mogelijk raakt dit alleen de runtime-*detectie* (de zoek-wizard), niet een handmatig aangewezen
runtime. Assertie 4 beslecht dit.

## Herkomst van het spoor + wat de p2f écht mist (2026-08-14)

Uit de Slack-thread van **16/17 sep 2025** (JBoss Tools EOL-aankondiging) en aanvullende berichten:

- **Emonds eigen formulering van zijn behoefte:** *"het enige dat ik gebruik is de connector om te
  deployen op wildfly"* — dus **WTP-managed deploy**, wat een targeted runtime impliceert en de
  `<supported>`-matrix wél laat meedoen. Martijn compileert daarentegen tegen Maven-artifacts en
  gebruikt de server als launcher + hotswap. **Twee verschillende workflows in hetzelfde team** — dat
  is waarom de "is de facet-matrix relevant"-vraag in dit gesprek twee keer omklapte: cosmetisch voor
  Martijn, dragend voor Emond. Behandel de matrix dus als dragend.
- **Emonds "stap 1":** *"oude zooi strippen en de builds up to date brengen, zodat het fatsoenlijk te
  bouwen is met een java 21 ofzo"*. Dat is precies wat op 2026-08-14 is opgeleverd (getrimde reactor +
  retarget naar 4.40, groen op JDK 21).
- **Martijns bouwpoging van sep 2025 liep vast**, en dat is het sterkste argument voor "fork
  `jbosstools-base` NIET": hij had **6 repo's** nodig (`magicfile4j`, `jbosstools-base`,
  `jbosstools-build`, `jbosstools-maven-plugins`, `jbosstools-server`, `jbosstools-target-platforms`)
  en strandde op `magicfile4j:1.0-SNAPSHOT` (ontbrekend, én `source/target 6 no longer supported`) en
  `stacks.core:1.4.300-SNAPSHOT`. De build van 2026-08-14 had **1 repo** nodig — door `jbosstools-base`
  als *binaries* van de p2-site te consumeren, de parent pom te vendoren en `repository-utils` **4.0.7**
  (release) te gebruiken i.p.v. de onvindbare `4.0.5-SNAPSHOT`.

### De p2f is niet alleen bloated, hij is te oud gepind

| | JBoss-locatie | levert `as.feature` |
| --- | --- | --- |
| `eclipse-202506.p2f` (huidig) | `photon/stable/composite/**4.25.0**` | `3.9.500.v20220706-1609` |
| werkende install van Martijn | *met de hand van de dev-builds gehaald* | `3.10.3.v20230714-1629` |
| **`photon/stable/composite/4.29.1`** | live, gemeten | **`3.10.3.v20230714-1629`** |

Gevolg: wie de p2f volgt krijgt `3.9.500` — mist de EE10-facets (`jst.web` 6.1 etc.) **en** is niet te
patchen met onze patch-feature, want die pint met `patch="true"` perfect-match op
`3.10.3.v20230714-1629`. De Slack-`Let op` ("die moet je dus al geïnstalleerd hebben") is daarmee een
val: de p2f geeft je die versie niet.

De oude tip "gebruik de snapshots-site" (uit 2020; staat alleen nog in `eclipse-202006.p2f` en
`eclipse-202012.p2f`, vanaf `202103` teruggedraaid naar stable) **werkt niet meer**: de composite
`photon/snapshots/updates/` heeft alleen `core/master` en `central/master` — `server/master` geeft
**404**, dus de server-adapter staat er niet op.

**Daarmee wordt niveau 1 groter dan "features weggooien".** Eén PR op
`topicusonderwijs/topicusonderwijs`, drie wijzigingen:

1. JBoss-locatie `composite/4.25.0` → **`composite/4.29.1`** + versiepins van alle JBoss-IU's mee bumpen;
2. de 7 ongebruikte JBoss-features eruit (20,1 MB, zie boven);
3. onze patch-site toevoegen (`https://topicusonderwijs.github.io/jbosstools-server/updates/latest/`).

Pas met (1) klopt de installatie-instructie uit de Slack-aankondiging voor een nieuwe collega.

> **Meet-valkuil:** p2 `content.xml` gebruikt **dubbele** quotes en splitst attributen over regels,
> terwijl `compositeContent.xml` enkele quotes gebruikt. Een regex op `id='…'` levert stil nul
> resultaten op een repo die de IU wél bevat — dat gebeurde hier en leidde eerst tot de onjuiste
> conclusie "adapter niet aanwezig". Parse met `<unit[^>]*?id="…"[^>]*?version="…"` en `re.S`, en
> controleer altijd tegen een unit-count.

## Verder snijden na de 26/28 — gemeten kandidaten (2026-08-14)

Vraag van Martijn: wat houden we precies over, en kan daar nog meer uit? Kernpunt: **nu we uit source
bouwen is een harde `Require-Bundle` geen muur meer** — wat install-level onmogelijk was, is nu een
manifest-edit plus wat code weghalen.

Gesorteerd op prijs:

| Wat eruit | Winst | Kosten |
| --- | --- | --- |
| **legacy API-jars uit `as.classpath.core`** | **~2,6 MB** | `build.properties`-edit |
| `as.doc.user` + `as.ui.mbeans` (leaves, niemand eist ze) | 92 KB, 2 bundles | nul |
| `archives.*` (Project Archives; core/ui/webtools/scanner) | 1,19 MB, 4 bundles | 4 bestanden, 5 refs |
| hele `common.*`-keten (tools.common, common.core, common.jdt, jdt.debug, jdt.debug.ui) | 630 KB, 5 bundles | 2 one-liners inlinen |
| `jmx.core` + `jmx.ui` | 283 KB, 2 bundles | 6 bestanden, 14 refs |
| `runtime.core` + `runtime.ui` + `as.runtimes.integration` + `foundation.checkup` | 407 KB, 4 bundles | 27 bestanden, ~80 refs |

**Alles doen: 28 → 11 bundles, 11,2 MB → ~6 MB.**

Drie bevindingen die dit dragen:

1. **`as.classpath.core` is voor 93% dood gewicht.** Gemeten in de gebouwde jar: 3,28 van 3,52 MB is
   `lib/j2ee-1.3`, `lib/j2ee-1.4`, `lib/javaee-5.0`, `lib/javaee-6.0` + hun `libsrc`-varianten
   (`mail.jar`, `jsf-api.jar`, `servlet-api.jar`, `hibernate-jpa-2.0-api`, `jboss-jaxb-api_2.2_spec`).
   Dat zijn classpath-containers voor **JBoss AS 4/5/6**. Eigen code + resources: 243 KB. Consistent met
   het al genomen besluit "alleen WildFly 11+" (we dropten `management.as7`/`wildfly9`/`eap61plus` al).

   **En nee, er hoeven geen EE11-API's in de plaats.** De bundle bestaat uit twee losse subsystemen:
   `jee/` (5 bestanden, 454 regels — `J2EE13`/`J2EE14`/`J2EE50ClasspathContainerInitializer`, die juist
   díe gebundelde jars consumeren; buiten `jee/` verwijst alleen `Messages.java` ernaar) en `runtime/`
   (32 bestanden, 3539 regels — `ProjectRuntimeClasspathProvider`, `LayeredProductPathProvider`,
   `ModuleSlot`), en dát pad **leest de `modules/`-map van de WildFly-install zelf**. De EE11-API's komen
   dus uit WildFly 42, niet uit onze plugin; de gebundelde jars zijn geen fallback maar een pre-Maven
   gemak. Bij deze workflow (compileren tegen Maven-artifacts) doet zelfs de runtime-container weinig.
   **Cut = `lib/` + `libsrc/` uit `build.properties` én het `jee/`-package weg**, en de "JBoss J2EE 1.3
   Libraries"-entries verdwijnen uit *Add Library*.
2. **De hele `common.*`-keten (630 KB, 5 bundles) hangt aan twee regels.** `as.core` gebruikt precies
   `ClasspathContainersHelper.applies(container, JRE_CONTAINER_ID)` en
   `JavaUtilities.getMajorMinor(JavaUtilities.getJavaVersionVMInstall(vmInstall))`. De eerste staat in
   `as/core/eap/xp/ProjectUtils.java` — **EAP Expansion Pack**-support die wij niet gebruiken, dus dat
   bestand kan vermoedelijk wég in plaats van de helper te inlinen.
3. **`archives.*` is grotendeels manifest-cruft.** Vijf bundles `Require-Bundle`-en `archives.core`,
   maar in de code die we houden staan maar 5 verwijzingen in 4 bestanden.

**Wat overblijft, blijft groot om één reden:** `as.management.wf11` = 3,45 MB, waarvan het meeste **11
meegebakken jars uit 2017** (`wildfly-controller-client 3.0.10`, `wildfly-elytron 1.1.7`, `xnio 3.5.4`,
`jboss-remoting 5.0.5`) naast 8 eigen java-bestanden. Ze worden via `maven-dependency-plugin:copy`
(phase `generate-resources`) gehaald en zijn `.gitignore`d, dus **versies bumpen is een pom-edit**. Los
van omvang is WildFly-11-era clientcode tegen WildFly 41 een latent protocol-risico.

### Alleen WildFly 42+ ondersteunen (vraag Martijn, 2026-08-14)

Aanleiding: na de JEE11-migratie is WF < 42 voor ons dood.

**Belangrijk: 27+, 37+ en 42+ maken géén verschil voor de bundle-set, en een "42+"-type aanmaken is
schadelijk.** De adapter heeft één *open-ended* type: `ServerBeanTypeWildfly10Plus.isMyResponsibility()`
laat het hoogst gedeclareerde type alles nieuwer claimen, dus WildFly 42 (→ `420`) valt onder
`WILDFLY_270`. Een nieuw type betekent een nieuw **server-type-id**, en dat staat in ieders
`servers.xml` → iedereen verliest zijn serverconfiguratie voor nul functionele winst.
**Advies: id `org.jboss.ide.eclipse.as.runtime.wildfly.270` behouden en alleen het label in
`plugin.properties` herschrijven.**

Wat het wél oplevert is toestemming om legacy te verwijderen:

| Legacy-oppervlak in `as.core` / `as.wtp.core` | Nu | Nodig |
| --- | --- | --- |
| `<runtimeType>` / `<serverType>` / `<runtime-component-version>` | 37 elk | 1 |
| `<supported>`-facetblokken (`plugin.xml` = 3252 regels) | 37 | 1 |
| `ExtendedProperties` legacy-specifiek | 27 bestanden / **1513 regels** | 8 / 863 generiek |
| `ServerBeanType*` detectieklassen | 27 | 3 (**1551 regels weg**) |
| `*DefaultLaunchArguments` | 14 / 751 regels | ~3 |

≈ **3800 regels java + ~2900 regels plugin.xml**. Geen MB's, maar wel de dode versielogica die bij elke
Eclipse-upgrade mee moet blijven compileren.

**Niet dubbeltellen:** de 2,6 MB legacy API-jars in `classpath.core` bestaan *juist* om die oude
runtime-types te bedienen. "Alleen 42+" is dus niet 2,6 MB erbovenop maar de **rechtvaardiging** ervoor.

**De dagelijks zichtbare winst:** de New Server-wizard biedt nu **37** servertypes aan (JBoss AS 3.2 t/m
EAP 8, SOA-P, JPP, EPP, EWP, GateIn). Dat wordt er één.

**⚠️ "42+" is het verkeerde getal — dat breekt WildFly 40/41.** Martijns reden voor 42 is goed (WildFly
42 is volgens Red Hats blog EE11-only, en de migratie duurt nog even), maar de `+`-werking gaat alleen
**omhoog**. Met een 42-only declaratie tegen de huidige install:

```
declared 42.0 -> condition = 420
detected 41.0.0.Final -> target = 410
WF-types met 420 <= v <= 410  ->  LEEG  ->  isMyResponsibility() = false  ->  niet gedetecteerd
```

Je declareert dus de **ondergrens** van wat je wil ondersteunen; alles daarboven komt gratis mee:

| Declareren | Dekt | Migratie |
| --- | --- | --- |
| `270` (huidig) | 27 … ∞ | geen |
| **`400`** | 40 … ∞ | nieuwe serverdefinitie voor wie < 40 zit |
| `420` | 42 … ∞ | **breekt de 40/41 die we vandaag draaien** |

Wil je een eerlijke EE11-ondergrens: **`400`**, niet `420` (main = WildFly 41, ee11-lijn = 40).

**Besluit-input 2026-08-15 (Martijn): WF 40/41-ondersteuning blijft voorlopig nodig** → `420` valt af.

**Belangrijke verfijning:** het opruimen van legacy hangt *niet* aan het typenummer. `ALL_JBOSS_SERVERS`
heeft maar vier gebruikers (de declaratie zelf, `ServerBeanTypeWildfly10Plus.isMyResponsibility`,
`ServerUtil:104`, `LatestServerUtility:42`) en die werken alle drie met een ladder van één sport:
`isMyResponsibility(270, 410)` → `{270}` → hoogste == ik → true. **Je kunt dus alle WildFly 8–24-sporten
én de AS/EAP-familie weggooien terwijl `270` blijft staan** — de ~3800 regels opruiming komt er hoe dan
ook uit.

Daarmee is `400` alleen nog een *eerlijk getal in een id die niemand ziet* (het label is vrij te
herschrijven). Advies, gekoppeld aan de coördinaten-keuze uit `coordinaten-en-branding.md`:

| | Dekt 40/41 | Legacy opruimen | Migratie |
| --- | --- | --- | --- |
| **`270` houden** (bij coördinaten-variant **B**) | ✅ | ✅ volledig | **geen** |
| **`400`** (bij variant **C**, want dan breekt alles tóch) | ✅ | ✅ volledig | iedereen nieuwe serverdefinitie |
| `420` | ❌ breekt 40/41 | — | — |

Eén keer breken of nul keer — niet ertussenin.

**Martijn is niet rouwig om nieuwe serverdefinities** ("het is ook een nieuwe server en een nieuwe
plugin"). Dat maakt `400` én variant **C** uit `coordinaten-en-branding.md` haalbaar. Advies dan: **doe
die twee in één keer**, zodat mensen één keer hun server opnieuw aanmaken. En leg vóór de omschakeling
de launch-config-instellingen vast (`-Xms4g -Xmx4g` + zes `EDUARTE_*`-env-vars — precies de config waar
in juni bijna paniek over ontstond), of lever die als **template** mee zodat "nieuwe server aanmaken"
niet "zoek zelf uit welke env-vars je nodig had" betekent.

Drie punten vóór uitvoering:

1. **Een servertype droppen breekt bestaande serverdefinities van dat type.** `WILDFLY_270` blijft, dus
   wie op "WildFly 27+" zit is veilig; wie nog een EAP 7.x / WildFly 26 / oude AS-server heeft krijgt
   "invalid server type". **Verifiëren bij Emond en Sven** — dit is het enige dat een collega raakt.
2. **Vandaag zitten we op 40/41, niet 42** (`onderwijs-parent 2026.45-ee10` → WildFly 41;
   `2026.37-ee11` → 40). Dus nergens een 42 hardcoden: houd het type open-ended, dan hoeft er bij 42, 45
   en 50 niets aan.
3. **Bonusbug**: `Wildfly11PlusExtendedProperties.getDefaultExecutionEnvironment()` geeft
   **`JavaSE-1.8`** terug, terwijl we op 21 compileren en WF42/EE11 21 eist. Nieuwe servers krijgen dus
   een Java-8-EE als default. Kleine fix, zelfde categorie als de facet-cap.

**Twee kanttekeningen.** De `common.*`-keten wegsnijden betekent Red Hat-code inlinen in `as.core` —
onder EPL toegestaan met attributie, maar het is source-divergentie, en dat is precies het argument
waarmee de package-rename is afgewezen (`coordinaten-en-branding.md` §4). Twee helpers is iets anders
dan 231k regels, maar het is niet gratis. En: elke snee is een runtime-risico via DS- en
extension-point-lookups die compile-time onzichtbaar zijn. **Dit hoort dus ná de runtime-verify van de
huidige 28**, anders is bij een storing niet te scheiden of het de afslanking of de retarget was.

## Meetmethode (reproduceerbaar)

Scripts stonden in de sessie-scratchpad (niet gecommit; ze zijn klein genoeg om te herschrijven):

- **closure** — index alle bundles in de install (parse `META-INF/MANIFEST.MF`, unfold de
  continuation-lines: `\n ` → ``), map `Export-Package` → bundle, loop dan de `feature.xml`
  `<plugin>`/`<includes>` van `org.jboss.ide.eclipse.as.feature` als roots en volg
  `Require-Bundle` + `Import-Package` (opgelost via de export-map) transitief, beperkt tot `org.jboss.*`.
- **reverse deps / optionaliteit** — voor een kandidaat-bundle: wie noemt hem in `Require-Bundle`
  (let op `;resolution:=optional`) of importeert een van zijn `Export-Package`s
  (`resolution:=optional`). Leaves = niemand ⇒ veilig uit een feature te laten.
- **fragiliteit** — `grep -rhoE "import +org\.eclipse\.[a-zA-Z0-9.]*internal[a-zA-Z0-9.]*\.[A-Za-z0-9_]+ *;"`
  over de behoudset, groeperen op owning component. Let op: in zsh splitst een unquoted `$VAR` niet
  op woorden — gebruik `set --` of een array, anders meet je stil 0.
