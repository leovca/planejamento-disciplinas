# Projeto: Rede colaborativa de rastreamento de transporte estudantil

## Visão geral

Aplicativo voltado à realidade de um campus rural, no qual estudantes
podem ter dificuldade para saber onde está o ônibus e acabam perdendo o
transporte.

A proposta é criar uma rede colaborativa em que os próprios estudantes
possam compartilhar a localização do ônibus, mesmo quando a empresa de
transporte ou o motorista não utiliza um sistema oficial de
rastreamento.

O projeto pode começar com o compartilhamento de localização pelo
celular de um estudante embarcado e evoluir para uma infraestrutura
própria de rastreamento por LoRa.

## Rastreamento colaborativo pelo celular

Um estudante que esteja dentro do ônibus abre o aplicativo, identifica a
linha ou viagem e ativa o compartilhamento da localização.

O aplicativo utiliza o GPS do celular para transmitir a posição aos
demais estudantes interessados naquela linha.

Os estudantes que estão esperando podem:

-   Consultar a posição do ônibus no mapa.
-   Ver o horário da última atualização.
-   Receber uma notificação quando o ônibus estiver se aproximando.
-   Consultar informações básicas da linha ou do trajeto.
-   Saber se existe alguém compartilhando a localização naquele momento.

O estudante que compartilha a posição deve poder encerrar o
compartilhamento ao desembarcar.

## Identificação da linha e da viagem

O sistema pode oferecer mecanismos para identificar o ônibus ou a
viagem:

-   Seleção de uma linha cadastrada.
-   QR Code associado à linha ou ao veículo.
-   Código de identificação da viagem.
-   Confirmação de embarque por um estudante.

Isso ajuda a evitar que a localização seja associada à linha errada.

## Extensão de IoT: caixa LoRa instalada no veículo

Foi proposta uma evolução importante: construir pequenas caixas com GPS
e rádio LoRa para instalar nos veículos.

O funcionamento imaginado é:

1.  Uma caixa é instalada em cada ônibus ou veículo participante.
2.  O dispositivo obtém a localização por GPS.
3.  A posição é transmitida por LoRa.
4.  Um receptor LoRa é instalado em um ponto elevado e adequado da
    cidade ou da região.
5.  Esse receptor possui conexão com a internet e encaminha as posições
    recebidas para o servidor.
6.  O aplicativo recebe os dados e apresenta a localização dos veículos
    aos estudantes.

Assim, seria possível realizar um experimento com vários veículos
equipados com as caixas, permitindo que todos transmitam informações
para a infraestrutura comunitária.

## Acompanhamento por familiares

Uma possibilidade adicional é permitir que pais ou responsáveis
acompanhem a localização do transporte dos estudantes durante o
deslocamento.

Esse recurso exigiria:

-   Vinculação autorizada entre estudante e responsável.
-   Controle explícito sobre quem pode visualizar a localização.
-   Compartilhamento limitado ao período da viagem.
-   Possibilidade de encerrar ou revogar o acesso.
-   Proteção dos dados de localização.

O objetivo é oferecer tranquilidade e informação, sem transformar o
aplicativo em rastreamento permanente dos estudantes.

## Funcionamento quando não houver internet

A arquitetura LoRa pode permitir que a caixa instalada no veículo
transmita a posição até um receptor conectado à internet, mesmo quando o
veículo não possui conexão móvel.

É importante observar que o receptor precisa estar dentro do alcance de
rádio do dispositivo. A cobertura real depende da distância, da
topografia, das antenas, dos obstáculos e da configuração dos
equipamentos.

Se o veículo estiver fora do alcance de qualquer receptor, as
informações poderão deixar de chegar ao servidor naquele momento. O
sistema deve mostrar a última posição recebida e seu horário, sem
apresentar uma posição antiga como se fosse atual.

## Funcionalidades adicionais possíveis

-   Estimativa de chegada ao ponto de embarque.
-   Alertas de aproximação.
-   Histórico de trajetos.
-   Confirmação colaborativa de passagem por determinados pontos.
-   Identificação de veículo sem atualização.
-   Painel de situação das linhas.
-   Cadastro de pontos de embarque.
-   Compartilhamento temporário com responsáveis.

## Tecnologias e recursos que podem ser explorados

-   Aplicativo móvel.
-   GPS e mapas.
-   Comunicação em tempo real.
-   Backend e API.
-   Notificações.
-   QR Code.
-   ESP32 ou microcontrolador equivalente.
-   Módulos LoRa.
-   Receptor/gateway LoRa conectado à internet.
-   Protocolo de comunicação entre os dispositivos e o servidor.

## Observações de escopo e segurança

A localização compartilhada pelo celular de um estudante é uma
estimativa da posição do ônibus. Ela não equivale necessariamente a um
rastreamento instalado no veículo.

A versão com caixas LoRa e gateway é uma evolução de IoT que pode ser
experimentada em pequena escala. Será necessário avaliar alcance,
posicionamento do gateway, alimentação elétrica, antenas e frequência de
transmissão.

O compartilhamento da localização de estudantes, especialmente menores
de idade, exige consentimento adequado, controle de acesso e limitação
temporal. A localização não deve ficar pública.
