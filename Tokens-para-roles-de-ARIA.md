Nesta página encontram-se uma padronização de descrições de landmarks para utilizar em construções em português.

Por exemplo, o elemento <code><nav></code> corresponde ao landmark "navigation", o qual é anunciado às tecnologias que usam a língua portuguesa, como "navegação". Mas há vários tipos de mecanismocs de navegação. Podem ser Breadcrumbs, Page Selectors, menus, ... Como podemos descrever uma landmark de acordo com a sua função?

Usando o atributo <code>aria-roledescription</code>. Por exemplo, <code><div role="region" aria-roledescription="painel de acordeão"</div></code>.

## <code><nav></code>

- menu = <code><nav aria-roledescription="menu"></code>
- breadcrum = <code><nav aria-roledescription="caminho para chegar à página"></code>

## <code><div></code>

- painel de acordeão = <code><div role="region" aria-roledescription="painel de acordeão"></code>

