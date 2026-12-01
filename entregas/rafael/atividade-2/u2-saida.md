Regra usada (só de `u1-saida.md`): quem tem o papel `supervisão` visualiza os chamados ativos (`aberto` ou `em_andamento`) de prioridade alta (impacto + urgência ≥ 5) de qualquer departamento. A ordem da lista recebida é mantida.

Valores dos chamados: T1 = 5, T2 = 3, T3 = 6 (fechado), T4 = 2, T5 = 4, T6 = 5.

| Caso | Consulta | Entrada | Esperado | Regra |
|---|---|---|---|---|
| Normal | Pessoa com papel `supervisão`, departamento Laboratório, pede os chamados de prioridade alta | T1 a T6 | T1 e T6, nessa ordem (ambos da Oficina, outro departamento) | u1 item 2; R1 (soma ≥ 5); R2 (aberto ou em_andamento); u1 item 4 (mantém a ordem) |
| Fronteira (soma 5 e soma 4) | Pessoa com papel `supervisão`, departamento Laboratório, pede os chamados de prioridade alta | T1 (Oficina, aberto, 3+2 = 5) e T5 (Laboratório, aberto, 2+2 = 4) | Só T1. T5 fica fora com soma 4, mesmo sendo do departamento da pessoa. | R1 (≥ 5); R2; u1 item 2 |
| Exclusão (fechado) | Pessoa com papel `supervisão`, departamento Laboratório, pede os chamados de prioridade alta | T3 (Oficina, fechado, 3+3 = 6) | Lista vazia. A soma 6 seria alta, mas o chamado está fechado. | R2 (só ativos); u1 item 4 (`fechado` fica fora) |

## Lacunas que a execução apontou

1. O texto original de R1 a R3 não foi fornecido. Usei só o que `u1-saida.md` repete deles: R1 soma ≥ 5, R2 aberto ou em_andamento, R3 só o próprio departamento.
2. u1 não diz se, para quem tem o papel supervisão, R3 mostraria um chamado fechado do próprio departamento. Por isso o caso de exclusão usa um chamado de outro departamento (Oficina). A regra precisa dizer isso.
3. Não usei a variante de exclusão "outro departamento sem o papel", porque exigiria um caso extra além dos três pedidos.
