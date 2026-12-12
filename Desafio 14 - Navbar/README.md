# Desafio 14 — Navbar Profissional

Menu de navegação de um sistema fictício, o **Trilha Dev** (o mesmo app de estudos dos desafios 07 e 10), feito só com HTML e CSS, sem JavaScript, como exercício da Formação Web Full Stack (Escola Nova Era Tech).

## Estrutura

- **Marca** com logo em SVG próprio
- **Links principais**: Início, Produto, Soluções, Recursos, Preços e Contato, cada um com ícone
- **Três submenus** (Produto, Soluções e Recursos) com ícone, título e descrição em cada item
- **Link ativo** em Início
- **Ações** à direita: Entrar e Começar grátis
- Pequeno conteúdo de demonstração abaixo da barra, explicando cada recurso

## O que foi praticado

- Alinhamento com **Flexbox** (marca, links e ações) e `position: sticky` na barra
- Pseudoclasses: `:hover`, `:focus-within`, `:focus-visible`, `:checked`, `:not()`, `:has()`, `:target`, `:active`
- Pseudoelementos: sublinhado animado com `::after`, seta do submenu e "ponte" invisível com `::before`
- Seletores avançados: atributo (`[aria-current="page"]`), irmãos (`+` e `~`) e filho direto (`>`)
- Submenu funcional com `opacity`, `visibility` e `transform` para animar a abertura
- Parte opcional: menu responsivo, ícones SVG e animações
- Menu mobile só com CSS (checkbox + label): o hambúrguer vira "X" e cada submenu abre com um toque, empurrando os itens de baixo
- Navegação pelo teclado (os submenus abrem com `Tab`) e respeito a `prefers-reduced-motion`

## Como testar

1. Abra o `index.html` no navegador.
2. Passe o mouse em **Produto**, **Soluções** e **Recursos**: o submenu desliza para baixo e a seta gira.
3. Passe o mouse nos itens do submenu e nos links: o fundo muda e o sublinhado cresce.
4. Repare que **Início** fica destacado como link ativo.
5. Aperte `Tab` várias vezes: o foco aparece em cada item e os submenus abrem pelo teclado.
6. Diminua a janela para menos de 1180px (ou use o modo celular do DevTools com `F12`): clique no hambúrguer e depois em um submenu para abrir e fechar.
