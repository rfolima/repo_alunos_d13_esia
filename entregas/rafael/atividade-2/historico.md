# Histórico de mudanças

Artefato versionado: a especificação. Os textos estão em `v1/`, `v2/` e `v3/`; `especificacao.md` é igual à v3, mais a seção "Técnica escolhida".

| Versão | Data e responsável | O que mudou | Por que mudou | Quem revisou | O que foi conferido depois |
|---|---|---|---|---|---|
| v1 | 30/11/2026, Rafael | Versão inicial **simulada** (plano B, sem v1 da aula 3): o rascunho C de `apoio/contingencia.md`, copiado sem alteração. São três frases, sem objetivo, entradas, saída nem critérios, escritas pelo professor para serem criticadas | Necessidade da demanda A: ver os chamados que precisam de atenção | Ninguém | Nada: sem critérios para conferir |
| v2 | 30/11/2026, Rafael | Reescrita no modelo, com 5 critérios, 2 partes e limites. Saiu "administradora vê todas as áreas" (R3), entrou `em_andamento` como ativo (R2) e saiu o prazo de duas horas. C4 e C5 ganharam conferência mais forte | Devolutiva simulada da Atividade 1 e revisão da v2 no Codex (GPT-6) | Devolutiva simulada, sem colega; Codex (GPT-6) | C1 a C5 e as duas partes passaram, por inspeção manual e script. Ver `evidencias.md` da Atividade 1 |
| v3 | 30/11/2026, Rafael | A "Saída esperada" agora diz: Markdown, a resposta inteira é a tabela, uma consulta por resposta, sem texto antes ou depois, e só a lacuna se faltar informação. C5 passou a conferir a primeira e a última linha da resposta. C2 diz que cada consulta é uma resposta | Execução da v2 em que o modelo conferiu os critérios: C5 "passou com ressalva" porque o formato não estava escrito e "sem texto extra" não era verificável | Subagente do Claude Code (modelo declarado: `claude-sonnet-5-5`) | Três casos, antes e depois, em 4 execuções. Mesma saída nas duas versões e todos passaram. Ver `verificacao.md` |

**Por que a v1 é muito menor que a v2:** a v1 é o rascunho do professor, o mesmo da Atividade 1, e não uma v1 minha da aula 3. Por isso a v2 foi uma reescrita completa no modelo, e não um ajuste. A v1 é igual nas duas atividades de propósito.

A diferença entre v2 e v3 está só no texto da especificação, e não no resultado: a v3 tornou C5 conferível, mas não corrigiu uma saída errada.

## Sugestões da IA

A execução da v2 em que o modelo conferiu os critérios apontou duas lacunas.

- **Aceita:** escrever o formato da saída na especificação e reescrever C5 com regras que se conferem por posição (primeira e última linha). Motivo: conferir "sem texto extra" exigia interpretação.
- **Não aplicada:** o que mostrar quando o departamento não tem chamado ativo. O modelo apontou que a regra não existe. Não mudei a especificação: não há regra em `caso/regras.md`, e escolher uma resposta seria inventar requisito. Continua como pergunta aberta.
