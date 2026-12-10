# Desafio 10 — Login Page

Tela de login do **Trilha Dev**, o app fictício de planner de estudos do Desafio 07, feita na Formação Web Full Stack (Escola Nova Era Tech). É só uma página de estudo: o formulário não envia nada para nenhum servidor.

## O que foi praticado

- Escopo pedido: campo de **e-mail**, campo de **senha**, botão **Entrar** e link **"Esqueci minha senha"**
- **Alinhamento centralizado** com Flexbox no `body` e Grid para dividir painel e cartão
- **Bordas arredondadas**, **sombras** e **espaçamentos** organizados em variáveis CSS (`:root`)
- **Pseudoclasses** para feedback visual:
  - `:hover` e `:focus` nos inputs (borda roxa e anel de foco)
  - `:focus-within` para pintar o ícone do campo que está em foco
  - `:user-invalid` para marcar o erro em vermelho só depois que a pessoa mexe no campo, e `:valid` para a borda verde
  - `:has()` para mostrar a dica de erro embaixo do campo
  - `:active` e `:focus-visible` no botão
- Validação nativa do HTML (`type="email"`, `required`, `minlength="6"`)
- Parte opcional:
  - **Ícones nos inputs** (SVG desenhados no próprio HTML)
  - **Efeitos hover** nos campos, links e botão
  - **Tela responsiva**: no celular o painel roxo some e fica só o cartão
  - Botão para **mostrar/ocultar a senha** e "Lembrar de mim"

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Clique no campo de e-mail: a borda fica roxa e o ícone muda de cor.
3. Digite um e-mail inválido (ex.: `teste`) e clique fora: o campo fica vermelho e aparece a dica.
4. Corrija para algo como `teste@exemplo.com`: a borda fica verde.
5. Na senha, clique no ícone de olho para mostrar e ocultar o texto.
6. Clique em **Entrar** com os campos vazios: o navegador avisa o que falta. Com tudo preenchido, aparece a mensagem verde de exemplo.
7. Passe o mouse sobre o botão e os links para ver os efeitos.
8. Diminua a janela (ou `F12` > ícone de celular): o painel roxo some e fica só o cartão centralizado.
