__Exercício 14__

Desenvolva um programa que leia os termos A, B e C de uma equação de segundo grau (A.X²+B.X+C=0). O programa deverá calcular e informar as soluções para a equação ou se a equação não possui solução real. 

```ruby
#include <stdio.h>
#include <math.h>

int main()
{
    float numA, numB, numC, delta, somaMenos, somaMais;
    printf("Digite o valor referente ao A da equação: ");
    scanf("%f", &numA);
    
    printf("Digite o valor referente ao B da equação: ");
    scanf("%f", &numB);
    
    printf("Digite o valor referente ao C da equação: ");
    scanf("%f", &numC);
    
    delta=pow(numB,2)-4*numA*numC;
    if (delta>0)
    {
        somaMais= (-numB+sqrt(delta))/(2*numA);
        somaMenos= (-numB-sqrt(delta))/(2*numA);
        printf("O resultado positivo será de %.f\n", somaMais);
        printf("O resultado negativo será de %.f", somaMenos);
    }
    else
        printf("Delta é um numero negativo, então não tem solução");

    
}
```

https://onlinegdb.com/SVD4gNW36

https://onlinegdb.com/rG_soPi4zE