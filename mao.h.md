# ✋ `mao.h` — Representação de uma Mão (Jogada) no Jogo Curto

No jogo Curto, o termo **“mão”** se refere a uma jogada individual em que todos os jogadores colocam uma carta na mesa, e um deles vence a mão.  
O arquivo `mao.h` define a estrutura necessária para **registrar essas jogadas** e determinar **quem venceu a mão**.

---

## 🎯 Objetivo

Este módulo serve para:
- Representar uma jogada feita por um jogador.
- Determinar o vencedor da mão (jogada), considerando a **manilha**.

---

## 📐 Conteúdo do Arquivo

### 1. Proteção contra múltiplas inclusões

```c
#ifndef MAO_H
#define MAO_H
...
#endif
```

Evita redefinições caso o arquivo seja incluído mais de uma vez.

---

### 2. Inclusão de `carta.h`

```c
#include "carta.h"
```

A estrutura da jogada depende da definição da `Carta`, que contém `valor` e `naipe`.

---

### 3. Estrutura `Jogada`

```c
typedef struct {
    int jogador_id;
    Carta carta;
} Jogada;
```

Essa estrutura representa a **ação de um jogador em uma mão**, ou seja, qual carta ele jogou.

| Campo        | Descrição                                  |
|--------------|--------------------------------------------|
| `jogador_id` | Índice (ou ID) do jogador que jogou        |
| `carta`      | Carta jogada pelo jogador                  |

---

### 4. Função `vencedor`

```c
int vencedor(Jogada* jogadas, int n, Valor manilha);
```

Determina **quem venceu a mão**, dado:
- As jogadas dos jogadores (`jogadas`)
- O número total de jogadores (`n`)
- A **manilha** da rodada (`Valor` especial que vence qualquer carta comum)

#### Regras aplicadas:
1. **Manilhas vencem tudo.**
2. **Entre manilhas**, vence o jogador com o **naipe mais forte**.
3. **Entre não-manilhas**, vence o de **maior valor**.
4. **Empate entre cartas não-manilha**: a mão fica **sem vencedor** (função retorna `-1`).

#### Exemplo de uso:

```c
Jogada jogadas[4] = {
  {0, {VALETE, PAUS}},
  {1, {REI, COPAS}},
  {2, {DOIS, OUROS}},
  {3, {VALETE, OUROS}},
};

int ganhador = vencedor(jogadas, 4, DOIS);
```

---

## ✅ Conclusão

O `mao.h` é responsável por representar e resolver **uma mão do jogo** — ou seja, uma jogada entre todos os jogadores de uma rodada. Ele:
- Armazena quem jogou o quê.
- Resolve quem venceu a mão.
- Aplica corretamente as regras de manilha e desempate por naipe.

---

## 📚 Para estudar

- Comparação de structs em C
- Enumeração e ordenação de valores
- Desempate por prioridade
- Funções que percorrem arrays de estruturas
