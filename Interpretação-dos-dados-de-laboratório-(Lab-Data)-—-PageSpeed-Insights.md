Esta página descreve como interpretar os **dados de laboratório (Lab Data)** apresentados pela ferramenta  
[PageSpeed Insights](https://pagespeed.web.dev/).

Os dados de laboratório resultam de **testes sintéticos**, executados num ambiente controlado através do **Lighthouse**, e são usados principalmente para **diagnóstico técnico**, comparação entre versões e apoio à melhoria contínua.

> Ao contrário dos dados reais (Field Data), estes resultados **não representam utilizadores reais**, mas sim um cenário simulado e repetível.

---

## Categorias avaliadas

O PageSpeed Insights organiza os dados de laboratório em quatro categorias principais:

- Desempenho  
- Acessibilidade  
- Práticas recomendadas  
- SEO  

Cada categoria gera uma **pontuação entre 0 e 100** e uma lista de auditorias automáticas.

---

## 1. Desempenho (Performance)

### O que avalia  
A rapidez e eficiência técnica do carregamento e execução da página num cenário simulado (dispositivo móvel médio + rede limitada).

### Métricas consideradas  
- First Contentful Paint (FCP)  
- Largest Contentful Paint (LCP)  
- Total Blocking Time (TBT)  
- Cumulative Layout Shift (CLS)  
- Speed Index  

Estas métricas são ponderadas para produzir a pontuação final.

### Como interpretar  
- **Pontuação alta**  
  - Carregamento rápido no cenário simulado  
  - Pouco JavaScript bloqueante  
  - Recursos bem otimizados  

- **Pontuação baixa**  
  - JavaScript pesado ou bloqueante  
  - Imagens ou fontes não otimizadas  
  - CSS bloqueante  
  - Main thread sobrecarregado  

### Nota importante  
- Não reflete diretamente a experiência real dos utilizadores  
- Serve sobretudo para **detetar gargalos técnicos** e validar melhorias

---

## 2. Acessibilidade (Accessibility)

### O que avalia  
Verificações automáticas de **acessibilidade técnica**, alinhadas com critérios das **WCAG**, detetáveis por ferramentas.

### Exemplos de verificações  
- Contraste de cores suficiente  
- Imagens com texto alternativo (`alt`)  
- Labels associados a campos de formulário  
- Estrutura correta de headings  
- Uso adequado de atributos ARIA  
- Elementos acessíveis por teclado  

### Como interpretar  
- **Pontuação alta**  
  - Ausência de problemas técnicos evidentes e automáticos  

- **Pontuação baixa**  
  - Falhas claras que afetam utilizadores de tecnologias de apoio  

### Limitações  
- Não substitui testes manuais  
- Não avalia:
  - Clareza da linguagem  
  - Ordem lógica de leitura  
  - Experiência real com leitores de ecrã  
  - Conteúdo multimédia complexo  

👉 Deve ser interpretada como:  
> “Cumprimento técnico mínimo verificável automaticamente”

---

## 3. Práticas recomendadas (Best Practices)

### O que avalia  
A **qualidade técnica geral**, segurança e robustez da implementação.

### Exemplos de verificações  
- Uso de HTTPS  
- Ausência de APIs obsoletas ou inseguras  
- Ausência de erros graves de JavaScript  
- Configuração segura de iframes  
- Uso correto de `rel="noopener"` em links externos  

### Como interpretar  
- **Pontuação alta**  
  - Implementação moderna e tecnicamente saudável  

- **Pontuação baixa**  
  - Riscos técnicos  
  - Dívida técnica  
  - Práticas desatualizadas ou inseguras  

> Esta categoria não mede UX nem acessibilidade — mede **saúde técnica**.

---

## 4. SEO

### O que avalia  
Requisitos **técnicos mínimos** para indexação e compreensão da página por motores de busca.

### Exemplos de verificações  
- Presença de `<title>`  
- Presença de `<meta name="description">`  
- Estrutura correta de headings  
- Links rastreáveis  
- Página indexável (sem bloqueios por `robots` ou `noindex`)  
- Conteúdo acessível sem dependência exclusiva de JavaScript  

### Como interpretar  
- **Pontuação alta**  
  - Página tecnicamente indexável  

- **Pontuação baixa**  
  - Bloqueios ou omissões técnicas básicas  

### O que não avalia  
- Qualidade ou relevância do conteúdo  
- Estratégia de palavras-chave  
- Autoridade do domínio  
- Backlinks  

👉 Interpretação correta:  
> “SEO técnico básico, não estratégia de SEO”

---

## Laboratório vs Experiência real

| Aspeto | Dados de laboratório | Dados reais (Field Data) |
|------|--------------------|--------------------------|
| Origem | Simulação (Lighthouse) | Utilizadores reais (CrUX) |
| Repetibilidade | Alta | Baixa |
| Diagnóstico técnico | Excelente | Limitado |
| Realismo | Médio | Alto |
| Impacto direto em SEO | Não | Sim (Core Web Vitals) |

---

## Boas práticas de utilização

1. Usar **dados de laboratório** para identificar problemas técnicos  
2. Implementar melhorias  
3. Validar impacto nos **dados reais**  
4. Complementar com:
   - Testes manuais de acessibilidade  
   - Avaliações UX  
   - Monitorização contínua  

---

## Resumo rápido

- **Desempenho** → rapidez técnica simulada  
- **Acessibilidade** → problemas técnicos detetáveis automaticamente  
- **Práticas recomendadas** → segurança e qualidade técnica  
- **SEO** → indexabilidade técnica básica  

---

## Referências

- https://pagespeed.web.dev/
- https://developer.chrome.com/docs/lighthouse/
- https://web.dev/performance-scoring/
- https://web.dev/accessibility/
- https://web.dev/seo/
