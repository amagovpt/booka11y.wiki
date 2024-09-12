Países que já usam QualWeb (engine of AccessMonitor)
- Portugal
- Dinamarca
- Noruega
- Finlândia
- Chipre
- Grécia
- Eslováquia
- Brasil (em fase de arranque)
- Holanda (a caminho)
- Singapura (serviços do governo já estão a usar)

Porquê:
- Grátis
- OpenSource
- Implementa [ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/about/)
  - ACT Rules Implementation in Tools: https://www.w3.org/WAI/standards-guidelines/act/implementations/ [nota 1](#nota-1)
 
Onde está:
- QualWeb
  - Ferramenta online: https://qualweb.di.fc.ul.pt/evaluator/
  - Repositório GitHub: https://github.com/qualweb
- AccessMonitor
  - Ferramenta online: https://accessmonitor.acessibilidade.gov.pt/
  - Repositório GitHub: https://amagovpt.github.io/ead/acessibilidade.html#ecossistema-das-aplicações-accessmonitor-inclui-observatório 

## Nota 1

O quadro de implementação a 21/06/2024 era o seguinte:

| Implementation | Standards | Consistent Rules | Report |
| --- | --- | --- | --- |
| Alfa (fully automated) 0.80.0 | * WCAG 2.2 Level A, AA, AAA<br>* WAI-ARIA 1.2 | 24 Rules<br><br>6 Proposed Rules | [![Alfa (fully automated) Report](/WAI/content-assets/wcag-act-rules/bar-chart-fill.svg)](./alfa) |
| Axe-core 4.8.3 | * WCAG 2.1 Level A, AA, AAA<br>* WAI-ARIA 1.2 | 26 Rules<br><br>4 Proposed Rules | [![Axe-core Report](/WAI/content-assets/wcag-act-rules/bar-chart-fill.svg)](./axe-core) |
| Equal Access Accessibility Checker 3.1.42-rc.0 | * WCAG 2.1 Level A, AA<br>* WAI-ARIA 1.2 | 22 Rules<br><br>3 Proposed Rules | [![Equal Access Accessibility Checker Report](/WAI/content-assets/wcag-act-rules/bar-chart-fill.svg)](./equal-access) |
| QualWeb 3.0.0 | * WCAG 2.1 Level A, AA, AAA<br>* WAI-ARIA 1.2 | 28 Rules<br><br>13 Proposed Rules | [![QualWeb Report](/WAI/content-assets/wcag-act-rules/bar-chart-fill.svg)](./qualweb) |
| SortSite 6.45 | * WCAG 2.1 Level A, AA, AAA<br>* WAI-ARIA 1.2 | 30 Rules<br><br>12 Proposed Rules | [![SortSite Report](/WAI/content-assets/wcag-act-rules/bar-chart-fill.svg)](./sortsite) |
| Total Validator (+Browser) 17.4.0 | * WCAG 2.1 Level A, AA, AAA<br>* WAI-ARIA 1.2 | 30 Rules<br><br>9 Proposed Rules | [![Total Validator (+Browser) Report](/WAI/content-assets/wcag-act-rules/bar-chart-fill.svg)](./total-validator-browser) |

Da análise ao quadro anterior dá para concluir que o QualWeb é a 2ª tool com mais regras ACT implementadas (41), só superada pela SortSite (42).