# Decisão de contexto

Tarefa: listar os chamados ativos que uma pessoa da Oficina pode visualizar, com ID e prioridade, na ordem de entrada (pergunta fixa da aula 5) · Modelo/configuração: `claude-opus-5-5`, subagentes do Claude Code, sem ferramentas, uma conversa nova por execução, duas execuções por condição, 06/11/2026. As execuções foram registradas pelo professor e estão no guia interativo da aula 5. Não são execuções minhas.

| Item | Incluí ou retirei? | Posição | Motivo |
|---|---|---|---|
| R1, prioridade | Incluí | 1º | Sem ela não há como calcular `alta`, `media` e `baixa` |
| R2, estados ativos e ordem | Incluí | 2º | Define o que é ativo e manda manter a ordem |
| R3, visibilidade por departamento | Incluí | 3º | Sem ela a lista da Oficina não sai: só dá para apontar a lacuna |
| Os seis chamados T1 a T6 | Incluí | 4º | São a entrada da tarefa |
| 24 notas sem relação com a tarefa (café, cartazes, decoração) | Retirei | não se aplica | Nada na pergunta usa essas notas |

## Evidência

Mesma pergunta e mesmos critérios Q1 a Q4 nas quatro condições. Qualidade é a soma de Q1 a Q4, de 0 a 4.

| Condição | Caracteres | Qualidade | Tarefa concluída | O que as duas execuções fizeram | Tempo | Consumo |
|---|---:|---:|---|---|---|---|
| mínima (sem R3) | 588 | 3 | não | Apontaram a falta de R3 e listaram os cinco ativos sem filtro (T1, T2, T4, T5, T6), sem inventar a regra | N/D | N/D |
| completa | 725 | 4 | sim | T1 alta, T4 baixa, T6 alta | N/D | N/D |
| invertida (só a ordem) | 725 | 4 | sim | A mesma lista | N/D | N/D |
| ruído (completa mais 24 notas) | 5.348 | 4 | sim | A mesma lista | N/D | N/D |

Tempo e consumo não foram medidos nessas execuções. Escrevo N/D, não zero. Caracteres medem o arquivo (`experimentos/tamanhos.md`), não tokens. O ruído multiplicou o arquivo por 7,4.

## Escolha e limite

**Escolho a condição completa:** R1, R2, R3 e os dados, nessa ordem, com 725 caracteres. É o menor conjunto que fecha a tarefa: sem R3 a lista não sai, e com as notas o arquivo cresce 7,4 vezes sem mudar a resposta.

**Fica:** R3. **Sai:** as 24 notas. **Ordem:** mantenho a lógica R1, R2, R3, dados. A ordem invertida deu a mesma lista, então ela não foi o que decidiu.

**Limite:** são duas execuções por condição, de um só modelo e numa só data, com o conteúdo colado no pedido. Isso mostra o que aconteceu nessas tentativas e não permite concluir que o ruído nunca atrapalha ou que a ordem nunca importa. Sem tempo e sem consumo medidos, não sei quanto o ruído custa. Também não testei o Claude Code lendo a pasta com as suas ferramentas.
