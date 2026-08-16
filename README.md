#include <stdio.h>

int main(){
    int num1, num2, num3;
    int soma, subtracao, multiplicacao;
    float divisao;

    printf("Digite o primeiro numero inteiro");
    scanf("%d", &num1);
    printf("Digite o segundo numero inteiro");
    scanf("%d", &num2);
    printf("Digite o terceiro numero inteiro");
    scanf("%d", &num3);

    printf("\n--Resultados das operacoes aritimeticas--\n");
    printf("Soma: %d\n", soma);
    printf("Subtracao: %d\n", subtracao);
    printf("Multplicacao; %d\n", multiplicacao);

    if(num2 !=0 && num3 !=0){
        divisao = (float) num1 / num2 / num3; 
        printf("Divisao(num1 / num2 / num3): %2f\n", divisao);
    } else{
        printf("Divisao: nao e possivel dividir por zero. \n");
    }

    printf("\n-- Verificacoes relacionais --\n");
    if(num1 > num2){
        printf("O primeiro numero e maior que o segundo.\n");
    } else{
        printf("O primeiro numero NAO e maior que o segundo.\n");
    }

    if(num2 < num3){
        printf("O segundo numero e maior que o terceiro.\n");
    } else{
        printf("O segundo numero NAO e maior que o terceiro.\n");
    }

    printf("\n-- Verificacao logica --\n");
    if(num1 > 0 && num2 %2 == 0){
        printf("O primeiro numero e positivo E o segundo numero e par!\n");
    } else{
        printf("A condicao (primeiro positvo E segundo par)nao foi satisfeita.\n");
    }


    return 0;
}