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

## What we are building

A Tycho build of only the bundles needed to start, stop, deploy and debug a modern WildFly from the
IDE, published as one feature on our own p2 site. Nothing else from JBoss Tools.

The suite is large and most of it is dead weight for this purpose:

| | bundles | size |
| --- | --- | --- |
| installed today | 68 | 43.0 MB |
| what the server adapter actually needs | 26 | 11.1 MB |
| after removing dead code from source | ~11 | ~6 MB |

At feature level the same story: the JBoss Tools 4.29.1 catalogue offers 51 installable features, our
plugin list asks for 8, p2 pulls in 10 more as dependencies, and one is left when this is done. The
per-feature verdicts are in [`docs/features-inventaris.md`](docs/features-inventaris.md).

Some of what goes is not a choice. `as.rse.core` and `as.rse.ui` cannot be built against Eclipse
2026-06 at all, because the Remote System Explorer was archived and removed from the release train.
Some of it is worth naming: Red Hat's usage reporting (`org.jboss.tools.usage`, 3.2 MB) is a hard
`Require-Bundle` of five bundles, so it can only be removed from source. And 93% of
`as.classpath.core` is J2EE 1.3 through Java EE 6 API jars, classpath containers for JBoss AS 4, 5 and
6, which we do not support.

## Why build it ourselves instead of patching

There is a patch feature for Eclipse 2026-06, live and in daily use. It fixes the crash and it is not
enough:

- It is pinned to one exact upstream build (`3.10.3.v20230714-1629`) with p2's `patch="true"`. Getting
  that build is a manual hunt through nightlies.
- A patch cannot remove anything. The telemetry and the dead bundles stay.
- It fixes one field. The next Eclipse release breaks something else, and we find out when someone
  crashes.

Building from source turns that last one around. Reverting the fix on this branch fails the build with
`JavaMainTab_St_op_in_main_1 cannot be resolved`, which means the breakage that shipped to users in June
would have been a red build instead.

## Where the fragility actually is

The bundles we keep contain 184 references to Eclipse-internal API. That sounds fatal and mostly is not:
about 150 of them are on WTP internals, and WTP has barely moved in years. Roughly 33 are on JDT and
Platform internals, which do move, and nearly all of those sit in `as.ui` around the launch
configuration tab. That is exactly where June's breakage was.

So the maintenance burden is small and identifiable rather than diffuse. In practice the recurring work
is not Java at all, it is bundle provenance: Orbit 4.40 dropped `org.apache.commons.exec` and renamed
`org.apache.commons.io`, the Remote System Explorer disappeared, and 12 of the 26 bundles come from
`jbosstools-base`, which we consume as binaries rather than fork.

## Alternatives considered

- **Stay on an older Eclipse.** Works until the next upgrade you cannot avoid, and freezes the rest of
  the IDE with it.
- **Use upstream's 4.5.1 zip.** No hosted site, missing our facet fixes, and the tag it was cut from
  does not build: the root pom moved to 4.5.1-SNAPSHOT while the sub-poms still point at parent 4.5.0.
- **RSP plus VS Code**, Red Hat's own successor. A large move for something used as a start, stop and
  debug button.
- **Fork everything, including `jbosstools-base`.** Tried in September 2025 and abandoned: it needs six
  repositories and drowns in missing SNAPSHOTs and `source option 6 is no longer supported`. Consuming
  the base bundles as binaries reduced that to one repository.

## Status

Source builds clean against Eclipse 4.40 (2026-06): 16 bundles, no errors, no warnings. There is not
yet an installable feature or p2 site from this build, and it has not been runtime-verified.

The stopgap patch feature for Eclipse 2026-06 is live and in daily use at
`https://topicusonderwijs.github.io/jbosstools-server/updates/latest/`.

Work is broken down into issues, ordered in four phases in the pinned
[roadmap](https://github.com/topicusonderwijs/server-tools-for-wildfly/issues/17). Slimming down comes
after the build is verified to work, deliberately: every bundle removed is looked up through
Declarative Services or an extension point, and those break at runtime rather than at compile time.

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
