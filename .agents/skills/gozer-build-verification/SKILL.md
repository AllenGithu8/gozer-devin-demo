---
name: gozer-build-verification
description: How to build, test, and verify the Gozer X12 parser library (headless Java, Maven + takari-lifecycle + JaCoCo), including bytecode-level and API-surface regression checks.
---

# Gozer build & verification

Gozer is a headless Java X12 parser library: no UI, no server. "End-to-end" verification means
the Maven build/test path plus bytecode and API-surface checks — never a browser, so do not record.

## Toolchain
- Default `java` on PATH may not be the version the build targets. Set JAVA_HOME explicitly:
  `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 mvn -B clean test`
- Maven 3.6.3 + JDK 21 works. Build takes ~15s; full `clean test` plus a master-baseline run is <1 min.

## Commands
- Tests: `mvn -B clean test` → expect `Tests run: 412, Failures: 0, Errors: 0, Skipped: 0` (50 test classes).
- Jar: `mvn -B package -Dmaven.test.skip=true` → `target/gozer-<version>.jar` (93 classes).
- Lint: `mvn checkstyle:check` — non-fatal, ~157 pre-existing javadoc violations.

## Verification recipes
- Don't trust the console summary alone: parse `target/surefire-reports/TEST-*.xml` and sum
  `tests/failures/errors/skipped` and collect `classname#name` pairs. Diffing those pairs against a
  baseline worktree catches tests silently lost by a JUnit/Surefire upgrade.
- Baseline comparison: `git worktree add /home/ubuntu/gozer-master master` and run the same commands there.
- Bytecode level: scan every class rather than spot-checking one —
  read bytes 6:8 of each `target/classes/**/*.class` (and each `.class` inside the jar);
  Java 8 = major 52, Java 21 = major 65.
- Public API diff: `javap -cp target/classes <all fqcns>` on both worktrees and `diff` the output.
  A pure toolchain/dependency bump should produce an empty diff.
- JaCoCo: `target/jacoco.exec` must be non-empty and `target/site/jacoco/jacoco.xml` must contain
  non-zero `covered` counters (~9.2k instructions covered). If Surefire's `<argLine>` is overridden,
  it MUST keep the `@{argLine}` placeholder or the JaCoCo agent silently stops attaching and coverage
  goes to zero — check the build log for the line `argLine set to -javaagent:.../org.jacoco.agent...`.

## Known/expected build warnings (pre-existing, not regressions)
- `X12ParserException does not declare a static final serialVersionUID` (1 occurrence)
- 6 raw-type / type-safety warnings in `src/test/java/sample/parser/X12SampleTest.java`
- checkstyle violations reported but `failOnViolation=false`
- On JDK 21, Mockito's ByteBuddy agent triggers
  `WARNING: A Java agent has been loaded dynamically` unless Surefire passes
  `-XX:+EnableDynamicAgentLoading`.

## Devin Secrets Needed
None — build is fully offline-capable after `mvn dependency:go-offline`.
