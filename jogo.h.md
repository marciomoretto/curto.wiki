# 🎮 `jogo.h` — Gerenciamento da Partida no Jogo Curto

O arquivo `jogo.h` define a estrutura principal que representa uma **partida inteira** de Curto. Ele também declara as funções que inicializam o jogo, conduzem as rodadas e imprimem os resultados finais.

---

## 🎯 Objetivo

Este módulo serve como **orquestrador geral da partida**, conectando todos os componentes:
- Distribui cartas e inicia rodadas.
- Armazena o estado global do jogo.
- Coordena os jogadores e contabiliza as penalidades.

---

## 📐 Conteúdo do Arquivo

### 1. Proteção contra múltiplas inclusões

```c
#ifndef JOGO_H
#define JOGO_H
...
#endif
```

Evita redefinições durante a compilação.

---

### 2. Inclusões necessárias

```c
#include "baralho.h"
#include "rodada.h"
#include "mao.h"
```

Esses módulos são fundamentais para o funcionamento do jogo:
- `baralho.h` para embaralhar e distribuir cartas.
- `rodada.h` para controlar cada rodada.
- `mao.h` para resolver jogadas.

---

### 3. Estrutura `Jogo`

```c
typedef struct {
    int num_jogadores;
    int jogador_inicial;
    int rodada_atual;
    int penalidades[5];
    Rodada rodada;
    Baralho baralho;
} Jogo;
```

#### Campos:

| Campo             | Descrição |
|-------------------|-----------|
| `num_jogadores`   | Total de participantes (de 2 a 5). |
| `jogador_inicial` | Jogador que começa a primeira rodada (e varia nas seguintes). |
| `rodada_atual`    | Índice da rodada em curso (de 0 a 4). |
| `penalidades[]`   | Soma de penalidades acumuladas por cada jogador. |
| `rodada`          | Estrutura com o estado da rodada atual. |
| `baralho`         | Baralho da partida, que é reembaralhado a cada rodada. |

---

### 4. Função `iniciar_jogo`

```c
void iniciar_jogo(Jogo* jogo, int num_jogadores);
```

Inicializa uma nova partida:
- Define número de jogadores.
- Zera penalidades.
- Seta jogador inicial e rodada atual.

---

### 5. Função `nova_rodada`

```c
void nova_rodada(Jogo* jogo);
```

Prepara a estrutura `Rodada` dentro do jogo:
- Reembaralha o baralho.
- Gira carta e define a manilha.
- Distribui as cartas para todos os jogadores.

---

### 6. Função `jogar_rodada`

```c
void jogar_rodada(Jogo* jogo, int (*apostadores[])(), int (*jogadores[])(), const char* nomes[]);
```

Executa toda a lógica de uma rodada:
- Cada jogador aposta.
- Cada mão é jogada.
- Contabiliza vitórias e penalidades.

Essa função recebe ponteiros para funções externas (implementadas pelos alunos), o que permite que diferentes **estratégias de jogadores** participem do campeonato.

---

### 7. Função `imprimir_resultado`

```c
void imprimir_resultado(Jogo* jogo, const char* nomes[]);
```

Exibe o placar final:
- Lista os nomes e penalidades de cada jogador.
- O jogador com **menos penalidades** vence.

---

## ✅ Conclusão

O `jogo.h` é o **coração do sistema**, integrando todas as peças:
- Cria o ambiente de jogo.
- Controla a passagem do tempo (rodadas).
- Interage com os módulos de cartas, baralho, rodada e jogadores.

É aqui que o campeonato acontece de verdade.

---

## 📚 Para estudar

- Ponteiros para funções em C (callback de jogadores)
- Organização modular em C
- Estruturas compostas contendo outras estruturas
- Controle de fluxo entre rodadas
