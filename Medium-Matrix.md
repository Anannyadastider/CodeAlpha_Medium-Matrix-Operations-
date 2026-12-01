#include <stdio.h>

#define MAX 10

void inputMatrix(int a[MAX][MAX], int r, int c);
void displayMatrix(int a[MAX][MAX], int r, int c);
void addition(int a[MAX][MAX], int b[MAX][MAX], int r, int c);
void multiplication(int a[MAX][MAX], int b[MAX][MAX], int r1, int c1, int r2, int c2);
void transpose(int a[MAX][MAX], int r, int c);

int main() {
    int a[MAX][MAX], b[MAX][MAX];
    int r1, c1, r2, c2, choice;

    do {
        printf("\n===== MATRIX OPERATIONS =====\n");
        printf("1. Matrix Addition\n");
        printf("2. Matrix Multiplication\n");
        printf("3. Matrix Transpose\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                printf("Enter rows and columns of first matrix: ");
                scanf("%d %d", &r1, &c1);

                printf("Enter elements of first matrix:\n");
                inputMatrix(a, r1, c1);

                printf("Enter elements of second matrix:\n");
                inputMatrix(b, r1, c1);

                addition(a, b, r1, c1);
                break;

            case 2:
                printf("Enter rows and columns of first matrix: ");
                scanf("%d %d", &r1, &c1);

                printf("Enter rows and columns of second matrix: ");
                scanf("%d %d", &r2, &c2);

                if(c1 != r2) {
                    printf("Multiplication is not possible!\n");
                    break;
                }

                printf("Enter elements of first matrix:\n");
                inputMatrix(a, r1, c1);

                printf("Enter elements of second matrix:\n");
                inputMatrix(b, r2, c2);

                multiplication(a, b, r1, c1, r2, c2);
                break;

            case 3:
                printf("Enter rows and columns of matrix: ");
                scanf("%d %d", &r1, &c1);

                printf("Enter elements of matrix:\n");
                inputMatrix(a, r1, c1);

                transpose(a, r1, c1);
                break;

            case 4:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice!\n");
        }
    } while(choice != 4);

    return 0;
}

void inputMatrix(int a[MAX][MAX], int r, int c) {
    int i, j;

    for(i = 0; i < r; i++) {
        for(j = 0; j < c; j++) {
            scanf("%d", &a[i][j]);
        }
    }
}

void displayMatrix(int a[MAX][MAX], int r, int c) {
    int i, j;

    for(i = 0; i < r; i++) {
        for(j = 0; j < c; j++) {
            printf("%d\t", a[i][j]);
        }
        printf("\n");
    }
}

void addition(int a[MAX][MAX], int b[MAX][MAX], int r, int c) {
    int sum[MAX][MAX], i, j;

    for(i = 0; i < r; i++) {
        for(j = 0; j < c; j++) {
            sum[i][j] = a[i][j] + b[i][j];
        }
    }

    printf("Result of Matrix Addition:\n");
    displayMatrix(sum, r, c);
}

void multiplication(int a[MAX][MAX], int b[MAX][MAX], int r1, int c1, int r2, int c2) {
    int product[MAX][MAX], i, j, k;

    for(i = 0; i < r1; i++) {
        for(j = 0; j < c2; j++) {
            product[i][j] = 0;

            for(k = 0; k < c1; k++) {
                product[i][j] += a[i][k] * b[k][j];
            }
        }
    }

    printf("Result of Matrix Multiplication:\n");
    displayMatrix(product, r1, c2);
}

void transpose(int a[MAX][MAX], int r, int c) {
    int t[MAX][MAX], i, j;

    for(i = 0; i < r; i++) {
        for(j = 0; j < c; j++) {
            t[j][i] = a[i][j];
        }
    }

    printf("Transpose of Matrix:\n");
    displayMatrix(t, c, r);
}
