# 🃏 `carta.h` — Representação das Cartas no Jogo Curto

Este arquivo define as estruturas básicas utilizadas para representar as **cartas** no jogo Curto. Ele é essencial para garantir que o jogo possa manipular cartas de forma padronizada e segura.

---

## 🎯 Objetivo

O objetivo principal de `carta.h` é fornecer:

- Tipos enumerados para **valores** e **naipes**.
- Uma **estrutura `Carta`** que combina valor e naipe.
- Um valor especial (`USADA`) para marcar cartas já jogadas.

---

## 📐 Conteúdo do Arquivo

### 1. Proteção contra múltiplas inclusões

```c
#ifndef CARTA_H
#define CARTA_H
...
#endif
```

Evita que o conteúdo do arquivo seja incluído mais de uma vez em um mesmo programa, prevenindo erros de compilação.

---

### 2. Enumeração dos Naipes (`Naipe`)

```c
typedef enum {
    OUROS = 0,
    ESPADAS,
    COPAS,
    PAUS
} Naipe;
```

Define os quatro **naipes** do baralho, com valores inteiros automáticos a partir de `0`. A ordem **define a força dos naipes em caso de empate entre manilhas**:

| Constante | Naipe   | Símbolo | Força (crescente) |
|-----------|---------|---------|-------------------|
| OUROS     | ♦       | ♢       | 0 (mais fraco)    |
| ESPADAS   | ♠       |         | 1                 |
| COPAS     | ♥       |         | 2                 |
| PAUS      | ♣       |         | 3 (mais forte)    |

---

### 3. Enumeração dos Valores (`Valor`)

```c
typedef enum {
    QUATRO = 0, CINCO, SEIS, SETE, 
    DAMA, VALETE, REI, AS, DOIS, TRES
} Valor;
```

Define os **valores das cartas**. A ordem também é usada para comparação entre cartas **não-manilhas**:

| Constante | Valor da Carta |
|-----------|----------------|
| QUATRO    | 4              |
| CINCO     | 5              |
| SEIS      | 6              |
| SETE      | 7              |
| DAMA      | Dama (Q)       |
| VALETE    | Valete (J)     |
| REI       | Rei (K)        |
| AS        | Ás (A)         |
| DOIS      | 2              |
| TRES      | 3              |

> Por exemplo, `TRES > DOIS > AS > ... > QUATRO`

---

### 4. Estrutura da Carta

```c
typedef struct {
    Valor valor;
    Naipe naipe;
} Carta;
```

A estrutura `Carta` combina um valor e um naipe para representar uma **carta única do baralho**. É usada em todas as fases do jogo — da distribuição à comparação das jogadas.

Exemplo:
```c
Carta c;
c.valor = REI;
c.naipe = PAUS; // Rei de paus
```

---

### 5. Carta Especial `USADA`

```c
extern const Carta USADA;
```

Essa constante representa uma carta **já usada**. Serve para **marcar uma carta como "descartada" ou "inativa"** dentro da mão do jogador, evitando que ela seja jogada novamente.

> A declaração está no `.h`, mas a definição (com valor exato) está no `carta.c`.

---

## ✅ Conclusão

O `carta.h` é simples, mas essencial. Ele organiza os elementos básicos do jogo Curto com:

- Enums para evitar usar números mágicos.
- Estrutura clara para representar cartas.
- Valor especial para marcar uso.

---

## 📚 Para estudar

Se você está aprendendo C agora, aqui vão alguns conceitos úteis para entender esse arquivo:

- `enum`: para criar tipos com valores nomeados.
- `struct`: para agrupar dados relacionados.
- `extern`: para declarar variáveis globais definidas em outro lugar.
- Modularização com `#ifndef`, `#define` e `#include`.
