# Desafio 15 — Página Temática: Altitude

Página temática sobre **drones**, meu hobby: paisagens vistas do alto, paisagens em movimento e takes em que um único elemento se move sobre um fundo quase parado. Feita só com HTML e CSS (sem frameworks e sem JavaScript), como desafio final da Formação Web Full Stack (Escola Nova Era Tech). As ilustrações da pasta `img/` são próprias e ocupam o lugar das minhas fotos e vídeos.

**Site no ar:** [altitude.dsjdev.com.br](https://altitude.dsjdev.com.br)

## Estrutura

- **Header** fixo com logo, menu, botão de tema e menu mobile
- **Banner** em vídeo com uma moldura de câmera de drone por cima (REC piscando, altitude subindo de 0 a 120 m, bateria, sinal, grade de terços e horizonte)
- **Seções** que "sobem de altitude": O hobby (0 m), Tipos de take (30 m), Galeria (60 m), Meu hangar (90 m) e Voo seguro (120 m), além de Links úteis
- **Cards** de números, de tipos de take (o ícone se mexe no hover), dos drones que uso e já usei, e das regras de voo
- **Galeria** em mosaico com ampliação (lightbox) feita com `:target`
- **Checklist** antes de decolar (cadastro na ANAC, autorização no SARPAS, baterias, vento...): ao marcar todos os itens aparece "Pronto para decolar!"
- **Links úteis** com os sites oficiais da ANAC, SISANT, DECEA, SARPAS e ANATEL e os tutoriais do gov.br para cadastrar o drone e pedir autorização de voo
- **Footer** com links e crédito

## O que foi praticado

- Identidade visual própria: paleta de pôr do sol (âmbar) + verde-água de HUD, fontes Space Grotesk e JetBrains Mono
- Classes reutilizáveis (`.container`, `.grade--2/3/4`, `.card`, `.btn`, `.btn--contorno`, `.tag`, `.altitude`) e variáveis CSS
- Seletores avançados: `:has()`, `:target`, `:checked`, `:not()`, `:nth-child()`, `::before/::after`, `:focus-visible`
- Contador CSS animado com `@property` (altitude no HUD) e contador numerado nas regras
- CSS Grid com `grid-auto-flow: dense` no mosaico, Flexbox nos cards e no header
- Animações com `@keyframes` e altímetro lateral ligado à rolagem (`animation-timeline: scroll()`, nos navegadores que suportam)
- Parte opcional: responsividade (1100, 900 e 640 px), animações, **dark mode** padrão com botão para o tema claro e respeito a `prefers-reduced-motion`

## Como testar

1. Abra o `index.html` no navegador (ou use o Live Server do VS Code).
2. Veja o HUD do banner: o REC pisca e a altitude conta até 120 m.
3. Use o menu: a página rola suavemente até cada seção. Em telas largas, o altímetro à direita sobe com a rolagem.
4. Passe o mouse nos cards de **Tipos de take**: cada ícone mostra o movimento da câmera.
5. Clique numa imagem da **Galeria** para ampliar e no × para fechar.
6. Marque todos os itens do **Checklist** para liberar o voo.
7. Em **Links úteis**, cada card abre o site oficial numa nova aba.
8. Clique em ☾/☀ para trocar o tema e diminua a janela para ver o menu mobile.

## Como trocar pelas minhas mídias

- **Vídeo do banner:** salve um MP4 curto (5 a 15 s, sem som, até ~5 MB) como `img/hero.mp4`. Enquanto ele não existir, aparece a ilustração `img/hero.svg`.
- **Fotos da galeria:** salve as fotos em `img/` e troque o `src` das tags `<img>` na galeria e no lightbox correspondente.
