# mylabmarketing.com.br → mylab.marketing

Este repositório só existe para levar quem digita **mylabmarketing.com.br** (com ou sem `www`) para o site da MYLAB,
em **https://mylab.marketing**. O site de verdade mora no repositório `mylab-site`.

- `index.html` e `404.html`: a mesma página, que redireciona na hora. Qualquer endereço antigo cai na página inicial do site novo.
- `CNAME`: o domínio. Não apagar.
- Publicação: GitHub Pages, a partir da branch `gh-pages` (a `main` guarda a mesma versão).
- DNS do domínio: raiz com quatro registros A (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153)
  e `www` como CNAME para `mayaralveloso-dev.github.io`. Os registros de e-mail (MX, SPF) não têm relação com este repositório.
