# LELA

Site oficial da DJ e produtora LELA: página principal (`/`) e página de links pra bio (`/links`).

HTML estático, sem build e sem dependências. Qualquer hospedagem de arquivos estáticos serve.

## Publicar na Vercel

1. Faça um **fork** deste repositório pra sua conta do GitHub (botão Fork, no topo).
2. Em [vercel.com](https://vercel.com), crie um projeto novo e importe o fork.
3. Framework preset: **Other**. Sem build command, sem output directory (o site está na raiz).
4. Deploy.
5. Em Settings → Domains, adicione o seu domínio e siga as instruções de DNS que a Vercel mostrar.

O `vercel.json` já cuida das URLs limpas (`/links` em vez de `/links/index.html`) e do cache das imagens.

## Antes de divulgar

- As duas páginas estão com `<meta name="robots" content="noindex, nofollow">`, pra não aparecerem no Google enquanto o conteúdo não for aprovado. Remova essa linha do `index.html` e do `links/index.html` quando estiver tudo certo.
- O formulário de booking abre o app de email de quem preenche. Não há envio automático ainda.
- Confira textos, fotos, shows e links.

## Editar conteúdo

No fim de cada HTML há um bloco `SITE = {...}` (links, email, set em destaque) e um `I18N = {en, pt}` (todos os textos, em inglês e português). O `CLAUDE.md` explica a estrutura e lista o que ainda falta.

Rodar local: `npx serve` na raiz.
