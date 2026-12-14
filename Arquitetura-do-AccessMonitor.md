![AccessMonitor - Diagrama da Infraestrutura #encontra-se descritto, em texto, ao longo do artigo](https://amagovpt.github.io/booka11y/amp-img/access-monitor.infra.ppr.png)
)



## 1. Visão geral

O diagrama representa uma arquitetura para alojar e executar o AccessMonitor, distribuída por dois servidores. Inclui uma zona DMZ, reverse proxies, serviços em contentores Docker, um browser automatizado e um serviço de recolha de telemetria.

Percurso geral:

1.  O utilizador acede ao AccessMonitor através da Internet.
2.  O pedido atravessa a camada pública, onde existem mecanismos de proteção e encaminhamento.
3.  O pedido chega ao servidor na DMZ.
4.  O Apache, a funcionar como reverse proxy, encaminha-o para o contentor adequado.
5.  O backend pode controlar um browser Chrome através do Browserless.
6.  O browser acede aos endereços web que devem ser auditados.
7.  O backend envia dados de telemetria para um OTel Collector instalado noutro servidor.

## 2. Os quatro blocos da arquitetura

### 2.1. Internet --- Public Edge

É a camada de entrada pública. Recebe os pedidos dos utilizadores e aplica mecanismos de proteção e encaminhamento.

O utilizador começa no seu browser, identificado no diagrama como `Client`.

O pedido segue por HTTPS, na porta 443, até à WAN e depois até aos Publicadores ARTE.

WAN significa *Wide Area Network*: uma rede de área alargada. Neste contexto, representa a ligação à Internet.

Os Publicadores ARTE estão identificados com duas funções:

-   Reverse Proxy;
-   WAF (*Web Application Firewall*).

O endereço público indicado é `accessmonitor.acessibilidade.gov.pt`.

Um reverse proxy recebe pedidos destinados a um serviço e encaminha-os para o servidor interno apropriado. O utilizador não precisa de conhecer a localização real do servidor onde a aplicação está alojada.

Um WAF é uma firewall especializada na proteção de aplicações web. Pode analisar pedidos HTTP e bloquear tráfego malicioso, como tentativas de SQL Injection ou Cross-Site Scripting (XSS).

### 2.2. DMZ --- FE01PPRACESSO

O pedido sai dos Publicadores ARTE e segue para:

-   Nome: `FE01PPRACESSO`
-   Endereço IP: `10.52.37.23`
-   Zona: DMZ

DMZ significa *Demilitarized Zone* (zona desmilitarizada). É uma zona de rede intermédia entre redes com diferentes níveis de confiança. Permite disponibilizar serviços que recebem tráfego proveniente da Internet sem expor diretamente todos os componentes internos.

A ligação indicada entre os Publicadores ARTE e este servidor utiliza HTTP, na porta 80.

No servidor existe um `Host Reverse Proxy — Apache :80`.

É um segundo reverse proxy, implementado com Apache. A sua função é encaminhar os pedidos para os diferentes contentores Docker, de acordo com o percurso solicitado.

Assim, o diagrama apresenta dois níveis de reverse proxy:

1.  Um nos Publicadores ARTE, na camada pública.
2.  Outro no servidor FE01PPRACESSO, responsável pelo encaminhamento interno.

O diagrama mostra HTTPS até aos Publicadores ARTE e HTTP a partir daí, mas não documenta explicitamente onde ocorre a terminação TLS.

### 2.3. Rede Docker --- access-monitor-network

No servidor FE01PPRACESSO existe uma rede Docker chamada `access-monitor-network`.

Docker é uma plataforma de execução de aplicações em contentores. Os contentores são ambientes isolados que partilham o kernel do sistema operativo anfitrião.

O diagrama mostra três contentores nesta rede.

#### Contentor 1 --- accessmonitor

-   Porta publicada no host: `3011`
-   Porta no contentor: `80`
-   Encaminhamento: `3011 → 80`
-   Percurso: `/amp/`

Este contentor disponibiliza a interface web do AccessMonitor.

A porta 3011 é a porta exposta no servidor anfitrião. A porta 80 é a porta onde o serviço recebe pedidos dentro do contentor.

#### Contentor 2 --- accessmonitor-backend

-   Porta publicada no host: `3010`
-   Porta no contentor: `3000`
-   Encaminhamento: `3010 → 3000`
-   Percurso: `/api`

Este contentor recebe os pedidos dirigidos à API e trata da lógica de processamento da aplicação.

API significa *Application Programming Interface*: uma interface que permite a comunicação entre aplicações ou componentes de software.

A distinção entre as portas é importante:

-   `3010`: porta publicada no servidor anfitrião;
-   `3000`: porta utilizada pelo serviço dentro do contentor.

#### Contentor 3 --- accessmonitor-browserless

-   Serviço: `browserless/chrome`
-   Porta interna indicada: `3000`
-   Acesso: *internal only*

Este contentor disponibiliza um browser Chrome ou Chromium para automação.

O browser automatizado permite abrir páginas, executar JavaScript, carregar recursos, interpretar o DOM e interagir com os conteúdos.

DOM significa *Document Object Model*: a representação estruturada de um documento HTML.

A indicação *internal only* significa que o serviço não está previsto para acesso direto a partir da Internet. A comunicação com o Browserless é feita através da rede interna.

## 3. Comunicação entre o backend e o Browserless

A ligação entre `accessmonitor-backend` e `accessmonitor-browserless` está identificada como `CDP — WebSocket`.

CDP significa *Chrome DevTools Protocol*. É o protocolo que permite controlar e inspecionar remotamente um browser Chrome ou Chromium.

Através do CDP, uma aplicação pode:

-   abrir uma página web;
-   executar JavaScript;
-   consultar o DOM;
-   inspecionar pedidos de rede;
-   obter informação sobre o conteúdo apresentado;
-   controlar a navegação.

WebSocket é um protocolo de comunicação persistente e bidirecional. Permite que os dois componentes enviem mensagens através da mesma ligação.

Neste caso:

1.  O backend envia comandos ao browser através do CDP.
2.  O Chrome executa as operações solicitadas.
3.  O browser devolve os resultados através da mesma ligação.

Esta comunicação permite ao AccessMonitor utilizar um browser automatizado para analisar páginas web.

## 4. Percurso de uma auditoria

No lado direito do diagrama aparece o destino `URLs auditadas — egress via WAN`.

Egress significa tráfego de saída de uma rede ou sistema.

O percurso lógico de uma auditoria é:

1.  O utilizador submete um endereço através da interface do AccessMonitor.
2.  O pedido chega ao backend através do percurso `/api`.
3.  O backend comunica com o Browserless através de CDP sobre WebSocket.
4.  O Chrome abre o endereço solicitado.
5.  O browser acede ao website através de HTTP ou HTTPS.
6.  O backend trata os resultados da auditoria.

A ligação entre o backend e o Browserless é interna. Já a ligação do browser aos websites auditados é uma ligação de saída para a Internet.

### Nota de segurança

O browser automatizado pode aceder a endereços fornecidos pelos utilizadores. É importante controlar os destinos a que pode aceder, para impedir, por exemplo, o acesso a endereços privados, serviços internos ou interfaces administrativas que não deveriam estar disponíveis a partir deste serviço.

## 5. O segundo servidor e a telemetria

O segundo servidor indicado no diagrama é:

-   Nome: `FE02PPRACESSO`
-   Endereço IP: `10.52.37.22`
-   Designação: Remote Server

Neste servidor está instalado um `OTel Collector`.

A ligação indicada é `OTLP gRPC — porta 4317`.

### OTel --- OpenTelemetry

OpenTelemetry é um conjunto de normas, APIs, SDKs e ferramentas para recolher dados sobre o funcionamento de aplicações e infraestruturas.

Os principais tipos de dados são:

-   Logs: registos de acontecimentos.
-   Metrics: métricas de desempenho e funcionamento.
-   Traces: rastos de execução de operações distribuídas.

Exemplos de informação que pode ser recolhida:

-   duração de uma auditoria;
-   número de pedidos processados;
-   erros de comunicação com o Browserless;
-   utilização de recursos.

### OTLP --- OpenTelemetry Protocol

É o protocolo utilizado para transportar dados de telemetria entre os componentes que os produzem e os sistemas que os recolhem.

### gRPC --- Google Remote Procedure Call

É uma tecnologia de comunicação entre aplicações que permite invocar operações de um serviço remoto. Utiliza HTTP/2 como transporte e, habitualmente, Protocol Buffers para serialização dos dados.

A porta 4317 é a porta convencional do OTLP sobre gRPC.

O Collector funciona como intermediário entre as aplicações e os sistemas que armazenam ou analisam os dados de observabilidade.

O diagrama não identifica o destino final da telemetria. Não permite concluir se os dados são enviados para Grafana, Jaeger, Prometheus ou outro sistema.

## 6. Tabela de portas

|        Componente         | Porta | Significado                         |
|:-------------------------:|:-----:|:------------------------------------|
|   Entrada HTTPS pública   |  443  | Entrada segura a partir da Internet |
|   Apache Reverse Proxy    |  80   | Entrada HTTP no servidor DMZ        |
|   accessmonitor — host    | 3011  | Porta publicada no servidor         |
| accessmonitor — contentor |  80   | Porta interna do contentor          |
|      backend — host       | 3010  | Porta publicada no servidor         |
|    backend — contentor    | 3000  | Porta interna do contentor          |
|        Browserless        | 3000  | Serviço interno de browser          |
|      OTel Collector       | 4317  | OTLP sobre gRPC                     |
[Tabela 1 — Portas utilizadas na arquitetura]

Quando se encontra uma configuração como `3010 → 3000`, significa que o serviço está acessível na porta 3010 do servidor anfitrião, mas funciona na porta 3000 do contentor.

São duas portas associadas à mesma comunicação, não necessariamente dois serviços diferentes.

### Exemplo ilustrativo de configuração Docker Compose

O seguinte excerto é apenas um exemplo para ilustrar o mapeamento de portas. Não corresponde necessariamente à configuração real do projeto.

``` yaml
services:
  accessmonitor:
    ports:
      - "3011:80"

  accessmonitor-backend:
    ports:
      - "3010:3000"

  accessmonitor-browserless:
    expose:
      - "3000"
```

## 7. Dicionário de siglas e termos

| Sigla ou termo |            Significado            | Explicação                                                              |
|:--------------:|:---------------------------------:|:------------------------------------------------------------------------|
|      WAN       |         Wide Area Network         | Rede de área alargada; neste contexto, Internet.                        |
|      DMZ       |        Demilitarized Zone         | Zona de rede intermédia entre redes com diferentes níveis de confiança. |
|      WAF       |     Web Application Firewall      | Firewall especializada na proteção de aplicações web.                   |
|      HTTP      |    Hypertext Transfer Protocol    | Protocolo de comunicação web.                                           |
|     HTTPS      |            HTTP Secure            | HTTP protegido por TLS.                                                 |
|      API       | Application Programming Interface | Interface de comunicação entre aplicações.                              |
|      TCP       |   Transmission Control Protocol   | Protocolo de transporte que fornece comunicação fiável.                 |
|       IP       |         Internet Protocol         | Protocolo de endereçamento e encaminhamento de pacotes.                 |
|      CDP       |     Chrome DevTools Protocol      | Protocolo de controlo e inspeção do Chrome.                             |
|   WebSocket    |        WebSocket Protocol         | Comunicação persistente e bidirecional.                                 |
|      gRPC      |   Google Remote Procedure Call    | Tecnologia de comunicação entre serviços.                               |
|      OTLP      |      OpenTelemetry Protocol       | Protocolo de transporte de dados de telemetria.                         |
|      OTel      |           OpenTelemetry           | Ecossistema de observabilidade.                                         |
|      DOM       |       Document Object Model       | Representação estruturada de um documento HTML.                         |
|     Egress     |                 —                 | Tráfego de saída de uma rede ou sistema.                                |
| Reverse Proxy  |                 —                 | Servidor que recebe pedidos e os encaminha para serviços internos.      |
|      Host      |                 —                 | Servidor anfitrião onde os contentores Docker são executados.           |
|   Container    |                 —                 | Ambiente isolado onde uma aplicação é executada.                        |
[Tabela 2 — Dicionário de siglas e termos técnicos]

## 8. Aspetos importantes da arquitetura

### 8.1. Existem dois reverse proxies

Um na camada pública, associado aos Publicadores ARTE, e outro no servidor DMZ, implementado com Apache.

É importante perceber onde termina a ligação HTTPS e onde começa a comunicação HTTP. O diagrama mostra HTTPS até aos Publicadores ARTE e HTTP a partir daí, mas não documenta explicitamente onde ocorre a terminação TLS.

### 8.2. A aplicação está dividida em frontend e backend

O frontend disponibiliza a interface. O backend trata da lógica da aplicação e da comunicação com os outros serviços.

Esta separação permite gerir os componentes independentemente.

### 8.3. O Browserless está isolado da Internet enquanto serviço

Não existe uma ligação de entrada pública para o Browserless. O backend comunica com ele através de CDP/WebSocket.

No entanto, o browser precisa de acesso de saída à Internet para realizar as auditorias.

### 8.4. Existe um segundo servidor dedicado à telemetria

O servidor FE02PPRACESSO recebe dados através de OTLP/gRPC.

Esta separação permite retirar parte das tarefas de observabilidade do servidor que executa a aplicação.

### 8.5. A segurança das auditorias merece atenção especial

O browser automatizado pode aceder a endereços fornecidos pelos utilizadores. É importante implementar mecanismos que impeçam o acesso indevido a endereços privados, serviços internos, interfaces administrativas e outros destinos não autorizados.

## 9. Representação simplificada do percurso

``` text
UTILIZADOR
    |
    | HTTPS :443
    v
PUBLICADORES ARTE
Reverse Proxy + WAF
    |
    | HTTP :80
    v
FE01PPRACESSO — DMZ
Apache Reverse Proxy
    |
    v
DOCKER — access-monitor-network
    |
    +---- accessmonitor
    |       :3011 -> :80
    |       /amp/
    |
    +---- accessmonitor-backend
    |       :3010 -> :3000
    |       /api
    |           |
    |           | CDP / WebSocket
    |           v
    |       accessmonitor-browserless
    |       Chrome :3000
    |           |
    |           | HTTP / HTTPS — egress
    |           v
    |       URLs auditadas
    |
    +---- Telemetria
            |
            | OTLP / gRPC :4317
            v
        FE02PPRACESSO
        OTel Collector
```

Esta representação é funcional e simplificada. As duas ligações de saída representam percursos distintos: a navegação do browser para os websites auditados e o envio de telemetria pelo backend.

## 10. Conclusão

Trata-se de uma arquitetura compartimentada. O AccessMonitor não é simplesmente uma aplicação web instalada num servidor: é um conjunto de serviços distribuídos, com encaminhamento por reverse proxy, execução em Docker, browser automatizado e recolha de telemetria noutro servidor.

Há uma questão que permanece por esclarecer: o significado das designações `FE01PPRACESSO` e `FE02PPRACESSO`. O diagrama não permite determinar com segurança o significado de `FE` e `PPR`, embora possam corresponder à nomenclatura interna dos servidores da ARTE.

Para confirmar a configuração efetiva, seria útil consultar o ficheiro `docker-compose.yml` da instalação. Esse ficheiro permitiria verificar as redes, as portas, os serviços e as dependências entre contentores.
