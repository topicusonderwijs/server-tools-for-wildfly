# JBoss Tools features: beschikbaar / nu / straks

Status: **inventaris compleet (2026-08-17)** — per feature een verdict met reden

Dit doc gaat over de features **zoals je ze in *Install New Software* selecteert**, niet over de
OSGi-bundles waaruit ze bestaan. Voor de bundle-kant zie [`lean-fork.md`](lean-fork.md); die twee lopen
niet gelijk (zie de observatie onderaan).

Bron: JBoss Tools **4.29.1.Final** stable site
(`.../static/photon/stable/updates/core/4.29.1.Final/`), namen uitgelezen uit de `feature.properties`
in de feature-jars zelf (de p2-metadata bevat alleen de onvertaalde `%featureName`-sleutel).

**51 selecteerbare features beschikbaar · 8 expliciet in onze p2f · 18 daadwerkelijk geïnstalleerd · 1 straks.**

## Uitgangspunt dat de meeste verdicts verklaart

Martijn, 2026-08-17: *"Wij hebben sinds 2004 Maven gebruikt als dependency/project manager, en
eigenlijk de Eclipse project management als een gegeven beschouwd, niet als leidend."*

Consistent met wat gemeten is: eduarte gitignoret `.settings`, `.project` en `.classpath` (regels
6/16/17) en er is nul facet-config gecommit. Eclipse-projectmetadata is dus **afgeleid**, niet leidend.
Daarmee vallen alle features weg die Eclipse-projectbeheer *leidend* maken — archetypes, project
conversion, project examples, library providers.

## Wat er nu geïnstalleerd staat (18)

`●` = expliciet in `eclipse-202506.p2f` · `○` = door p2 meegetrokken als dependency

| Feature | Nu | Straks | Reden |
| --- | --- | --- | --- |
| **JBoss AS, WildFly & EAP Server Tools** | ● | **✓ wordt ons product** | dit is waar het om gaat |
| JBoss AS… — Core Functionality | ○ | ✓ de kern | `as.core`/`as.ui`/`as.wtp.*` |
| JBoss AS… — Compression Integration | ○ | ✗ | `archives.webtools`; diepere snee |
| JBoss AS… — JMX Integration | ○ | ✗ | al uit de lean set |
| JBoss AS… — Remote Systems Integration | ○ | ✗ **moet** | RSE is uit Eclipse 2026-06 verdwenen |
| JBoss Archives Tools | ○ | ✗ | Project Archives; wij deployen via Maven/kopie |
| JBoss Archives Tools Directory Scanners | ○ | ✗ | idem |
| JBoss Tools Common | ○ | ✗ | diepere snee (`common.*`-keten) |
| **JBoss Tools JDT Extensions** | ● | ✗ | hangt aan 2 regels in `as.core` |
| **JBoss Tools Common - Launcher** | ● | ✗ | ongebruikt; zit niet eens op de 4.29.1-site |
| JMX Console | ○ | ✗ | diepere snee |
| **JBoss Tools Java Standard Tools** | ● | ✗ | de JSF/EL-validators, 4,5 MB |
| **JBoss Maven Integration** | ● | ✗ | zie hieronder |
| **JBoss Tools Maven Source Lookup** | ● | ✗ | **m2e levert dit zelf** — zie hieronder |
| **JBoss Tools EGit Integration** | ● | ✗ | OpenShift/EGit-koppeling, ongebruikt |
| JBoss Runtime Detection Core | ○ | ✗ | diepere snee |
| JBoss Stacks Tools | ○ | ✗ | al uit de lean set (haalt "stacks" van jboss.org) |
| **JBoss Tools Usage Reporting** | ● | ✗ | **Red Hat-telemetrie** |

### JBoss Maven Integration is een uitbreiding *op* m2e, geen vervanging

Gemeten extension points: `org.eclipse.m2e.core.archetypeCatalogs`,
`org.eclipse.m2e.core.projectConversionParticipants` (in `conversion.ui`),
`org.eclipse.jst.common.project.facet.core.libraryProviders` **×4**, plus facet/runtime-koppelingen en
wat preference pages en marker resolutions.

Wat het toevoegt is voor ons dood:

- de vier library providers zijn `maven-library-provider` + **`jsf11`/`jsf12`/`jsf20`**-varianten — JSF
  1.1/1.2/2.0. Niet wat een Jakarta EE 10/11-project gebruikt; m2e-wtp doet de Maven↔facet-koppeling zelf.
- de archetype-catalogus wijst naar `http://repo1.maven.org/maven2/` — **plain http**, wat Maven Central
  sinds 2020 weigert. Die is dus sowieso stuk.
- *Convert to Maven project* — bevestigd niet gebruikt; waarschijnlijk bedoeld voor Red Hat
  Studio-gebruikers die vanuit Eclipse-projecten begonnen. Wij niet, zie het uitgangspunt hierboven.

### JBoss Tools Maven Source Lookup is inmiddels dubbelop

Het haakt op `org.eclipse.debug.core.sourcePathComputers` en `.sourceContainerTypes`. **m2e levert dat
zelf**: `org.eclipse.m2e.sourcelookup` 2.1.100 en `.ui` staan al geïnstalleerd en gebruiken dezelfde
extension points. Twee concurrerende source path computers is eerder een risico dan winst — debuggen
blijft dus gewoon werken zonder de JBoss-variant.

## De 33 die we nooit installeerden

Dat was een bewuste keuze, geen omissie.

| Groep | Features |
| --- | --- |
| **CDI** | Contexts and Dependency Injection Tools · Apache Deltaspike Tools · Eclipse Jakarta Faces CDI Tools · Eclipse MicroProfile CDI Tools · JBoss Maven CDI Configurator |
| **Hibernate/JPA** | JBoss Tools Hibernate ORM Runtimes · JBoss Maven Hibernate Configurator |
| Maven-configurators | Endorsed Libraries · Packaging · Spring Boot · Project Examples |
| OpenShift/containers | JBoss OpenShift Tools · OpenShift JavaScript Tools · Red Hat CDK Support |
| Central/voorbeelden | JBoss Central · Central Community · UI Themes · Community Project Examples · Project Examples |
| Web-editors | Visual Page Editor *(deprecated)* · HTML Preview *(deprecated)* |
| Overig | **Quarkus Tools** *(zie hieronder)* · Runtime Server Protocol Server Tooling · Apache Tomcat Integration · Server LaunchBar · Fuse Data Transformation *(deprecated)* · Common Core · Common UI · Common Text editing extensions · OAuth · Verification · Foundation · Foundation Security for Linux · License |

## Quarkus Tools — zelfde ziekte, gunstiger prognose

Aanleiding: we bouwen ook Quarkus-projecten. Is die plugin net zo dood?

**De Eclipse-plugin: ja.** Feature `org.jboss.tools.quarkus.feature` staat op
`1.10.100.v20231012-1606` — **oktober 2023**. In `jbosstools/jbosstools-quarkus` is de laatste
functionele commit `2023-10-12` ("fix application.properties completion"); daarna alleen parent-pom-bumps
van de release-engineer, laatste activiteit juni 2024, 12 open issues.

**De motor eronder: nee, springlevend.** `redhat-developer/quarkus-ls` had commits op **2026-08-12**
(migratie naar lsp4j 1.0.0, Qute semantic tokens); `eclipse-lsp4mp/lsp4mp` 2026-07-31;
`eclipse-lsp4jakarta/lsp4jakarta` 2026-08-14.

Verklaring: de Eclipse-plugin is een **dunne schil** om die language servers. Feature-inhoud:
`org.eclipse.lsp4e.jdt` (generieke LSP-client), `org.eclipse.lsp4mp.jdt.core` +
`com.redhat.microprofile.jdt.quarkus` (de JDT-extensies uít de levende LS-repo's), en
`org.jboss.tools.quarkus.{core,ui,runtime,cheatsheet,lsp4e}` als lijm. Vereist
`org.eclipse.wildwebdeveloper.feature` — **die staat al in onze p2f**.

Wat het levert (gelezen uit de plugin.xml's):

| Bundle | Functionaliteit |
| --- | --- |
| `quarkus.core` | een **Quarkus launch-configuratietype** (dev mode) |
| `quarkus.ui` | launch-tabs, **nieuw-Quarkus-project-wizard**, eigen perspectief + views |
| via lsp4mp/quarkus-ls | **`application.properties` completion, validatie, hover-docs** voor Quarkus- en MicroProfile-keys |
| `quarkus.cheatsheet` | cheatsheets |

De derde regel is de dagelijkse winst. Niet aanwezig: **Qute**-templateondersteuning — die heeft
`quarkus-ls` inmiddels wel, maar de Eclipse-feature van 2023 kent 'm niet.

**Advies: apart houden van het WildFly-spoor.** Zelfde patroon, maar omdat de zware kant leeft is een
Eclipse-client dun en herbouwbaar. Het is wél een tweede fork-verplichting. Eerst goedkoop te testen:
installeer de 2023-build op Eclipse 4.40 en kijk of hij überhaupt draait — dat is dezelfde
risicoklasse als de server-adapter en het antwoord is onbekend.

## Observatie: feature-niveau ≠ bundle-niveau

**"JBoss Tools Foundation" staat níet als feature geïnstalleerd**, maar `foundation.core`,
`foundation.ui` en `foundation.checkup` zitten wél in `plugins/` — p2 heeft die als losse requirements
binnengehaald zonder de feature. Daarom is de feature-lijst het juiste niveau om keuzes op te maken en
de bundle-lijst het niveau waarop je ziet wat er echt landt.
