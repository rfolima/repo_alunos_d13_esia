# Evidências

Origem dos resultados: **simulação** para a devolutiva (não houve colega) e **inspeção manual** para a conferência da v2. Para a conferência, repeti os cálculos com um script curto (`conferir.py`, fora desta pasta) sobre `caso/chamados.json`. O script confere só as regras R1 a R3. Não foi uma execução do Claude Code sobre a v2.

## 1. Devolutiva do colega (SIMULAÇÃO)

Crítica da v1 pelos critérios da atividade. Não veio de uma pessoa.

Artefato: `especificacao-v1.md` (rascunho C de `apoio/contingencia.md`).

1. Consegui executar só com o texto? **Não.** A v1 não diz o objetivo, a entrada, a saída nem o departamento de quem consulta. Não há ordem, nem como mostrar a prioridade.
2. Critério conferido: nenhum. A v1 não tem critérios, então todos "não passaram, não consegui conferir".
3. Mudanças que recomendo:
   - R2: "ativos são apenas abertos" erra. `em_andamento` também é ativo (T2 e T4 sumiriam).
   - R3: "administradora consulta todas as áreas" contradiz a regra. É requisito inventado.
   - Prazo: "alta atendida em duas horas" não tem regra. É requisito inventado.
4. Informação nova: acesso global e prazo de duas horas. Os dois estão fora do contrato (`caso/regras.md`).
5. Sem verificar: o que mostrar quando o departamento não tem chamado ativo. Não há regra.

## 2. Conferência dos critérios da v2

Cálculo (R1: soma ≥ 5 alta, 3 ou 4 media, 2 baixa):

| ID | Departamento | Estado | Soma | Prioridade | Ativo? |
|---|---|---|---:|---|---|
| T1 | Oficina | aberto | 3+2=5 | alta | sim |
| T2 | Laboratório | em_andamento | 1+2=3 | media | sim |
| T3 | Oficina | fechado | 3+3=6 | alta | não |
| T4 | Oficina | em_andamento | 1+1=2 | baixa | sim |
| T5 | Laboratório | aberto | 2+2=4 | media | sim |
| T6 | Oficina | aberto | 2+3=5 | alta | sim |

| Critério | Evidência | Passou? |
|---|---|---|
| C1 | Oficina ativa: T1, T4, T6, nesta ordem, com alta, baixa, alta | Passou |
| C2 | T6 soma 5 dá `alta`; T5 soma 4 dá `media` | Passou |
| C3 | T3 é `fechado`; fica fora da lista da Oficina, apesar de soma 6 | Passou |
| C4 | Laboratório ativo: exatamente T2 media e T5 media; T1, T3, T4 e T6 são da Oficina e ficam de fora | Passou |
| C5 | A ordem T1, T4, T6 e T2, T5 é a da lista recebida; só duas colunas; nenhum texto fora da tabela no resultado esperado | Passou |

| Parte | Evidência | Passou? |
|---|---|---|
| 1 | T1 alta, T2 media, T3 alta, T4 baixa, T5 media, T6 alta | Passou |
| 2 | Oficina: T1, T4, T6. Laboratório: T2, T5 | Passou |

Limites: confirmei que os critérios dão o resultado certo contra as regras. Isso não mostra que uma IA, ao executar a v2, produz a tabela esperada. A revisão da v2 por uma IA está na seção 3.

## 3. Revisão da v2 no Codex (30/11/2026)

O Codex leu `especificacao-v2.md` e `caso/regras.md` e comparou os critérios de aceite com as regras e os registros do caso. A revisão inicial foi feita sem alterações nos arquivos. O modelo exibido na resposta do Codex foi **GPT-6**.

### Problemas confirmados

Todos os critérios permitem marcar passou ou falhou com base no resultado esperado. Em dois deles, a coluna “Como vou conferir” deixa parte da verificação de fora:

- **C4.** Conferir o departamento de cada linha não detecta se T2 ou T5 está faltando ou se alguma prioridade está errada. O resultado esperado exige exatamente T2 e T5, ambos com prioridade `media`.
- **C5.** Inspecionar o cabeçalho e a ordem dos IDs não detecta texto extra fora da tabela. O critério exige conferir a saída inteira.

A revisão não encontrou contradições com R1 a R4. As prioridades, os filtros e a ordem esperada batem com os registros do caso. Classificar os seis registros na parte 1 é coerente com a orientação de aplicar o filtro por departamento apenas quando a tarefa o exige.

### Sugestões adotadas na especificação

- **C2.** Fazer duas consultas com T1 a T6 como entrada, uma para a Oficina e outra para o Laboratório. Além de refazer as somas, localizar T6 com prioridade `alta` e T5 com prioridade `media` nas respectivas tabelas.
- **C3.** Conferir a exclusão de T3 na mesma tabela de C1, depois de confirmar que C1 passou. Assim, a verificação registra tanto a presença dos chamados ativos esperados da Oficina quanto a ausência de T3.

### Decisão e correção posterior

Rafael aceitou as quatro recomendações, inclusive os problemas de C4 e C5. O Codex só revisou e não alterou arquivos. A reescrita da coluna "Como vou conferir" de C4 e C5 foi feita depois, no Claude Code, a pedido de Rafael. Os dois critérios foram conferidos de novo na seção 2, contra o resultado do cálculo. Não houve nova execução de IA sobre a v2.
