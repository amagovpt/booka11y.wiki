## Evidência de Organizações Utilizadoras

## Enquadramento

Apesar de o Microsoft Power BI disponibilizar funcionalidades orientadas para acessibilidade, várias **organizações que o adotaram em contextos regulados por WCAG** — em particular no setor público europeu — publicaram **relatórios, declarações de acessibilidade e análises técnicas independentes** que evidenciam **limitações estruturais na obtenção de conformidade total com as WCAG 2.1 e 2.2, nível AA**.

Este documento sintetiza essas evidências com base em **avaliações reais de relatórios Power BI em produção**, evitando documentação promocional ou diretrizes produzidas pela própria Microsoft.

---

## 1. Relatório de Acessibilidade – Worcestershire County Council (Reino Unido)

### Fonte

- *Power BI Accessibility Report – Worcestershire County Council*  
- Documento PDF público:  
  https://www.worcestershire.gov.uk/sites/default/files/2025-09/Power%20BI%20Accessibility%20Report%20WCC.pdf  

O relatório baseia-se no trabalho previamente desenvolvido pelo **Norfolk County Council** e foi produzido no âmbito das obrigações legais decorrentes do *Public Sector Bodies (Websites and Mobile Applications) Accessibility Regulations 2018*, alinhado com as **WCAG 2.2 AA**.

---

### Conclusão Geral

> Não é possível criar e publicar relatórios Power BI totalmente conformes com WCAG AA, mesmo quando são seguidas as boas práticas conhecidas, devido a limitações intrínsecas da própria plataforma.

O documento identifica explicitamente que várias não conformidades **não podem ser resolvidas ao nível do autor do relatório**, dependendo da evolução técnica do Power BI.

---

### Critérios WCAG Identificados como Não Conformes

#### 1.4.10 — Reflow

- O conteúdo não se reorganiza adequadamente a 400% de zoom.
- Surge scroll bidimensional em dashboards com múltiplos visuais.
- O modelo de layout de “canvas fixo” do Power BI impede uma adaptação fluida.

**Impacto:** utilizadores com baixa visão.

---

#### 2.1.1 — Keyboard

- Nem todos os visuais são totalmente operáveis apenas com teclado.
- Problemas recorrentes:
  - Ordem de tabulação pouco previsível  
  - Foco perdido em elementos interativos  
  - Impossibilidade de aceder a tooltips e menus contextuais

**Impacto:** utilizadores de teclado e tecnologias de apoio.

---

#### 1.4.13 — Content on Hover or Focus

- Informação relevante apresentada apenas através de *hover tooltips*.
- Os tooltips:
  - Não são persistentes  
  - Não são acessíveis por teclado  
  - Não são corretamente anunciados por leitores de ecrã
  - São parcial ou totalmente escondidos a quem faz uso de softwares de ampliação de ecrã

**Impacto:** utilizadores de leitores de ecrã, utilizadores com baixa visão e de teclado.

---

#### 1.4.1 — Use of Colour

- Forte dependência de cor para transmitir significado em gráficos.
- Ausência de padrões, rótulos ou alternativas textuais suficientes.

**Impacto:** utilizadores com daltonismo ou dificuldades de perceção cromática.

---

#### 1.3.1 — Info and Relationships

- Impossibilidade de definir estrutura semântica adequada:
  - Hierarquia de títulos  
  - Relações entre filtros, gráficos e tabelas
- Leitores de ecrã não conseguem interpretar corretamente a organização do conteúdo.

**Impacto:** utilizadores de leitores de ecrã.

---

## 2. Declarações de Acessibilidade com Power BI Embebido

### Exemplo: Greater Norwich Growth Board

- Declaração de acessibilidade pública:  
  https://www.greaternorwichgrowth.org.uk/article/63689/Accessibility-Statement

Esta organização declara explicitamente **não conformidade parcial** do seu website devido a conteúdos embebidos em Power BI, identificando problemas como:

- Navegação por teclado incompleta  
- Conteúdo dependente de hover  
- Problemas de zoom e reflow  
- Uso de cor como único meio de transmissão de informação

Diz a Declaração:

> We include or link to Power BI dashboards and reports from some web pages. They have the following accessibility issues:

> - Some charts and other data visualisations show information when you hover over them using a mouse. You can't access this information using a keyboard, which means people who can't use a mouse may miss out on information. You also can't hover your mouse over the information without it disappearing. This means people who need to zoom in and/or use large pointers may not be able to see all the information. This fails WCAG 2.1.1 Keyboard and WCAG 1.4.13 Content on Hover or Focus
> - Some charts and other data visualisations use colour coding to communicate information. This information is not explained in another accessible way, which means people who cannot see the colour difference may miss out on the information. This fails WCAG 1.4.1 Use of Color
> - Some text headings are not coded correctly. This means that the way text is organised may be difficult to understand for screen reader users. This fails WCAG 1.3.1 Info and Relationships
> - When using a screen display resolution of 1280 x 1024 and zoomed in up to 400%, you must scroll both horizontally and vertically to see all content. This fails WCAG 1.4.10 Reflow
> - Some Power BI reports may have additional accessibility issues. To help mitigate this, we provide further details on accessibility issues and how to request an accessible version alongside each report.

Estas declarações constituem **evidência formal**, no contexto legal europeu, de que o Power BI é reconhecido como fonte de não conformidade WCAG quando utilizado como conteúdo embebido essencial.

---

## 3. Estratégias de Mitigação Adotadas pelas Organizações

Nenhuma das organizações analisadas afirma que estas medidas tornam o Power BI totalmente conforme. São descritas como **estratégias de mitigação parcial**, usadas para reduzir o impacto das limitações existentes.

### Práticas Comuns

#### a) Conteúdos Alternativos

- Publicação de:
  - Tabelas HTML acessíveis
  - Ficheiros CSV ou Excel
  - Relatórios PDF com estrutura adequada
- Ligação explícita a estes conteúdos a partir dos dashboards Power BI.

---

#### b) Simplificação de Dashboards

- Redução do número de visuais por página.
- Preferência por:
  - Tabelas em vez de gráficos complexos
  - Gráficos simples com rótulos visíveis
- Minimização de interações complexas.

---

#### c) Declarações de Acessibilidade Transparentes

- Identificação clara de:
  - Critérios WCAG não cumpridos
  - Limitações técnicas da plataforma
  - Mecanismos de contacto para pedido de informação alternativa

---

## 4. Síntese Crítica

| Aspeto | Evidência |
|------|---------|
| Conformidade WCAG AA total | Não atingível atualmente |
| Principais falhas | Reflow, teclado, hover, estrutura semântica |
| Origem das falhas | Limitações estruturais do Power BI |
| Reconhecimento institucional | Sim (relatórios e declarações públicas) |
| Reconhecimento comunitário | Sim (relatos técnicos recorrentes) |

---

## 5. Conclusão

A evidência disponível demonstra que:

- O Power BI é amplamente adotado, incluindo por organizações sujeitas a obrigações legais de acessibilidade.
- Essas organizações reconhecem publicamente **limitações significativas de conformidade WCAG**, documentadas em relatórios técnicos e declarações formais.
- O posicionamento institucional dominante é de **gestão de risco e mitigação**, enquanto se aguarda evolução da plataforma.

Em contextos regulados por WCAG, o Power BI deve ser encarado como:

> Uma ferramenta de visualização complementar, e não como o único meio de disponibilização de informação essencial.

**Nota ARTE:** Já em 2024 o PowerBI foi alvo intenso de análises de acessibilidade e de usabilidade por parte da Equipa de Experiência Digital interna. Acompanhámos o fornecedor na sua implementação, mas constatámos que: 
- a sua implementação na observação das WCAG foi altamente comsumidora de horas. Com facilidade a plataforma de edição reformatava os conteúdos e eliminava a marcação acessível inserida, obrigando a recomeçar toda a marcação da página desde o início;
- a utilização com leitor de ecrã, só com teclado ou com software de ampliação torna a experiência confusa, frustrante e, não raras vezes, impossível de percecionar e operar; 
- o Power BI tem fraco suporte à acessibilidade dos agentes de utilizador e inclusivamente às tecnologias de apoio. Tenta suprir esta lacuna incorporando, ele próprio, funcionalidades de acessibilidade como ampliação, navegação por teclado, ocnstrução de tabelas de dados, mas com resultados inferiores aos que os utilizadores de tecnologias de apoio estão habituados. Esta construção proprietária obriga o utilizador a reaprender toda uma nova lógica de navegação e interação com os objetos, disponibilizando a Microsoft para o efeito um vasto conjunto de informação, novos conceitos e teclas de atalho.

- [PowerBI e Acessibilidade - Referências](https://github.com/amagovpt/booka11y/wiki/Power-BI-e-Acessibilidad)
- [(2024/05/15). DashBoard GIAP - Relatório do PowerBI. Relatório Interno em PDF com acesso restrito a utilizadores ARTE](https://amagovpt.sharepoint.com/:b:/s/EAD2/IQCMS81YVlaHQ5xQg0odY2vWAfjDvca5NWx3EzMOFnO1eXQ?e=pkoIwd&isSPOFile=1&xsdata=MDV8MDJ8fDBjMGUzMjAzNWQxMzRiN2QxYjY2MDhkZTUzOTgzYWFjfDVmM2I0YTBjMGIxZTQ3NzY5ZTk1NjkzM2U0NDA4ZTk3fDB8MHw2MzkwNDAxMTA0MTc2ODEyNTR8VW5rbm93bnxWR1ZoYlhOVFpXTjFjbWwwZVZObGNuWnBZMlY4ZXlKRFFTSTZJbFJsWVcxelgwRlVVRk5sY25acFkyVmZVMUJQVEU5R0lpd2lWaUk2SWpBdU1DNHdNREF3SWl3aVVDSTZJbGRwYmpNeUlpd2lRVTRpT2lKUGRHaGxjaUlzSWxkVUlqb3hNWDA9fDF8TDJOb1lYUnpMekU1T2pGaU9HTTRPRGcwTFdJMlpqRXRORFpoTnkwNVpESXhMVGxrTkdVek5qaG1ZakE1Tmw4ME5HSmlOVFZpT1Mwd056ZGhMVFEwWlRFdE9HUmxNeTA1TjJWbU0yVXpORE5oWVdGQWRXNXhMbWRpYkM1emNHRmpaWE12YldWemMyRm5aWE12TVRjMk9EUXhOREkwTURrd01RPT18N2NkYzY5MDJjYTM3NGIwYjA4ZTcwOGRlNTM5ODNhYWF8ZjhjNmVhZjYyM2E0NDQ1Njg5ZDJiNTM1YjVlMGY4Y2Q%3D&sdata=TFN0eVhwVnJyL3N2WlpQVCtsWGdQZHJQUUhBZUhsb3QyOUdXTjVRMXlNYz0%3D&ovuser=5f3b4a0c-0b1e-4776-9e95-6933e4408e97%2Cjorge.fernandes%40ama.pt)
