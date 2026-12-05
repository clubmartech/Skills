# Interface — varredura-de-gargalos

**Quando entra:** Dá zoom out numa operação e devolve hipóteses de gargalo, não um plano, varrendo cinco grupos: mercado e público, arquitetura de receita, gente e gestão, planejamento tributário e visão sistêmica de quem dirige, cada suspeita com o grau de evidência (medida, relatada, inferida, ausente). Use para "onde está o gargalo", "o que está travando o negócio", "a operação não cresce", "faço tudo e nada anda", "faz um diagnóstico do negócio", "mapeia os problemas", "a empresa está estagnada". NÃO use para priorizar as hipóteses (`triagem-de-restricao`), refazer a conta de canal e margem (`arquitetura-de-receita`), executar a correção nem auditar um site (`seo-audit`).

**Recebe:** operação, resultados e sinais de limitação

**Entrega:** mapa de hipóteses com evidência e incerteza, antes do plano

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter restrição priorizada ou rejeição de hipótese sem sustentação → triagem-de-restricao** (`propria:triagem-de-restricao`). Entregue: mapa de hipóteses com evidência e incerteza, antes do plano; decisões, fontes, restrições e pendências preservadas. Localização: `../triagem-de-restricao/SKILL.md`.
- **Se uma afirmação importante ainda não estiver sustentada → exigencia-de-evidencia** (`propria:exigencia-de-evidencia`). Entregue: mapa de hipóteses com evidência e incerteza, antes do plano; decisões, fontes, restrições e pendências preservadas. Localização: `../exigencia-de-evidencia/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar diagnóstico, hipótese e recomendação; explicitar premissas, trade-offs, métricas e próximo experimento.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
