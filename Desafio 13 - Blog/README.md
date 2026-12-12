# Desafio 13 — Blog

Blog estático **Diário de Bordo Dev**, feito só com HTML e CSS (sem frameworks), como exercício da Formação Web Full Stack (Escola Nova Era Tech). Os posts são textos de exemplo escritos para o exercício.

## Estrutura

- **Header** fixo com marca, menu de navegação e botão de tema
- **Banner** com campo de busca (apenas visual)
- **Área de posts** com um post em destaque, quatro posts em lista e paginação
- **Sidebar** com sobre o autor, categorias, mais lidos e tags
- **Footer** com links e crédito

## O que foi praticado

- Layout com **CSS Grid** (posts + sidebar) e **Flexbox** (menu, autor, rodapé)
- Unidades relativas (`rem`, `%`, `fr`) e `clamp()` no título
- Seletores avançados: `:hover`, `:last-child`, `::before`, `[aria-current]`, `:has()`, `:focus-visible`
- Contador CSS (`counter-increment`) na lista de mais lidos
- Variáveis CSS (`:root`) para as cores e para o **tema dark**
- Texto justificado nos posts e `position: sticky` no header e na sidebar
- Parte opcional: categorias, busca visual e tema dark (automático pelo sistema e com botão)
- Responsivo: sidebar desce abaixo de 860px e a capa dos posts empilha abaixo de 560px

## Como testar

1. Abra o `index.html` no navegador.
2. Clique nos links do menu: a página rola suavemente até a seção.
3. Passe o mouse nos posts: o cartão sobe e a borda muda de cor.
4. Clique em **◐ Tema** para alternar entre claro e escuro (o tema do sistema também é respeitado).
5. Role a página: o header e a sidebar acompanham.
6. Diminua a janela para ver a sidebar descer para baixo dos posts.
