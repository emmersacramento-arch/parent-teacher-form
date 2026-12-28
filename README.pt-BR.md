# Parent Teacher Conference Form (Formulário de Reunião de Pais e Professores)

Um formulário responsivo para agendar reuniões entre pais e professores, feito só com HTML e CSS. É um workshop da certificação Responsive Web Design do freeCodeCamp.

[Read in English](README.md)

![Prévia do formulário](preview.png)

## O que ele faz

- Coleta o nome e a série do aluno, o nome do responsável, a forma de contato preferida e observações opcionais.
- Verifica os campos obrigatórios no navegador, sem JavaScript.
- Usa um botão de rádio animado e personalizado para a forma de contato.
- Mantém o formulário centralizado e legível em qualquer tamanho de tela.

## Como abrir

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` no navegador.

Abra o `showcase.html` para ver o formulário funcionando ao lado do código.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| `index.html` | A estrutura do formulário |
| `styles.css` | Todo o estilo |
| `showcase.html` | O formulário funcionando ao lado do código, em uma página |
| `preview.png` | A imagem de prévia mostrada acima |

## O que eu pratiquei

- **Estrutura de formulário:** `fieldset` e `legend` agrupam campos relacionados, e cada `label` é ligado ao seu campo com `for` e `id`.
- **Validação do próprio navegador:** `required`, `type="number"` e `placeholder`.
- **Um botão de rádio personalizado:** `appearance: none`, uma bolinha com `::before`, `:checked`, `transform` e `transition`.
- **Seletores precisos:** `label:not(.contact-method)` e `input:not(.contact-method-radio-btn)`.
- **Um container flexível:** `width: 80%`, `max-width: 600px` e `margin: 20px auto`.
- **Estados interativos:** a cor do botão de envio muda com `:hover`.

## Créditos

Feito como parte da certificação Responsive Web Design do [freeCodeCamp](https://www.freecodecamp.org/).
