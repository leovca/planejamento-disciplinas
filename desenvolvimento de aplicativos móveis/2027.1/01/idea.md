# Projeto: Ecossistema inteligente de gestão de medicamentos para idosos

## Visão geral

Sistema integrado para facilitar o registro, a organização e o
acompanhamento de medicamentos por pessoas idosas, com foco em
acessibilidade e simplicidade de uso.

A proposta não é apenas criar um aplicativo de agenda de remédios. O
sistema pode conectar o paciente a uma plataforma utilizada por
profissionais de saúde e oferecer mecanismos de interação por voz,
importação de prescrições e, como extensão opcional, um dispositivo
físico de apoio.

Todos esses elementos pertencem a **um único projeto**: o ecossistema de
gestão de medicamentos.

## Plataforma web para médicos e farmacêuticos

O profissional autorizado acessa uma plataforma web para registrar as
informações da prescrição ou do plano de uso de medicamentos,
respeitando as atribuições profissionais aplicáveis.

Informações que podem ser cadastradas:

-   Identificação do paciente.
-   Nome do medicamento.
-   Dosagem e apresentação, quando aplicável.
-   Frequência de uso.
-   Horários previstos.
-   Data de início e término, quando aplicável.
-   Orientações e observações relevantes.

Depois do cadastro, a plataforma pode gerar um QR Code ou disponibilizar
outra forma segura de vincular os dados ao aplicativo do paciente.

## Importação para o aplicativo do idoso

O paciente pode receber ajuda do médico, farmacêutico ou atendente para
configurar o aplicativo.

A importação dos dados pode ocorrer por:

-   Leitura de QR Code apresentado na plataforma ou impresso.
-   Aproximação do celular por NFC, caso exista uma etiqueta ou
    dispositivo compatível.
-   Outro mecanismo de vinculação disponibilizado pelo sistema.

A intenção é evitar que o idoso precise digitar manualmente todos os
medicamentos, horários e demais informações.

## Aplicativo móvel acessível

O aplicativo deve priorizar uma experiência simples, com atenção às
necessidades de pessoas idosas.

Possíveis características:

-   Botões grandes e fáceis de identificar.
-   Textos legíveis e navegação simples.
-   Poucas etapas para realizar tarefas comuns.
-   Leitura em voz alta das informações.
-   Notificações de horários.
-   Consulta dos medicamentos previstos para determinado momento.
-   Confirmação de que o paciente tomou ou não tomou a dose, conforme o
    fluxo definido.

## Interação por voz e Inteligência Artificial

O paciente pode falar naturalmente para cadastrar ou consultar
informações. Por exemplo:

-   "Quero cadastrar um medicamento."
-   "Quais remédios preciso tomar agora?"
-   "Que horas é o próximo medicamento?"
-   "Me lembre de tomar este remédio às oito da noite."

O sistema pode utilizar Speech-to-Text para transformar a fala em texto,
interpretar a intenção e preencher os campos correspondentes. O
Text-to-Speech pode ser usado para responder ao paciente e ler
lembretes.

A IA pode ajudar a interpretar linguagem natural, mas não deve inventar
medicamentos, alterar prescrições ou decidir dosagens. Quando uma
informação estiver incompleta ou ambígua, o aplicativo deve pedir
confirmação ou encaminhar o usuário para conferir os dados com o
profissional responsável.

## Possibilidade de assistente local/offline

Uma possibilidade a ser explorada é executar parte do reconhecimento de
fala ou da interpretação de comandos diretamente no celular, sem
depender continuamente de uma API externa.

Isso pode envolver:

-   Reconhecimento de fala offline, quando suportado pelo dispositivo ou
    por uma biblioteca adequada.
-   Interpretação local de comandos simples.
-   Respostas por síntese de voz.
-   Regras locais para consultar horários e lembretes.

Um assistente local não precisa ser equivalente a um assistente geral
como Google Assistente. Para o escopo do projeto, pode ser suficiente
compreender um conjunto limitado de comandos relacionados à rotina de
medicamentos.

## Extensão opcional de IoT: caixa inteligente de medicamentos

Como extensão do mesmo ecossistema, pode ser construída uma caixa de
medicamentos conectada, utilizando ESP32 ou outro microcontrolador.

Possibilidades:

-   Receber a programação do aplicativo.
-   Emitir alerta luminoso ou sonoro no horário previsto.
-   Detectar abertura de um compartimento por meio de sensor.
-   Enviar ao aplicativo o evento de abertura.
-   Informar que uma dose está pendente de confirmação.
-   Enviar alertas a um familiar ou cuidador, se houver autorização e se
    essa funcionalidade fizer parte do escopo.

A abertura do compartimento não comprova que o medicamento foi ingerido.
O sistema deve distinguir claramente entre dose programada,
compartimento aberto e dose confirmada pelo paciente.

## Tecnologias e recursos que podem ser explorados

-   Aplicativo móvel.
-   Plataforma web.
-   Backend e API.
-   QR Code e NFC.
-   Speech-to-Text e Text-to-Speech.
-   IA para interpretação de comandos.
-   Recursos locais/offline.
-   Notificações.
-   BLE ou Wi-Fi para comunicação com o dispositivo IoT.
-   ESP32 e sensores, caso a extensão física seja escolhida.

## Cuidados importantes

O projeto é uma ferramenta de organização e apoio, não um sistema
autônomo de prescrição ou diagnóstico. Os dados de prescrição devem ser
inseridos ou validados por profissionais autorizados. O aplicativo não
deve recomendar alterações de dose nem substituir orientação médica ou
farmacêutica.

Dados de saúde exigem proteção especial: autenticação, controle de
acesso, transmissão segura e cuidado com o compartilhamento com
familiares ou cuidadores.
