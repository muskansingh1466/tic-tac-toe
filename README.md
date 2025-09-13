#include <stdio.h>

char board[3][3];  // 3x3 board
char currentPlayer = 'X';

// Function to initialize the board
void initializeBoard() {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            board[i][j] = ' ';
}

// Function to display the board
void printBoard() {
    printf("\n");
    printf(" %c | %c | %c\n", board[0][0], board[0][1], board[0][2]);
    printf("---|---|---\n");
    printf(" %c | %c | %c\n", board[1][0], board[1][1], board[1][2]);
    printf("---|---|---\n");
    printf(" %c | %c | %c\n", board[2][0], board[2][1], board[2][2]);
    printf("\n");
}

// Function to check for a win
int checkWin() {
    // Rows and columns
    for (int i = 0; i < 3; i++) {
        if ((board[i][0] == currentPlayer &&
             board[i][1] == currentPlayer &&
             board[i][2] == currentPlayer) ||
            (board[0][i] == currentPlayer &&
             board[1][i] == currentPlayer &&
             board[2][i] == currentPlayer)) {
            return 1;
        }
    }

    // Diagonals
    if ((board[0][0] == currentPlayer &&
         board[1][1] == currentPlayer &&
         board[2][2] == currentPlayer) ||
        (board[0][2] == currentPlayer &&
         board[1][1] == currentPlayer &&
         board[2][0] == currentPlayer)) {
        return 1;
    }

    return 0;
}

// Function to check for a draw
int checkDraw() {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            if (board[i][j] == ' ')
                return 0;  // Empty cell found
    return 1;  // No empty cells — draw
}

// Function to switch the player
void switchPlayer() {
    currentPlayer = (currentPlayer == 'X') ? 'O' : 'X';
}

// Function to handle player move
void playerMove() {
    int row, col;

    while (1) {
        printf("Player %c, enter your move (row and column: 1 1 for top-left): ", currentPlayer);
        scanf("%d %d", &row, &col);

        // Adjust for 0-based indexing
        row--;
        col--;

        if (row >= 0 && row < 3 && col >= 0 && col < 3) {
            if (board[row][col] == ' ') {
                board[row][col] = currentPlayer;
                break;
            } else {
                printf("That cell is already taken. Try again.\n");
            }
        } else {
            printf("Invalid move. Try again.\n");
        }
    }
}

int main() {
    initializeBoard();

    printf("🎮 Welcome to Tic Tac Toe!\n");
    printBoard();

    while (1) {
        playerMove();
        printBoard();

        if (checkWin()) {
            printf("🎉 Player %c wins!\n", currentPlayer);
            break;
        }

        if (checkDraw()) {
            printf("🤝 It's a draw!\n");
            break;
        }

        switchPlayer();
    }

    return 0;
}
