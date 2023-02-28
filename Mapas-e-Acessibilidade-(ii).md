## 01. Fabricantes e mapas personalizados com acessibilidade integrada

Os fabricantes da tecnologia geralmente têm diretrizes de acessibilidade definidas, pelo que é importante pesquisar informação no contexto da tecnologia que é utilizada no vosso produto e, por sua vez, no Design System (neste caso, o Àgora.)

A Google e a Apple disponibilizam documentação oficial sobre a acessibilidade e bibliotecas dos mapas nos seus sistemas operativos que recomendamos consultar:

### Google Maps

- A documentação do Google Maps disponibiliza dicas de implementação de SDKs, APIs, Routes e Places nas suas apps em várias linguagens de programação: [Google Maps Platform Documentation](https://developers.google.com/maps/documentation).
- Se recorrerem à API do Google Maps, é possível utilizar as funcionalidades de Acessibilidade já incluídas no sistema operativo [Android](https://support.google.com/accessibility/answer/6396990?hl=en&co=GENIE.Platform%3DAndroid) e [iOS/iPad](https://support.google.com/accessibility/answer/6396990?hl=en&co=GENIE.Platform%3DiOS&oco=0), como os leitores de ecrã, o ajuste do tamanho do texto, zoom e o comportamento dos gestos.

### iOS/iPad

É possível integrar mapas personalizados diretamente com o leitor de ecrã VoiceoOver a partir de bibliotecas específicas como a [Mapbox Maps SDK](https://blog.mapbox.com/accessible-maps-on-ios-2147e755c4ac).

- Ver [passos do processo de instalação](https://docs.mapbox.com/ios/maps/guides/install/) do SDK
- Ver [coleção de exemplos de mapas.](https://docs.mapbox.com/ios/maps/examples/)

Para além dos leitores de ecrã, pode-se recorrer [à assistente virtual Siri](https://developer.apple.com/siri/) para realizar ações nas apps.

## 02. Boas práticas da Google e Apple para a Acessibilidade
Partilhamos boas práticas de acessibilidade da Google e Apple que também são úteis para o desenvolvimento de mapas, considerando que estes utilizam elementos gerais como botões, imagens e recorrem a um sistema de cores.

### Google

Recursos e guias de acessibilidade da plataforma Android que ajudam no design e desenvolvimento de apps:
- [Criar apps acessíveis](https://developer.android.com/guide/topics/ui/accessibility/index.html)
- [Desenhar apps acessíveis](https://m3.material.io/foundations/accessible-design/overview)
- [Desenvolver apps acessíveis](https://developer.android.com/guide/topics/ui/accessibility/apps) (com sugestões de código)
- [Princípios para melhorar a acessibilidade em apps](https://developer.android.com/guide/topics/ui/accessibility/principles) (com sugestões de código)
- [Scanner da Google](https://developer.android.com/codelabs/starting-android-accessibility#2) para testar a acessibilidade em apps Android.

### Apple

Recursos e guias de acessibilidade da Apple, que explicam como aproveitar as ferramentas já integradas nos dispositivos da Apple:

- [Criar apps acessíveis](https://developer.apple.com/accessibility/)
- [Acessibilidade (Developer Apple)](https://developer.apple.com/design/human-interface-guidelines/foundations/accessibility/)

Resumindo alguns pontos, é importante garantir as seguintes práticas de acessibilidade, que costumam estar integradas nos próprios SDK e APIs:

- Descrever na própria aplicação quais os gestos específicos que os utilizadores devem realizar quando navegam com o leitor de ecrã. 
- Rotular corretamente e com linguagem clara os pontos de interesse e imagens do mapa para que sejam identificados pelo leitor de ecrã e comunicado o seu propósito.
- Garantir a legibilidade do texto e que esse seja ajustável para que o utilizador consiga aumentá-lo caso seja necessário.
- Garantir que as cores do mapa e a informação contida no mesmo possuem o contraste necessário para cumprir os requisitos mínimos. A utilização de cores de alto contraste facilita a identificação dos diferentes elementos do mapa (ex: ruas, edifícios e pontos de interesse) por utilizadores com baixa visão.
  - [Material Design 3](https://m3.material.io/styles/color/the-color-system/accessibility) contém indicações de como definir um sistema de cores acessível.
  - [Acessibilidade (Developer Apple)](https://developer.apple.com/design/human-interface-guidelines/foundations/accessibility/), na âncora “Color and effects”.
- Definir áreas de clique acessíveis de acordo com as recomendações de cada SO. 
  - Android recomenda maior ou igual a 48 x 48px.
  - iOS recomenda maior ou igual a 44 x 44px.

## 03. Leitores de ecrã VoiceOver (iOS) e TalkBack (Android) nos mapas

Os leitores de ecrã TalkBack e VoiceOver conseguem ler as informações que se encontram nos mapas, incluindo o nome das ruas, edifícios, landmarks, etc. É possível também ativar as ações de zoom, centrar a localização e pedir direções. Os gestos disponibilizados por esses leitores de ecrã incluem:

- Swipe left/right para mover entre elementos.
- Double-tapping para selecionar um elemento. 
- Usar dois dois dedos para fazer zoom in/out.

Para garantirem que os gestos funcionam devidamente na leitura do vosso mapa, podem consultar a documentação de [gestos do VoiceOver](https://support.apple.com/guide/iphone/learn-voiceover-gestures-iph3e2e2281/ios) e de [gestos do Talkback](https://support.google.com/accessibility/android/answer/6151827?hl=en#zippy=).

## 04. Boas práticas de Usabilidade para mapas em mobile

Considerando a dificuldade de interação com mapas em dispositivos móveis, [os estudos de usabilidade](https://www.interaction-design.org/literature/article/getting-lost-and-found-maps-and-the-mobile-user-experience) recomendam:

- Delimitar a área do mapa para facilitar o [pan gesture](https://developer.apple.com/documentation/uikit/touches_presses_and_gestures/handling_uikit_gestures/handling_pan_gestures), não estendendo o mapa até às bordas.
- A área clicável dos pins deve ser suficiente para facilitar a interação para todos os utilizadores. Para o tamanho de largura e altura desses botões em dispositivos móveis, recomenda-se seguir os standards definidos pela Google (48px) e iOS (44px).
- Garantir as distância entre os pins para que as áreas de clique não se sobreponham.
- Possibilitar uma visão das opções do mapa em lista sempre que possível.
  - Por exemplo, o modo de navegação do Google Maps permite uma visualização em lista do mesmo percurso visível no mapa.
- Minimizar a barra de ferramentas quando o utilizador interage com o mapa.