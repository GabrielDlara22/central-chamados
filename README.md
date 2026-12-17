# Central de chamados (TI)

Página única e offline para atender chamados do Zendesk: triagem, diagnóstico e resposta.

- **Atendimento:** 34 tipos de problema, nas categorias e subcategorias do Zendesk.
  - **Triagem:** as perguntas certas para o usuário.
  - **Diagnóstico:** checklist interno com links para a BaseTI.
  - **Resolução:** escolhe a causa e gera a resposta ao usuário e a nota interna.
- **Modelos:** respostas prontas editáveis, com campos `{{Campo}}` e `{{Campo|op1|op2}}`.
- **✨ Analisar chamado com IA:** sem custo e sem chave de API.
  - A página monta o pedido e você cola no claude.ai.
  - Depois cola a resposta de volta: a página classifica o chamado, abre a resolução sugerida e traz um rascunho.
  - A própria página não envia nada para a internet. A CSP bloqueia qualquer conexão.

Para usar, abra o `index.html` no navegador. Os dados ficam no `localStorage` do navegador.
