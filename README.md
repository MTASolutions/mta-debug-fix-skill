# MTA Debug/Fix

Skill de Codex para corrigir bugs de back-end e front-end. Recebe um relato ou um achado de Review ou QA, identifica onde o comportamento diverge do esperado e entrega a correção com evidência e passos para reteste. Usa as convenções e as ferramentas do projeto em que foi acionada.

## Instalação

Para uma nova instalação, execute no terminal.

```bash
git clone https://github.com/MTASolutions/mta-debug-fix-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/debug-fix"
```

## Uso

Abra o Codex no projeto e descreva o defeito ou indique o relatório.

```text
$debug-fix Corrija o BUG-01 do relatório de QA. Ao salvar uma alteração
e reabrir a tela, o valor anterior reaparece. Verifique a persistência
e devolva os passos para reteste.
```

Em projetos com sessões coordenadas, a skill usa o plano da entrega e mantém os IDs dos achados no relatório de correção. Para correções visuais, há um [modelo de padrões de interface](references/padroes-ui.md) que pode ser adaptado ao projeto.

[Instruções da skill](SKILL.md) · [Licença MIT](LICENSE)
