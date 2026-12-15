# Cotações AgroZoo — site

Site de cotação para os vendedores, com login, comissão e PDF.

- **Site (telas):** arquivos desta pasta, hospedados de graça no GitHub Pages.
- **Banco e login:** Supabase (plano gratuito). Custos, preços mínimos e regras de comissão ficam só no servidor. O celular do vendedor nunca recebe esses dados.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app (telas, PDF) |
| `config.js` | Endereço e chave pública do Supabase |
| `logo.jpg`, `icon-*.png`, `manifest.webmanifest` | Logo e ícone para "Adicionar à tela inicial" |

## Colocar no ar

1. **Supabase**: projeto já criado e configurado (os scripts do banco NÃO ficam neste repositório público, porque contêm custos).
2. **Supabase → Authentication**: desligar cadastro público; cadastrar cada usuário (Add user, com "Auto Confirm").
3. Ajustar nome, loja e gerente na tabela `perfis`.
4. Copiar **Project URL** e **anon public key** para o `config.js`.
5. **GitHub**: repositório público `cotacoes-agrozoo` com estes arquivos → Settings → Pages → Branch `main`, pasta `/ (root)` → Save.
6. Endereço: `https://SEU_USUARIO.github.io/cotacoes-agrozoo/`.

Nunca coloque no site a **service_role key** nem a senha do banco.

## Manutenção

- Mudar custo, preço mínimo ou produto: Supabase → Table Editor → `produtos`.
- Mudar faixas de comissão, financeiro, desconto à vista, teto: Table Editor → `regras`.
- Novo vendedor: Authentication → Users → Add user, depois ajustar nome/loja em `perfis`.
- Vendedor saiu: Authentication → Users → apagar o usuário.
