# Projeto: Prestação de contas de viagens por voz e câmera

## Visão geral

Aplicativo móvel para registrar despesas de uma viagem de trabalho no momento em que acontecem. A pessoa fotografa o comprovante e explica o gasto por voz. Um agente de IA extrai os dados, organiza as despesas por viagem, pergunta sobre informações ausentes e prepara uma prestação de contas para revisão e envio.

O problema central é evitar que comprovantes e justificativas se percam entre a viagem e a elaboração do relatório. O aplicativo móvel é a ferramenta principal: acompanha a pessoa durante os deslocamentos e funciona mesmo quando não há conexão.

## Experiência no aplicativo móvel

Antes da viagem, o usuário pode consultar o período, o destino, a finalidade e as regras de despesas cadastradas para aquela atividade. Durante a viagem, ele pode:

- Fotografar recibos, notas ou bilhetes no momento da despesa.
- Ditar uma explicação curta, como “almoço durante a visita ao cliente”.
- Conferir e corrigir valor, data, estabelecimento, categoria e forma de pagamento extraídos do comprovante.
- Associar a despesa a uma viagem e a uma atividade específica.
- Registrar uma despesa sem comprovante, quando as regras permitirem, indicando a justificativa.
- Consultar totais por categoria e pendências antes de encerrar a viagem.
- Guardar imagens e registros localmente e sincronizá-los depois.

O registro por voz deve aceitar correção antes de produzir qualquer lançamento definitivo.

## Trabalho do agente de IA

O agente pode:

1. Combinar a fala com o texto reconhecido na imagem para preencher uma proposta de lançamento.
2. Identificar dados ausentes, ilegíveis ou contraditórios e pedir confirmação no celular.
3. Sugerir uma categoria com base nas regras da organização, mostrando por que a escolheu.
4. Apontar possíveis comprovantes duplicados ou despesas fora dos limites cadastrados.
5. Organizar as despesas em ordem cronológica e preparar um relatório com comprovantes anexos.

As regras de reembolso devem ser configuradas e conferidas por pessoas responsáveis. A IA ajuda a revisar e organizar; a aprovação e o pagamento continuam sob responsabilidade da organização.

## Exemplo de uso

Uma profissional fotografa o recibo de uma corrida e dita: “Transporte do hotel para a reunião com o fornecedor”. O aplicativo identifica a data e o valor, mas não consegue ler o nome do estabelecimento. O agente pede a confirmação desse campo e associa o gasto à viagem. No fim, a profissional revisa todas as despesas e gera o relatório.

## Primeira versão demonstrável

Para uma dupla, o recorte inicial pode incluir:

1. Cadastro simples de uma viagem e de algumas categorias de despesa.
2. Captura de comprovante pela câmera e explicação por voz.
3. Extração de texto da imagem, preenchimento sugerido e correção manual.
4. Armazenamento local e sincronização posterior.
5. Lista de pendências e geração de um relatório revisável.

Uma política de reembolso pequena e fictícia permite demonstrar a detecção de exceções sem integração com sistemas financeiros reais.

## Evoluções possíveis

- Detecção de comprovantes duplicados em viagens diferentes.
- Integração com sistemas de viagens, projetos ou contabilidade.
- Acompanhamento do processo de análise e aprovação.
- Relatórios por equipe, centro de custo ou atividade.
- Leitura de documentos em diferentes formatos e moedas.

## Cuidados importantes

- Texto extraído de imagens e transcrições pode conter erros; valores e datas exigem conferência.
- Comprovantes podem conter dados pessoais e financeiros. O acesso e o armazenamento precisam ser protegidos.
- Uma despesa marcada como possível exceção não deve ser automaticamente rejeitada.
- A localização do aparelho não é necessária para comprovar todos os gastos e deve ser opcional se usada.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android, câmera, microfone e notificações.
- Reconhecimento de texto em imagens e transcrição de fala.
- Armazenamento local e sincronização posterior.
- Backend para viagens, regras, comprovantes e relatórios.
- Agente de IA para revisão interativa dos registros.

## Referências técnicas iniciais

- [Reconhecimento de texto no Android](https://developers.google.com/ml-kit/vision/text-recognition/v2/android).
- [Reconhecimento de fala no Android](https://developer.android.com/reference/android/speech/SpeechRecognizer).
- [Arquitetura offline no Android](https://developer.android.com/topic/architecture/data-layer/offline-first).
