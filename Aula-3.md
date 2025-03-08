__Exercício 4__

Esse código proposto pelo exercício quatro tem a função de converter graus Celsius para fahrenheit

```ruby
#include <stdio.h>

int main()
{
    float Cel, F;
    printf("Informe quantos C° você quer converter: ");
    scanf("%f", &Cel);
    F=(9*Cel+160)/5;
    printf("O valor em fahrenheit é de %.2f", F);
}
```

__Exercício 5__

 Desenvolver um programa que leia o valor de uma compra, considere que será parcelada em 10x, calcule e informe o valor da prestação. 

```ruby
#include <stdio.h>

int main()
{
    int valor, soma;
    printf("Informe o valor inteiro da compra que será dividida em 10x: ");
    scanf("%d", &valor);
    soma=valor/10;
    printf("O valor de cada prestação será de: %.2d", soma);
}
```

https://onlinegdb.com/M_KVE1Pxfz