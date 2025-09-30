gcc main.c -o jogo_batalha_naval


# Desafio-Jogo-da-batalha-naval
jogo
#include <stdio.h>

// Definindo o tamanho do tabuleiro
#define TAMANHO 10
#define TAMANHO_NAVIO 3

// Função para exibir o tabuleiro
void exibirTabuleiro(int tabuleiro[TAMANHO][TAMANHO]) {
    printf("Tabuleiro:\n");
    for (int i = 0; i < TAMANHO; i++) {
        for (int j = 0; j < TAMANHO; j++) {
            printf("%d ", tabuleiro[i][j]);
        }
        printf("\n");
    }
}

// Função para posicionar o navio horizontalmente
int posicionarNavioHorizontal(int tabuleiro[TAMANHO][TAMANHO], int linha, int coluna) {
    if (coluna + TAMANHO_NAVIO > TAMANHO) {
        printf("Posição horizontal fora dos limites do tabuleiro.\n");
        return 0; // Não pode posicionar
    }
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        if (tabuleiro[linha][coluna + i] != 0) {
            printf("Posição já ocupada pelo navio! Escolha outra coordenada.\n");
            return 0; // Não pode posicionar
        }
    }
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        tabuleiro[linha][coluna + i] = 3; // Colocando o navio (representado por 3)
    }
    return 1; // Sucesso ao posicionar
}

// Função para posicionar o navio verticalmente
int posicionarNavioVertical(int tabuleiro[TAMANHO][TAMANHO], int linha, int coluna) {
    if (linha + TAMANHO_NAVIO > TAMANHO) {
        printf("Posição vertical fora dos limites do tabuleiro.\n");
        return 0; // Não pode posicionar
    }
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        if (tabuleiro[linha + i][coluna] != 0) {
            printf("Posição já ocupada pelo navio! Escolha outra coordenada.\n");
            return 0; // Não pode posicionar
        }
    }
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        tabuleiro[linha + i][coluna] = 3; // Colocando o navio (representado por 3)
    }
    return 1; // Sucesso ao posicionar
}

int main() {
    // Inicializando o tabuleiro com 0 (água)
    int tabuleiro[TAMANHO][TAMANHO] = {0};

    // Exibindo o tabuleiro inicial
    exibirTabuleiro(tabuleiro);

    // Posicionando o navio horizontalmente na linha 2, coluna 3
    if (posicionarNavioHorizontal(tabuleiro, 2, 3)) {
        printf("Navio horizontal posicionado com sucesso!\n");
    }

    // Posicionando o navio verticalmente na linha 5, coluna 5
    if (posicionarNavioVertical(tabuleiro, 5, 5)) {
        printf("Navio vertical posicionado com sucesso!\n");
    }

    // Exibindo o tabuleiro após o posicionamento dos navios
    exibirTabuleiro(tabuleiro);

    return 0;
}


git commit -m "Desenvolvendo o jogo Batalha Naval"
