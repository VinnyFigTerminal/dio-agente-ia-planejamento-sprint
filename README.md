# Agente de IA para planejamento de sprint

Desafio de engenharia de prompt da DIO. O agente transforma um backlog de checkout em um plano de duas semanas com limite de 20 pontos.

## Como testar

1. Copie o [prompt do agente](prompt-agente.md) para um assistente de IA.
2. Substitua a última linha pela tabela do [backlog de teste](exemplo-backlog.md) e envie a mensagem.
3. Compare a resposta com o [resultado esperado](resultado-esperado.md).

O teste verifica se o agente respeita uma dependência mesmo quando o item bloqueado tem a maior urgência. A sequência esperada é B, C, D e A. O item E excede o saldo e F precisa de estimativa.

Para repetir o teste, altere a estimativa de E para 2 pontos. E deve preceder D pelo desempate e a sprint deve fechar em 20 pontos.
