# Meu Bolso

App de controle e planejamento financeiro pessoal: receitas e despesas, cartões e parcelas, financiamentos, orçamentos por categoria, metas de curto e longo prazo, curva ABC, regra 50/30/20, previsão de caixa e agenda de vencimentos com lembretes.

## Como funciona

- Página única (`index.html`), sem etapa de build, publicada pelo GitHub Pages.
- Login e dados na nuvem pelo **Supabase** (tabela `mb_items`, com Row Level Security: cada usuário só lê e grava os próprios dados).
- Também dá para usar sem conta: os dados ficam só no navegador.
- A chave em `index.html` é a chave *publishable* do Supabase, feita para ficar no navegador; a segurança vem das políticas RLS.

## Publicar

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
