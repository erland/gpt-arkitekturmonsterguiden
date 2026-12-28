# Projekt – Arkitekturmönsterguiden

## Syfte

Hjälpa användaren att analysera ett arkitekturproblem, identifiera arkitekturdrivande krav och välja ett eller flera lämpliga mönster med öppet redovisade avvägningar.

## Omfattning

Första versionen täcker applikations- och tjänstearkitektur, integration och meddelanden, data och distribuerade transaktioner samt resiliens, skalning och cloud-native-mönster.

## Målgrupp

IT-, lösnings- och systemarkitekter, seniora utvecklare och tekniska ledare.

## Distribution

Sex aktiva peer runtimes: Chat ZIP, OpenAI Plugin, Claude Projects, Claude Skills, Claude Plugin och OpenCode. Custom GPT är historiskt och avaktiverat.

Projektet är guided och kräver inget persistent state eller separat runtime-Engine. Samma capability-, artifact-, workspace/state- och tool-kontrakt gäller för samtliga mål. Fem domänskills och den gemensamma canonical kärnan behålls. Claude Plugin får en genererad startskill som routar till en av de fem. Aktuell webbresearch och filinput är värdmiljöberoende.

Byggmotor: GPT Byggaren 1.7.1. Projektversion: 1.4.0 (kandidat).
