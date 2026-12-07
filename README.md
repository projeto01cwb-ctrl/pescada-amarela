# Restaurante Pescada Amarela — site

Site estático (HTML + imagens). Não precisa de build.

## Publicar na Vercel (grátis)

**Opção 1 — arrastar e soltar (mais fácil)**
1. Crie conta em vercel.com (pode entrar com GitHub ou e-mail).
2. Instale a CLI uma vez: `npm i -g vercel`
3. Dentro desta pasta: `vercel --prod`
   - Project name: `pescada-amarela`
   - Framework: **Other** · Build command: vazio · Output: `.`

**Opção 2 — GitHub (atualiza sozinho a cada commit)**
1. Crie um repositório e suba o conteúdo desta pasta.
2. Vercel → Add New → Project → importe o repositório.
3. Framework Preset: **Other**, sem build. Deploy.

## Domínio próprio
Vercel → Project → Settings → Domains → adicione `seudominio.com.br`
e crie no registro.br os registros que a Vercel mostrar (A `76.76.21.21` ou CNAME `cname.vercel-dns.com`).

Depois troque `https://pescada-amarela-one.vercel.app` pelo domínio novo em:
`index.html` (canonical, og:url, og:image), `robots.txt` e `sitemap.xml`.

## Depois de publicar
- Google Search Console → adicionar o domínio → enviar `sitemap.xml`.
- Google Perfil da Empresa → colocar o link do site.
- Teste rich results: search.google.com/test/rich-results
