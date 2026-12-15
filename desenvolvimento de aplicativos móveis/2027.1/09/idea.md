# Projeto: Inspeção de campo com NFC, QR Code e fotos assistidas por IA

## Visão geral

Aplicativo móvel para equipes que fazem rondas de inspeção em prédios, laboratórios, escolas ou instalações industriais: extintores, quadros elétricos, bebedouros, elevadores, equipamentos de laboratório. O inspetor identifica cada item por NFC ou QR Code, responde a um checklist e registra fotos e observações. Um agente de IA ajuda a descrever problemas, verificar se o checklist está completo e priorizar ocorrências.

O problema central é que inspeções em papel ou planilha se perdem, são preenchidas depois da ronda e não deixam evidência de que o item foi realmente visitado. O celular é a ferramenta principal: funciona em subsolos e áreas sem sinal e comprova a presença no local.

## Experiência no aplicativo móvel

Ao iniciar uma ronda, o inspetor vê a lista de itens previstos e o que já foi feito. Em cada ponto, ele pode:

- Aproximar o celular da etiqueta NFC ou escanear o QR Code do equipamento.
- Responder ao checklist específico daquele tipo de item (conforme, não conforme, não se aplica).
- Fotografar o item e marcar na imagem o ponto do problema.
- Ditar uma observação por voz e revisar a transcrição.
- Consultar o histórico de inspeções e ocorrências anteriores do mesmo item.
- Concluir a ronda mesmo sem conexão e sincronizar depois.

Itens esquecidos ficam destacados antes do encerramento da ronda.

## Trabalho do agente de IA

O agente pode:

1. Transformar fala e foto em uma descrição objetiva da ocorrência, para revisão do inspetor.
2. Sugerir campos do checklist com base na imagem, sempre como proposta a confirmar.
3. Comparar a foto atual com a anterior do mesmo item e apontar diferenças aparentes.
4. Agrupar ocorrências repetidas e sugerir uma ordem de prioridade com justificativa.
5. Redigir o relatório da ronda e a solicitação de manutenção.

A classificação final de risco e a decisão de interditar um equipamento pertencem a pessoas responsáveis, não à IA.

## Exemplo de uso

Um técnico escaneia a etiqueta de um extintor e responde ao checklist. Ao fotografar o item, o agente observa que o lacre parece ausente e pede confirmação. O técnico confirma e dita: “Lacre rompido, pressão no verde”. O aplicativo registra a ocorrência com foto e horário, e ela aparece na lista de manutenção da ronda.

## Primeira versão demonstrável

Para uma dupla, o recorte inicial pode incluir:

1. Cadastro de dois ou três tipos de item, cada um com checklist próprio.
2. Identificação por QR Code e, se o aparelho permitir, por etiqueta NFC.
3. Registro de resposta, foto e observação por voz.
4. Armazenamento local e sincronização posterior com um backend simples.
5. Relatório da ronda com itens visitados, ocorrências e pendências.

Etiquetas QR impressas e algumas NFC baratas permitem demonstrar a ronda no próprio campus.

## Evoluções possíveis

- Agendamento automático de rondas e lembretes de itens vencidos.
- Painel para gestores com mapa de ocorrências.
- Assinatura digital do inspetor e do responsável.
- Integração com sistemas de chamados de manutenção.
- Detecção de padrões de falha por tipo de equipamento.

## Cuidados importantes

- Uma etiqueta NFC ou QR Code pode ser copiada. A presença no local é uma evidência, não uma prova definitiva.
- A análise de imagens pode errar e não substitui a inspeção humana de itens críticos de segurança.
- Fotos podem captar pessoas ou áreas restritas; o aplicativo deve orientar o uso e controlar o acesso.
- A localização do aparelho, se usada para validar a ronda, deve ser opcional e explicada ao inspetor.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android com NFC, câmera, microfone e notificações.
- Leitura de QR Code.
- Armazenamento local e sincronização posterior.
- Transcrição de fala e análise de imagens.
- Backend para itens, checklists, rondas e relatórios.

## Referências técnicas iniciais

- [NFC básico no Android](https://developer.android.com/develop/connectivity/nfc/nfc).
- [Leitura de código de barras e QR Code com ML Kit](https://developers.google.com/ml-kit/vision/barcode-scanning/android).
- [Arquitetura offline no Android](https://developer.android.com/topic/architecture/data-layer/offline-first).
