# Interpretação dos dados de experiência real dos utilizadores (PageSpeed Insights)

Esta página explica como interpretar as métricas de **experiência real dos utilizadores** (*Field Data*) apresentadas pela ferramenta [PageSpeed Insights](https://pagespeed.web.dev/), com base em dados do **Chrome User Experience Report (CrUX)**.

Os dados refletem a experiência de utilizadores reais nos últimos ~28 dias e são apresentados, regra geral, com base no **percentil 75**.

---

## Core Web Vitals

As **Core Web Vitals** são métricas principais usadas pelo Google para avaliar a experiência da página.

### LCP — Largest Contentful Paint

**O que mede**  
Tempo até o maior elemento de conteúdo visível (imagem, vídeo ou bloco de texto principal) ser renderizado.

**O que indica**  
A rapidez com que o utilizador consegue ver o conteúdo principal da página.

**Valores de referência**
- ✅ Bom: ≤ 2,5 s  
- ⚠️ Precisa de melhoria: 2,5 s – 4,0 s  
- ❌ Fraco: > 4,0 s  

---

### INP — Interaction to Next Paint

**O que mede**  
O tempo de resposta às interações do utilizador (cliques, toques, teclas), desde a interação até à próxima atualização visual.

**O que indica**  
A fluidez e capacidade de resposta da interface durante o uso real.

**Valores de referência**
- ✅ Bom: ≤ 200 ms  
- ⚠️ Precisa de melhoria: 200 ms – 500 ms  
- ❌ Fraco: > 500 ms  

> Nota: O INP substitui o FID como métrica principal de interatividade.

---

### CLS — Cumulative Layout Shift

**O que mede**  
A soma dos deslocamentos inesperados de elementos visuais durante o carregamento da página.

**O que indica**  
A estabilidade visual e previsibilidade do layout.

**Valores de referência**
- ✅ Bom: ≤ 0,1  
- ⚠️ Precisa de melhoria: 0,1 – 0,25  
- ❌ Fraco: > 0,25  

---

## Outras métricas relevantes

### FCP — First Contentful Paint

**O que mede**  
O tempo até aparecer o primeiro conteúdo visível (texto, imagem, SVG ou canvas não vazio).

**O que indica**  
Quando o utilizador percebe que a página começou a carregar.

**Nota**  
Não faz parte das Core Web Vitals, mas é útil para avaliar a perceção inicial de desempenho.

---

### TTFB — Time To First Byte

**O que mede**  
O tempo entre a requisição do browser e a receção do primeiro byte da resposta do servidor.

**O que indica**  
O desempenho do servidor, da rede e da infraestrutura backend.

**Valores de referência (orientativos)**
- ✅ Bom: ≤ 800 ms  
- ⚠️ Aceitável: 800 ms – 1800 ms  
- ❌ Lento: > 1800 ms  

---

## Como ler o relatório no PageSpeed Insights

- Os dados apresentados correspondem a utilizadores reais (não testes sintéticos).
- As métricas são classificadas por cores:
  - 🟢 Verde — Bom  
  - 🟡 Amarelo — Precisa de melhoria  
  - 🔴 Vermelho — Fraco
- Para uma página ser considerada **boa em Core Web Vitals**, todas as três métricas (LCP, INP e CLS) devem estar no intervalo “Bom”.

---

## Resumo rápido

| Métrica | Mede | Tipo de experiência |
|-------|------|---------------------|
| LCP | Quando o conteúdo principal aparece | Velocidade de carregamento |
| INP | Tempo de resposta às interações | Interatividade |
| CLS | Instabilidade visual | Estabilidade do layout |
| FCP | Primeiro conteúdo visível | Perceção inicial |
| TTFB | Resposta inicial do servidor | Backend / rede |

---

## Referências

- https://web.dev/vitals/
- https://developers.google.com/search/docs/appearance/core-web-vitals
- https://developer.chrome.com/docs/crux/
