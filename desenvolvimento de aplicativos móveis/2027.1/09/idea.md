# Projeto: Caderneta agroecológica com registro por voz e IA offline

## Visão geral

Aplicativo Android para digitalizar a Caderneta Agroecológica, permitindo que agricultoras registrem sua produção e o destino dos produtos por **comandos de voz ou preenchimento manual**.

A proposta simplifica o preenchimento da caderneta: a agricultora relata naturalmente suas atividades e o aplicativo transforma o relato em registros estruturados. O aplicativo deve funcionar mesmo sem conexão com a internet.

## Funcionalidades principais

O aplicativo contempla as funcionalidades da caderneta original:

- Cadastro de dados pessoais da agricultora.
- Cadastro e identificação dos produtos.
- Registro da produção.
- Registro de produtos consumidos pela família.
- Registro de produtos doados.
- Registro de produtos trocados.
- Registro de produtos vendidos.
- Atribuição de valores monetários aos produtos.
- Consulta dos registros.
- Relatórios e consolidação mensal.

O objetivo é contabilizar não apenas a renda obtida com vendas, mas também o valor econômico da produção consumida, doada e trocada.

## Registro utilizando inteligência artificial

A principal inovação é o registro por voz. A agricultora pressiona o botão do microfone e fala naturalmente sobre suas atividades.

Exemplo:

> Hoje colhi cinco quilos de tomate. Dois quilos consumi aqui em casa e três quilos vendi na feira por dez reais.

O aplicativo processa a fala e identifica:

| Informação      | Resultado |
| --------------- | --------- |
| Produto         | Tomate    |
| Produção        | 5 kg      |
| Consumiu        | 2 kg      |
| Vendeu          | 3 kg      |
| Valor informado | R$ 10,00  |

Os dados identificados são apresentados em uma tela para confirmação ou correção antes de serem salvos.

## Arquitetura de inteligência artificial

A proposta inicial usa dois componentes, ambos executados localmente no celular.

Fluxo:

1. **Entrada de áudio:** gravação pelo microfone.
2. **Whisper Tiny (offline):** transforma a fala em texto. Modelo multilíngue, com aproximadamente 31 MB na versão Q5_1.
3. **Interpretador especializado em TypeScript (offline):** identifica operações, produtos, quantidades, unidades e valores, e aplica regras de negócio.
4. **Resultado estruturado:** geração de registros em JSON.
5. **Confirmação da agricultora:** corrigir, confirmar ou complementar as informações.

| Componente            | Tecnologia                   |
| --------------------- | ---------------------------- |
| Reconhecimento de voz | Whisper.cpp Tiny             |
| Interpretação         | TypeScript + regras próprias |
| Banco de produtos     | Dicionário local             |
| Processamento         | Local no Android             |

Uma alternativa complementar é usar um LLM pequeno, como o Qwen2.5 0.5B, para interpretar frases mais complexas quando o interpretador baseado em regras não conseguir resolver a informação. A proposta inicial, porém, é testar primeiro a solução sem LLM.

## Interpretador especializado

O interpretador é desenvolvido especificamente para as necessidades da Caderneta Agroecológica.

**Dicionário de operações:**

| Expressões                  | Operação |
| --------------------------- | -------- |
| Comi, consumi, usei em casa | Consumiu |
| Dei, doei, presenteei       | Deu      |
| Troquei, fiz uma troca      | Trocou   |
| Vendi, comercializei        | Vendeu   |
| Colhi, produzi              | Produção |

**Dicionário de produtos:** cada produto pode ter nomes alternativos e regionais. Por exemplo, mandioca, aipim e macaxeira são associados ao mesmo produto.

**Reconhecimento de quantidades:**

- Cinco quilos = 5 kg.
- Meio quilo = 0,5 kg.
- Uma dúzia = 12 unidades.
- Dois litros = 2 L.

**Regras de negócio:**

- Verificar se as quantidades são válidas.
- Identificar informações ausentes.
- Verificar inconsistências entre produção e movimentações.
- Calcular valores totais quando houver informações suficientes.
- Solicitar esclarecimentos quando houver ambiguidades.

## Funcionamento offline

O aplicativo é desenvolvido com abordagem *offline-first*. Todas as funcionalidades essenciais funcionam sem internet:

- Reconhecimento de voz.
- Interpretação das informações.
- Cadastro e edição de registros.
- Consulta de informações.
- Relatórios.
- Armazenamento dos dados.

Os registros ficam armazenados localmente no SQLite. Quando houver conexão, o aplicativo sincroniza os dados com o servidor.

## Tecnologias de desenvolvimento

| Camada                | Tecnologia                  |
| --------------------- | --------------------------- |
| Aplicativo mobile     | React Native + Expo         |
| Linguagem             | TypeScript                  |
| Formulários           | React Hook Form             |
| Banco local           | SQLite                      |
| Reconhecimento de voz | Whisper.cpp                 |
| Integração nativa     | Kotlin + C++                |
| Backend               | Laravel                     |
| Comunicação           | API REST                    |
| Sincronização         | Fila local de sincronização |

É necessário usar Expo Development Build, pois os motores de IA precisam de integração com bibliotecas nativas Android.

## Estratégia para reduzir o tamanho do aplicativo

Uma preocupação importante é evitar que o aplicativo fique muito grande. A configuração proposta é:

- Whisper Tiny Q5_1: cerca de 31 MB.
- Interpretador TypeScript: sem modelo adicional.
- **Total dos modelos: cerca de 31 MB** (não inclui o tamanho do aplicativo e suas bibliotecas).

Os modelos são disponibilizados separadamente do aplicativo, quando necessário, evitando aumentar o tamanho inicial do download.

## Etapas de desenvolvimento

| Etapa | Atividade                                                   |
| ----- | ----------------------------------------------------------- |
| 1     | Desenvolver interpretador em TypeScript.                    |
| 2     | Criar catálogo de produtos, sinônimos e operações.          |
| 3     | Testar interpretação com aproximadamente 100 frases reais.  |
| 4     | Integrar Whisper.cpp ao Android.                            |
| 5     | Implementar interface de gravação e confirmação.            |
| 6     | Desenvolver cadastro e gerenciamento da caderneta.          |
| 7     | Implementar SQLite e sincronização com Laravel.             |
| 8     | Realizar testes com agricultoras.                           |

## Diferencial da proposta

A principal inovação é permitir que a agricultora registre suas atividades sem precisar preencher formulários ou digitar informações. O aplicativo usa reconhecimento de voz e interpretação especializada para transformar relatos cotidianos em dados estruturados, preservando a simplicidade da caderneta original.

A solução será:

- Funcional sem internet.
- Leve para celulares Android intermediários.
- Adaptável aos vocabulários regionais.
- Utilizável por voz ou toque.
- Capaz de solicitar esclarecimentos.
- Preparada para sincronização posterior.

**Decisão técnica inicial:** começar com Whisper Tiny + interpretador próprio em TypeScript, sem LLM. A inclusão de um modelo de linguagem fica condicionada aos resultados dos testes de precisão.
