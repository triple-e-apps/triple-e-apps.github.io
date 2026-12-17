# Site da Triple E Apps

Site institucional e páginas legais da **Triple E Apps**, feito em HTML e CSS puros. Não precisa de build: basta publicar a pasta como está no GitHub Pages.

## Estrutura

```
/
├── index.html                          Home da Triple E Apps
├── biblia-acolhe/
│   ├── privacidade/index.html          Política de Privacidade — Bíblia Acolhe
│   └── excluir-conta/index.html        Exclusão de conta e dados — Bíblia Acolhe
├── assets/
│   ├── style.css                       Estilos (claro e escuro via prefers-color-scheme)
│   ├── emblema-triple-e-apps.svg       Emblema (três E's + coroa)
│   ├── icone-biblia-acolhe.svg         Ícone fita v2
│   ├── favicon.svg
│   └── fonts/                          Nunito e Literata (subset local, sem Google Fonts)
├── .nojekyll                           Desliga o Jekyll no GitHub Pages
└── README.md
```

Todos os links e arquivos são **relativos** (`./`, `../../`). Por isso o site funciona em `https://triple-e-apps.github.io/`.

## Adicionar um app novo (ex.: CatCrush)

1. Crie `catcrush/privacidade/index.html` e `catcrush/excluir-conta/index.html`, copiando as páginas do Bíblia Acolhe e ajustando os textos.
2. Na home, troque o cartão do CatCrush por um com os links `./catcrush/privacidade/` e `./catcrush/excluir-conta/`.
3. Mantenha o mesmo cabeçalho e rodapé. Para dar a cara do app, use uma classe no cartão ou na página (como `.card--biblia`) em vez de mudar o CSS global.
4. Nas páginas internas, os caminhos para a raiz usam `../../` e os de um app para o outro usam `../`.

## Testar localmente

```bash
python3 -m http.server 8000
# abra http://localhost:8000/
```
