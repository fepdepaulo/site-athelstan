# Ordem Maçônica de Athelstan · Província do Brasil

Site institucional da Ordem Maçônica de Athelstan, Província do Brasil: a Ordem, história, liderança, Cortes, região de Alfred the Great e contato.

## Estrutura

- `index.html`: página única, com HTML, CSS e JavaScript embutidos (com as imagens em `img/`).
- `.github/workflows/pages.yml`: publica o site automaticamente no GitHub Pages a cada push na `main`.
- `.nojekyll`: faz o GitHub Pages servir os arquivos como estão.

## Ver localmente

Abra `index.html` no navegador, ou rode `python3 -m http.server` na pasta e acesse http://localhost:8000.

## Publicar

No GitHub: Settings → Pages → Source: **GitHub Actions**. Depois do primeiro push, o endereço aparece nessa mesma tela.
