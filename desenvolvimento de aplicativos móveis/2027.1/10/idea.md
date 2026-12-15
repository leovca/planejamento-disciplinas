# Projeto: Avaliações acessíveis assistidas por IA para estudantes com deficiência visual

> Versão preliminar para discussão. Vários pontos abaixo ainda estão em aberto e serão refinados.

## Visão geral

Aplicativo móvel que apoia professores e estudantes com dificuldade de visão na realização de avaliações, aumentando a autonomia do estudante. O professor carrega a prova; o estudante interage com ela por voz, toque e leitor de tela, responde às questões e conta com a assistência de uma IA, dentro dos limites definidos pelo professor.

O projeto nasce de uma pesquisa de apoio a professores e estudantes com deficiência visual na execução de avaliações.

## Problema e objetivo

Estudantes com baixa visão ou cegueira dependem, com frequência, de um ledor ou de uma versão adaptada da prova, preparada às pressas. Isso reduz a autonomia, depende da disponibilidade de outra pessoa e pode expor a pessoa em sala. O objetivo é permitir que o estudante faça a prova de forma mais independente, com material acessível e preparado com antecedência pelo professor.

## Fluxo geral

1. O professor carrega a prova (texto, PDF ou imagem) e configura as regras da avaliação.
2. O sistema extrai e estrutura as questões; a IA propõe descrições de figuras, gráficos e fórmulas.
3. O professor revisa e corrige a versão acessível antes de liberar.
4. O estudante faz a prova no aplicativo, ouvindo e respondendo.
5. As respostas e o registro da interação ficam disponíveis para o professor.

## Experiência do estudante

- Ouvir enunciados e alternativas em velocidade ajustável.
- Pedir repetição de uma questão, alternativa ou trecho.
- Navegar entre questões por comandos de voz, gestos ou leitor de tela.
- Responder por voz ou teclado, com confirmação antes de gravar a resposta.
- Revisar e alterar respostas antes de enviar.
- Ver, por voz, o tempo restante e as questões ainda sem resposta.
- Ajustar fonte, contraste, voz e velocidade conforme a preferência pessoal.

## Experiência do professor

- Carregar a prova e revisar o texto extraído.
- Conferir e editar descrições de figuras, tabelas e fórmulas.
- Definir o que a IA pode ou não fazer em cada prova.
- Acompanhar o envio das respostas e o registro de uso da assistência.

## Papel da IA (ponto central em aberto)

Possíveis níveis de assistência, configuráveis por prova:

1. **Leitura:** apenas ler e repetir o conteúdo.
2. **Descrição:** descrever figuras, gráficos, tabelas e fórmulas.
3. **Interação sobre a prova:** responder perguntas sobre o enunciado, como "o que a questão pede?".
4. **Apoio conceitual:** explicar conceitos. Esse nível pode revelar respostas e deve ser desativado por padrão.

A IA não deve avaliar nem sugerir respostas, salvo definição explícita do professor. Qualquer conteúdo gerado deve ser tratado como apoio, não como fonte oficial da prova.

## Questões em aberto

- Público: cegueira, baixa visão ou ambos, e a diversidade de tecnologias assistivas que já usam.
- Papel exato da IA: "assistente" ou algo além disso.
- Tipos de questão: objetivas, discursivas, cálculos e fórmulas.
- Como registrar o uso da IA com transparência, sem criar vigilância excessiva.
- Se o aplicativo deve funcionar sem internet durante a prova.
- Integração com sistemas de avaliação já usados na instituição.
- Escola ou professor parceiro para validação.

## Primeira versão demonstrável

Para uma dupla, um recorte possível:

1. Cadastro simples de uma prova objetiva, com texto digitado ou extraído de PDF.
2. Revisão do texto pelo professor e liberação da prova.
3. Aplicativo do estudante com leitura em voz alta e navegação entre questões.
4. Resposta por voz ou toque, com confirmação.
5. Descrição de uma figura por IA, revisada previamente pelo professor.
6. Relatório simples de respostas e uso da assistência.

Questões discursivas, fórmulas complexas e a assistência conceitual ficam para etapas posteriores.

## Evoluções possíveis

- Suporte a questões discursivas, com ditado e revisão.
- Leitura e ditado de fórmulas matemáticas.
- Integração com Braille display e outras tecnologias assistivas.
- Prova adaptada gerada a partir de materiais já existentes, sempre com revisão docente.
- Painel para professores com análise de acessibilidade das provas.
- Estudo de usabilidade com estudantes e professores.

## Cuidados importantes

- A deficiência visual é dado sensível. Dados do estudante precisam de proteção e consentimento.
- Provas e respostas são dados confidenciais. É preciso definir o que fica no aparelho, no servidor e em serviços de IA externos.
- A IA pode errar ao descrever figuras ou fórmulas. A revisão do professor antes da liberação é essencial.
- O uso de IA em avaliações deve seguir as regras da instituição e ser transparente para estudante e professor.
- Estudantes com deficiência devem participar do desenho e dos testes, e não apenas da avaliação final.
- A solução não deve criar constrangimento ou diferenças de tratamento entre estudantes.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android com TalkBack, síntese e reconhecimento de fala e fones de ouvido.
- Extração de texto de PDF e imagens (OCR).
- IA para descrição de imagens e interação com o conteúdo da prova.
- Backend para provas, respostas e registros.
- Armazenamento local e sincronização posterior.

## Referências técnicas iniciais

- [Acessibilidade no Android](https://developer.android.com/guide/topics/ui/accessibility).
- [Reconhecimento de fala no Android](https://developer.android.com/reference/android/speech/SpeechRecognizer).
- [Reconhecimento de texto no Android](https://developers.google.com/ml-kit/vision/text-recognition/v2/android).
- [WCAG: diretrizes de acessibilidade para conteúdo web](https://www.w3.org/WAI/standards-guidelines/wcag/).
