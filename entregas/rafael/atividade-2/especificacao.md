# Especificação curta

Responsável: Rafael · Versão: v3 · Data: 30/11/2026

## Necessidade e objetivo
Uma pessoa da Oficina ou do Laboratório precisa ver quais chamados do seu departamento ainda precisam de atenção, para saber o que atender (demanda A). Objetivo: listar os chamados ativos do departamento de quem consulta, com ID e prioridade, na ordem em que foram recebidos.

## Entradas e fonte da verdade
- `caso/chamados.json` (T1 a T6): departamento, estado, impacto e urgência. As entradas são válidas.
- Departamento de quem consulta: Oficina ou Laboratório.
- Regras confirmadas: R1 (prioridade), R2 (ativo e ordem), R3 (visualização) em `caso/regras.md`; decisão da demanda A em `caso/decisoes-confirmadas.md`.

## Limites e dúvidas
- Confirmado: "ativo" é `aberto` ou `em_andamento` (R2); só o departamento de quem consulta (R3); manter a ordem recebida; `media` sem acento.
- Fora do escopo, por não haver regra: prazo de atendimento, papel administrador ou acesso geral, e-mail, banco de dados, autenticação.
- Não alterar `caso/regras.md` nem os dados.
- Pergunta aberta: o que mostrar se o departamento não tiver chamado ativo? Não há regra. Não é critério desta versão.

## Saída esperada
Formato: Markdown. A resposta inteira é uma tabela, uma consulta por resposta, sem título, frase, explicação ou comentário antes ou depois. Se faltar informação para responder, a resposta é só a lacuna, sem tabela.

Tabela com duas colunas, nesta ordem: `ID | prioridade`. Prioridade é `alta`, `media` ou `baixa`. Uma linha por chamado ativo do departamento, na ordem de entrada. Sem outras colunas.

Exemplo (Oficina):

| ID | prioridade |
|---|---|
| T1 | alta |
| T4 | baixa |
| T6 | alta |

## Critérios de aceite
| ID | Dada esta entrada | Deve acontecer | Como vou conferir |
|---|---|---|---|
| C1 | T1 a T6, consulta da Oficina | A tabela tem T1 alta, T4 baixa e T6 alta, nesta ordem | R1, R2 e R3: somar impacto e urgência de cada chamado da Oficina e comparar linha a linha |
| C2 (fronteira) | T1 a T6, uma consulta da Oficina e outra do Laboratório, cada uma numa resposta | T6 aparece com prioridade `alta` na tabela da Oficina e T5 aparece com prioridade `media` na tabela do Laboratório | Refazer as somas de T6 (2+3=5) e T5 (2+2=4), aplicar R1 e localizar cada ID com a prioridade esperada na tabela do seu departamento |
| C3 (exclusão por estado) | T1 a T6, consulta da Oficina de C1 | T3 não aparece, mesmo com prioridade `alta` | Confirmar que C1 passou e que T3, cujo estado é `fechado` (R2), não aparece na mesma tabela |
| C4 (exclusão por departamento) | T1 a T6, consulta do Laboratório | A tabela tem só T2 media e T5 media; nenhum chamado da Oficina aparece | R3: confirmar que a tabela tem exatamente duas linhas, T2 media e T5 media, e que nenhum ID da Oficina (T1, T3, T4, T6) aparece |
| C5 (ordem e formato) | Resultado de C1 e de C4 | Ordem igual à de entrada; só as colunas ID e prioridade; sem prazo nem texto extra | R2 e limites: a primeira linha da resposta é o cabeçalho da tabela (colunas ID e prioridade) e a última é a última linha de dados; os IDs seguem a ordem de entrada; só existem as colunas ID e prioridade |

Cada critério permite marcar passou ou não passou.

## Partes do trabalho
| Parte | Entrada | Saída | Depende de | Critério próprio |
|---|---|---|---|---|
| 1. Classificar | Os 6 registros, só impacto e urgência, sem filtro | Tabela de ID e prioridade, de T1 a T6 | nada | T1 alta, T2 media, T3 alta, T4 baixa, T5 media, T6 alta (R1) |
| 2. Filtrar e listar | Saída da parte 1, mais estado, departamento e departamento de quem consulta | Tabela de ID e prioridade só com os ativos do departamento, na ordem de entrada | Parte 1 | Oficina: T1, T4, T6. Laboratório: T2, T5 (R2 e R3) |

## Técnica escolhida
**Pedido direto (técnica A), com a regra escrita no pedido.** Uma chamada, sem exemplos e sem rodada de revisão.

- **Por que:** a tarefa é decidida por R1, R2 e R3, que estão escritas na especificação. O professor registrou, em 06/11/2026, execuções do `claude-opus-5-5` no caso P1 a P4, que também se resolve só pela R1. O pedido direto e o pedido com dois exemplos deram 4 de 4 nas duas execuções de cada um. Os exemplos acrescentariam 620 caracteres ao pedido (valor da variante D1 a D8) e mais uma coisa a conferir, sem ganho nesse caso.
- **Resultado que motivou a escolha:** 4 de 4 nas duas formas de pedir, no caso P1 a P4 (guia interativo da aula 2, execuções registradas fornecidas pelo professor). Não rodei as três técnicas na demanda A: N/D.
- **Quando ela não ajuda:** quando a convenção não está escrita no pedido. Na variante D1 a D8, as quatro tentativas diretas do ensaio (Sonnet e Haiku) erraram D6, e as quatro com exemplos acertaram. Se uma regra da equipe só existir como hábito, o pedido direto não a carrega: ou ela entra por escrito, ou entram exemplos que a cubram.
- **Limite:** o caso P1 a P4 é mais simples que a demanda A. A escolha vale enquanto as regras estiverem escritas. Se R1, R2 ou R3 mudarem, repetir C1 a C5.
