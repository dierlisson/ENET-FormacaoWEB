# Desafio 09 — Restaurante

Página institucional do **Quintal Nova Era**, um restaurante fictício de comida brasileira caseira, feita na Formação Web Full Stack (Escola Nova Era Tech). Nome, endereço, telefone e preços são inventados, só para o layout.

## O que foi praticado

- Escopo pedido: **banner principal**, **cardápio**, **seção sobre**, **contato** e **rodapé**
- **Imagens de fundo** com `background-image`, combinando um `linear-gradient` escuro com a imagem para o texto continuar legível (banner e seção de contato)
- **Paleta de cores** em variáveis CSS (`:root`): marrom, terracota, mostarda, verde e creme
- **Fontes** do Google Fonts: Playfair Display nos títulos e Lato nos textos
- Cardápio em três grupos (entradas, pratos principais, sobremesas e bebidas), com nome, preço, descrição e selos
- Organização com Grid e Flexbox, CSS separado em blocos comentados
- Imagens próprias em SVG na pasta `img/`
- Parte opcional:
  - **Menu fixo** no topo, com rolagem suave até cada seção
  - **Efeitos hover** nos links do menu, botões, grupos do cardápio, cards de contato e galeria
  - **Galeria de imagens** com zoom e legenda que aparece ao passar o mouse
  - Layout responsivo com media queries em 900px e 640px

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Confira o banner com a imagem de fundo escurecida e os botões "Ver cardápio" e "Fazer reserva".
3. Clique nos links do menu: a página rola suavemente até cada seção e o menu continua fixo no topo.
4. Passe o mouse sobre os links do menu, os botões, os grupos do cardápio e os cards de contato para ver os efeitos.
5. Na galeria, passe o mouse sobre as fotos: a imagem dá um zoom e a legenda sobe.
6. Role até o contato: o fundo fica parado enquanto a página rola.
7. Diminua a janela (ou `F12` > ícone de celular): o "Sobre" vira uma coluna, a galeria passa para 2 e depois 1 coluna, e o menu fica embaixo do logo.
