# Desafio 06 — Card de Produto

Vitrine da "Loja Nova Era" com três cards de produto no estilo de loja virtual, feita na Formação Web Full Stack (Escola Nova Era Tech).

## O que foi praticado

- Estrutura do card com `article`, `figure`, `h2`, `p` e `button`, contendo os itens pedidos: imagem, nome, descrição, preço e botão de compra
- Box model: `box-sizing: border-box`, `padding` interno no card, `margin` entre os elementos e `margin-top: auto` para alinhar preço e botão no fim de todos os cards
- Bordas finas, cantos arredondados (`border-radius`), linha tracejada separando o preço e `box-shadow`
- Tipografia e cores organizadas em variáveis CSS (`:root`), com hierarquia entre categoria, nome, descrição e preço
- Imagens próprias em SVG na pasta `img/` e selos de desconto/novidade posicionados sobre a imagem
- Parte opcional:
  - Hover no botão (inverte as cores) e efeito de clique
  - Sombra que cresce e card que sobe ao passar o mouse
  - Cards responsivos: a grade passa de três colunas para uma conforme a largura da tela, sem media query para as colunas (`auto-fit` + `minmax`)

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Confira os três cards: imagem, categoria, nome, avaliação, descrição, preço (com preço antigo riscado quando há desconto), parcelamento e botão **Comprar**.
3. Repare que os preços e botões ficam alinhados na mesma altura, mesmo com descrições de tamanhos diferentes.
4. Passe o mouse sobre um card: ele sobe e a sombra aumenta. Passe sobre o botão: as cores se invertem.
5. Use a tecla `Tab` para navegar pelos botões e ver o contorno de foco.
6. Diminua a janela (ou use o modo celular do DevTools, `F12` > ícone de celular): os cards vão de três para duas e depois uma coluna.
7. Opcional: `F12` > Elements, selecione um card e veja na aba **Computed** o desenho do box model (margin, border, padding e conteúdo).
