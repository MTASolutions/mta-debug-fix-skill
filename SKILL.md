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

### Conectar as sessões do lote

Cada lote usa uma conversa por papel (Review, QA, Fix e Orquestração) para até quatro PRs distintos. O usuário pode trocar após três. Conte cada `org/repo#PR` uma vez, incluindo PRs complementares. Retestes e novas rodadas usam a mesma entrada. Ao trocar de PR, releia o escopo, a fonte da regra, o head e os artefatos da pasta correspondente.

Na primeira mensagem que identifique o papel, inclusive só `Review`, `QA`, `Fix` ou `Orquestração`, registre o ID real da própria conversa no cadastro compartilhado `.ai-handoff/sessoes.md`. Use o ID fornecido pelo Codex. Siga a organização em lotes do workspace. Na ausência de cadastro, crie o primeiro lote com uma vaga para cada um dos quatro papéis e uma lista de PRs. Ao editar, use `flock` em `sessoes.md.lock`, releia o arquivo sob o lock e substitua-o atomicamente. O cadastro contém apenas destinos e referências às pastas dos PRs.

Quem entra ocupa a vaga do próprio papel no lote em formação e avisa a Orquestração via `send_message_to_thread`. Se ela entrar por último, lê o cadastro diretamente. A Orquestração comunica o mapa atualizado aos participantes registrados e encaminha as pendências vigentes aos destinatários que acabaram de entrar. Registre quais IDs receberam cada versão do mapa. Uma conversa já cadastrada retoma o próprio lote. Na troca solicitada, o primeiro novo papel abre o próximo lote se preciso e os demais se juntam a ele. Preserve os destinos dos PRs em andamento até uma transferência explícita. No quarto PR, conclua ou encaminhe as pendências antes de sugerir `/new` para o próximo lote.

Ao entregar uma etapa autorizada, envie uma mensagem ao ID do próximo responsável, com repositório/PR, rodada, SHA, caminho absoluto do arquivo e ação esperada. Review, QA e Fix devolvem os resultados à Orquestração. Ela despacha o plano ao Fix e o reteste ao QA. Registre o envio aceito no artefato do remetente e confira destino, plano e versão antes de reenviar. Se faltar o destino ou a ferramenta, registre o handoff pendente para retomada. A conclusão depende do relatório do destinatário.

### Identificar a pasta do PR

Na raiz compartilhada do workspace (inclusive em worktrees), use `.ai-handoff/pr-<numero>-<autor>/`, por exemplo `.ai-handoff/pr-142-joao/`. Sem PR, use `.ai-handoff/<branch>-<autor>/`. Para o PR, consulte o repositório de destino, número, título, branch de origem e login do autor nos metadados do provedor. Para branch avulsa, use o autor identificado no pedido ou na abertura do handoff. Use o autor do último commit (`git log -1 --format='%an'`) como pista, confirmando a identidade antes de reservar a pasta. Para o caminho, normalize cada valor em minúsculas sem acentos, substitua sequências fora de `[a-z0-9]` por um hífen e remova hífens das pontas. Preserve os valores originais no cabeçalho.

Na configuração do workspace, inclua `/.ai-handoff/` no `.gitignore` da raiz compartilhada. Confira a exclusão antes de criar arquivos. Reserve a subpasta com criação exclusiva. Quem a criar publica primeiro `escopo.md` com repositório, PR/título ou branch e autor. Em pasta existente, confira essa identidade antes de acessar os relatórios. Se estiver em inicialização, aguarde a identificação. Se outra identidade ocupar o mesmo nome, acrescente `--<org>-<repo>`; para branches do mesmo repo que normalizem para o mesmo nome, acrescente os 12 primeiros caracteres do SHA-256 do nome original da branch em UTF-8. Reutilize o caminho confirmado entre rodadas. Se a branch ganhar PR, transfira o histórico para o caminho do PR entre rodadas, com as sessões informadas e sem sobrescrever outra entrega.

Mantenha os seis arquivos de handoff, quando aplicáveis, exclusivamente na pasta do PR em questão. Escreva repositório, PR/título, branch, autor, rodada e SHA (ou versão exercitada) em **cada artefato**. Registre em pastas distintas os links, SHAs e dependências dos PRs complementares. Inclua no encaminhamento o caminho absoluto do arquivo. Confira no cadastro o destino do papel para esse PR e lote. Para um ciclo anterior já em andamento, conclua no caminho documentado e preserve suas referências históricas.

Leia primeiro `fix-plan.md` e confira task, repositórios, versão de partida e IDs. Um plano vigente delimita a correção aos P0/P1 listados. Se a versão divergir, confirme a aplicabilidade ou devolva o plano para atualização. Na ausência de plano, use `qa.md` e `review.md` da mesma entrega para a triagem do pedido de correção. Respeite itens escalados, já resolvidos ou em reteste no `ledger.md` e deixe sugestões P2 no backlog. Um relato avulso continua sendo entrada válida.

Grave a entrega em `fix.md` com task, ID do plano, IDs dos itens e versão antes/depois por componente. Identifique patches locais de forma verificável (ex.: checkout e digest do diff que foi validado, incluindo arquivos novos relevantes). Por item, registre tentativas sem sucesso, causa comprovada, mudança, validação com resultado e estado final. Para reteste, informe condição inicial, ação, resultado esperado e regressão vizinha. Registre também impedimentos. No chat, informe IDs corrigidos ou pendentes e caminho do relatório.

### Antes de usar `/new`

1. Atualize e releia o resumo desta conversa e sua entrada no índice de conversas do workspace. No Locavibe ficam em `api/.codex/docs/`. Registre lote e papel na linha única do índice. No resumo, confira cada PR do lote em uma entrada própria com autor, SHA, decisões, evidências, pendências e próximo responsável.
2. Abra `fix.md` com IDs, versões e pontos de reteste e confira seu cabeçalho, resultado, links de evidência e próxima ação. Registre o caminho absoluto no resumo. Crie apenas os artefatos da etapa alcançada; um bloqueio deve constar com o motivo e o que falta.
3. Entregue o caminho à próxima sessão ou ao usuário conforme o encaminhamento autorizado. Confirme onde a conversa pode ser retomada. Se um registro ou arquivo necessário faltar, complete-o antes de indicar `/new`. Informe quais PRs continuam no lote anterior e onde retomar cada pendência.
