# Bloco reutilizável para AGENTS.md

Ao adotar o bloco, preencha os campos entre colchetes com as referências reais do repositório.

## Padrões de interface

- Use [biblioteca e modo de estilização do módulo]. Procure controles reutilizáveis em [diretório de componentes] e consulte [tema ou tokens] antes de definir cor, tipografia ou espaçamento.
- Preserve as interações previstas para o controle, inclusive foco e teclado. Em fluxos assíncronos, valide os estados de carregamento, vazio, erro e sucesso que a ação pode atingir.
- Para corrigir layout, reproduza a rota com os mesmos dados e viewport do relato. Use [breakpoints suportados] para conferir o tamanho adjacente quando a regra modificada for responsiva. Verifique sobreposição, acesso às ações e rolagem involuntária.
- Faça o ajuste no componente ou estilo que origina o defeito. Ao alterar um componente compartilhado, verifique também uma tela que o consome. Use [comando de teste visual do projeto ou roteiro de navegador] e registre as condições que permitem repetir a comparação.
