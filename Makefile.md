# 🛠️ Makefile — Compilação Automatizada do Projeto Curto

O `Makefile` é responsável por **automatizar a compilação** dos arquivos fonte em C que compõem o jogo Curto. Com ele, basta rodar o comando `make` no terminal para compilar tudo corretamente, sem precisar digitar comandos do `gcc` manualmente.

---

## 🎯 Objetivo

- Compilar todos os arquivos `.c` necessários para o jogo.
- Linkar os módulos com os arquivos dos jogadores.
- Criar o executável final chamado `curto`.

---

## 🧾 Alvo principal

```make
all: curto
```

Esse é o **alvo padrão**, chamado quando você digita apenas `make`.  
Ele depende do alvo `curto`, que compila o programa completo.

---

## ⚙️ Compilação do Executável

```make
curto: main.o jogo.o rodada.o baralho.o mao.o carta.o jogador_XXXXX.o
	$(CC) -o curto main.o jogo.o rodada.o baralho.o mao.o carta.o jogador_XXXXX.o
```

Este alvo define como gerar o executável chamado `curto`.  
- Ele compila todos os arquivos `.o` (objetos) e os linka.
- O nome `jogador_XXXXX.o` será substituído pelo jogador específico no campeonato.

---

## 🧱 Regras de compilação

Cada uma das linhas abaixo gera o arquivo `.o` correspondente a um `.c`:

```make
main.o: main.c jogo.h
	$(CC) -c main.c

jogo.o: jogo.c jogo.h baralho.h rodada.h mao.h
	$(CC) -c jogo.c

rodada.o: rodada.c rodada.h carta.h mao.h
	$(CC) -c rodada.c

baralho.o: baralho.c baralho.h carta.h
	$(CC) -c baralho.c

mao.o: mao.c mao.h carta.h
	$(CC) -c mao.c

carta.o: carta.c carta.h
	$(CC) -c carta.c

jogador_XXXXX.o: jogadores/jogador_XXXXX.c
	$(CC) -c jogadores/jogador_XXXXX.c
```

Cada regra diz:
1. Quais arquivos `.c` e `.h` são necessários.
2. Qual comando usar para gerar o `.o`.

> ⚠️ Lembre-se: substitua `XXXXX` pelo seu número USP para compilar seu jogador corretamente.

---

## 🧹 Limpeza

```make
clean:
	rm -f *.o curto
```

Remove todos os arquivos objetos (`*.o`) e o executável `curto`.  
Use esse comando para **limpar o projeto** antes de recompilar.

```bash
make clean
```

---

## 🏁 Como usar

No terminal, dentro da pasta do projeto:

```bash
make jogador=1234567
```

Ou diretamente no Makefile, substitua o nome do jogador.

---

## 📚 Para estudar

- `make` e `Makefile`
- Compilação em etapas com `gcc -c`
- Linking de arquivos objeto
- Variáveis automáticas e regras implícitas no Make

---

## ✅ Conclusão

O `Makefile` simplifica a vida de quem desenvolve em C, permitindo compilar projetos complexos com um único comando.  
No projeto Curto, ele também garante que **todos os jogadores sejam compilados de forma uniforme**, facilitando a organização de torneios.
