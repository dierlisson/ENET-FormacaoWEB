# Desafio 04 — Tabela de Produtos

Tabela HTML com o estoque de uma loja virtual de materiais de construção (o "Armazém da Nova Era"), feita na Formação Web Full Stack (Escola Nova Era Tech).

## O que foi praticado

- Tabela com as três partes semânticas: `thead` (cabeçalho), `tbody` (10 produtos) e `tfoot` (linha de totais)
- `caption` descrevendo a tabela e `scope="col"`/`scope="row"` para ligar cada dado ao seu cabeçalho
- Colunas pedidas no enunciado: nome do produto, categoria, preço e quantidade em estoque, além de ID e valor em estoque (preço × quantidade)
- `colspan` na linha de totais
- Parte opcional:
  - Ícone em cada produto (emoji, sem depender de imagens externas)
  - Estilos CSS com cabeçalho em destaque (faixa em gradiente e texto em caixa alta), linhas zebradas e efeito ao passar o mouse
  - Estoque baixo (menos de 50) em vermelho e estoque alto (1.000 ou mais) em verde, com legenda
  - Campo de pesquisa que filtra os produtos ignorando acentos e maiúsculas (um pequeno script)
  - Rolagem horizontal da tabela em telas pequenas

## Totais

| Produtos | Itens em estoque | Valor total em estoque |
|---|---|---|
| 10 | 3.535 | R$ 159.190,00 |

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Confira as 10 linhas de produtos, a linha de totais no fim e a legenda de cores abaixo da tabela.
3. Veja os destaques: Serra Circular e Interruptor Wi-Fi em vermelho (estoque baixo) e Parafusos em verde (estoque alto).
4. Digite na pesquisa, por exemplo `ferramentas` ou `tinta`: só as linhas que combinam ficam visíveis. Os acentos são ignorados: `lampada`, `lâmpada` e `LAMP` encontram a Lâmpada LED. Digite algo que não existe para ver o aviso "Nenhum produto encontrado". Apague o texto para voltar tudo.
5. Diminua a janela (ou use o modo celular do DevTools, `F12`): a tabela ganha rolagem horizontal sem quebrar o layout.
6. Opcional: `F12` > Elements para ver a estrutura `caption`, `thead`, `tbody` e `tfoot`.
