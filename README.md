# JavaScript na Prática

Atividade da disciplina de Desenvolvimento Web (IFMG – Campus São João Evangelista) com as práticas da aula sobre **funções normais, funções anônimas, event listeners e manipulação de arrays**.

## Conteúdo

| Arquivo | Prática | O que faz |
| --- | --- | --- |
| `funcoes.js` | Função normal | `calcularAreaTriangulo(base, altura)` devolve a área do triângulo `(base * altura) / 2` |
| `anonimas.js` | Função anônima (arrow function) | `quadrado` recebe um número e retorna o seu quadrado |
| `eventos.js` | Event listener | Ao clicar no botão `#meuBotao`, muda a cor de fundo da página |
| `arrays.js` | Métodos de array | `map()` cria os dobrados e `filter()` cria os pares de `[1, 2, 3, 4, 5, 6]` |
| `index.html` | Página | Carrega os quatro scripts e tem o botão **Mudar cor de fundo** |

## Como executar

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/italocodess/anima-o.git
   ```
2. Abra o `index.html` no navegador (dois cliques nele).
3. Clique em **Mudar cor de fundo** para ver o evento funcionando.
4. Abra o console com **F12 → Console** para ver os resultados dos `console.log`.

## Resultados esperados no console

```
25
25
[2, 4, 6, 8, 10, 12]
[2, 4, 6]
```

Os dois primeiros `25` vêm de `calcularAreaTriangulo(10, 5)` e de `quadrado(5)`.

## Tecnologias

- HTML5
- JavaScript

## Autor

Italo ([@italocodess](https://github.com/italocodess)) — Sistemas de Informação, IFMG – Campus São João Evangelista.
