# Fila QR — Barbearia e Salão (site independente)

Sistema de fila por QR Code, custo R$ 0. Página única (`index.html`), sem build.

## Rotas
- `#/cliente` · `#/loja` · `#/admin`
- `#/<loja>/cliente` · `#/<loja>/loja` · `#/<loja>/consultar` (ex.: `#/barbearia-demo/cliente`)

Em domínio próprio, o endereço limpo fica `teudominio.com.br/<loja>/cliente`
(as rotas usam `#` para funcionar em qualquer hospedagem estática sem configuração).

## Senhas de demonstração (trocar antes de vender)
- Admin geral: ver relatório de entrega / constante `ADMIN_SENHA_PADRAO` no `index.html`
- Loja demo: `loja123` (editável no admin)

## Dados
Demonstração guarda no navegador (`localStorage`) — cliente e loja no mesmo
aparelho/abas sincronizam. Para vender: ligar Supabase Free ou Cloudflare D1/KV
na camada `db()/save()` do `index.html` e login por loja no servidor.

## Deploy gratuito (Cloudflare Pages, uso comercial permitido)
1. Criar conta grátis em dash.cloudflare.com (só o dono pode criar).
2. Workers & Pages → Create → Pages → Upload assets → enviar esta pasta. Ou:
   `npx wrangler pages deploy . --project-name fila-qr`
3. Domínio próprio depois do 1º cliente: Registro.br R$ 40/ano, apontar no Pages.

Alternativas R$ 0: Vercel (Hobby é não-comercial), Netlify, GitHub Pages.
