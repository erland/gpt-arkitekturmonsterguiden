# Arkitekturmönsterguiden

Beslutsorienterade rekommendationer om arkitekturmönster för system, integration, distribuerade lösningar och moln.

## Distributioner

GPT Byggaren 1.7.1 bygger sex aktiva distributionsmål från samma modulära canonical instruktion:

- Chat ZIP
- OpenAI Plugin
- Claude Project
- Claude Skills
- Claude Plugin (börja med `/arkitekturmonsterguiden:start`)
- OpenCode

Fem domänskills bevaras. Custom GPT är avvecklat; inget separat Engine-paket behövs eftersom kärnflödet inte kör egna skript.

## Lokal validering

Kör från projektroten med Python 3.12 och en ren arbetskopia.

```bash
python -m pip install -r requirements-dev.txt
export PYTHONDONTWRITEBYTECODE=1
python scripts/project_hygiene.py --project-root . --mode final
python scripts/lint_gpt_project.py --project-root .
python scripts/run_tests.py
python scripts/validate_instruction_adherence.py --project-root .
python scripts/validate_modular_parity.py
python scripts/validate_skill_quality.py
python scripts/build_distributions.py --project-root . --version 1.4.0
python scripts/validate_distributions.py --project-root .
python scripts/validate_generated_delivery.py --project-root . --require-current-targets
python scripts/validate_workflow_parity.py
python scripts/validate_release_readiness.py
python scripts/validate_runtime_parity.py
```

Byggresultatet består av källprojekt-ZIP, sex runtime-ZIP, leveransmanifest och SHA-256-kontrollsummor i `dist/`. GitHub Release-taggen styr versionsnumret vid release. Byggmotorn är versionslåst genom den installerade koden i projektet, inte projektversionen.

Se [migrationsrapporten](docs/migration-1.7.1.md) och [status](STATUS.md). Verifiering i verkliga värdmiljöer och GitHub CI återstår.
