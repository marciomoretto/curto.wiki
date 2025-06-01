# Curto — Regras do Jogo

Curto é um jogo de cartas inspirado nas mecânicas do truco, desenvolvido para partidas automatizadas entre agentes programados em C. O objetivo é vencer o maior número de rodadas com o menor número de penalidades possível.

## 🎴 Componentes do Jogo

- Baralho de 40 cartas com os seguintes valores em ordem crescente:
  `4 < 5 < 6 < 7 < Q < J < K < A < 2 < 3`
- Cada valor aparece em quatro naipes: ♢, ♡, ♠, ♣
- De 2 a 5 jogadores

---

## 🔄 Estrutura da Partida

A partida é composta por 5 rodadas, com número crescente de cartas por jogador:

| Rodada | Cartas por Jogador |
|--------|---------------------|
| 1      | 2                   |
| 2      | 3                   |
| 3      | 4                   |
| 4      | 5                   |
| 5      | 6                   |

---

## 🕹️ Dinâmica de Cada Rodada

### Distribuição
- Cada jogador recebe **N** cartas.
- Uma **carta extra é virada** na mesa.
- A **manilha** é o valor seguinte ao da carta virada (com ordem circular, ou seja, depois do 3 vem o 4).

### Apostas
- Cada jogador anuncia quantas **mãos pretende vencer** naquela rodada.
- As apostas são públicas.

### Descarte
- O jogador inicial joga uma carta.
- Os demais seguem em ordem horária.
- A **maior carta vence a mão**, segundo as regras de comparação.
- Manilhas vencem todas as demais cartas.
- Empate entre manilhas: vence o naipe mais forte (♢ < ♡ < ♠ < ♣).
- Empate entre não-manilhas: a mão é suspensa (ponto acumulado, sem vencedor).

### Fim da Rodada
- Após todas as mãos, compara-se a quantidade de vitórias de cada jogador com sua aposta.
- Penalidade = `|aposta − vitórias|`
- O jogador seguinte à direita do anterior começa a próxima rodada.
- O baralho é reembaralhado.

---

## 🏁 Fim da Partida

- Após 5 rodadas, o jogo termina.
- Vence o jogador com **menor soma de penalidades**.

---

## ⚖️ Regras de Comparação de Cartas

1. **Manilha vence qualquer carta não-manilha.**
2. Empate entre **manilhas**: vence quem tiver o **naipe mais forte**:  
   ♢ < ♡ < ♠ < ♣
3. Empate entre **não-manilhas**: a mão é suspensa (sem vencedor).
4. Entre cartas comuns, vence o **valor mais alto** na ordem:
   `4 < 5 < 6 < 7 < Q < J < K < A < 2 < 3`

---

## 🚫 Penalidades

- Penalidade por rodada = `|Aposta − Vitórias|`
- Não há bônus por acerto exato.
- Jogadores com penalidades mais altas são desvantajados no placar final.

---

## 👨‍💻 Torneio de Agentes

- Cada jogador é implementado como um agente em C.
- O agente deve implementar as funções:
  - `int apostar_XXXXX()`: decide quantas mãos pretende vencer.
  - `int jogar_XXXXX(...)`: escolhe qual carta jogar.
- Os jogadores competem em partidas automatizadas, e o desempenho é avaliado com base na pontuação final (menor penalidade total).

## 📂 Arquivos de Cabeçalho (`.h`)

A seguir estão os principais arquivos de cabeçalho usados na implementação do jogo **Curto**. Cada um deles encapsula parte da lógica e estrutura do jogo, como cartas, baralho, rodadas e mãos dos jogadores.

| Arquivo        | Descrição                                              |
|----------------|--------------------------------------------------------|
| [carta.h](carta.h)       | Define a estrutura `Carta`, com valor e naipe, e declara cartas especiais. |
| [baralho.h](baralho.h)   | Funções para embaralhar e distribuir cartas aos jogadores.                 |
| [mao.h](mao.h)           | Manipulação da mão do jogador: adicionar, remover, marcar carta usada.     |
| [rodada.h](rodada.h)     | Gerencia o estado e as jogadas dentro de uma rodada.                        |
| [jogo.h](jogo.h)         | Controla o andamento geral da partida, da rodada 1 à 5.                     |




