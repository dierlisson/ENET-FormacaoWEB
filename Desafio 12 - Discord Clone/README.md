# Desafio 12 — Clone Discord

Clone da interface do **Discord** feito como exercício de estudo na Formação Web Full Stack (Escola Nova Era Tech). Todos os nomes de servidores, canais e pessoas são **fictícios** e os avatares são círculos coloridos feitos em CSS. Discord é marca de seus donos; este projeto não tem relação com a empresa.

São duas páginas:

- `index.html`: a tela do app (barra de servidores, canais, chat e membros), igual ao print do aplicativo.
- `landing.html`: a home page de apresentação (navbar, hero com imagem de fundo, sessões informativas e rodapé), que é o escopo do enunciado da escola.

## O que foi praticado

- Layout em **CSS Grid** de 4 colunas (servidores, canais, chat, membros) ocupando a tela toda
- **Flexbox** nas barras, mensagens e painel do usuário
- **Seletores avançados**: `::before`, `::after`, `:hover`, `:focus-within`, `[data-s]` (status online), `.msg.cont` (mensagens seguidas do mesmo autor)
- Detalhes da interface: menções, resposta com linha curva, divisor de data, card de link (embed), reações, indicador de canal novo, selos nos servidores
- **Imagens de fundo** e blocos alternados na landing page
- Parte opcional: **responsividade** (sem a lista de membros abaixo de 1100px, só servidores e chat abaixo de 720px), **hover animado** (ícones de servidor viram quadrados arredondados, reações crescem) e **menu mobile** só com CSS na landing page
- JavaScript curto: clicar em um canal troca o título e o campo de mensagem

## Como testar

1. Abra o `index.html` no navegador.
2. Passe o mouse nos ícones de servidor à esquerda: eles ficam arredondados e ganham a barrinha branca.
3. Clique nos canais da lista: o título e o texto do campo de mensagem mudam.
4. Passe o mouse sobre as mensagens e sobre os membros para ver o destaque.
5. Clique no campo de busca: ele aumenta.
6. Diminua a janela: a lista de membros some, e depois a de canais.
7. Clique no primeiro ícone (balão roxo) para abrir a `landing.html`; lá teste os links da navbar e o menu de três barras no celular.
