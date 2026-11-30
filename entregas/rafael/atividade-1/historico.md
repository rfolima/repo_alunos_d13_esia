# Histórico de mudanças

| Versão | Data e responsável | O que mudou | Por que mudou | Quem revisou | O que foi conferido depois |
|---|---|---|---|---|---|
| v1 | 30/11/2026, Rafael | Versão inicial (rascunho C, simulação): três frases soltas | Necessidade da demanda A: ver os chamados que precisam de atenção | Ninguém (sem colega) | Nada: a v1 não tinha critério para conferir |
| v2 | 30/11/2026, Rafael | Removi "administradora consulta todas as áreas" e escrevi o limite R3: só o departamento de quem consulta. Criei o critério C4 | Devolutiva, ponto 3: a frase contradiz R3 e ninguém conseguia conferi-la | Devolutiva simulada, sem colega; revisão do Codex (GPT-6) | C4: a lista do Laboratório tem só T2 e T5. Inspeção manual contra R3, repetida por cálculo em script. Passou. Detalhes em `evidencias.md` |

As outras mudanças, também ligadas à devolutiva: ativo passou a incluir `em_andamento` (R2, ponto 3), e o prazo de duas horas saiu por não ter regra (pontos 3 e 4). A v1 está em `especificacao-v1.md`, sem alteração.

## Sugestões da IA

A revisão da v2 foi feita no Codex (GPT-6), que só leu os arquivos e não alterou nada. Rafael aceitou as quatro recomendações. As correções de C4 e C5 foram feitas depois, no Claude Code, a pedido de Rafael. A sessão do Codex não as aplicou.

- **C2.** Especificar duas consultas com T1 a T6, uma para cada departamento. Assim, quem confere sabe qual entrada usar e onde procurar T6 com prioridade `alta` e T5 com prioridade `media`.
- **C3.** Conferir a ausência de T3 na mesma tabela de C1, depois de confirmar que C1 passou. Assim, uma tabela vazia não serve como evidência de que o chamado fechado foi excluído.

- **C4.** Conferir que a tabela do Laboratório tem exatamente T2 e T5, ambos `media`. Sem isso, uma linha faltando passaria.
- **C5.** Ler a saída inteira, não só o cabeçalho e os IDs. Sem isso, texto extra fora da tabela passaria.

Antes de aceitar tudo, conferi cada recomendação com `caso/chamados.json` e R1 a R3: T6 `alta` na Oficina, T5 `media` no Laboratório, T3 ausente da Oficina, e só T2 e T5 no Laboratório. Ver a seção 2 de `evidencias.md`.
