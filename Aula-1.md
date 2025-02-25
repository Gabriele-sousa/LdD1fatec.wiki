Esse é um programa que faz a soma de dois números com a linguagem C :

```ruby
#include <stdio.h>
int main()
{
    int V1, V2, SOMA;//declaração das variáveis
    printf("Informe primeiro valor: ");
    scanf("%d", &V1);
    printf("Informe segundo valor: ");
    scanf("%d", &V2);
    SOMA=V1+V2;
    printf("Resultado = %d", SOMA);
}
```