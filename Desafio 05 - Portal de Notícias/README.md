# Desafio 05 — Portal de Notícias

Mini portal de notícias (o "Portal Nova Era") sobre tecnologia, carreira e educação, feito na Formação Web Full Stack (Escola Nova Era Tech). As notícias são fictícias, criadas para fins de estudo.

## O que foi praticado

- Página completa com HTML semântico: `header`, `nav`, `main`, `section`, `article`, `aside` e `footer`
- Cabeçalho com nome do portal, descrição e data (`time`)
- Menu de navegação com links internos (âncoras) para cada seção: Destaque, Tecnologia, Carreira, Educação e Eventos
- 7 notícias organizadas em seções, cada uma com imagem, categoria, título, data, resumo e link "Leia mais"
- Imagens com texto alternativo (`alt`), guardadas na pasta `img/` (ilustrações em SVG feitas para o projeto, sem depender de sites externos)
- Links "Leia mais" que abrem a matéria completa usando só HTML e CSS (a pseudoclasse `:target`), com link "Fechar matéria"
- Parte opcional:
  - CSS com cartões, faixa de categoria e cabeçalho fixo no topo
  - Barra lateral (`aside`) com "Mais lidas", categorias com contagem de notícias e "Sobre o portal", que acompanha a rolagem da página (`position: sticky`)
  - Layout responsivo: a barra lateral desce para baixo do conteúdo em telas menores e os cartões ficam em uma coluna no celular

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Clique nos itens do menu (Tecnologia, Carreira, Educação, Eventos): a página rola até a seção certa, e o título dela não fica escondido atrás do cabeçalho.
3. Clique em "Leia mais" em qualquer notícia: o restante da matéria aparece logo abaixo do resumo. Clique em "Fechar matéria ↑" para escondê-lo. Repare que o endereço da página ganha um `#materia-...` no final.
4. Role a página para baixo: a barra lateral acompanha a rolagem e continua visível ao lado das notícias. Clique em uma notícia de "Mais lidas" ou em uma categoria: a página leva até ela.
5. No rodapé, clique em "Voltar ao topo ↑".
6. Diminua a janela (ou use o modo celular do DevTools, `F12`): a barra lateral vai para baixo e as notícias ficam em uma coluna.
7. Opcional: `F12` > Elements para ver a estrutura `header`, `nav`, `main`, `section`, `article`, `aside` e `footer`.
