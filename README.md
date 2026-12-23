# DevLinks

Página pessoal de links (link na bio), usada como cartão de visitas online. Projeto desenvolvido acompanhando o programa gratuito de ensino de tecnologias web da Rocketseat, a partir do layout "DevLinks" disponibilizado por eles no Figma.

## Funcionalidades

- Foto de perfil e nome de usuário.
- Lista de botões de links.
- Ícones de redes sociais (GitHub, Instagram, YouTube e LinkedIn) com Ionicons.
- Alternância entre tema escuro e tema claro por um botão-chave animado, feita em JavaScript adicionando a classe `light` ao elemento `html`.
- Cores e imagens de fundo controladas por variáveis CSS, com imagens diferentes para cada tema.
- Layout responsivo: imagem de fundo própria para telas a partir de 700px (media query).

## Tecnologias

- HTML
- CSS (variáveis CSS, animações com `@keyframes`, `backdrop-filter`, media queries)
- JavaScript
- Ionicons e Google Fonts
- Layout de referência no Figma

## Estrutura

Atualmente os arquivos do projeto estão dentro da pasta `.vscode/`:

```
.vscode/
├── index.html
├── style.css
├── script.js
├── assets/          # avatar, imagens de fundo e ícones de sol/lua
└── .github/preview.jpg
```

## Como abrir

Abra o arquivo `.vscode/index.html` no navegador (ou use a extensão Live Server do VS Code, recomendada em `.vscode/extensions.json`).

## Layout

O layout de referência está disponível na comunidade do Figma: https://www.figma.com/community/file/1187422022288947321

## Créditos

Projeto e layout propostos pela Rocketseat. Implementação de Aquiles Ascar.
