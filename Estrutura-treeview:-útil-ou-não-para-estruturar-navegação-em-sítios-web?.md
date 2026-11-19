**Em regra, não. Uma estrutura ARIA do tipo&#x20;**`treeview`**&#x20;não é a escolha apropriada para implementar o menu de navegação principal de um sítio Web.**

Embora visualmente possa parecer adequada — sobretudo quando existe uma hierarquia de categorias e subcategorias —, o padrão `treeview` foi concebido para um contexto de interação diferente daquele que caracteriza a navegação habitual de um sítio Web.

A distinção fundamental é esta: **uma árvore representa uma estrutura hierárquica de itens que o utilizador explora através de um modelo de interação próprio; um menu de navegação representa um conjunto de ligações que permite percorrer as diferentes secções de um sítio Web.**

## **1. Porque não utilizar o padrão treeview?**

O exemplo que indicaste, da WAI-ARIA Authoring Practices Guide (APG), implementa um padrão de interação bastante específico.

Uma árvore ARIA pressupõe, entre outras coisas:

- Navegação entre itens através das teclas de setas (cima, baixo, esquerda e direita).
- Utilização de `Home` e `End` para percorrer os extremos da árvore.
- Expansão e recolha de ramos através das teclas de interação previstas.
- Gestão de foco através de um modelo próprio, frequentemente com *roving tabindex* ou `aria-activedescendant`.
- Uma relação semântica explícita entre os elementos `tree`, `treeitem` e `group`.

Este modelo é particularmente adequado para interfaces como:

- Exploradores de ficheiros e pastas.
- Árvores de categorias selecionáveis.
- Navegação em estruturas hierárquicas de dados.
- Seleção de elementos numa estrutura organizacional.

Não é, contudo, o modelo habitual de navegação de um sítio Web.

## **2. As principais razões**

Há cinco razões que considero particularmente relevantes.

### **A. Complexidade desnecessária na interação por teclado**

Numa navegação convencional, o utilizador percorre as ligações com `Tab` e `Shift + Tab`.

Num `treeview`, o comportamento é diferente:

| Tecla          | Comportamento esperado                           |
| -------------- | ------------------------------------------------ |
| `Tab`          | Entra ou sai do componente                       |
| `↑` / `↓`      | Percorre os itens                                |
| `→`            | Expande um ramo ou avança para um nível inferior |
| `←`            | Recolhe um ramo ou regressa ao nível superior    |
| `Home` / `End` | Vai para o primeiro ou último item               |
| `Enter`        | Ativa o item ou executa a ação definida          |

Isto significa que o utilizador tem de aprender e utilizar um modelo de interação adicional, sem que daí resulte necessariamente uma vantagem para a navegação.

### **B. Gestão de foco mais exigente**

Um `treeview` é um *composite widget*: em condições normais, o conjunto de itens constitui uma única paragem na sequência de navegação por teclado.

É necessário implementar corretamente:

- Gestão do foco entre os diferentes níveis.
- Controlo de `tabindex`.
- Expansão e recolha dos ramos.
- Comportamento do foco quando um ramo é recolhido.
- Tratamento dos itens selecionados e do item correspondente à página atual.

Uma implementação incompleta pode criar dificuldades significativas para utilizadores de teclado e tecnologias de apoio.

### **C. Maior dependência de JavaScript e ARIA**

Uma lista convencional de ligações HTML já disponibiliza uma semântica e um comportamento de navegação nativos.

Com `treeview`, é necessário implementar e manter um conjunto adicional de comportamentos e propriedades ARIA, nomeadamente:

- `role="tree"`
- `role="treeitem"`
- `role="group"`
- `aria-expanded`
- `aria-level`
- `aria-posinset`
- `aria-setsize`

Não basta acrescentar os atributos ARIA: é necessário implementar integralmente o padrão de interação.

### **D. Compatibilidade com tecnologias de apoio**

O padrão `treeview` pode apresentar diferenças de comportamento entre combinações de browsers e tecnologias de apoio.

O próprio exemplo da W3C alerta para possíveis lacunas de suporte, nomeadamente em dispositivos móveis e interfaces táteis.

É particularmente importante considerar utilizadores de leitores de ecrã, como NVDA, JAWS e VoiceOver, que estão habituados a encontrar regiões de navegação (`nav`) e listas de ligações.

### **E. Desalinhamento com as expectativas dos utilizadores**

Numa página Web, um menu de navegação é normalmente entendido como um conjunto de ligações.

Um `treeview` é entendido como um componente interativo de exploração e seleção de uma estrutura hierárquica.

Esta diferença não é apenas técnica: afeta o modelo mental do utilizador e a previsibilidade da interação.

## **3. Qual é a alternativa recomendada?**

A própria W3C responde diretamente a esta questão.

Recomenda o padrão **Disclosure Navigation**, em vez de `treeview`, para a maioria dos menus de navegação com subníveis.

Referência: [[WAI-ARIA APG — Example Disclosure Navigation Menu](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/?utm_source=chatgpt.com)](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/?utm_source=chatgpt.com).

O padrão utiliza:

- Elemento HTML `<nav>` para delimitar a região de navegação.
- Listas HTML `<ul>` e `<li>` para estruturar os níveis hierárquicos.
- Ligações `<a>` para navegar para páginas.
- Botões `<button>` para expandir e recolher submenus.
- `aria-expanded` para comunicar o estado de expansão.
- Opcionalmente, `aria-controls` para identificar o conteúdo controlado.

A grande vantagem é preservar a semântica nativa do HTML e o comportamento habitual de navegação por teclado.

### **Exemplo simplificado de implementação**

Imagina uma navegação com três secções, uma das quais tem subsecções:

```
<nav aria-label="Navegação principal">
  <ul>
    <li>
      <a href="/inicio">Início</a>
    </li>

    <li>
      <button
        type="button"
        aria-expanded="false"
        aria-controls="submenu-servicos">
        Serviços
      </button>

      <ul id="submenu-servicos" hidden>
        <li>
          <a href="/servicos/empresas">Empresas</a>
        </li>
        <li>
          <a href="/servicos/cidadaos">Cidadãos</a>
        </li>
      </ul>
    </li>

    <li>
      <a href="/contactos">Contactos</a>
    </li>
  </ul>
</nav>
```

Neste exemplo:

- `Tab` percorre os elementos interativos pela ordem do documento.
- `Enter` ou `Espaço` no botão expande ou recolhe o submenu.
- Quando expandido, as ligações do submenu passam a integrar a sequência de navegação.
- O atributo `aria-expanded` é atualizado pelo JavaScript.
- O atributo `hidden` é removido ou aplicado em simultâneo com a alteração do estado.

Há ainda uma variante interessante na APG: o padrão *Disclosure Navigation with Top-Level Links*, que permite que os elementos de primeiro nível sejam simultaneamente ligações e controlos de expansão, através de elementos separados. [[Consultar o exemplo](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation-hybrid/?utm_source=chatgpt.com)](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation-hybrid/?utm_source=chatgpt.com).

## **4. Mas a W3C também apresenta um exemplo de Treeview para navegação!**

Sim, e esta é uma distinção importante.

A W3C disponibiliza efetivamente um exemplo denominado *Navigation Treeview Example*:

[[WAI-ARIA APG — Navigation Treeview Example](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/examples/treeview-navigation/?utm_source=chatgpt.com)](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/examples/treeview-navigation/?utm_source=chatgpt.com).

Não significa, porém, que recomende esta solução para os menus convencionais.

Aliás, a própria documentação contém uma advertência explícita:

> A pattern more suited for typical site navigation with expandable groups of links is the disclosure pattern.

Ou seja, a W3C reconhece que é tecnicamente possível implementar uma navegação de sítio Web com `treeview`, mas considera que, na generalidade dos casos, o padrão `disclosure` é mais apropriado.

A utilização de `treeview` pode justificar-se quando a interface tem efetivamente características de uma árvore interativa e os utilizadores beneficiam do respetivo modelo de navegação por teclado.

## **5. A minha recomendação para avaliação de acessibilidade**

Se estivermos a avaliar um sítio Web da Administração Pública, recomendaria os seguintes critérios:

| Aspeto                | Recomendação                                |
| --------------------- | ------------------------------------------- |
| Região de navegação   | `<nav>` com nome acessível                  |
| Estrutura hierárquica | Listas `<ul>` e `<li>`                      |
| Navegação             | Ligações `<a>`                              |
| Expansão de submenus  | Botões `<button>`                           |
| Estado de expansão    | `aria-expanded`                             |
| Página atual          | `aria-current="page"`                       |
| Teclado               | `Tab`, `Shift + Tab`, `Enter` e `Espaço`    |
| Foco                  | Visível e coerente com a ordem do documento |

**Uma última observação importante:** não confundiria `treeview` com `menu` ou `menubar` no sentido dos papéis ARIA. Também estes últimos são, em regra, desaconselhados para a navegação convencional de sítios Web, porque pressupõem outro modelo de interação por teclado.

A APG explica expressamente esta distinção no exemplo de Disclosure Navigation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.w3.org\&sz=32)

W3C+1



**Conclusão:** para um menu de navegação convencional, utilizaria HTML semântico, listas de ligações e o padrão Disclosure para os submenus. Reservaria `treeview` para interfaces que sejam verdadeiramente árvores interativas, e não apenas menus com vários níveis hierárquicos.

Esta é também a solução que melhor privilegia o princípio de utilizar HTML nativo antes de recorrer a semântica e comportamentos ARIA adicionais.