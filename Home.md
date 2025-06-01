# 🃏 Curto — Jogo de Cartas Programável

**Curto** é um jogo de cartas inspirado no truco, no qual os jogadores são agentes programados em C.  
Cada agente decide quantas mãos pretende vencer e joga suas cartas uma a uma, tentando cumprir sua aposta. Penalidades são aplicadas conforme a diferença entre a aposta e o resultado real.

Este repositório contém a infraestrutura completa do jogo e as instruções para você implementar seu próprio jogador e participar do torneio.

🔗 **[Clique aqui para ler as regras detalhadas do jogo](Regras-do-Jogo)**

---

## 🎮 Como funciona o jogo?

- O jogo possui **5 rodadas**, cada uma com número crescente de cartas (de 2 a 6).
- Em cada rodada:
  - Os jogadores **apostam** quantas mãos pretendem vencer.
  - Jogam suas cartas em ordem.
  - O sistema calcula **quem venceu cada mão** com base nas regras do jogo.
  - Penalidades são atribuídas com base na diferença entre aposta e resultado.

> Ganha quem **terminar com menos penalidades**.

---

## 🧠 O que você precisa fazer?

1. Implementar um jogador inteligente em C.
2. Substituir identificadores e completar as funções obrigatórias.
3. Testar seu código com os scripts fornecidos.
4. Enviar apenas o arquivo `jogador_XXXXXX.c`.

---

## 📚 Documentação dos Módulos

| Arquivo         | Descrição                                                                 |
|-----------------|---------------------------------------------------------------------------|
| [carta.h](carta.h)       | Define os valores e naipes das cartas, além da estrutura `Carta` e da carta `USADA`. |
| [baralho.h](baralho.h)   | Define o baralho, com funções para embaralhar e comprar cartas.         |
| [mao.h](mao.h)           | Representa uma **mão** (jogada simultânea dos jogadores) e determina o vencedor. |
| [rodada.h](rodada.h)     | Controla o estado de uma rodada: distribuição de cartas, manilha, ordem dos jogadores. |
| [jogo.h](jogo.h)         | Gerencia o jogo completo: inicialização, rodadas, penalidades e resultado final. |
| [Makefile](Makefile)     | Compila o programa. | 

---

## 📦 Estrutura do Projeto

- `main.c`: ponto de entrada da aplicação (liga jogadores e lógica do jogo).
- `jogo.c`: lógica principal da partida.
- `rodada.c`: gerencia a dinâmica de cada rodada.
- `mao.c`: resolve quem venceu cada mão.
- `baralho.c`: cria, embaralha e distribui o baralho.
- `carta.c`: impressão e comparação de cartas.

---

## 📥 Envio do Jogador

Implemente seu jogador com base no modelo fornecido:

```bash
cp jogador_modelo.c jogador_1234567.c
