# Projeto: Mapeamento colaborativo da qualidade de estradas

## Visão geral

Sistema para identificar e acompanhar as condições de estradas, especialmente vias rurais. O aplicativo móvel registra o trajeto e combina localização, movimento do veículo e imagens da pista. Um módulo opcional com ESP32 e câmera pode fazer capturas independentes e enviá-las a um servidor. Os resultados aparecem como uma camada sobre um mapa baseado em dados do OpenStreetMap.

O objetivo é mostrar onde existem buracos, trechos muito irregulares e mudanças no tipo de superfície, como asfalto, terra ou cascalho. O mapa também deve indicar quando e como cada trecho foi observado, pois a condição de uma estrada muda com o tempo.

## Coleta pelo aplicativo móvel

Durante um percurso, o celular pode:

- Registrar a rota por GPS e o horário de cada observação.
- Capturar dados do acelerômetro e, quando disponível, do giroscópio para detectar impactos e irregularidades.
- Capturar imagens periódicas da pista ou fotos acionadas após um impacto suspeito.
- Permitir que a pessoa marque manualmente buracos, lama, erosões e outros problemas.
- Guardar dados localmente quando não houver internet e enviá-los depois.

As imagens e os dados dos sensores são complementares. Um impacto isolado pode ser causado por uma lombada, uma frenagem ou pela forma como o celular está preso ao veículo; a imagem e a confirmação de outros percursos ajudam a interpretar o evento.

## Análise das imagens

O servidor recebe imagens associadas à posição e ao horário da captura. O processamento pode buscar:

- Tipo aparente da superfície: asfalto, terra, cascalho ou outra categoria definida no projeto.
- Buracos e danos visíveis na pista.
- Presença de água, lama ou obstruções, se houver dados suficientes para avaliar essas classes.
- Evidências para confirmar ou revisar os eventos detectados pelos sensores.

Uma primeira versão pode classificar imagens ou pequenos trechos com revisão humana. A detecção automática de buracos e uma pontuação geral de qualidade podem ser acrescentadas depois de reunir e rotular exemplos locais. Cada resultado automático deve registrar a confiança da classificação e permitir correção, sem apresentar uma inferência incerta como fato.

## Módulo opcional com ESP32 e câmera

Um módulo instalado no veículo pode capturar imagens da pista sem depender da câmera do celular. Para que cada imagem apareça no lugar correto do mapa, o módulo precisa receber localização e horário do celular ou ter um receptor GPS próprio.

Possíveis formas de envio:

1. **Via celular:** o ESP32 transfere as imagens por Wi-Fi local para o aplicativo, que acrescenta localização e sincroniza com o servidor quando houver internet.
2. **Direto ao servidor:** o módulo usa uma conexão Wi-Fi disponível no veículo ou em um ponto de parada; nesse caso, precisa armazenar as imagens até conseguir enviá-las.

O módulo pode incluir armazenamento local e um sensor de movimento para selecionar momentos de captura. O uso de câmera exige verificar resolução, iluminação, alimentação elétrica e fixação no veículo. Rádio LoRa pode transmitir pequenos eventos ou coordenadas, mas não é um caminho adequado para o envio rotineiro das imagens.

## Mapa e resultados

O aplicativo e um painel web podem mostrar uma camada própria sobre o mapa:

- Trechos classificados por tipo de superfície e condição observada.
- Pontos de buracos ou outros problemas, com evidência visual quando disponível.
- Data da última observação e quantidade de passagens que confirmaram o resultado.
- Filtros por tipo de problema, gravidade estimada e período.
- Comparação de um trecho em datas diferentes, para mostrar melhora ou deterioração.

O OpenStreetMap fornece a base cartográfica. As observações, fotos e classificações ficam no banco de dados do projeto e são exibidas como uma camada separada. O uso de mapas e imagens de terceiros deverá respeitar atribuição, licenças e política do provedor de mapas escolhido.

## Primeira versão demonstrável

Para uma dupla, o recorte inicial pode ser um trajeto curto conhecido:

1. Registrar GPS e acelerômetro durante o percurso.
2. Permitir fotos manuais ou capturas em pontos selecionados.
3. Armazenar as observações offline e sincronizá-las depois.
4. Classificar manualmente as fotos como asfalto, terra ou cascalho e marcar buracos visíveis.
5. Exibir rota, fotos, impactos e classificações no mapa.

Esse recorte permite testar o fluxo completo antes de incluir análise automática de imagens ou hardware adicional.

## Evoluções possíveis

- Classificação automática do tipo de superfície.
- Detecção visual de buracos e comparação com eventos do acelerômetro.
- Cálculo de um indicador de condição por trecho, com critérios explícitos.
- Confirmação colaborativa por vários usuários e percursos.
- Módulo ESP32 com câmera e armazenamento local.
- Priorização de manutenção com base em gravidade, frequência de uso e data das observações.
- Exportação de relatórios para equipes responsáveis pelas vias.

## Cuidados de implementação

- A posição do GPS e o instante da imagem precisam ser sincronizados; pequenos erros podem atribuir um buraco ao trecho errado.
- A velocidade, o tipo de veículo e a fixação do celular influenciam as leituras de movimento. A comparação entre percursos deve considerar esses fatores.
- A câmera deve apontar para a pista sem exigir interação do motorista durante a condução.
- Imagens que incluam rostos ou placas precisam de tratamento adequado antes de divulgação pública.
- A avaliação produz evidências sobre a via, não um laudo técnico automático. Resultados incertos devem continuar visíveis como hipóteses a confirmar.

## Referências técnicas iniciais

- [Sensores de movimento no Android](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion).
- [Driver de câmera para ESP32 da Espressif](https://github.com/espressif/esp32-camera).
- [Política de uso dos mapas do OpenStreetMap](https://operations.osmfoundation.org/policies/tiles/).
