# Prática: Conectivos Lógicos

Resolução dos exercícios de conectivos lógicos e tabela verdade da Rocketseat.

## Regras dos conectivos

| Conectivo | Símbolo | Regra |
|---|:---:|---|
| E (conjunção) | ∧ | Verdadeiro apenas se ambas as proposições forem verdadeiras |
| OU (disjunção) | ∨ | Verdadeiro se pelo menos uma das proposições for verdadeira |
| SE... ENTÃO (condicional) | → | Falso apenas quando a primeira é verdadeira e a segunda é falsa |
| SE E SOMENTE SE (bicondicional) | ↔ | Verdadeiro quando ambas têm o mesmo valor |

**Legenda:** V = verdadeiro, F = falso.

Com 2 proposições, a tabela tem 2² = 4 linhas. Com 3 proposições, tem 2³ = 8 linhas.

---

## 1. Eu estudei para a prova e fiz todos os exercícios.

- **P:** Eu estudei para a prova
- **Q:** Eu fiz todos os exercícios

**Representação:** `P ∧ Q`

| P | Q | P ∧ Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

---

## 2. Eu vou ao cinema ou fico em casa assistindo séries.

- **P:** Eu vou ao cinema
- **Q:** Eu fico em casa assistindo séries

**Representação:** `P ∨ Q`

| P | Q | P ∨ Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

> No dia a dia, essa frase sugere só uma das opções (OU exclusivo). Aqui foi usado o OU inclusivo (∨), conforme a regra do exercício.

---

## 3. Se eu acordar cedo, então conseguirei pegar o ônibus.

- **P:** Eu acordo cedo
- **Q:** Eu consigo pegar o ônibus

**Representação:** `P → Q`

| P | Q | P → Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | V |

---

## 4. Se eu estudar muito, então passarei na prova e ganharei um presente.

- **P:** Eu estudo muito
- **Q:** Eu passo na prova
- **R:** Eu ganho um presente

**Representação:** `P → (Q ∧ R)`

| P | Q | R | Q ∧ R | P → (Q ∧ R) |
|:---:|:---:|:---:|:---:|:---:|
| V | V | V | V | V |
| V | V | F | F | F |
| V | F | V | F | F |
| V | F | F | F | F |
| F | V | V | V | V |
| F | V | F | F | V |
| F | F | V | F | V |
| F | F | F | F | V |

---

## 5. Eu vou jogar videogame ou vou estudar lógica de programação.

- **P:** Eu vou jogar videogame
- **Q:** Eu vou estudar lógica de programação

**Representação:** `P ∨ Q`

| P | Q | P ∨ Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

---

## 6. Eu comi pizza e tomei refrigerante.

- **P:** Eu comi pizza
- **Q:** Eu tomei refrigerante

**Representação:** `P ∧ Q`

| P | Q | P ∧ Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

---

## 7. Se eu tiver dinheiro, então viajarei nas férias.

- **P:** Eu tenho dinheiro
- **Q:** Eu viajo nas férias

**Representação:** `P → Q`

| P | Q | P → Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | V |

---

## 8. Eu lerei um livro se e somente se terminar meu trabalho.

- **P:** Eu leio um livro
- **Q:** Eu termino meu trabalho

**Representação:** `P ↔ Q`

| P | Q | P ↔ Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | V |

---

## 9. Se estiver sol, então irei à praia ou ao parque.

- **P:** Está sol
- **Q:** Eu vou à praia
- **R:** Eu vou ao parque

**Representação:** `P → (Q ∨ R)`

| P | Q | R | Q ∨ R | P → (Q ∨ R) |
|:---:|:---:|:---:|:---:|:---:|
| V | V | V | V | V |
| V | V | F | V | V |
| V | F | V | V | V |
| V | F | F | F | F |
| F | V | V | V | V |
| F | V | F | V | V |
| F | F | V | V | V |
| F | F | F | F | V |

---

## 10. Eu farei um bolo se e somente se comprar os ingredientes.

- **P:** Eu faço um bolo
- **Q:** Eu compro os ingredientes

**Representação:** `P ↔ Q`

| P | Q | P ↔ Q |
|:---:|:---:|:---:|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | V |
