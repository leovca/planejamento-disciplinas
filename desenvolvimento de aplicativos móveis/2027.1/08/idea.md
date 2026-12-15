# Projeto: Aprendizado de idiomas com conversas por IA e revisão espaçada

## Visão geral

Aplicativo móvel de aprendizado de idiomas que combina um curso em sequência com leitura, escuta, escrita e conversas por voz com um avatar. A IA gera textos, áudios e situações de diálogo adequados ao estágio do estudante. Um algoritmo de revisão espaçada acompanha palavras e expressões para decidir o que apresentar, o que praticar novamente e quando avançar.

O inglês pode ser o primeiro idioma oferecido. A estrutura deve permitir outros idiomas futuramente, sem exigir que a primeira versão implemente vários cursos.

## Problema e objetivo

Um curso linear apresenta conteúdos em ordem, mas estudantes diferentes esquecem e dominam palavras em ritmos distintos. Conversas livres oferecem prática, mas podem introduzir vocabulário demais ou não retomar dificuldades anteriores. A proposta conecta os dois caminhos: o curso introduz conteúdos de forma planejada, e o sistema adapta exercícios e conversas com base nas evidências de aprendizagem de cada pessoa.

## Aplicativo móvel

No celular, o estudante pode:

- Seguir unidades de um curso com objetivos, diálogos, textos, áudios e atividades curtas.
- Ouvir frases e textos em velocidade normal ou reduzida.
- Gravar respostas orais, comparar com a transcrição e repetir tentativas.
- Fazer uma “ligação” dentro do aplicativo para conversar por voz com um avatar.
- Consultar palavras, expressões, exemplos e revisões previstas para o dia.
- Receber lembretes de revisão e acompanhar o próprio progresso.

A ligação é uma experiência de áudio em tempo real dentro do app, com interface visual de chamada e avatar animado. Não depende de realizar uma chamada telefônica convencional. O avatar deve manter o contexto da conversa e responder de acordo com o nível e o cenário escolhido.

## Curso em sequência

O curso define uma progressão pedagógica: temas, funções comunicativas, estruturas e vocabulário-alvo. Uma sequência inicial de inglês poderia começar com apresentações, rotina, compras e pedidos de informação. Cada unidade contém:

1. Conteúdo de introdução com exemplos revisados.
2. Atividades de compreensão de texto e áudio.
3. Prática de recuperação, em que o estudante precisa lembrar ou usar o conteúdo sem receber a resposta pronta.
4. Uma situação de conversa relacionada ao tema.
5. Revisões posteriores das palavras e expressões trabalhadas.

A IA pode criar variações de textos, áudios e exercícios a partir dos objetivos da unidade. O conteúdo gerado precisa respeitar o nível, o tema e um conjunto controlado de palavras novas. O curso oferece a sequência; o algoritmo personaliza o ritmo.

## Conversas com avatar

O estudante escolhe uma situação, como pedir informação, fazer uma compra ou conversar sobre o dia. Durante a chamada, o avatar pode falar mais devagar, repetir, reformular ou dar uma dica quando solicitado. O sistema registra eventos relevantes para o aprendizado, sem interromper constantemente a conversa para corrigir cada erro.

Ao final, o aplicativo apresenta um retorno curto e verificável:

- O que o estudante conseguiu comunicar.
- Palavras e expressões usadas espontaneamente ou com ajuda.
- Palavras que apareceram na conversa e merecem revisão.
- Trechos em que houve dificuldade de compreensão ou formulação.
- Observações de pronúncia, quando houver evidência suficiente, com exemplos de áudio para ouvir e tentar novamente.
- Uma sugestão de próxima atividade.

O estudante deve poder rever ou apagar a gravação e corrigir a transcrição. Uma transcrição incorreta não pode ser tratada automaticamente como erro de pronúncia.

## Modelo de conhecimento por palavra ou expressão

O sistema acompanha itens lexicais como palavras em um sentido específico e expressões frequentes, por exemplo “take a break”. Para cada item, registra evidências separadas de:

- **Exposição:** apareceu em texto ou áudio efetivamente apresentado ao estudante.
- **Reconhecimento:** o estudante demonstrou entender o item ao ler ou ouvir.
- **Recuperação:** conseguiu lembrar o significado ou a forma sem ver a resposta.
- **Produção:** usou o item corretamente em fala ou escrita, de forma espontânea ou após uma dica.
- **Pronúncia:** sua fala foi compreensível naquele contexto, quando a análise de áudio for confiável.

O painel pode resumir essas evidências em um nível de familiaridade, mas deve permitir ver as dimensões separadamente. Ouvir uma palavra muitas vezes aumenta a exposição; por si só, isso não comprova que a pessoa consegue usá-la. Uma palavra também pode ser conhecida na leitura e ainda difícil de compreender na fala.

## Revisão espaçada e introdução de palavras

Cada item possui um histórico de tentativas e uma próxima data de revisão. Uma primeira versão do algoritmo pode seguir estas regras:

1. Apresentar primeiro as revisões vencidas ou próximas do vencimento.
2. Usar respostas de recuperação ativa para ajustar o intervalo: acerto seguro amplia o intervalo; erro ou necessidade de dica reduz o intervalo.
3. Dar menos peso a exposições passivas do que a acertos em atividades de compreensão e produção.
4. Introduzir palavras novas quando o volume de revisões estiver administrável e quando as palavras forem necessárias para a próxima unidade ou conversa.
5. Retomar itens difíceis em formatos variados: escuta, leitura, resposta oral, escrita e diálogo.
6. Considerar um item mais consolidado somente após acertos distribuídos no tempo, em vez de um grande número de repetições na mesma sessão.

Um agendador como o FSRS pode servir de referência para estimar dificuldade, estabilidade da memória e probabilidade de lembrança. O projeto deve definir como transformar respostas de atividades linguísticas em avaliações de revisão; simples menções durante uma conversa não equivalem a uma resposta correta de cartão.

## Relação entre curso, conversas e revisões

O planejamento diário pode combinar três filas: revisões devidas, objetivo da unidade atual e vocabulário útil para a conversa escolhida. O avatar recebe uma seleção pequena de itens para tentar inserir naturalmente no diálogo. Se o estudante usá-los com sucesso, isso gera evidência para o perfil; se apenas ouvi-los, o registro é de exposição. Depois da chamada, as dificuldades alimentam as próximas revisões e podem ajustar o ritmo do curso.

## Primeira versão demonstrável

Para uma dupla, um recorte possível é:

1. Aplicativo móvel com três unidades iniciais de inglês e um conjunto limitado de palavras e expressões-alvo.
2. Exercícios de leitura, escuta e recuperação com registro de acertos, erros e dicas.
3. Algoritmo simples de revisão espaçada com próxima data por item.
4. Uma ou duas situações de ligação com avatar, usando reconhecimento e síntese de fala.
5. Resumo pós-ligação com transcrição, itens praticados e sugestão de revisão.
6. Painel que distingue exposição, reconhecimento e uso de cada item.

Esse recorte testa a integração entre curso, conversa e memória antes de expandir a animação do avatar, os níveis do curso ou a avaliação automática de pronúncia.

## Evoluções possíveis

- Trilhas alinhadas a níveis de referência para idiomas, com conteúdo revisado por professores.
- Personalização do agendador com o histórico real de revisões do estudante.
- Conversas com personagens e situações diferentes.
- Geração controlada de histórias e podcasts curtos com o vocabulário estudado.
- Avaliação de inteligibilidade e padrões específicos de pronúncia, validada com falantes diversos.
- Prática em pares com outra pessoa, usando a IA para sugerir atividades e revisar a conversa posteriormente.
- Recursos locais para escuta e revisão sem conexão, conforme a capacidade do aparelho.

## Cuidados importantes

- O reconhecimento de fala pode errar, especialmente com aprendizes e sotaques diversos. O retorno de pronúncia deve ser uma sugestão específica e revisável, sem atribuir uma nota definitiva apenas pela transcrição.
- O objetivo da pronúncia é favorecer a compreensão; o aplicativo não deve exigir imitação de um único sotaque.
- Textos, exemplos e correções gerados por IA precisam ser apropriados ao nível e podem exigir revisão editorial.
- Áudios de conversas são dados pessoais. O aplicativo deve explicar a finalidade da gravação, controlar a retenção e permitir exclusão.
- A chamada precisa oferecer uma saída simples quando houver falha de conexão, latência alta ou reconhecimento incorreto.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android com microfone, reprodução de áudio, notificações e armazenamento local.
- Reconhecimento de fala, síntese de voz e geração de texto.
- Serviço de conversa por voz com manutenção do contexto.
- Algoritmo de revisão espaçada e banco de eventos de aprendizagem.
- Interface de avatar durante a ligação, inicialmente simples.

## Referências iniciais

- [FSRS: algoritmo de revisão espaçada](https://github.com/open-spaced-repetition/free-spaced-repetition-scheduler).
- [Quadro Europeu Comum de Referência para Línguas: volume complementar](https://www.coe.int/en/web/common-european-framework-reference-languages/cefr-companion-volume-and-its-language-versions).
- [Reconhecimento de fala no Android](https://developer.android.com/reference/android/speech/SpeechRecognizer).
- [Estudo sobre limites da avaliação automática de pronúncia](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0354603).
