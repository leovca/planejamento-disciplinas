# Projeto: Navegação assistiva em ambientes internos por áudio e vibração

## Visão geral

Aplicativo móvel que ajuda pessoas com deficiência visual, ou que não conhecem o local, a se orientar dentro de edifícios como campus, hospital ou terminal. Onde o GPS não funciona bem, o aplicativo usa sinais de beacons Bluetooth de baixa energia (BLE) instalados em pontos conhecidos, sensores de movimento do celular e instruções por voz e vibração.

O problema central é que a navegação interna costuma depender de placas visuais e de ajuda de terceiros. O aplicativo oferece instruções curtas e confiáveis, desenhadas para uso com o celular no bolso ou na mão e sem olhar a tela.

## Experiência no aplicativo móvel

O usuário pode:

- Dizer ou escolher o destino, como “biblioteca” ou “sala 204”.
- Receber instruções curtas por voz, como “siga em frente 15 passos, depois porta à direita”.
- Sentir vibrações distintas para indicar curva, chegada ou desvio de rota.
- Pedir que a última instrução seja repetida.
- Ativar rotas acessíveis, evitando escadas e priorizando rampas e elevadores.
- Consultar pontos de referência próximos, como banheiros, saídas e elevadores.
- Usar o aplicativo com leitor de tela e contraste alto.

A interface deve ser operável sem depender da visão, e as instruções, testadas com usuários reais.

## Posicionamento e mapa interno

Beacons BLE em pontos conhecidos fornecem uma estimativa aproximada de proximidade. O acelerômetro, o giroscópio e o magnetômetro ajudam a estimar passos e direção entre os beacons. O mapa interno é um grafo simples de corredores, portas, escadas e elevadores, com atributos de acessibilidade.

A estimativa de posição é imprecisa e varia com paredes, pessoas e interferência. O aplicativo deve comunicar incerteza em vez de fingir exatidão, e pedir confirmação ao passar por marcos conhecidos.

## Trabalho do agente de IA

O agente pode:

1. Converter pedidos em linguagem natural em destinos do mapa.
2. Reescrever rotas em instruções curtas, na ordem e no nível de detalhe preferidos pelo usuário.
3. Responder perguntas sobre o ambiente, como “onde fica o banheiro mais próximo?”, usando apenas o mapa cadastrado.
4. Descrever o que a câmera enxerga quando o usuário solicitar, deixando claro que a descrição pode errar.

O cálculo da rota deve ser determinístico, feito sobre o grafo do mapa. A IA ajuda na interação e na descrição, não na decisão de segurança.

## Primeira versão demonstrável

Para uma dupla, o recorte inicial pode incluir:

1. Mapa de um andar ou corredor do campus com cerca de oito pontos de interesse.
2. Quatro a seis beacons BLE (ou ESP32 simulando beacons) em pontos fixos.
3. Estimativa de posição por proximidade e contagem de passos.
4. Rota entre dois pontos com instruções por voz e vibração.
5. Opção de rota acessível e comando de repetir instrução.

Uma avaliação com poucos voluntários, com consentimento, mostra onde as instruções confundem.

## Evoluções possíveis

- Edição colaborativa do mapa por equipes do local.
- Integração com navegação externa ao entrar e sair do prédio.
- Alertas de obras, elevadores fora de serviço ou áreas bloqueadas.
- Uso de câmera para reconhecer placas de sala.
- Suporte a fones com áudio espacial.

## Cuidados importantes

- O aplicativo é uma ajuda complementar. Não deve ser usado como única fonte de orientação em situações de risco, como escadas e saídas de emergência.
- Erros de posição podem levar o usuário a lugares inesperados; a rota precisa permitir parar, repetir e pedir ajuda.
- Descrições de imagens por IA podem estar erradas e precisam avisar isso.
- O histórico de deslocamento é dado sensível e deve ficar no aparelho sempre que possível.
- Pessoas com deficiência devem participar do desenho e dos testes, e não apenas da avaliação final.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android com Bluetooth BLE, sensores de movimento, vibração e microfone.
- Síntese e reconhecimento de fala; TalkBack e recursos de acessibilidade.
- Beacons BLE ou ESP32.
- Grafo de navegação e algoritmo de menor caminho.
- Agente de IA para linguagem natural e descrição.

## Referências técnicas iniciais

- [Visão geral de Bluetooth Low Energy no Android](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview).
- [Acessibilidade no Android](https://developer.android.com/guide/topics/ui/accessibility).
- [Sensores de movimento no Android](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion).
