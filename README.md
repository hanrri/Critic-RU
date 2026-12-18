# CRU: Critic RU · UFPI

Protótipo de front-end para consultar o cardápio dos Restaurantes Universitários (RU) da UFPI e avaliar os pratos.

**Demo:** https://hanrri.github.io/Critic-RU/

## Funcionalidades

- Cardápio do dia por RU, com abas de almoço e jantar
- Avaliação de pratos e histórico de avaliações por dia
- Pratos favoritos e alertas de favoritos
- Perfil do usuário e tela de login/cadastro
- Painel do administrador e gerenciamento do catálogo de itens

## Tecnologias

HTML, CSS e JavaScript puros, sem framework e sem etapa de build. Ícones do [Lucide](https://lucide.dev/) e fonte Inter. Hospedado no GitHub Pages.

## Limitações

Este é um protótipo **somente de front-end**: não tem back-end nem banco de dados. Os cardápios, as notas e as contagens de avaliações vêm de dados de exemplo em [`js/data.js`](js/data.js) e não representam avaliações reais.

## Estrutura

```
index.html               cardápio do dia
detalhes-ru.html         cardápio e avaliações de um RU
avaliacoes.html          avaliações gerais por dia
minhas-avaliacoes.html   avaliações do usuário
meus-favoritos.html      pratos favoritos
perfil.html, login.html  conta do usuário
admin.html, gerenciar-itens.html   área administrativa
js/data.js               dados de exemplo (fonte única de dados)
js/*.js, css/style.css   lógica e estilos
```

## Como rodar localmente

Abra `index.html` no navegador ou sirva a pasta:

```bash
python -m http.server 8000
```

## Licença

[MIT](LICENSE)
