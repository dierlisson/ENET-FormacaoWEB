# Desafio 08 — Instagram Profile

Perfil social **inspirado no Instagram**, com a minha foto, bio e uma grade de publicações sobre programação e hobbies, feito na Formação Web Full Stack (Escola Nova Era Tech). É uma página fictícia: o nome "fotogrid" e os números são só para o layout.

## O que foi praticado

- Escopo pedido: **foto de perfil**, **nome**, **bio**, **botões** (Seguir, Mensagem, Ver site) e **grid de imagens**
- Estrutura com `div` e `span` organizada em blocos: barra superior, cabeçalho do perfil (foto + informações), destaques, abas e grade
- Alinhamentos com Flexbox (perfil, botões, números, destaques, abas) e Grid (grade de 3 colunas com `aspect-ratio: 1 / 1`)
- Margin e padding para separar cada bloco, e anel colorido em volta da foto feito com `padding` + gradiente
- Imagens das publicações em SVG próprios na pasta `img/`
- Parte opcional:
  - **Hover nas imagens**: a foto aumenta um pouco e aparece uma camada escura com curtidas e comentários
  - **Ícones sociais** (LinkedIn, GitHub e site) desenhados em SVG, com hover
  - **Layout responsivo** com media queries em 735px e 480px
  - Contorno de foco visível para navegação pelo teclado

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Confira o cabeçalho: foto com anel colorido, nome de usuário, botões, números, bio e ícones sociais.
3. Passe o mouse sobre as fotos da grade: a imagem dá um leve zoom e mostra curtidas e comentários. Clique em uma para abrir a imagem em outra aba.
4. Passe o mouse sobre os botões e os ícones sociais para ver o hover.
5. Use a tecla `Tab` para percorrer botões, links e fotos e veja o contorno azul de foco.
6. Diminua a janela (ou `F12` > ícone de celular): a foto e os destaques ficam menores, a grade continua com 3 colunas e, abaixo de 480px, o perfil fica centralizado em uma coluna.
