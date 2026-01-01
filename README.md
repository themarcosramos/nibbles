# nibbles

Jogo da cobrinha (Snake) feito em C utilizando a biblioteca ncurses para interface no terminal.

## Descrição
O objetivo do jogo é controlar a cobrinha (@) para comer a comida ($) que aparece aleatoriamente na tela, aumentando seu tamanho e sua pontuação. O jogo termina se a cobrinha bater nas paredes.

## Como compilar

Requer o compilador GCC e a biblioteca ncurses instalada.

```
sudo apt-get install libncurses5-dev
gcc nibbles.c -o nibbles -lncurses
```

## Como jogar

Execute o jogo com:

```
./nibbles
```

### Controles
- Setas do teclado: Movimentam a cobrinha
- q ou x: Sai do jogo

## Pontuação
Cada comida coletada aumenta a pontuação em 10 pontos.

---
Desenvolvido por Marcos.
