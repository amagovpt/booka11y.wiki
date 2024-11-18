Nesta página encontram-se uma padronização de descrições de landmarks para utilizar em construções em português.

Por exemplo, o elemento <code><nav></code> corresponde ao landmark "navigation", o qual é anunciado às tecnologias que usam a língua portuguesa, como "navegação". Mas há vários tipos de mecanismocs de navegação. Podem ser Breadcrumbs, Page Selectors, menus, ... Como podemos descrever uma landmark de acordo com a sua função?

Usando o atributo <code>aria-roledescription</code>. Por exemplo, <code><div role="region" aria-roledescription="painel de acordeão"</div></code>.

## nav

- menu = `<nav aria-roledescription="menu">`
- breadcrumb = `<nav aria-roledescription="caminho para chegar à página">`
- selector = `<nav aria-roledescription="seletor de páginas">`

## div

- painel de acordeão = `<div role="region" aria-roledescription="painel de acordeão">`

