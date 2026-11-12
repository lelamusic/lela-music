# Site da LELA (DJ e produtora)

Site oficial + página de links (substitui o Linktree). Cliente do João. Vai ser hospedado na conta Vercel da própria Lela, no domínio que ela está comprando.

O brief completo está em `_material/LELA_Website_Developer_Brief.pdf`. Ele manda no conteúdo, na copy EN/PT e nos critérios de aceite.

## Estrutura

- `index.html`: one-page (hero, set, shows, música, sobre, imprensa, booking, privacidade, footer).
- `links/index.html`: página `/links` pro link da bio.
- `assets/`: fotos em WebP, logo e ícone. Nome com `-v1`: ao trocar uma foto, subir a versão no nome (o cache é de 1 ano).
- `vercel.json`: `cleanUrls` (por isso todo caminho de asset é absoluto, `/assets/...`).
- `_material/`: brief, release, logos e fotos originais da Lela. Fica só nesta pasta local: está no `.gitignore` (o repositório é público) e no `.vercelignore`.

HTML estático, sem build, sem dependências. Abrir com qualquer servidor estático na raiz (ex.: `npx serve`).

## Onde editar conteúdo

No fim de cada HTML tem um bloco `SITE = {...}` (links, email, set em destaque) e `I18N = {en, pt}` (toda a copy). O `SITE` existe nos dois arquivos: mudou link num, muda no outro.

- Link vazio em `SITE.links` esconde o botão sozinho.
- Shows: cada card/linha tem `data-hide-after` e some depois da data. Sem nenhum, aparece o estado vazio.
- Set em destaque: `SITE.set` (id do YouTube, título, duração). O iframe só carrega no clique.
- Idioma: escolha salva, depois idioma do aparelho (pt = PT, resto = EN).

## Estado em 12/11/2026

Feito: layout, copy EN/PT do brief, set embedado, shows de Cork (20/11) e Réveillon DHUN (31/12), página de links, SoundCloud certo (`soundcloud.com/thisislela`).

Falta:
1. **Aprovação da Lela**: textos, fotos escolhidas, parágrafo internacional (`showInternationalParagraph`, hoje `false`) e email de booking.
2. **Tirar o `noindex`** dos dois HTML só depois da aprovação. Aí criar `robots.txt`, `sitemap.xml`, canonical e OG image (1200x630).
3. **Formulário de booking**: hoje abre o app de email do visitante. Pra envio real, criar `api/booking.js` (função serverless na Vercel dela, ex. Resend ou Brevo, com honeypot e limite por IP) e preencher `SITE.bookingEndpoint`. Os textos de sucesso e falha já estão no `I18N`. Depois disso, corrigir o texto de privacidade (`priv.text`), que hoje diz que o site não guarda nem envia nada.
4. **Rotas `/en` e `/pt-br` com hreflang**, como o brief pede. Hoje é uma URL só com troca por JS.
5. **Press kit**: hoje é botão de solicitar por email. Trocar por download quando a Lela aprovar o EPK.
6. **Analytics**: nada instalado. O `track()` no `index.html` é o ponto único pra ligar GA4 ou Plausible, depois de decidir consentimento.
7. Fontes vêm do Google Fonts. Se quiser zero terceiros, hospedar Space Grotesk e Inter em `assets/`.

## Regras

- Nunca inventar show, número, depoimento, parceria ou conquista. Só o que a Lela confirmar.
- Botão sem destino real não vai pro ar.
- Não mexer no logo original (`_material/logo/`).
- Todo texto existe em EN e PT.
- O preview antigo continua em `joaobustamante.eu/lela` (repo `joaotrbfa-ai/joaobustamante-eu`, pasta `lela/`). Quando o domínio dela entrar no ar, tirar de lá.
