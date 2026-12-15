# Projeto: Assistente móvel para vendas externas

## Visão geral

Aplicativo para representantes que visitam clientes presencialmente. O celular reúne a preparação da visita, a consulta ao catálogo, o registro de pedidos por voz ou leitura de códigos, as fotos autorizadas do ponto de venda e os compromissos assumidos. Um agente de IA organiza essas informações, propõe o próximo passo comercial e prepara pedidos e propostas para conferência do representante.

A proposta atende a uma rotina de venda em campo entre empresas ou entre fornecedor e estabelecimento. Ela se diferencia de uma loja virtual: o representante conversa com o cliente, observa a situação local e registra decisões durante a visita.

## Antes da visita

No aplicativo, o representante pode consultar o histórico do cliente, os pedidos anteriores, os produtos do catálogo, a tabela de preços autorizada, a disponibilidade informada pelo fornecedor e as pendências da última visita. O agente resume os pontos que merecem atenção e ajuda a montar um roteiro de conversa.

## Durante a visita pelo aplicativo móvel

O representante pode:

- Localizar o cliente e consultar as informações necessárias sem depender continuamente de internet.
- Ler códigos de barras ou QR Codes de produtos para adicioná-los a um pedido em preparação.
- Ditar itens, quantidades, objeções e acordos feitos na conversa.
- Fotografar prateleiras ou produtos, com autorização, para registrar falta de itens, exposição e concorrência observada.
- Comparar o pedido proposto com preços, disponibilidade e condições previamente cadastradas.
- Mostrar ao cliente um resumo dos itens antes de confirmar o pedido.
- Registrar tarefas de retorno, como enviar uma amostra ou esclarecer uma condição comercial.

O agente pode interpretar uma fala como “quero mais seis unidades do produto X” e preparar a alteração, mas o representante deve confirmar produto, quantidade, preço e condições antes de finalizar.

## Trabalho do agente de IA

1. Preparar um resumo da visita com base no histórico do cliente.
2. Converter falas e anotações em uma proposta estruturada de pedido.
3. Perguntar quando houver ambiguidade em nomes, quantidades ou prazos.
4. Apontar divergências entre o pedido e o catálogo ou a disponibilidade cadastrada.
5. Organizar objeções, oportunidades e compromissos assumidos.
6. Preparar um resumo pós-visita e uma lista de ações de acompanhamento.

A análise de fotos do ponto de venda e a sugestão de produtos adicionais são evoluções possíveis. As sugestões devem usar dados verificáveis do catálogo e do histórico, sem inventar disponibilidade ou condições comerciais.

## Exemplo de uso

Em uma visita a um mercado, o representante lê o código de um produto, dita o pedido de reposição e fotografa uma prateleira vazia. O agente acrescenta os itens a um rascunho, avisa que um produto não aparece como disponível e pergunta se deve registrá-lo como interesse para uma próxima visita. O representante revisa a proposta com o cliente e confirma o pedido.

## Primeira versão demonstrável

Para uma dupla, o recorte inicial pode usar um catálogo e clientes de demonstração:

1. Consultar cliente, catálogo, preços e histórico no celular.
2. Registrar uma visita por voz e adicionar itens por leitura de código ou seleção.
3. Gerar um rascunho de pedido com quantidades e valores verificáveis.
4. Detectar dados ambíguos e pedir confirmação.
5. Salvar compromissos e produzir um resumo da visita.
6. Sincronizar os registros após um período sem conexão.

Esse fluxo já mostra a função do aplicativo móvel durante uma visita realista. Reconhecimento visual de prateleiras, planejamento de rotas e integração com ERP podem vir depois.

## Evoluções possíveis

- Comparação de fotos de prateleiras em visitas diferentes.
- Identificação assistida de produtos ausentes ou mal posicionados.
- Sugestão de reposição baseada em histórico e disponibilidade.
- Planejamento da agenda e da rota diária de visitas.
- Geração de propostas para aprovação e compartilhamento com o cliente.
- Acompanhamento de pedidos e compromissos após a visita.

## Cuidados importantes

- Preços, descontos, estoque e prazos devem vir de fontes cadastradas e ser confirmados antes do pedido.
- Fotos do estabelecimento e informações comerciais exigem autorização e controle de acesso.
- A transcrição de voz pode confundir produtos e quantidades; o pedido precisa de revisão explícita.
- O aplicativo deve distinguir pedido rascunhado, confirmado pelo representante e aceito pelo fornecedor.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android, câmera, microfone, leitura de códigos e notificações.
- Armazenamento local e sincronização posterior.
- Backend para catálogo, clientes, visitas e pedidos.
- Agente de IA para preparação, interpretação de registros e acompanhamento.

## Referências técnicas iniciais

- [Leitura de códigos no Android](https://developers.google.com/ml-kit/vision/barcode-scanning/android).
- [Reconhecimento de fala no Android](https://developer.android.com/reference/android/speech/SpeechRecognizer).
- [Arquitetura offline no Android](https://developer.android.com/topic/architecture/data-layer/offline-first).
