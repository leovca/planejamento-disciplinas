# Projeto: Assistente móvel para atividades de extensão

## Visão geral

Aplicativo para estudantes e equipes que realizam projetos de extensão fora da sala de aula. Durante cada atividade, o participante usa o celular para registrar o que ocorreu por voz, texto, fotos e, quando fizer sentido, localização. Um agente de IA organiza os registros, identifica informações que faltam, relaciona as ações aos objetivos do projeto e prepara um diário de bordo e rascunhos de relatório para revisão da equipe.

O centro da proposta é o trabalho realizado no local da atividade: o aplicativo móvel acompanha o planejamento, a execução e o registro das evidências. Um painel web para o coordenador pode complementar o sistema, mas a experiência principal acontece no celular.

## Problema

As informações de uma ação de extensão frequentemente ficam espalhadas entre mensagens, fotos, áudios e anotações. Dias depois, torna-se difícil reconstruir o que foi feito, quais resultados foram observados e quais pendências ficaram para a próxima visita. A proposta é transformar os registros feitos no momento da atividade em informações organizadas, preservando a origem de cada afirmação.

## Aplicativo móvel durante a atividade

O participante pode:

- Consultar objetivos, roteiro, tarefas e materiais previstos para a visita.
- Iniciar uma atividade e registrar horário, equipe e local, com localização opcional.
- Ditar observações curtas e anexar fotos, vídeos ou documentos autorizados.
- Registrar atendimentos ou participantes por quantidade, quando aplicável, sem exigir identificação pessoal.
- Marcar tarefas concluídas, imprevistos e demandas para o retorno.
- Consultar um resumo parcial e corrigir registros antes de enviá-los.
- Continuar registrando sem internet e sincronizar quando houver conexão.

Exemplo: após uma oficina em uma comunidade rural, uma estudante dita: “Participaram 18 pessoas; demonstramos o uso do aplicativo; três pediram uma nova oficina sobre segurança digital”. O aplicativo guarda o áudio original, a transcrição revisável e o vínculo com aquela atividade.

## Agente de IA

O agente recebe os registros e o plano do projeto para:

1. Transcrever e estruturar os áudios em atividades, resultados, dificuldades e pendências.
2. Perguntar pelo celular sobre dados ausentes ou ambíguos enquanto a atividade ainda está recente.
3. Relacionar cada ação registrada a um objetivo ou etapa do projeto, mostrando a evidência usada.
4. Montar uma linha do tempo e um diário de bordo da equipe.
5. Preparar um rascunho de relatório periódico e uma lista de tarefas para a próxima ação.

As ações do agente devem ser verificáveis. Ele não deve inventar participantes, resultados ou avaliações de impacto. Informações estimadas ou não confirmadas precisam ser sinalizadas. O envio de relatórios ou mensagens a terceiros depende de revisão e decisão de uma pessoa responsável.

## Visão do coordenador

Uma interface complementar pode permitir ao coordenador acompanhar as atividades registradas, revisar evidências, comentar pendências e aprovar versões dos relatórios. O histórico deve mostrar quem registrou e quem alterou cada informação.

## Primeira versão demonstrável

Para uma dupla, o projeto pode começar com um único projeto de extensão e uma atividade simulada ou real autorizada:

1. Cadastrar objetivos e um roteiro simples da atividade.
2. Criar o aplicativo móvel para gravar áudio, tirar fotos e registrar tarefas, inclusive offline.
3. Sincronizar os registros com um servidor.
4. Transcrever os áudios e gerar um diário de bordo com links para os registros originais.
5. Permitir que o estudante corrija o texto e aprove um rascunho de relatório.

Esse fluxo completo já demonstra o valor do aplicativo móvel e da IA sem depender de integrações institucionais.

## Evoluções possíveis

- Agente que acompanha pendências entre visitas e sugere o roteiro da próxima atividade.
- Extração de dados de formulários ou listas fotografadas, quando houver autorização.
- Perguntas por voz durante o trabalho em campo.
- Modelos de relatório para diferentes modalidades de extensão.
- Comparação entre atividades planejadas e realizadas.
- Geração de materiais de divulgação a partir de informações aprovadas pela equipe.

## Cuidados importantes

- Fotos, áudios e localização podem conter dados pessoais. O registro deve ter finalidade clara, acesso controlado e consentimento quando necessário.
- A localização deve ser coletada apenas quando contribuir para a atividade; o sistema não precisa rastrear continuamente os participantes.
- O resumo gerado deve apontar para os registros que o sustentam, para permitir correção.
- A gravação e a transcrição offline dependem dos recursos disponíveis no aparelho. O aplicativo pode guardar o áudio localmente e processá-lo depois da sincronização.

## Recursos móveis e tecnologias que podem ser explorados

- Aplicativo Android, câmera, microfone e notificações.
- Armazenamento local e sincronização posterior.
- Reconhecimento de fala e geração de texto com IA.
- Backend para organizar projetos, atividades e evidências.
- Painel web de revisão, caso o escopo permita.

## Referências técnicas iniciais

- [Arquitetura offline no Android](https://developer.android.com/topic/architecture/data-layer/offline-first).
- [Reconhecimento de fala no Android](https://developer.android.com/reference/android/speech/SpeechRecognizer).
- [Digitalização de documentos no Android](https://developers.google.com/ml-kit/vision/doc-scanner/android).
