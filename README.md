# Orçamentos – Padaria Pão Bento

Site estático que substitui a planilha `Controle_Master.xlsm`. Sem servidor e sem macros.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `orcamentos`) e envie estes arquivos: `index.html`, `data.js`, `logo.png`.
2. No repositório: **Settings → Pages → Branch: main / (root) → Save**.
3. O site abre em `https://SEU-USUARIO.github.io/orcamentos/`.

> Repositório **público** deixa clientes e preços visíveis a qualquer pessoa. Para manter privado, use um repositório privado (GitHub Pages privado exige plano pago) ou hospede em outro lugar.

## Como os dados funcionam
- `data.js` traz os dados originais da planilha (83 produtos, 46 clientes, 1 orçamento).
- Alterações feitas no site ficam salvas **no navegador** de quem usa (localStorage).
- Aba **Backup**: exporte um `.json` com frequência; importe em outro computador.

## Regras preservadas da planilha
- Código `AAAA-NNN`, sequencial por ano da emissão.
- Cliente não cadastrado tem prioridade e entra em Clientes com CNPJ "Pendente Cadastro".
- Preço manual vazio usa a tabela (zero conta como manual); descrição livre vazia usa o produto.
- Emissão automática (hoje) ou retroativa, nunca futura; entrega ≥ emissão; ao menos 1 item válido; até 30 linhas.
- Ao editar, mantém o mesmo código e a emissão original; o preço aplicado vai para "Preço manual".
- Preços gravados ficam fixos, mesmo se a tabela de produtos mudar.
