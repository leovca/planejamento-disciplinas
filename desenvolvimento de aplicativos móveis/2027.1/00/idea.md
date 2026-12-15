# Projeto: Rastreamento e comunicação entre veículos durante viagens

## Visão geral

Aplicativo móvel destinado a pessoas que viajam em dois ou mais veículos
e desejam acompanhar a posição dos demais, manter comunicação entre os
carros e continuar trocando informações mesmo quando não houver conexão
com a internet.

Um exemplo de uso é uma viagem em que duas pessoas --- como irmãos ou
amigos --- seguem em carros diferentes. Elas configuram uma viagem,
conectam seus aplicativos e passam a compartilhar localização e
mensagens.

## Entrada e pareamento na viagem

O aplicativo deve permitir que os participantes entrem na mesma viagem
por diferentes mecanismos:

-   **NFC:** aproximar um celular do outro para iniciar o pareamento.
-   **QR Code:** um participante apresenta um código para o outro
    escanear.
-   **Link de convite:** compartilhar um endereço ou convite para entrar
    na viagem.

Essas alternativas são importantes para que o sistema não dependa de um
único recurso de hardware. Se um dos celulares não tiver NFC, por
exemplo, ainda será possível parear por QR Code ou link.

## Localização e acompanhamento

-   Utilizar o GPS dos celulares para obter a posição dos veículos.
-   Exibir os participantes em um mapa.
-   Compartilhar a localização pela internet quando houver
    conectividade.
-   Atualizar a posição dos demais participantes durante o deslocamento.
-   Exibir a última posição conhecida quando um participante ficar
    temporariamente sem comunicação.

## Comunicação sem internet: LoRa

O diferencial tecnológico do projeto é a possibilidade de utilizar
dispositivos LoRa externos aos celulares para permitir comunicação
direta entre os veículos quando não houver internet.

Uma possibilidade é cada veículo possuir uma pequena caixa ou módulo com
rádio LoRa e GPS. O dispositivo obtém ou recebe coordenadas e transmite
informações aos demais dispositivos do grupo.

A comunicação LoRa pode ser usada para transmitir mensagens curtas, por
exemplo:

-   Coordenadas ou posição aproximada.
-   Alertas entre os veículos.
-   Avisos de parada ou de mudança de situação.
-   Informações sobre distância ou perda de contato.

O celular permanece como a interface principal do sistema, enquanto o
equipamento LoRa atua como meio alternativo de comunicação.

## Funcionalidades adicionais possíveis

-   Alerta quando a distância entre os veículos ultrapassar determinado
    limite.
-   Aviso quando um veículo ficar sem atualização de localização.
-   Indicação da última comunicação recebida e do horário
    correspondente.
-   Histórico simplificado do trajeto.
-   Mensagens rápidas predefinidas para situações comuns.
-   Possibilidade de uso de mapas offline, caso o escopo e os recursos
    permitam.

## Tecnologias e recursos que podem ser explorados

-   Aplicativo Android.
-   NFC.
-   Leitura e geração de QR Code.
-   Compartilhamento de links.
-   GPS e mapas.
-   Comunicação em tempo real pela internet.
-   LoRa e microcontroladores, por exemplo ESP32 com módulo de rádio
    compatível.
-   Armazenamento local e sincronização posterior.
-   Notificações.

## Observações de escopo

O projeto deve distinguir a comunicação pela internet da comunicação por
rádio. LoRa não fornece acesso à internet por si só: ele permite
transmitir pequenos pacotes de dados entre dispositivos compatíveis. A
solução precisará de um protocolo simples para identificar a viagem, os
participantes e as mensagens.

A frequência de atualização, a distância operacional e a quantidade de
dispositivos dependerão dos módulos escolhidos, das antenas, do ambiente
e das regras locais de uso do rádio. Não é necessário definir esses
parâmetros agora.
