# 🃏 `baralho.h` — Manipulação do Baralho no Jogo Curto

O arquivo `baralho.h` define a estrutura de dados e as operações básicas relacionadas ao **baralho** do jogo Curto. Ele permite inicializar, embaralhar e comprar cartas durante a partida.

---

## 🎯 Objetivo

Este módulo encapsula o funcionamento interno do baralho, garantindo que:
- Haja no máximo 40 cartas.
- A ordem seja embaralhada de forma aleatória.
- As cartas sejam retiradas na ordem correta ("do topo").

---

## 📐 Conteúdo do Arquivo

### 1. Proteção contra múltiplas inclusões

```c
#ifndef BARALHO_H
#define BARALHO_H
...
#endif
```

Evita que o cabeçalho seja incluído mais de uma vez no mesmo programa, prevenindo erros de compilação.

---

### 2. Inclusão do módulo `carta.h`

```c
#include "carta.h"
```

O baralho depende da estrutura `Carta` para funcionar corretamente, então ele importa suas definições.

---

### 3. Definição de Constante

```c
#define MAX_CARTAS 40
```

Define que o baralho terá exatamente 40 cartas, compatível com a regra do jogo (4 naipes × 10 valores).

---

### 4. Estrutura `Baralho`

```c
typedef struct {
    Carta cartas[MAX_CARTAS];
    int topo;
} Baralho;
```

- `cartas`: array de 40 cartas, armazenando o baralho atual.
- `topo`: índice da próxima carta a ser comprada (pensa como uma pilha).

---

### 5. Função `inicializar_baralho`

```c
void inicializar_baralho(Baralho* b);
```

Preenche o baralho com todas as 40 combinações possíveis de valores e naipes, **em ordem previsível** (sem embaralhar).  
Usada para criar um baralho novo antes do embaralhamento.

---

### 6. Função `embaralhar`

```c
void embaralhar(Baralho* b);
```

Reorganiza as cartas em ordem aleatória. Usa um algoritmo de embaralhamento (normalmente Fisher-Yates, implementado em `baralho.c`).

> Após o embaralhamento, o baralho está pronto para distribuir cartas.

---

### 7. Função `comprar_carta`

```c
Carta comprar_carta(Baralho* b);
```

Retorna a carta do topo do baralho e avança o índice `topo`.  
Comportamento típico de uma **pilha decrescente**.

Exemplo de uso:

```c
Carta c = comprar_carta(&b);
```

---

### 8. A constante `USADA`

A constante global `USADA` representa uma carta especial que **foi usada ou descartada**.  
Ela é útil para sinalizar que uma posição da mão ou da mesa **não possui mais uma carta válida**.

Ela é definida no arquivo `carta.c` como algo como:

```c
const Carta USADA = { .valor = -1, .naipe = -1 };
```

Você pode usar essa constante para **invalidar** cartas após jogá-las:

```c
mao[i] = USADA;
```

Ou para **verificar** se uma posição está livre:

```c
if (mao[i].valor == USADA.valor) {
    // posição já foi usada
}
```

---

## ✅ Conclusão

O `baralho.h` organiza toda a lógica necessária para:
- Construir o baralho inicial
- Embaralhá-lo
- Distribuir cartas de maneira controlada
- Marcar cartas como usadas de forma explícita com `USADA`

Tudo isso sem precisar conhecer os detalhes internos de como as cartas são armazenadas ou sorteadas.

---

## 📚 Para estudar

- `struct` com arrays
- Passagem de ponteiros para funções
- Modularização em C
- Conceito de pilha (topo do baralho)
- Uso de constantes globais como marcadores especiais (`USADA`)
