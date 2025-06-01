# 🔁 `rodada.h` — Controle de uma Rodada no Jogo Curto

O arquivo `rodada.h` define a estrutura de dados e as funções responsáveis por gerenciar o **estado de uma rodada completa** do jogo Curto. Cada rodada envolve a distribuição de cartas, a definição da manilha, o controle de jogadas e a contagem de cartas restantes.

---

## 🎯 Objetivo

Este módulo centraliza as informações que dizem respeito a **uma única rodada do jogo**, incluindo:
- Quantas cartas foram distribuídas.
- Quem começou a rodada.
- Quais cartas cada jogador tem.
- Qual é a manilha da vez.
- Quantas cartas cada jogador ainda pode jogar.

---

## 📐 Conteúdo do Arquivo

### 1. Proteção contra múltiplas inclusões

```c
#ifndef RODADA_H
#define RODADA_H
...
#endif
```

Evita duplicação do conteúdo ao incluir este arquivo em múltiplos pontos do programa.

---

### 2. Inclusões necessárias

```c
#include "carta.h"
#include "mao.h"
```

Este módulo depende das definições de carta (`Carta`, `Valor`) e da estrutura `Jogada` usada nas mãos.

---

### 3. Definição de `MAX_JOGADORES`

```c
#define MAX_JOGADORES 5
```

Limita o número de jogadores em uma rodada para, no máximo, 5. Essa constante é usada para alocar arrays com tamanho fixo.

---

### 4. Estrutura `Rodada`

```c
typedef struct {
    int rodada_id;
    int jogador_inicial;
    int cartas_por_jogador;
    int cartas_restantes[MAX_JOGADORES];
    Carta maos[MAX_JOGADORES][6];
    Carta carta_virada;
    Valor manilha;
} Rodada;
```

#### Campos:

| Campo                  | Descrição |
|------------------------|----------|
| `rodada_id`            | Número da rodada atual (1 a 5). |
| `jogador_inicial`      | Índice do jogador que começa a rodada. |
| `cartas_por_jogador`   | Quantidade de cartas distribuídas nesta rodada. |
| `cartas_restantes[]`   | Número de cartas que cada jogador ainda pode jogar. |
| `maos[][]`             | Matrizes com as cartas de cada jogador. |
| `carta_virada`         | Carta virada que define a manilha. |
| `manilha`              | Valor que representa a manilha nesta rodada. |

---

### 5. Função `iniciar_rodada`

```c
void iniciar_rodada(Rodada* r, int rodada_id, int jogador_inicial, int num_jogadores, Baralho* b);
```

Inicializa uma rodada:
- Define o número da rodada e o jogador que começa.
- Distribui as cartas para cada jogador.
- Gira uma carta na mesa.
- Calcula a **manilha** (valor da carta seguinte, com ciclo circular).

> A distribuição de cartas é feita com base em um ponteiro para um `Baralho` embaralhado.

---

### 6. Função `imprimir_estado_rodada`

```c
void imprimir_estado_rodada(Rodada* r, int num_jogadores);
```

Exibe no terminal as informações de debug sobre o estado atual da rodada:
- Cartas na mão de cada jogador.
- Carta virada e manilha.
- Quantas cartas cada jogador ainda pode jogar.

---

## ✅ Conclusão

O `rodada.h` encapsula todas as informações e funções necessárias para conduzir uma rodada no jogo Curto. Ele serve como ponto central para:

- Controlar as mãos dos jogadores.
- Gerar e aplicar a manilha.
- Rastrear quem ainda pode jogar e quantas cartas restam.

---

## 📚 Para estudar

- Arrays bidimensionais em C
- Estruturas compostas com ponteiros
- Modularização entre arquivos `.h` e `.c`
- Conceito de ciclo circular (ordem de valores das cartas)
