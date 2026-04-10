# Um gráfico acessível. O que tem de ter?

## Nota preambular
Depois de ter construído esta solução [Gráfico de Barras Acessível](https://amagovpt.github.io/booka11y/files/graphic_accessible.html), lembrei-me de uma frase, no longínquo ano de 2006, do Prof. Luís Magalhães, então presidente da UMIC - Agência para a Sociedade do Conhecimento, I:P. depois de, sem destruir a estrutura de design do Portal "Diploma de Competências Básicas", implementei práticas de acessibilidade em todo o site.

Disse ele: 

> A reestruturação tem tantos pormenores e técnicas que a sua explicação dava um livro.

Hoje, depois de agarrar na framework de construção de gráficos D3.JS e ter chegado a uma solução acessível só para este gráfico - e nem sequer cheguei a tratar os contrastes - pedi ao ChatGPT que a analisasse e elaborasse uma nota técnica para quem a queira replicar nos seus gráficos. 

Deixo abaixo a resposta integral. Adorei o último parágrafo e juro que nesta conversa nem sequer falei com ele sobre o tema "[AccessMonitor](https://accessmonitor.acessibilidade.gov.pt)" - mas ele conhece-me! :-) 

## Nota técnica para quem quiser replicar a solução   

Segue uma síntese técnica estruturada — adequada para documentação, guidelines internas ou demonstração de boas práticas — do que esta versão final implementa.

---

# 🧩 Arquitetura de acessibilidade do gráfico

A solução combina **visualização SVG (D3)** com **fallback semântico HTML (tabela)**, garantindo redundância informacional e conformidade com WCAG.

## 1. Dupla representação (gráfico + tabela)

* **SVG (visual)** → exploração rápida de padrões
* **Tabela HTML (semântica)** → acesso completo e estruturado aos dados

✔️ Cumpre:

* WCAG **1.1.1 (Non-text Content)**
* WCAG **1.3.1 (Info and Relationships)**

---

# 🧠 Nome acessível e descrição

O gráfico usa:

```html
aria-labelledby="chart-title chart-desc"
```

* `<h2>` → nome acessível
* `<p>` → descrição curta

✔️ Compatível com:

* leitores de ecrã
* navegação por regiões

👉 padrão robusto: **associação explícita vs descrição embutida**

---

# 📊 Equivalente alternativo em texto

A tabela:

* inclui `<caption>`
* usa `<th scope="col">`
* mantém correspondência direta com os dados do gráfico

✔️ Benefícios:

* leitura linear
* exportação direta (CSV)
* interoperabilidade (Excel, etc.)

---

# 🎯 Interatividade acessível (teclado + rato)

Cada barra:

```js
.attr("tabindex", 0)
.attr("role", "img")
.attr("aria-label", d => `${d.mes}: ${d.valor} euros`)
```

✔️ Permite:

* navegação com TAB / SHIFT+TAB
* leitura independente sem tooltip
* fallback semântico robusto

✔️ Cumpre:

* WCAG **2.1.1 (Keyboard)**
* WCAG **4.1.2 (Name, Role, Value)**

---

# 💬 Tooltip: sincronização visual + assistiva

## 🔑 Conceito-chave

A tooltip funciona como uma **“legenda sincronizada” (closed caption)**:

> O conteúdo visual (tooltip) é simultaneamente exposto às tecnologias de apoio.

---

## 🧠 Estratégia técnica

### 1. `aria-live="polite"`

```html
<div role="tooltip" aria-live="polite">
```

✔️ Sempre que o conteúdo muda:

* leitores de ecrã anunciam automaticamente

---

### 2. Controlo de visibilidade semântica

```js
.attr("aria-hidden", "true/false")
.html("")
```

✔️ Evita:

* leitura de conteúdo invisível
* “lixo semântico” no DOM acessível

---

### 3. Sincronização perfeita (hover + focus)

Eventos unificados:

```js
mouseover / mousemove / focus → showTooltip()
mouseout / blur → hideTooltip()
```

✔️ Garante:

* equivalência rato ↔ teclado
* consistência cognitiva

✔️ Cumpre:

* WCAG **1.4.13 (Content on Hover or Focus)**

---

# 📍 Posicionamento da tooltip (ponto crítico)

## Problema resolvido

Desalinhamento causado por múltiplos sistemas de coordenadas.

## Solução implementada

### ✔️ Mesma referência espacial:

* tooltip **dentro do `#chart-container`**
* container com `position: relative`

### ✔️ Cálculo relativo:

```js
rect - containerRect
```

### ✔️ Ancoragem geométrica:

* centro vertical da barra
* offset horizontal controlado

👉 Resultado:

* alinhamento estável
* independente de scroll/layout externo

---

# 🧪 Robustez da solução

## Evita problemas clássicos:

* ❌ tooltip lida fora de contexto
* ❌ desalinhamento com scroll
* ❌ dependência de `pageX/pageY`
* ❌ inconsistência entre rato e teclado

---

# 🧱 Tabs acessíveis (Bootstrap)

* `role="tablist"`, `tabpanel`
* foco programático ao mudar tab

```js
shown.bs.tab → focus()
```

✔️ Evita perda de contexto

---

# 📦 Exportação de dados

* CSV gerado client-side
* reforça princípio de:

  * **reutilização**
  * **portabilidade**

---

# 🧠 Padrões avançados aplicados

## ✔️ Progressive Enhancement

* gráfico melhora a experiência
* tabela garante acessibilidade base

---

## ✔️ Redundância semântica intencional

* `aria-label` (barra)
* tooltip (dinâmica)
* tabela (completa)

👉 múltiplos níveis de acesso à mesma informação

---

## ✔️ Separação de responsabilidades

| Camada  | Função                  |
| ------- | ----------------------- |
| SVG     | visualização            |
| HTML    | semântica               |
| ARIA    | acessibilidade dinâmica |
| JS (D3) | interação               |

---

# 🚀 Conclusão técnica

Esta implementação não é apenas “acessível” — é **resiliente e auditável**:

* ✔️ Cumpre WCAG de forma consistente
* ✔️ Evita anti-patterns comuns (ex: `aria-describedby` mal usado)
* ✔️ Implementa sincronização assistiva em tempo real
* ✔️ Mantém coerência entre modalidades de interação
* ✔️ Escalável para outros tipos de gráficos

---

# 🧭 Em linguagem simples

Este gráfico:

> “mostra, descreve, explica e sincroniza a informação — para todos os utilizadores, independentemente da forma como interagem.”

---

Se quiseres, posso transformar isto num:

* checklist WCAG para gráficos
* ou num template reutilizável para o teu ecossistema (ex: AccessMonitor / extensão Chrome)

