# Desafio 03 — Formulário de Cadastro

Formulário de cadastro completo feito na Formação Web Full Stack (Escola Nova Era Tech), com campos organizados em grupos, validação nativa do HTML e mensagem de sucesso.

## O que foi praticado

- `form`, `fieldset` e `legend` para agrupar os campos (dados pessoais, dados de acesso e sobre você)
- Cada campo com seu `label` ligado ao `input` pelo `for`/`id`
- Tipos de input corretos: `text`, `email`, `password`, `date`, `tel`, `radio` e `checkbox`, além de `select` e `textarea`
- Botões de envio (`submit`) e de limpar (`reset`)
- Parte opcional:
  - Validação HTML com `required`, `minlength`, `maxlength`, `min`/`max` na data e `pattern` na senha e no celular
  - Tela estilizada com CSS, com destaque de foco e borda vermelha/verde só depois que o campo é usado (`:user-invalid` e `:user-valid`), e layout adaptado para celular
  - Mensagem de sucesso exibida depois de um envio válido (um pequeno script, já que não há servidor)

## Campos

| Campo | Tipo | Obrigatório | Regra |
|---|---|---|---|
| Nome completo | `text` | Sim | 3 a 80 caracteres |
| Data de nascimento | `date` | Sim | Entre 01/01/1900 e 31/12/2012 |
| Celular | `tel` | Não | Formato `(11) 91234-5678` |
| Sexo | `radio` | Sim | Uma das três opções |
| E-mail | `email` | Sim | Endereço válido |
| Senha | `password` | Sim | 8 caracteres ou mais, com letra e número |
| Área de interesse | `select` | Não | — |
| Sobre você | `textarea` | Não | Até 300 caracteres |
| Receber novidades | `checkbox` | Não | — |
| Aceite dos termos | `checkbox` | Sim | Precisa estar marcado |

## Como testar

1. Abra o arquivo `index.html` no navegador (dois cliques, ou pela extensão Live Server do VS Code).
2. Clique em **Cadastrar** com tudo vazio: o navegador para no primeiro campo obrigatório e mostra o aviso.
3. Digite um e-mail sem `@` ou uma senha só com letras e saia do campo: a borda fica vermelha. Corrija e ela fica verde.
4. Preencha tudo certo, marque o aceite dos termos e clique em **Cadastrar**: aparece a mensagem de sucesso com o seu primeiro nome.
5. Clique em **Fazer novo cadastro** para voltar ao formulário vazio, ou use **Limpar** a qualquer momento.
6. Diminua a janela (ou use o modo celular do DevTools, `F12`) para ver os campos em uma coluna.

Nenhum dado é enviado ou guardado: a página é só para estudo.
