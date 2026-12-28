# Migrering 1.4.0 – 2026-12-28

Källa: erland/gpt-arkitekturmonsterguiden, GitHub main (tree 5556d7d1dce03ae262233c0ce299a28acf19e12c), senaste publicerade projektversion 1.3.1. Samtliga 115 ursprungsfiler hämtades via GitHub och kontrollerades mot respektive Git blob-SHA. Projektversionen höjs till 1.4.0 eftersom en ny distributionsform tillkommer. Byggmotor: installerad GPT Byggaren 1.7.1 (integritets- och självtest godkänt).

## Migrationschecklista

1. Inventering: samtliga domäninstruktioner, Knowledge, schemas, evals och tester inventerade; originalkatalog oförändrad.
2. Projektmodell: modulära fem domänskills bevarade; redundant historisk runtime.openai_plugin mappad till befintlig runtime.plugin. Historisk mapping och rapport flyttade till docs/history. Detta löser originalmigratorns vägran att skriva över den tidigare pluginplanen.
3. Motor: canonical kopieringsmigrering och installerare körda; textbaserad rådgivning kräver ingen separat Engine ZIP. Bygg-/testscripts är inte runtimeverktyg.
4. Distributioner: sex aktiva mål, Claude Plugin med /arkitekturmonsterguiden:start. Explicita referens-, asset- och skriptlistor. Mönsterval och jämförelse får de relevanta katalogerna; ADR får befintlig ADR-mall. Ingen domäninstruktion ändrad.
5. Hygien: README, PROJECT, STATUS, utvecklingsplan, byggsystem, parity och CI/release synkroniserade. Äldre rapporter och mallar bevarade för spårbarhet. Aktiva byggmallar installerade från 1.7.1. Canonical lint installerad från samma motor. Skill-schema hämtat från v1.7.1 med en minimal utökning för motorns dokumenterade resource_policy. jsonschema deklarerat i dev-beroenden. Den stateful-specifika modellrobusthetsvalidatorn är inte tillämplig på detta guided-projekt; ingen state machine införs.
6. Slutverifiering: lokal lint, projekttester, instruktionsefterlevnadskontrakt, byte-identisk modulär projektion, skillkvalitet, distributionsvalidering, generated delivery, workflowparitet, checksumma/ZIP-integritet och runtime-struktur godkända. Faktisk GitHub CI, värdmiljö-/LLM-acceptans och release återstår.

Tidigare releasebeskrivningar i docs behålls som historisk dokumentation, inte som aktuell releasebedömning. Ingen extern repositoryändring eller release har utförts.
