---
name: debug-fix
description: Corrige bugs de back-end e front-end a partir de um relato, falha de teste ou achado de review ou QA. Investiga a causa, implementa a correção e entrega evidências e passos de reteste.
---

# Debug/Fix

## Receber e reproduzir

Aceite um relato livre ou uma lista de achados. Preserve o identificador de cada item até o reteste. Leia as instruções do repositório, confirme a versão afetada, o checkout de destino e a origem do comportamento esperado. Preserve alterações locais. Descubra a stack e os comandos pelos manifestos, scripts e testes do próprio projeto.

Reproduza o erro com a menor entrada que mantenha o sintoma pelo ponto de entrada relevante. Use dados de teste e isole efeitos externos. Escolha a evidência conforme o problema.

| Sintoma | Primeira comparação |
| --- | --- |
| Build ou contrato | Comando e primeiro diagnóstico relevante, versões e contrato entre produtor e consumidor. |
| Resultado de negócio incorreto | Entrada, saída e estado persistido do caso que falha e de um caso equivalente que funciona. |
| Integração ou rede | Requisição emitida, resposta e efeito observado em cada lado da fronteira. |
| Estado, concorrência ou intermitência | Ordem dos eventos, identificadores e estado inicial. Controle o tempo ou a ordem das operações em ambiente isolado quando possível. |
| Interface | Rota, ação, estado dos dados, navegador e viewport do relato. Confira o DOM, a rede ou a geometria conforme o sintoma. |

## Isolar e corrigir

Rastreie a divergência até a primeira camada que viola o comportamento esperado. Formule uma hipótese verificável, altere uma variável por vez e compare com o caso de controle. Quando o problema depender de uma condição rara, registre qual evidência confirmou a causa e quais condições continuam sem reprodução. Oculte dados pessoais e credenciais de logs, capturas e relatos.

Aplique a menor mudança que corrija a causa e preserve os contratos dos consumidores. Em UI, reutilize os componentes, tokens e estilos do projeto. Quando a origem estiver em uma regra compartilhada, confira também um consumidor vizinho. Para registrar convenções em outro projeto, há um [modelo de bloco para AGENTS.md](references/padroes-ui.md).

Se três tentativas de correção do mesmo defeito falharem, interrompa a sequência de patches. Registre qual previsão cada tentativa contrariou e revise a camada escolhida. Se o conserto exigir mudar uma regra de negócio ou ampliar a arquitetura, apresente essa decisão ao responsável.

## Validar e devolver

- Repita a mesma reprodução antes e depois. Reaproveite o teste que captura a falha ou adicione cobertura permanente na camada que consegue observá-la. Preserve o resultado esperado definido pela regra. Se a comprovação depender de execução manual, documente como repeti-la.
- Para UI, use o navegador ou runner disponível. Em projetos com Playwright Test e pnpm, por exemplo, adapte `pnpm exec playwright test caminho/do/caso.spec.ts --grep 'nome do cenário' --workers=1` ao arquivo e ao teste existentes. Repita a interação na rota e no viewport afetados. Para sobreposição, confira os limites dos elementos e se o controle recebe o clique. Para perda de estado, confira o valor após a interação. Compare capturas nas mesmas condições e verifique novos erros de console ou respostas HTTP inesperadas. Se o navegador estiver indisponível, explicite a pendência visual.
- Antes de iniciar lint, typecheck, build ou testes, confira se já há validação rodando na máquina, inclusive em outros repositórios e sessões. Execute uma por vez. Valide os fluxos afetados e amplie somente quando houver impacto identificado. Remova instrumentação e dados temporários da investigação e preserve a evidência citada.
- Por achado, informe o identificador, o resultado (corrigido, já resolvido ou pendente), a causa com arquivo e linha quando disponíveis, a alteração, a versão testada e a evidência antes/depois. Entregue a condição inicial e a ação que review ou QA deve repetir. Identifique alterações ainda locais. Publicação, merge e deploy seguem as instruções da tarefa.

## Receber e devolver o plano da entrega

Em workspace com orquestração configurada, use a pasta da entrega definida pelo AGENTS.md. Leia primeiro `fix-plan.md` e confira task, repositórios, versão de partida e IDs. Um plano vigente delimita a correção aos P0/P1 listados. Se a versão divergir, confirme a aplicabilidade ou devolva o plano para atualização. Na ausência de plano, use `qa.md` e `review.md` da mesma entrega para a triagem do pedido de correção. Respeite itens escalados, já resolvidos ou em reteste no `ledger.md` e deixe sugestões P2 no backlog. Um relato avulso continua sendo entrada válida.

Grave a entrega em `fix.md` com task, ID do plano, IDs dos itens e versão antes/depois por componente. Identifique patches locais de forma verificável (ex.: checkout e digest do diff que foi validado, incluindo arquivos novos relevantes). Por item, registre tentativas sem sucesso, causa comprovada, mudança, validação com resultado e estado final. Para reteste, informe condição inicial, ação, resultado esperado e regressão vizinha. Registre também impedimentos. No chat, informe IDs corrigidos ou pendentes e caminho do relatório.
