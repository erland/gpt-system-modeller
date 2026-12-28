# System Modeller

**System Modeller** är ett LLM-baserat stöd för att bygga, förvalta, analysera och presentera en spårbar modell av hur ett system fungerar och är uppbyggt.

Målet är **systemförståelse före maximal implementationsdetalj**. Den kanoniska systemmodellen lagras i YAML och är sanningskälla för arkitekturvyer, analyser, rapporter och exporter.

## Status

Plan A (MVP), Plan B (runtime-robusthet och rapportering) och Plan C (multi-runtime distributions) är implementerade. Byggbasen är migrerad till GPT Byggaren **1.7.1** med sex aktiva runtime-mål. Föreslagen projekt-release är **v1.7.0**. Den historiska utvecklingsversionen i `VERSION` behålls för äldre regressioner; release-taggen styr paketets version.

- Chat ZIP
- Claude Project
- Claude Skills
- Claude Plugin (startkommando `/system-modeller:start`)
- OpenCode
- OpenAI Plugin

Custom GPT är historiskt och ingår inte i den aktuella leveransen. Full modellmutation kräver verifierad Python-validering och skrivbar, beständig arbetsyta. System Modellers separata Engine ZIP finns som reservväg när installerade resurser inte kan exekveras.

Se [projektstatus](project-status.yaml), [projektkontrakt](gpt-project.yaml) och [migrationsplan](docs/development-plan.md).

## Grundprinciper

- **YAML är canonical source of truth** för systemmodellen.
- **Modell och vy separeras**; diagram och rapporter härleds från modellen.
- **Runtime-distribution och systemprojekt separeras**; System Modeller är verktyget, systemprojektet innehåller modellen av ett konkret system.
- **Stabila ID:n** bevarar modellobjektens identitet över tid.
- **Evidens, origin och osäkerhet** ska vara explicita och spårbara.
- **Systemförståelse prioriteras framför maximal detalj**; implementation är evidens och blir inte automatiskt arkitektur.
- **Fakta och inferens hålls isär**; deklarerat, observerat och infererat innehåll ska kunna särskiljas.
- **Validering före och efter mutation** är en del av det canonical runtimeflödet.

Fördjupning: [`docs/modeling-principles.md`](docs/modeling-principles.md) beskriver de normativa modellerings- och abstraktionsreglerna.

Det gemensamma runtimeflödet är:

`INSPECT → VALIDATE → PLAN → CHANGE → VALIDATE → DERIVE → PACKAGE`

## Repositorystruktur

```text
system-modeller/
├── README.md
├── VERSION
├── CHANGELOG.md
├── STATUS.md
├── gpt-project.yaml
├── project-status.yaml
├── instructions/     # canonical runtime- och source-analysis-instruktioner
├── metamodel/        # metamodell och rapportprofiler
├── schemas/          # maskinvaliderbara formatkontrakt
├── scripts/          # deterministiska verktyg, builders och validators
├── templates/        # systemprojekt- och distributionsspecifikationer
├── examples/         # referenssystem och testunderlag
├── evals/            # instruction/small-model/report-evals
├── tests/            # regressionstester
└── docs/             # design-, runtime- och användardokumentation
```

## Bygg och verifiering

Den kanoniska byggmotorn 1.7.1 är installerad i källprojektet med bevarade System Modeller-adaptrar. Kör:

```bash
python3 -m pip install -r requirements-ci.txt
python3 scripts/build_distributions.py --project-root . --version 1.7.0
python3 scripts/validate_distributions.py --project-root .
python3 scripts/verify_chat_main_parity.py --version 1.7.0
python3 scripts/verify_system_modeller_engine.py --version 1.7.0
```

Leveransen innehåller åtta ZIP-filer: källprojekt, sex runtimes och System Modeller Engine, samt `DELIVERY-MANIFEST.json` och `SHA256SUMS.txt`. Äldre paketerare bevaras för historiska regressionstester, inte som aktuell releaseväg.

## Systemprojekt

Ett konkret System Modeller-projekt använder obligatorisk `project.yaml`, canonical YAML-shards och separata kataloger för bland annat interactions, sources, views, reports och exports.

Validera ett systemprojekt:

```bash
python3 scripts/validate.py /path/to/system-project
```

Skapa kompakt arbetskontext:

```bash
python3 scripts/context.py /path/to/system-project --format yaml
```

Generera arkitekturbeskrivning:

```bash
python3 scripts/report.py /path/to/system-project
```

Paketera ett portabelt systemprojekt:

```bash
python3 scripts/package_project.py /path/to/system-project --output project.zip
```

## GitHub Actions och release

`.github/workflows/ci.yml` verifierar repositoryt, kör project hygiene och bygger den unified leveransen på pull requests, `main` och manuella körningar. CI använder den reserverade distributionsversionen `0.0.0-ci`.

`.github/workflows/release.yml` triggas av en publicerad GitHub Release. Release-taggen är auktoritativ versionskälla och releasen bifogar projektpaketet, sex runtime-ZIP:ar, Engine ZIP, checksummor och delivery manifest. Endast release-jobbet har write-behörighet.

Se [`docs/github-actions.md`](docs/github-actions.md), [`docs/unified-build.md`](docs/unified-build.md), [`docs/runtime-parity-baseline.md`](docs/runtime-parity-baseline.md), [`docs/claude-project-distribution.md`](docs/claude-project-distribution.md) och [`docs/opencode-distribution.md`](docs/opencode-distribution.md).

## Utveckling

Kör hela regressionen:

```bash
bash scripts/test.sh
```

Projektets utvecklingsplaner och historik finns i `docs/PLAN-*.md`, `STATUS.md` och `CHANGELOG.md`.
