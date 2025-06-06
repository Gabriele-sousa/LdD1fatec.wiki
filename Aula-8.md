__Exercicio 38__
```
#include <stdio.h>

int main()
{
    int i, A[6];
    for(i=0;i<=5;i++)
    {
    printf(" digite valor: ");
    scanf("%d", &A[i]);
    }
    for(i=5;i>=0;i--)
    printf("%d ", A[i]);
    
}
```

https://onlinegdb.com/8m7nBufeh

__Exercicio 39__

```
#include <stdio.h>

int main()
{
    int i, A[6];
    for(i=0;i<=5;i++)
    {
    printf(" digite valor: ");
    scanf("%d", &A[i]);
    }
    for(i=5;i>=0;i--)
    printf("%d ", A[i]);
    
}
```
https://onlinegdb.com/ZNRfaoX9m

__Exercicio 40__

```ruby
#include <stdio.h>

int main()
{
    int i, linha, coluna, A[5], B[5], C[5], matriz[5][3];
    
    for(linha=0;linha<=4;linha++)
        for(coluna=0;coluna<=2;coluna++)
        {
            printf("Digite um numero para a linha %d e a coluna %d: ",linha ,coluna);
            scanf("%d", &matriz[linha][coluna]);
        }
        
        for(linha=0;linha<=4;linha++)
        {
            A[linha]=matriz[linha][0];
            B[linha]=matriz[linha][1];
            C[linha]=matriz[linha][2];
        }
        
    printf("Vetor A  Vetor B  Vetor C \n");
    
    for(i=0;i<=4;i++)
    {
    printf("   %d         %d         %d\n", A[i],B[i],C[i]);   
    }
        
    return 0;
}

```
https://onlinegdb.com/3SPLc0cL6

```ruby

#include <stdio.h>

int main()
{
    int i, A[10], B[10], C[10];
    
    for(i=0;i<=9;i++)
    {
    printf("Digite os números para tabela A: ");
    scanf("%d", &A[i]);
    printf("Digite os números para tabela B: ");
    scanf("%d", &B[i]);
    C[i]=A[i]-B[i];
    }
    for(i=0;i<=9;i++)
    printf(" %d ", C[i]);
    

}

```

https://onlinegdb.com/5UWeA43xG