# Projeto: Caderno de campo para pequenas hortas e lavouras com sensores e diagnóstico por foto

## Visão geral

Aplicativo móvel para produtores de hortas, quintais produtivos ou pequenas lavouras acompanharem o cultivo no próprio terreno. O produtor fotografa folhas, frutos e pragas, registra o que fez (rega, adubo, poda, colheita) e, opcionalmente, recebe leituras de sensores de umidade do solo e temperatura conectados por Bluetooth. Um agente de IA organiza o caderno e sugere hipóteses sobre problemas observados.

O problema central é que muitas decisões são tomadas de memória e sem histórico, e que o sinal de internet é fraco ou inexistente no campo. O aplicativo precisa funcionar offline, com o celular como principal instrumento.

## Experiência no aplicativo móvel

O produtor pode:

- Cadastrar canteiros ou talhões, com espécie, data de plantio e localização no mapa.
- Registrar atividades por voz, como “reguei o canteiro 2 por vinte minutos”.
- Fotografar plantas e receber, no próprio aparelho, hipóteses sobre o problema com nível de confiança.
- Ver leituras de sensores (umidade do solo, temperatura) em gráficos simples por canteiro.
- Receber lembretes de tarefas, como rega, colheita ou nova foto de acompanhamento.
- Consultar a linha do tempo de cada canteiro com fotos, atividades e leituras.
- Exportar um resumo da safra.

Os sensores são opcionais: o caderno funciona apenas com fotos e registros.

## Sensores de baixo custo

Um módulo com ESP32 e sensor de umidade do solo pode enviar leituras por Bluetooth quando o celular estiver por perto, guardando localmente as medições anteriores. O aplicativo sincroniza o histórico ao se conectar. Sensores baratos variam muito entre unidades e exigem calibração; o aplicativo deve mostrar tendências e faixas, não números como se fossem exatos.

## Trabalho do agente de IA

O agente pode:

1. Analisar uma foto e listar possíveis causas (pragas, deficiência de nutrientes, excesso de água), com confiança e o que falta saber.
2. Fazer perguntas simples para reduzir a dúvida, como “as manchas aparecem em folhas novas ou velhas?”.
3. Relacionar o problema com o histórico de rega, chuva e leituras do sensor.
4. Resumir a semana do canteiro e sugerir tarefas.
5. Redigir um relatório de safra a partir do caderno.

As respostas devem ser tratadas como hipóteses. Recomendações de defensivos ou tratamentos exigem validação de profissional habilitado ou fonte técnica confiável.

## Primeira versão demonstrável

Para uma dupla, o recorte inicial pode incluir:

1. Cadastro de canteiros e registro de atividades por voz ou texto.
2. Linha do tempo com fotos, armazenada localmente.
3. Diagnóstico por foto para um conjunto pequeno de culturas e problemas, com modelo no aparelho ou serviço remoto.
4. Um sensor de umidade com ESP32 enviando leituras por Bluetooth.
5. Gráfico por canteiro e lembretes de tarefas.

Uma horta pequena do campus ou de um voluntário serve como cenário de demonstração.

## Evoluções possíveis

- Treinamento do modelo com fotos locais, validadas por agrônomos.
- Integração com previsão do tempo e dados de chuva.
- Calendário de plantio regional.
- Compartilhamento de ocorrências de pragas entre produtores próximos.
- Ligação com o e-commerce de agricultura familiar para anunciar a colheita.

## Cuidados importantes

- Diagnósticos por imagem têm precisão limitada, variam com iluminação e cultura, e não substituem assistência técnica.
- Os dados dos sensores devem mostrar incerteza e passar por calibração.
- A localização da propriedade é dado sensível e deve ser opcional e controlada pelo produtor.
- O uso de agrotóxicos tem regras legais e de segurança; o aplicativo não deve recomendar doses.
- A interface deve ser simples, legível sob sol forte e usável com as mãos sujas, por exemplo com comandos de voz.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android com câmera, microfone, Bluetooth, GPS e notificações.
- Armazenamento local e sincronização posterior.
- Modelo de classificação de imagens no aparelho.
- ESP32 com sensor de umidade do solo.
- Agente de IA para perguntas, resumos e relatórios.

## Referências técnicas iniciais

- [Classificação de imagens com LiteRT no Android](https://ai.google.dev/edge/litert/android).
- [Arquitetura offline no Android](https://developer.android.com/topic/architecture/data-layer/offline-first).
- [Visão geral de Bluetooth Low Energy no Android](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview).
