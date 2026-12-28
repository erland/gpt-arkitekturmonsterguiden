# Release candidate 1.0.0-rc.1
> Historisk rapport. Aktuell migreringsstatus finns i migration-1.7.1.md och STATUS.md i projektroten.

## Omfattning

Första kompletta release candidate för Arkitekturmönsterguiden med:

- canonical analys- och rekommendationsworkflow,
- capability-kontrakt och runtimeparitet,
- sju Knowledge-filer,
- fyra ämneskataloger,
- snabb rekommendation, fördjupning, jämförelse, granskning och ADR-underlag,
- deterministiska tester samt kärn- och domänevals,
- Chat ZIP och Custom GPT-distribution.

## Kända begränsningar

- Produktspecifika och versionsberoende frågor kräver tillgänglig webbsökning.
- Domänevals är kvalitativa testfall och kräver en modellbaserad evalmiljö för faktisk svarspoängsättning.
- Katalogen är avsiktligt kuraterad och är inte en fullständig encyklopedi över alla namngivna mönster.

## Godkännandekriterier

RC:n godkänns när lint, deterministiska tester, instruktionskontrakt, Python-syntax, distributionsvalidering, paritet och final hygiene saknar blockerande fel.
