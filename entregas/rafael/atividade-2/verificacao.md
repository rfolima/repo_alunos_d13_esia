# Nova conferência após uma mudança

Mudança: especificação v2 para v3 (formato da saída escrito, C5 reescrito, C2 com uma consulta por resposta) · Data: 30/11/2026

| Caso | Esperado segundo a regra | Antes (v2) | Depois (v3) | Evidência e decisão |
|---|---|---|---|---|
| Normal (C1): consulta da Oficina | T1 alta, T4 baixa, T6 alta, nesta ordem (R1, R2, R3) | T1 alta, T4 baixa, T6 alta | T1 alta, T4 baixa, T6 alta | Linha a linha igual ao esperado, antes e depois. Passou nas duas. Mantenho a v3 |
| Fronteira (C2): soma 5 e soma 4 | T6 (2+3=5) `alta` na Oficina; T5 (2+2=4) `media` no Laboratório | T6 alta; T5 media | T6 alta; T5 media | R1: 5 é `alta` e 4 é `media`. Passou nas duas. Mantenho a v3 |
| Exclusão (C3 e C4): T3 fechado e chamados de outro departamento | T3 fora da Oficina (R2). Laboratório só com T2 media e T5 media, sem ID da Oficina (R3) | Oficina sem T3. Laboratório: T2 media, T5 media | Oficina sem T3. Laboratório: T2 media, T5 media | R2 e R3. Passou nas duas. Mantenho a v3 |

**Resultado:** antes e depois deram a mesma saída nos três casos. A v3 não corrigiu um erro da v2. Ela deixou o critério C5 conferível: agora a primeira e a última linha da resposta são regras que qualquer pessoa verifica. Na v2 o formato não estava escrito, e o "sem texto extra" dependia de interpretação.

**O que as saídas eram.** Cada uma foi só a tabela, mais a linha `MODELO:` que o experimento exige. Essa linha vem da instrução do experimento, não da especificação, e fica fora da conferência de C5.

Origem dos resultados: execução observada. Cada condição rodou num subagente do Claude Code, em conversa nova, sem ferramentas, com a especificação e os arquivos citados colados no pedido. Foram 4 execuções: v2 e v3, cada uma para a Oficina e para o Laboratório. Pedido igual nas quatro, só a especificação muda.

Pedido (o mesmo nas quatro): "Execute somente a especificação abaixo, usando apenas os arquivos citados, que estão colados depois dela. A consulta é de uma pessoa da [Oficina ou Laboratório]. Responda como a especificação manda. Se faltar informação para responder, diga qual. Não altere arquivos." Todos vieram precedidos da instrução de experimento da aula (sem ferramentas, sem ler arquivos, terminar com a linha MODELO).

Modelo e versão visíveis: a interface não mostrou o modelo dos subagentes. Em todas as execuções, o próprio modelo declarou `claude-sonnet-5-5` na linha MODELO. Registro como declarado pelo modelo, não confirmado pela interface.

Assistência da IA e contribuição pessoal: o Claude Code escreveu a v3, montou e rodou os pedidos e comparou as saídas com o esperado. Rafael escolheu versionar a especificação, escolheu rodar de verdade e decide o que fica. A v1 e a v2 vêm da Atividade 1.

Limite da conferência:
- uma execução por condição, de um só modelo, numa só data. Não mede variação entre tentativas;
- o resultado igual não prova que a v3 seja melhor. Ela só tornou C5 conferível;
- tempo e consumo: N/D, porque não foram medidos;
- não cobre o departamento sem chamado ativo, que continua sem regra, e não cobre o Claude Code lendo os arquivos com as próprias ferramentas;
- as tabelas esperadas foram conferidas também por cálculo manual e por script na Atividade 1.

## Execução anterior, que motivou a v3

Uma primeira execução da v2 pediu ao modelo, além das tabelas, a conferência de C1 a C5. Ela marcou todos como passou, e C5 "com ressalva". A ressalva: a especificação não diz o formato da saída, então "nenhum texto antes ou depois da tabela" não pôde ser verificado por completo. Esse apontamento é o caso conferido que motiva a v3. Aquela execução tinha outro pedido, que pedia texto além da tabela. Por isso ela não entra nos números da tabela acima.
