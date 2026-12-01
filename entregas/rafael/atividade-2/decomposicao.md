# Dividir o trabalho

Objetivo do conjunto: escrever, para a demanda D (a supervisão acompanha os chamados de prioridade alta de todos os departamentos), a regra, três casos de teste e a conferência dos casos. Sem implementar nada.

| Unidade | Entrada | Saída | Critério de aceite | Depende de | Quem confere |
|---|---|---|---|---|---|
| U1. Regra da supervisão | Demanda D; R1 a R3 de `caso/regras.md`; decisão D de `caso/decisoes-confirmadas.md` | `u1-saida.md`: a regra do papel supervisão, em até 6 linhas | Diz quem tem o papel e o que vê: chamados ativos de prioridade alta de qualquer departamento. Os demais casos seguem R3. R1 e R2 não mudam. Não cria prazo, e-mail, banco de dados, autenticação nem administrador com acesso geral | nenhuma | Responsável pelo acesso (decisão D) e depois Rafael |
| U2. Três casos de teste | `u1-saida.md`, R1 a R3 de `caso/regras.md` e os chamados T1 a T6 | `u2-saida.md`: tabela com 3 casos (normal, fronteira, exclusão), cada um com consulta, entrada, resultado esperado e regra que o sustenta | Cada caso diz quem consulta (papel e departamento) e traz o resultado esperado. Se `u1-saida.md` não disser o departamento de quem tem o papel, registrar a lacuna em vez de escolher um. Um caso é de fronteira (soma 5 ou soma 4) e um é de exclusão (fechado ou outro departamento sem o papel). Nenhum caso usa regra que não esteja em `u1-saida.md` ou em R1 a R3 | U1 | Rafael |
| U3. Conferir os casos | `u2-saida.md`, `u1-saida.md`, R1 a R3 e os chamados T1 a T6 | `u3-saida.md`: cada caso marcado passou ou não passou, com o cálculo | O resultado esperado de cada caso confere com R1 a R3 e com a regra de U1, refeito à mão. Um caso errado vira "não passou", não é corrigido em silêncio | U2 | Um revisor que não escreveu U2 |

## Passagem entre unidades
- **U1 para U2:** o arquivo `u1-saida.md`, em Markdown, até 6 linhas. U2 recebe o arquivo inteiro, mais a lista T1 a T6, sem explicação oral.
- **U2 para U3:** o arquivo `u2-saida.md`, uma tabela Markdown com as colunas Caso, Consulta, Entrada, Esperado e Regra. U3 recebe a tabela e o `u1-saida.md`.

## Decisão humana
- **Decidida:** criar o papel supervisão. Quem tem o papel vê os chamados ativos de prioridade alta de qualquer departamento. Os demais casos seguem R3 (`caso/decisoes-confirmadas.md`, seção D).
- **Limite da decisão:** vale só para este pacote da demanda D. A especificação e o `CLAUDE.md` deste conjunto seguem a R3 original.
- **Perguntas em aberto:** (1) como o sistema sabe que uma pessoa tem o papel supervisão? Autenticação não é requisito do caso. (2) Quem tem o papel pertence a um departamento? Se pertencer, vê também os chamados não altos desse departamento, por R3? Quem responde pelo acesso precisa decidir. Nenhuma unidade deve supor a resposta.
- **Pode começar antes da decisão:** nenhuma unidade. U1, U2 e U3 dependem dela.

## Teste do corte
Origem: execução observada. Executei U1 e U2 em subagentes do Claude Code, sem ferramentas, cada um numa conversa nova, recebendo só o texto da unidade e os arquivos da entrada, sem explicação. U2 recebeu o `u1-saida.md` produzido por U1. Modelo declarado pelo próprio modelo: `claude-sonnet-5-5`. As saídas estão em `u1-saida.md` e `u2-saida.md`. U3 não foi executada. Uma execução por unidade.

**O que funcionou:** U1 entregou 6 linhas que cumprem o critério. U2 gerou os 3 casos, e conferi cada um à mão contra R1 a R3: normal dá T1 e T6, fronteira dá só T1 (T5 tem soma 4) e exclusão dá lista vazia (T3 está fechado). Sem dependência de conversa entre as unidades.

**O que vazou, com evidência:**
1. **O departamento da pessoa com o papel supervisão.** `u1-saida.md` não diz se esse papel pertence a um departamento. Os três casos de U2 afirmam "departamento Laboratório", e isso não está em nenhuma fonte: U2 escolheu um. U1 já havia registrado a dúvida na própria resposta. Consequência: nenhum caso cobre supervisão da Oficina nem pessoa sem o papel.
2. **R1 a R3 não chegaram a U2.** O critério de U2 manda usar `u1-saida.md` ou R1 a R3, mas a entrada listava só `u1-saida.md` e T1 a T6. U2 apontou a lacuna e trabalhou com o que U1 repete das regras.

**O que revi (não reexecutado):** a entrada de U2 agora inclui R1 a R3, e o critério de U2 passou a mandar registrar a lacuna quando `u1-saida.md` não disser o departamento de quem tem o papel, em vez de escolher um. A pergunta sobre o departamento foi para "Decisão humana".

**Limite:** uma execução por unidade, de um só modelo, que não é o de outro grupo. Não mede variação. A revisão da decomposição não foi testada de novo.
