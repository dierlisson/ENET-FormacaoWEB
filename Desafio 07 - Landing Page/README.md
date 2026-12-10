# Desafio 07 — Landing Page

Landing page do **Trilha Dev**, um aplicativo fictício de planner de estudos para quem está aprendendo programação, feita na Formação Web Full Stack (Escola Nova Era Tech).

## O que foi praticado

- Seções pedidas no escopo, cada uma com seu `section` e `id`: **Hero**, **Sobre**, **Benefícios**, **CTA** (chamada para ação) e **Rodapé**, além de uma seção extra "Como funciona"
- Cabeçalho fixo (`position: sticky`) com menu de navegação por âncoras
- Alinhamentos com Flexbox (cabeçalho, botões, números) e Grid (hero em duas colunas, sobre, grade de benefícios, passos e rodapé)
- Cores personalizadas em variáveis CSS (`:root`), com gradientes no hero e no CTA
- Fontes do Google Fonts: **Poppins** para títulos e **Inter** para textos, com fontes do sistema como reserva; tamanhos fluidos com `clamp()`
- Ilustrações próprias em SVG na pasta `img/`
- Parte opcional:
  - Efeitos hover nos botões, nos cards de benefícios e no menu (linha que cresce embaixo do link)
  - Scroll suave (`scroll-behavior: smooth`), com `scroll-padding-top` para o título não ficar escondido atrás do cabeçalho
  - Responsividade com media queries para tablet (900px) e celular (640px)
  - Acessibilidade: contorno de foco visível e animações desligadas para quem ativou "reduzir movimento" no sistema

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code). Com internet, as fontes Poppins e Inter são carregadas; sem internet, a página usa Segoe UI/Arial e continua funcionando.
2. Clique nos itens do menu (**Sobre**, **Benefícios**, **Como funciona**): a página rola suavemente até a seção, e o título aparece logo abaixo do cabeçalho.
3. Role a página e veja que o cabeçalho continua fixo no topo.
4. Passe o mouse sobre os links do menu, os botões e os cards de benefícios para ver os efeitos hover.
5. Clique em **Criar minha trilha** ou **Começar grátis** para ir até o CTA, e em **Quero começar agora** para voltar ao topo.
6. Use a tecla `Tab` para navegar pelos links e botões e ver o contorno de foco amarelo.
7. Diminua a janela (ou `F12` > ícone de celular): o hero e o "Sobre" passam para uma coluna, os benefícios vão de três para duas e depois uma coluna, e o menu se reorganiza abaixo do logo.
