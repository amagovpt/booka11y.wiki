# Usar OpenStreetMap para Mapas Interativos Acessíveis (WCAG)

Excelente questão — e sim, estás a tocar num ponto crucial. A verdade é que **usar o OpenStreetMap (OSM) para criar mapas interativos acessíveis, cumprindo as diretrizes WCAG**, **não é simples nem imediato**, mas **há soluções e bibliotecas prontas que podes aproveitar**, reduzindo muito o esforço.

---

## 🎯 Resumo direto
👉 **Sim, dá trabalho criar uma solução 100% acessível com OSM**, mas **já existem ferramentas, bibliotecas e boas práticas** que podes aproveitar para facilitar o processo.

---

## 🧩 Desafios ao usar OSM diretamente
- O OSM **fornece apenas os dados geográficos brutos** (via API ou ficheiros .osm/.pbf).
- **Mapas interativos** (tipo Leaflet, MapLibre, OpenLayers) **não são, por padrão, acessíveis** a:
  - Leitores de ecrã (VoiceOver, NVDA)
  - Navegação por teclado
  - Alternativas textuais (ex: descrição de um mapa)

Para cumprir as **WCAG 2.1 AA ou AAA**, seria necessário:
- Criar **descrições alternativas** para conteúdo visual (ex: POIs, caminhos)
- Garantir que o mapa seja **usável por teclado**
- Suportar leitores de ecrã com **ARIA roles/labels corretos**
- Fornecer **métodos alternativos de navegação e consulta de informação geoespacial**

---

## ✅ Soluções e ferramentas prontas (mais acessíveis)

### 1. Leaflet + Acessibilidade com plugins
[Leaflet](https://leafletjs.com) é uma biblioteca JS para mapas interativos com OSM. Por padrão, **não é acessível**, mas:

- Há **plugins e práticas** para adicionar acessibilidade:
  - `leaflet-accessibility` (navegação por teclado e ARIA labels)
  - `leaflet-geosearch` com ARIA-friendly search
  - Uso de tooltips e popups com texto alternativo

🔧 *Exemplo: podes configurar um mapa que lê POIs com VoiceOver quando se passa o cursor ou tecla por cima.*

---

### 2. MapLibre GL JS (moderno, open-source, estilo Mapbox)
- Biblioteca moderna de renderização vetorial.
- Precisa de **customização para acessibilidade**, mas há boas práticas:
  - [Accessible Mapbox GL](https://github.com/mapbox/mapbox-gl-js/issues/7668) — muitos pontos aplicáveis ao MapLibre.
  - Trabalhos para tornar UI de zoom, popups e menus **compatíveis com leitores de ecrã**.

---

### 3. WheelMap + API
- Projeto baseado em OSM focado em acessibilidade.
- Podes **integrar conteúdo via API ou iframe**, sem desenvolver o teu próprio mapa.
- Oferece dados sobre acessibilidade de locais (entrada com rampa, WC, etc.)

🔗 [https://wheelmap.org](https://wheelmap.org)

---

### 4. OpenRouteService
- Tem API e mapas interativos que **já incluem modos de acessibilidade** (ex: rotas para cadeiras de rodas).
- Pode ser usado como base para um frontend mais acessível.
- Dados provenientes do OSM.

🔗 [https://openrouteservice.org](https://openrouteservice.org)

---

## 📌 Conclusão

| Caminho                | Esforço | Acessibilidade (sem trabalho extra) | Recomendado para...                      |
|------------------------|---------|-------------------------------------|-----------------------------------------|
| **Leaflet + plugins**   | Médio   | Parcial                             | Projetos com controlo sobre UI           |
| **MapLibre GL**         | Alto    | Baixa                              | Projetos avançados e personalizados      |
| **WheelMap (API/embed)**| Baixo   | Alta (para acessibilidade física)  | Sites informativos e sociais              |
| **OpenRouteService**    | Médio   | Boa                                | Roteamento acessível                      |

---

Se quiseres, posso:

- Ajudar a montar um protótipo com Leaflet acessível.
- Sugerir arquitetura técnica para o teu projeto.
- Mostrar um exemplo em código de um mapa interativo com suporte a leitor de ecrã.

Queres avançar por alguma destas vias?
