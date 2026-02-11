Quando se usam links do tipo "leia mais", ou "ver mais", ou "clique aqui" estamos a pressupor que o utilizador conhece o contexto. Ou melhor, estamos a pressupor que a nossa interface transmite a informação suficiente para que o utilizador consiga estabelecer a relação entre este link e a informação contextual.

E o designer tem razão! É verdade que, quase sempre, é possível ao utilizador estabelecer esta relação e determinar o que vai acontecer ao clicar em "saber mais", "ler mais" ou "clicar aqui". Bom, há, quase sempre, um pressuposto à partida, em toda esta lógica: o utilizador consegue percecionar através da visão a relação existente na informação que está presente na interface. E se o utilizador usar uma interface não visual? Se usar uma interface áudio, em que a informação é-lhe lida por uma aplicação de leitura de ecrã que usa um sintetizador de fala, ou uma interface háptica, em que a informação é transformada por uma aplicação de leitura de ecrã que envia o output para um dispositivo braille?

Para estes casos, os requisitos de acessibilidade aconselham a estabelecer entre o link e a informação ocntextual uma relação programaticamente estabelecida, para que, qualquer tecnologia, incluíndo as tecnologias de apoio, consigam transmitir essa relação ao utilizador.

No exemplo seguinte, a relação é estabelecida entre o link "Leia mais..." e o título da notícia através do `id` e do `aria-describedby`. Desta forma é adicionado ao texto do link um descritivo adicional que permite contextual o mesmo.

```html

<h2 id="n1">Hoje vai chover</h2>
<p>Hoje vai chover, diz o boletim metereológico desta manhã. <a href="#" aria-describedby="n1">Leia mais...</a></p>
<h2 id="n2">Amanhã vai chover</h2>
<p>Amanhã vai chover, diz o boletim metereológico desta manhã. <a href="#" aria-describedby="n2">Leia mais...</a></p>

```