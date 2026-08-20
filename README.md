# Topicus Server Tools for WildFly

Unofficial fork of the JBoss Tools WildFly/EAP server adapter for Eclipse. Keeps "start, stop, deploy
and debug a local WildFly from the IDE" working on current Eclipse releases, in a slimmed-down form.

Not affiliated with or endorsed by Red Hat. EPL-1.0, same as upstream.

## Why this exists

Red Hat stopped maintaining JBoss Tools (last real release 4.29.1.Final, June 2024). Eclipse 2026-06
removed a JDT-internal NLS field the adapter's `JavaMainTabClone` reached into, so opening a WildFly
server's launch configuration threw `NoSuchFieldError` and the dialog died. There is no community fork
to adopt, and the modern Red Hat path (RSP + VS Code) is a big move for something we use as a
start/stop/debug button.

Upstream took the one-line fix as a cherry-pick and a zip
([jbosstools-server#805](https://github.com/jbosstools/jbosstools-server/issues/805),
[PR #806](https://github.com/jbosstools/jbosstools-server/pull/806)), but has nowhere left to deploy.
So we build it ourselves.

## Status

Source builds clean against Eclipse 4.40 (2026-06): 16 bundles, no errors, no warnings. There is not
yet an installable feature or p2 site from this build, and it has not been runtime-verified.

The stopgap patch feature for Eclipse 2026-06 is live and in daily use at
`https://topicusonderwijs.github.io/jbosstools-server/updates/latest/`.

## Building

```
mvn -Dno-target-platform \
    -DjbossTychoPluginsVersion=4.0.7 \
    -DskipBaselineComparison=true \
    -Dlegacy.orbit.mirror.url=<url> \
    -DskipTests clean verify
```

`-Dno-target-platform` disables the parent pom's Maven-artifact target platform so Tycho resolves
against the p2 repositories in `pom.xml` instead: Eclipse 2026-06, Orbit 4.40 and jbosstools-base.

Three things need arranging up front:

- The JBoss Tools parent pom (`org.jboss.tools:parent:4.30.0.Final-SNAPSHOT`) has to be in your local
  repository. Corporate Maven mirrors tend to intercept `jboss-public-repository-group`, so install it
  by hand. It should be vendored here.
- `repository-utils` 4.0.5-SNAPSHOT from the parent pom is unreachable; 4.0.7 is a release and works.
- Orbit 4.40 dropped `org.apache.commons.exec` entirely and renamed `org.apache.commons.io` to
  `org.apache.commons.commons-io`, while the manifests still require the legacy names. Point
  `legacy.orbit.mirror.url` at a small p2 repository holding those two bundles.

## Provenance

Full upstream git history is preserved. To diff against upstream:

```
git remote add upstream https://github.com/jbosstools/jbosstools-server.git
git fetch upstream
git diff upstream/main
```

Bundle symbolic names and server/runtime type ids stay in the `org.jboss.*` namespace on purpose. The
ids are written into every workspace's `servers.xml`, and the Java packages mark ~231k lines of EPL
code that is not ours.

## Docs

- [`docs/lean-fork.md`](docs/lean-fork.md) - what the slimmed-down set contains and why, the fragility
  measurement, and the build against 4.40
- [`docs/features-inventaris.md`](docs/features-inventaris.md) - all 51 JBoss Tools features with a
  verdict each; also covers Quarkus Tools
- [`docs/coordinaten-en-branding.md`](docs/coordinaten-en-branding.md) - naming, versioning and bundle
  coordinates
- [`docs/installatie-recepten.md`](docs/installatie-recepten.md) - the two migration paths
