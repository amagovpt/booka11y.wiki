A abordagem que se apresenta a seguir usa a metodologia dedutiva, partindo do geral para o particular em termos de marcação dos conteúdos numa página digital.

## 1. As 3 Landmarks principais + 1

Verificar se existe uma estrutura de landmarks nas várias páginas do site:

- 1 banner (`<header>`)
- 1 main (`<main>`)
- 1 contentinfo (`<footer>`)
- 1 search (`role="search"`)

Verificar se todo o conteúdo existente na página está dentro de um dos 3 landmarks principais: `<header>`, `<main>`, `<footer>`.

Verificar que não existe mais do que 1 dos 3 landmarks por página: 1 `<header>`, 1 `<main>`, 1 `<footer>`

Atribuir um nome a cada um dos landmarks, de preferência não genérico. Deve-se evitar o uso de nomes genéricos como: "menu principal", "menu secundário", "corpo da página". Deve-se privilegiar nomes que reflitam o conteúdo existente na landmark. Caso não se consiga fazer este último exercício poderemos recorrer às fórmulas genéricas até se encontrar nomes que reflitam o propósito dos conteúdos.

## 2. Estrutura de títulos e subtítulos existentes na página

- 1 H1 que marca o conteúdo que corresponde ao título principal da página
- H2 que marca cada secção existente na página
- H3 que marca cada subsecção existente na página
- Não deverá existir uma subsecção que não tenha a correspondente secção

## 3. Identificação dos menus existentes na página - a landmark `<nav>`

- todos os menus devem ser marcados como `<nav>`
- todos os menus devem ter um nome (p.e `<nav ... aria-label="categorias principais do Gov.pt">`)
- identificar os `<nav>` que correspondem a menus (`<nav ... aria-roledescription="menu">`)
- verificar que os menus estão marcados como estruturas de lista (i.e `<ul><li>`)
- verificar que é possível alcançar as opções e as subopções usando rato e teclado

