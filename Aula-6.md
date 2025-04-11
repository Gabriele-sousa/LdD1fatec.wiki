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