# spring-boot-loader startup tests

Reproduces the before/after behaviour of
[spring-projects/spring-boot#52395](https://github.com/spring-projects/spring-boot/pull/52395)
("Size the nested jar inflater buffer from the compressed size").

| Variant | Loader |
|---|---|
| `rc2` | `spring-boot-loader-4.2.0-RC2.jar` from Maven Central (**before**) |
| `pr`  | `loader/spring-boot-loader` built from your spring-boot clone (**after**) |

The sample app (`sample-app/`) is built **once** with the 4.2.0-RC2 Maven plugin. Each variant is
that same fat jar with only `org/springframework/boot/loader/**` replaced, so the application,
its dependencies and the nested-jar layout are identical.

## Setup

Requirements: JDK 25, Maven, `zip`/`unzip`.

Clone spring-boot yourself and check out the PR:

```bash
git clone https://github.com/spring-projects/spring-boot.git
cd spring-boot
git fetch origin pull/52395/head:pr-52395
git checkout pr-52395
```

The scripts build the clone **as it is**: whatever branch is checked out, including uncommitted
changes. `work/loaders/pr.txt` records the commit that was built (and whether there were local
changes). Gradle build output goes to the clone's own `build/` directories.

## Run

```bash
./run-all.sh /path/to/spring-boot          # small app: sample-app/pom.xml (default)
./run-all.sh /path/to/spring-boot big      # larger app: sample-app/pom-big.xml

# or step by step
./scripts/build-loaders.sh /path/to/spring-boot   # work/loaders/{rc2,pr}.jar
./scripts/build-apps.sh [pom-big.xml]             # work/apps/app-{rc2,pr}.jar (default pom.xml)
RUNS=20 JFR_RUNS=5 JVM_OPTS="-Xms256m -Xmx256m" \
  ./scripts/run-benchmark.sh                      # results/<timestamp>/
```

## What is measured

1. **micro** – `alloc-bench/InflaterAllocBench.java` opens every `BOOT-INF/lib/*.jar` with the
   loader's `NestedJarFile` and `readAllBytes()` every deflated `.class` entry. Allocation is
   read from `ThreadMXBean.getCurrentThreadAllocatedBytes()`, so it is **exact and
   deterministic** (no sampling). It also prints the buffer bytes predicted by the old/new rule.
2. **startup** – `RUNS` interleaved plain launches (no JFR) per variant; JVM uptime at
   `ApplicationReadyEvent`.
3. **jfr** – `JFR_RUNS` startups per variant with `jdk.ObjectAllocationSample#throttle=off`, exiting
   at `ApplicationReadyEvent`; `alloc-bench/JfrAnalyze.java` then sums sample weights for: everything, stacks containing `org.springframework.boot.loader.*`, and stacks containing
   `ZipInflaterInputStream.<init>`; plus the young GC count (GC pause times are also written to
   `jfr-summary.tsv`).

## Results (2026-11-09, Corretto 25.0.2, macOS arm64, `-Xms256m -Xmx256m`)

`rc2` = spring-boot-loader 4.2.0-RC2, `pr` = loader built from `startup-experiments` at
`68a41206a95`. JFR runs stop at `ApplicationReadyEvent`, so they measure startup only.

### In short

With the PR, the loader allocates about 23–26% less memory while reading classes than
4.2.0-RC2. Startup time doesn't change. In the big app, startup also needs one or two fewer
young GCs.

- **Inflater buffers:** the buffers the PR resizes (`ZipInflaterInputStream.<init>`) allocate
  57–60% less during startup (25.7 → 10.4 MB small app, 41.0 → 17.5 MB medium app,
  100.1 → 42.0 MB big app).
- **Loader and total:** all allocation in `org.springframework.boot.loader` is 7–9% lower, and
  total startup allocation is 5–7% lower.
- **Scaling:** the inflater saving in MB grows with the number of classes loaded (about 15 MB at
  ~9,700 classes, 23 MB at ~15,200 and 58 MB at ~32,100), while the percentage stays about the
  same.
- **Startup and GC:** median startup time is unchanged (1618 vs 1637 ms small, 2621 vs 2613 ms
  medium, 7537 vs 7509 ms big). Young GCs are the same for the small and medium apps (7 and 11).
  In the big app they drop from 20–21 to 19–20 per startup.
- **Trade-off:** only 9 of 16,052 class entries (small app), 65 of 36,359 (medium) and 234 of
  168,179 (big) now get a larger buffer, which matches what the JDK's own `ZipFile` does.

The gain is less short-lived memory churn during class loading. At ~32,000 classes on a 256 MB
heap it starts to save a GC or two, but it isn't a startup-time improvement.

### Summary: small, medium and big app

The medium app is the earlier, smaller `pom-big.xml` (in git history before this change). It
isn't in the working tree anymore, but its results are kept here to show how the saving scales.

| | Small app (rc2 → pr) | change | Medium app (rc2 → pr) | change | Big app (rc2 → pr) | change |
|---|---|---|---|---|---|---|
| nested jars / class entries | 55 / 16,052 | | 116 / 36,359 | | 440 / 168,179 | |
| classes loaded at startup | ~9,700 | | ~15,190 | | ~32,100 | |
| **micro:** bytes allocated reading all classes | 147.1 → 111.7 MB | **-24%** | 347.1 → 269.0 MB | **-23%** | 1655.1 → 1216.6 MB | **-26%** |
| **micro:** predicted inflater input buffers | 59.8 → 24.1 MB | -60% | 139.9 → 53.9 MB | -61% | 653.2 → 244.6 MB | -63% |
| **jfr:** `ZipInflaterInputStream.<init>` | 25.7 → 10.4 MB | **-60%** | 41.0 → 17.5 MB | **-57%** | 100.1 → 42.0 MB | **-58%** |
| **jfr:** stacks in `org.springframework.boot.loader` | 183.0 → 167.6 MB | -8% | 302.3 → 274.9 MB | -9% | 952.7 → 886.2 MB | -7% |
| **jfr:** total sampled | 244.6 → 229.8 MB | -6% | 386.8 → 360.2 MB | -7% | 1235.8 → 1172.8 MB | -5% |
| **jfr:** young GCs | 7 → 7 | same | 11 → 11 | same | 21 → 19 | -1 to -2 |
| **startup:** median (10 runs, no JFR) | 1618 → 1637 ms | same | 2621 → 2613 ms | same | 7537 → 7509 ms | same |

The saving in MB grows with the number of classes loaded, while the percentage stays roughly
constant. Startup time doesn't change measurably at this heap size.

### Small app (`pom.xml`, `./run-all.sh <clone>`: jdbc, security, webmvc, actuator, h2)

55 nested jars, 16,052 deflated class entries (60.6 MB uncompressed / 24.1 MB compressed),
~9,700 classes loaded at startup. Raw output: `results/20261109-114710`.

**micro (exact)**

| | rc2 | pr | change |
|---|---|---|---|
| bytes allocated reading all classes | 147.1 MB | 111.7 MB | **-35.4 MB (-24%)** |
| predicted inflater input buffers | 59.8 MB | 24.1 MB | -35.7 MB (-60%) |

Only 9 of 16,052 entries get a *larger* buffer with the PR (uncompressed > 64 KiB but
compressed <= 64 KiB: 8 KiB -> up to 64 KiB).

**jfr (avg of 5 startups)**

| | rc2 | pr | change |
|---|---|---|---|
| `ZipInflaterInputStream.<init>` | 25.7 MB | 10.4 MB | **-60%** |
| stacks in `org.springframework.boot.loader` | 183.0 MB | 167.6 MB | -8% |
| total sampled | 244.6 MB | 229.8 MB | -6% |
| young GCs | 7 | 7 | same |

**startup (10 runs, no JFR)** – median 1618 ms (rc2) vs 1637 ms (pr): no measurable difference.

### Big app (`pom-big.xml`, `./run-all.sh <clone> big`: ~70 starters)

Nearly every non-test Spring Boot starter that can coexist in one app: data stores (JPA, JDBC,
Mongo, Redis, Neo4j, Elasticsearch, Couchbase, Cassandra, LDAP), messaging (Kafka, Rabbit, Pulsar,
JMS, ActiveMQ, Artemis), Batch, Quartz, Integration, GraphQL, gRPC, WebFlux, Jersey, web services,
WebSocket, RSocket, OAuth2, Flyway, Liquibase, jOOQ, OpenTelemetry, Zipkin, Hazelcast, the template
engines and JSON libraries, plus the extras from the earlier medium app. Left out: test starters,
alternatives (Jetty, Log4j2), `security-saml2` (OpenSAML isn't on Maven Central) and R2DBC (it
disables the JDBC `DataSource`). Cassandra's auto-configuration is excluded in
`application.properties` because it connects at startup; its jars are still in the app.

338 MB fat jar, 440 nested jars, 168,179 deflated class entries (684.9 MB uncompressed /
246.9 MB compressed), ~32,100 classes loaded at startup. Raw output: `results/20261109-200915`.

**micro (exact)**

| | rc2 | pr | change |
|---|---|---|---|
| bytes allocated reading all classes | 1655.1 MB | 1216.6 MB | **-438.5 MB (-26%)** |
| predicted inflater input buffers | 653.2 MB | 244.6 MB | -408.7 MB (-63%) |

234 of 168,179 entries get a larger buffer.

**jfr (avg of 5 startups)**

| | rc2 | pr | change |
|---|---|---|---|
| `ZipInflaterInputStream.<init>` | 100.1 MB | 42.0 MB | **-58%** |
| stacks in `org.springframework.boot.loader` | 952.7 MB | 886.2 MB | -7% |
| total sampled | 1235.8 MB | 1172.8 MB | -5% |
| young GCs | 21 (20–21 per run) | 19 (19–20 per run) | -1 to -2 |
| GC pause total | 83.7 ms | 80.3 ms | -4% |

**startup (10 runs, no JFR)** – median 7537 ms (rc2) vs 7509 ms (pr): no measurable difference.
Means are 7993 vs 8438 ms, pulled up by a few slow outliers (max 12.3 s and 16.1 s).

The medium app's raw output (the earlier `pom-big.xml`) is in `results/20261109-114411`.
