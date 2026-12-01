# Instruções do projeto

## Finalidade
Escrever pedidos, especificações, casos de teste e documentação para o serviço fictício Fila Clara, que recebe chamados das áreas Oficina e Laboratório. Não há código a implementar.

## Fontes e convenções
- As regras estão em `caso/regras.md`. Consultar esse arquivo antes de responder sobre prioridade, estado ou visibilidade. Não copiar as regras para cá nem para outros arquivos.
- Escrever nomes e valores como no contrato: `alta`, `media` (sem acento), `baixa`; `aberto`, `em_andamento`, `fechado`.
- Manter a ordem da lista recebida, salvo pedido explícito.
- As decisões confirmadas ficam em `caso/decisoes-confirmadas.md`. Uma decisão vale só para o pacote que ela cita.

## Como conferir
Antes de concluir uma resposta que cite prioridade, estado ou lista de chamados, refazer à mão a conta de cada chamado citado contra `caso/regras.md`:
1. soma de impacto e urgência, e a faixa de R1 (soma 5 ou mais é `alta`, 3 ou 4 é `media`, 2 é `baixa`);
2. estado `aberto` ou `em_andamento` entra; `fechado` fica fora (R2);
3. só chamados do departamento de quem consulta (R3).

Resultado esperado para a Oficina, com os registros T1 a T6: T1 `alta`, T4 `baixa`, T6 `alta`, nessa ordem. Para o Laboratório: T2 `media`, T5 `media`.

## Limites
- Não alterar `caso/regras.md` nem os dados dos chamados.
- Não criar regra de prazo de atendimento, envio de e-mail, administrador com acesso geral, banco de dados ou autenticação. Se aparecer numa resposta, é sugestão e depende de decisão, não é requisito.
- Não incluir segredo, senha, token nem dado de cliente.
- Não alterar arquivos sem pedido explícito de edição.

## Quando faltar informação
Registrar a dúvida como pergunta, sem supor a resposta. Separar fato confirmado, sugestão e pergunta. Uma sugestão não vira requisito sem decisão de quem responde pelo caso.

## Manutenção
Responsável: Rafael. Revisar este arquivo quando mudar uma regra de `caso/regras.md`, quando uma decisão nova for confirmada, ou quando uma conferência mostrar que uma instrução não pôde ser seguida.
