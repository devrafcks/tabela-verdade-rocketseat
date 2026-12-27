# Conectivos Lógicos

Exercícios de lógica da Rocketseat. Cada frase foi escrita com os conectivos e depois resolvida na tabela verdade.

## Conectivos

| Símbolo | Nome | Quando é verdadeiro |
| --- | --- | --- |
| ∧ | E | quando as duas são verdadeiras |
| ∨ | OU | quando pelo menos uma é verdadeira |
| → | SE ENTÃO | só é falso quando a primeira é V e a segunda é F |
| ↔ | SE E SOMENTE SE | quando as duas têm o mesmo valor |

V = verdadeiro, F = falso

## Exercícios

### 1. Eu estudei para a prova **e** fiz todos os exercícios.

- p: Eu estudei para a prova
- q: Fiz todos os exercícios

Expressão: `p ∧ q`

| p | q | p ∧ q |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

### 2. Eu vou ao cinema **ou** fico em casa assistindo séries.

- p: Eu vou ao cinema
- q: Fico em casa assistindo séries

Expressão: `p ∨ q`

| p | q | p ∨ q |
| --- | --- | --- |
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

### 3. **Se** eu acordar cedo, **então** conseguirei pegar o ônibus.

- p: Eu acordar cedo
- q: Conseguirei pegar o ônibus

Expressão: `p → q`

| p | q | p → q |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | V |

### 4. **Se** eu estudar muito, **então** passarei na prova **e** ganharei um presente.

- p: Eu estudar muito
- q: Passarei na prova
- r: Ganharei um presente

Expressão: `p → (q ∧ r)`

| p | q | r | q ∧ r | p → (q ∧ r) |
| --- | --- | --- | --- | --- |
| V | V | V | V | V |
| V | V | F | F | F |
| V | F | V | F | F |
| V | F | F | F | F |
| F | V | V | V | V |
| F | V | F | F | V |
| F | F | V | F | V |
| F | F | F | F | V |

### 5. Eu vou jogar videogame **ou** vou estudar lógica de programação.

- p: Eu vou jogar videogame
- q: Vou estudar lógica de programação

Expressão: `p ∨ q`

| p | q | p ∨ q |
| --- | --- | --- |
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

### 6. Eu comi pizza **e** tomei refrigerante.

- p: Eu comi pizza
- q: Tomei refrigerante

Expressão: `p ∧ q`

| p | q | p ∧ q |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

### 7. **Se** eu tiver dinheiro, **então** viajarei nas férias.

- p: Eu tiver dinheiro
- q: Viajarei nas férias

Expressão: `p → q`

| p | q | p → q |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | V |

### 8. Eu lerei um livro **se e somente se** terminar meu trabalho.

- p: Eu lerei um livro
- q: Terminar meu trabalho

Expressão: `p ↔ q`

| p | q | p ↔ q |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | V |

### 9. **Se** estiver sol, **então** irei à praia **ou** ao parque.

- p: Estiver sol
- q: Irei à praia
- r: Irei ao parque

Expressão: `p → (q ∨ r)`

| p | q | r | q ∨ r | p → (q ∨ r) |
| --- | --- | --- | --- | --- |
| V | V | V | V | V |
| V | V | F | V | V |
| V | F | V | V | V |
| V | F | F | F | F |
| F | V | V | V | V |
| F | V | F | V | V |
| F | F | V | V | V |
| F | F | F | F | V |

### 10. Eu farei um bolo **se e somente se** comprar os ingredientes.

- p: Eu farei um bolo
- q: Comprar os ingredientes

Expressão: `p ↔ q`

| p | q | p ↔ q |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | V |
