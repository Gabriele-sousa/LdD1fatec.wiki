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

__Exercício 29__

Desenvolva um programa que calcule e informe o resultado do fatorial de um número lido. Observe que, por exemplo, 
5! = 5 x 4 x 3 x 2 x 1 = 120, 
6! = 6 x 5 x 4 x 3 x 2 x 1 = 720…
Utilize laço enquanto. 

```ruby
#include <stdio.h>

int main()
{
    int n, f;
    printf("Digite um numero para a fatoração:");
    scanf("%d", &n);
    f=1;
    while(n>=1){
    f=f*n;
    n=n-1;}
    
    printf("%d",f);
    
    return 0;
}
```

https://onlinegdb.com/ZfzfO0AIR

__Exercicio 30_

```ruby
#include <stdio.h>

int main()
{
    int B, E, R;
    printf("Informe a base: ");
    scanf("%d", &B);
    printf("Informe o valor do expoente: ");
    scanf("%d", &E);
    R=1;
    while(E>=1){
        R=R*B;
        E--;
    }
    printf("%d", R);
    return 0;
}
```
https://onlinegdb.com/aHMYh4prP