# Runtimeparitet – 1.4.0

| Runtime | Aktiv | Strukturell byggvalidering | Hosttest |
|---|---|---|---|
| Chat | Ja | Godkänd | Ej utfört |
| OpenAI Plugin | Ja | Godkänd | Ej utfört |
| Claude Project | Ja | Godkänd | Ej utfört |
| Claude Skills | Ja | Godkänd | Ej utfört |
| Claude Plugin | Ja | Godkänd | Ej utfört |
| OpenCode | Ja | Godkänd | Ej utfört |

Samma canonical beteende, capability-, artifact-, workspace/state- och tool-kontrakt ligger till grund för distributionerna. Fem befintliga domänskills har distinkta referensuppsättningar. Claude Plugins startskill genereras av byggmotorn. Webbresearch och filinput beror på värdmiljön; inga runtime-skript eller persistent state krävs. Custom GPT är avvecklat. Strukturella kontroller är inte funktionella språkmodelltester.
