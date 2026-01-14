## Enquadramento

Apesar de o Microsoft Power BI disponibilizar funcionalidades orientadas para acessibilidade, várias **organizações que o adotaram em contextos regulados por WCAG** (nomeadamente setor público europeu) publicaram **relatórios, declarações de acessibilidade e análises técnicas independentes** que evidenciam **limitações estruturais na obtenção de conformidade total WCAG 2.1 / 2.2 nível AA**.

Este documento sintetiza essas evidências, com foco em **avaliações reais de relatórios Power BI em produção**, e não em documentação ou marketing da Microsoft.

---

## 1. Relatório de Acessibilidade – Worcestershire County Council (Reino Unido)

### Fonte
- *Power BI Accessibility Report – Worcestershire County Council*  
- https://www.worcestershire.gov.uk/sites/default/files/2025-09/Power%20BI%20Accessibility%20Report%20WCC.pdf

### Conclusão Geral
> Não é possível criar e publicar relatórios Power BI totalmente conformes com WCAG AA, devido a limitações intrínsecas da plataforma.

### Critérios WCAG Não Conformes
- **1.4.10 Reflow**
- **2.1.1 Keyboard**
- **1.4.13 Content on Hover or Focus**
- **1.4.1 Use of Colour**
- **1.3.1 Info and Relationships**

---

## 2. Declarações de Acessibilidade com Power BI Embebido

Exemplo: Greater Norwich Growth Board  
https://www.greaternorwichgrowth.org.uk/article/63689/Accessibility-Statement

Identificam explicitamente não conformidades associadas a conteúdos Power BI embebidos. Dizem:

> "Some pages include or link to Power BI dashboards and reports, which have several issues that might make them difficult for some people to use.
> (...)
> Some Power BI reports may have additional accessibility issues. To help mitigate this, we provide further details on accessibility issues and how to request an accessible version alongside each report."


---

## 3. Estratégias de Mitigação

- Disponibilização de conteúdos alternativos (HTML, CSV, PDF)
- Simplificação de dashboards
- Declarações de acessibilidade transparentes

---

## Conclusão

O Power BI deve ser encarado como **ferramenta complementar**, não como único meio de acesso à informação essencial em contextos regulados por WCAG.
