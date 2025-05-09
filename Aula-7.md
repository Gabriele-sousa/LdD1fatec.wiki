__Exercício 25__
Refazer exercicio 25 usando do, while.

```ruby
#include <stdio.h>

int main()
{
    int x, y;
    x=1;
    y=0;
    
    do
    {
        y=y+x;
        x++;
    }
    while(x<=100);
    printf("%d", y);
}
```

https://onlinegdb.com/uU1W1O7gA

__Exercicio 25__

Refazer exercicio 25 usando do, for.

```ruby
#include <stdio.h>

int main()
{
    int x, y;
    y=0;
    
    for(x=1;x<=100;x++)
    y=y+x;
    printf("%d ", y);
}
```
https://onlinegdb.com/UYY9DB0MH

#include <stdio.h>

int main()
{
    int x, y, valor;
    
    printf("Digite um valor para descobrir a tabuada dele: ");
    scanf("%d", &x);
    
    y=1;
    
    do
    {
    valor=x*y;
    printf("\n %d ", valor);
    y++;
    }
    
    while(y<=10);
    
}

https://onlinegdb.com/gqDzS0Fga