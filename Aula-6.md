__Exercício 24__

escrever na tela os números inteiros de 1 até 10.

```ruby
#include <stdio.h>

int main()
{
    int x;
    x=1;
    while(x<=10){
    printf("%d ", x);
    x=x+1;
    }
}
```

https://onlinegdb.com/fTG4Z6oxZ

__Exercicio 25__

 Desenvolva um programa que some e apresente o resultado da soma: 
S = 1 + 2 + 3 + … + 97 + 98 + 99 + 100 (Soma Gauss). 

```ruby
#include <stdio.h>

int main()
{
    int x, y;
    x=1;
    y=0;
    while(x<=100){
        y=y+x;
        x=x+1;
        
    }
    printf("%d ",y);
}

```
https://onlinegdb.com/5T9PhpEaw

__Exercicio 26__

Desenvolva um programa que leia um valor e apresente na tela a tabuada desse valor. Por exemplo, se o usuário digitar 3 teremos:
1 x 3 = 3
2 x 3 = 6
3 x 3 = 9

```ruby
#include <stdio.h>

int main()
{
    int x, y, valor;
    printf("Digite um numero de 0 a 9: ");
    scanf("%d", &x);
    
    y=0;
    
    while(y<=10)
    {
        valor=x*y;
        printf("\nO valor é de %d x %d é: %d", x, y, valor);
        y=y+1;
    }

}
```

__Exercício 27__

Desenvolva um programa que escreva na tela uma tabela de equivalência entre graus Celsius e Graus Fahrenheit, de 10 até 38 Celsius. 


```ruby
#include <stdio.h>

int main()
{
    float f, c;
    
    c=1;
    
    while(c<=38){
        f=(9*c+160)/5;
        printf("%.1f oC -- %.1f oF\n", c, f);
        c=c+1;
    }



```

https://onlinegdb.com/OxUP14nLn