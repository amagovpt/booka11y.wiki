A primeira preocupação que devo ter quando construo uma página HTML é definir as landmarks. Há 3 landmarks que todas as páginas HTML, hoje em dia, devem ter. E devem ter apenas 1 landmark destas e elas não devem estar dentro de outros elementos semânticos. Eles devem ocupar o primeiro nível da página.

Pedi, em inglês, ao chat GPT:
<p lang="en"><img alt="create an HTML page with landmarks header, main, footer" width="287" src="https://github.com/amagovpt/booka11y/assets/27677125/5ff8caf0-22ab-4849-b10f-e2523d999d23"></p>

A resposta do chat GPT foi rápida:
<p lang="en"><img width="353" alt="Here's an example of an HTML page with landmarks header, main, and footer:" src="https://github.com/amagovpt/booka11y/assets/27677125/2057d7b0-862a-4dd0-8f31-0e3441bb21c5"></p>

```html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Landmarks Page</title>
</head>
<body>
  <header>
    <h1>My Landmarks Page</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>
  
  <main>
    <section>
      <h2>Landmark 1</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed euismod lorem eu eros lobortis, quis lobortis odio pellentesque. Nam euismod eleifend risus, at lobortis orci rhoncus eu. Suspendisse ac sodales tellus. Nullam elementum tellus in lectus commodo, sit amet dictum tellus luctus.</p>
    </section>
    
    <section>
      <h2>Landmark 2</h2>
      <p>Phasellus hendrerit suscipit elit. Fusce fringilla hendrerit mauris, in auctor metus convallis nec. Nunc vel nunc augue. Quisque aliquet, est eget dictum rhoncus, augue lacus hendrerit urna, vel auctor odio nunc eget nunc.</p>
    </section>
    
    <section>
      <h2>Landmark 3</h2>
      <p>Praesent nec semper tellus. Vivamus elementum mollis purus, ut blandit neque mattis vel. Pellentesque sit amet nibh tellus. Nullam sed est lobortis, interdum velit vitae, lacinia mauris. Aliquam erat volutpat.</p>
    </section>
  </main>
  
  <footer>
    <p>&copy; 2023 My Landmarks Page. All rights reserved.</p>
  </footer>
</body>
</html>
```
E ainda adicionou:

<p><em lang="en">In this example, the header element contains the page title, a h1 element, and a navigation menu using an unordered list (ul) and list items (li). The main element contains three sections, each with a h2 element for the landmark title and a p element for the landmark description. The footer element contains a copyright notice.</em></p>

E, já agora, faz o mesmo mas em português:
<p lang="en"><img width="221" alt="create the same page but in portuguese" src="https://github.com/amagovpt/booka11y/assets/27677125/84af8a7e-6250-454c-9d31-68eef61483d7"></p>

E a resposta, passou para:

<p lang="en"><img width="399" alt="Aqui está um exemplo de uma página HTML com os mesmos elementos de cabeçalho, conteúdo principal e rodapé, mas em português:" src="https://github.com/amagovpt/booka11y/assets/27677125/6386163c-027f-4ce4-801b-b8698345cdbc"></p>

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Minha Página de Pontos Turísticos</title>
</head>
<body>
  <header>
    <h1>Minha Página de Pontos Turísticos</h1>
    <nav>
      <ul>
        <li><a href="#">Início</a></li>
        <li><a href="#">Sobre</a></li>
        <li><a href="#">Contato</a></li>
      </ul>
    </nav>
  </header>
  
  <main>
    <section>
      <h2>Ponto Turístico 1</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed euismod lorem eu eros lobortis, quis lobortis odio pellentesque. Nam euismod eleifend risus, at lobortis orci rhoncus eu. Suspendisse ac sodales tellus. Nullam elementum tellus in lectus commodo, sit amet dictum tellus luctus.</p>
    </section>
    
    <section>
      <h2>Ponto Turístico 2</h2>
      <p>Phasellus hendrerit suscipit elit. Fusce fringilla hendrerit mauris, in auctor metus convallis nec. Nunc vel nunc augue. Quisque aliquet, est eget dictum rhoncus, augue lacus hendrerit urna, vel auctor odio nunc eget nunc.</p>
    </section>
    
    <section>
      <h2>Ponto Turístico 3</h2>
      <p>Praesent nec semper tellus. Vivamus elementum mollis purus, ut blandit neque mattis vel. Pellentesque sit amet nibh tellus. Nullam sed est lobortis, interdum velit vitae, lacinia mauris. Aliquam erat volutpat.</p>
    </section>
  </main>
  
  <footer>
    <p>&copy; 2023 Minha Página de Pontos Turísticos. Todos os direitos reservados.</p>
  </footer>
</body>
</html>
```

E adicionou o chat GPT:

> Neste exemplo, o elemento header contém o título da página, um elemento h1 e um menu de navegação utilizando uma lista não ordenada (ul) e itens de lista (li). O elemento main contém três seções, cada uma com um elemento h2 para o título do ponto turístico e um elemento p para a descrição do ponto turístico. O elemento footer contém um aviso de direitos autorais.

Não contente ainda com o resultado :), solicitei ao GPT que usasse a variante português de Portugal.

<p><img width="266" alt="Faz o mesmo mas para a variante português de Portugal" src="https://github.com/amagovpt/booka11y/assets/27677125/0cf70193-4468-4076-938f-9343e668e678"></p>

Aqui está a resposta:

<p><img width="406" alt="imagem" src="https://github.com/amagovpt/booka11y/assets/27677125/0a10a4ad-4b06-42e5-9cd0-39e36699126c"></p>

E o código corrigido. De notar a regra de acessibilidade "marcar o idioma principal da página" que passou para `html lang="pt-PT"`:

```html
<!DOCTYPE html>
<html lang="pt-PT">
<head>
  <meta charset="UTF-8">
  <title>Minha Página de Pontos Turísticos</title>
</head>
<body>
  <header>
    <h1>Minha Página de Pontos Turísticos</h1>
    <nav>
      <ul>
        <li><a href="#">Início</a></li>
        <li><a href="#">Sobre</a></li>
        <li><a href="#">Contacto</a></li>
      </ul>
    </nav>
  </header>
  
  <main>
    <section>
      <h2>Ponto Turístico 1</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed euismod lorem eu eros lobortis, quis lobortis odio pellentesque. Nam euismod eleifend risus, at lobortis orci rhoncus eu. Suspendisse ac sodales tellus. Nullam elementum tellus in lectus commodo, sit amet dictum tellus luctus.</p>
    </section>
    
    <section>
      <h2>Ponto Turístico 2</h2>
      <p>Phasellus hendrerit suscipit elit. Fusce fringilla hendrerit mauris, in auctor metus convallis nec. Nunc vel nunc augue. Quisque aliquet, est eget dictum rhoncus, augue lacus hendrerit urna, vel auctor odio nunc eget nunc.</p>
    </section>
    
    <section>
      <h2>Ponto Turístico 3</h2>
      <p>Praesent nec semper tellus. Vivamus elementum mollis purus, ut blandit neque mattis vel. Pellentesque sit amet nibh tellus. Nullam sed est lobortis, interdum velit vitae, lacinia mauris. Aliquam erat volutpat.</p>
    </section>
  </main>
  
  <footer>
    <p>&copy; 2023 Minha Página de Pontos Turísticos. Todos os direitos reservados.</p>
  </footer>
</body>
</html>
```

E a nota adicional do chat GPT:

> Neste exemplo, o elemento header contém o título da página, um elemento h1 e um menu de navegação utilizando uma lista não ordenada (ul) e itens de lista (li). O elemento main contém três seções, cada uma com um elemento h2 para o título do ponto turístico e um elemento p para a descrição do ponto turístico. O elemento footer contém um aviso de direitos autorais. Note que em português de Portugal, a palavra "Contato" é substituída por "Contacto".


