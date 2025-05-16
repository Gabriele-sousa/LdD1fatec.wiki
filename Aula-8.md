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
    int i, linha, coluna, A[5], B[5], C[5], M[5][3];
    for(linha=0;linha<=4;linha++)
        for(coluna=0;coluna<=2;coluna++)
    {
    printf(" digite valor para linha %d, coluna %d: ", linha, coluna);
    scanf("%d", &M[linha][coluna]);
    }
    printf("\n");
    for(linha=0;linha<=5;linha++)
    {
        A[linha]=M[linha][0];
        B[linha]=M[linha][1];
        C[linha]=M[linha][2];
    }
    printf("Vetor A  Vetor B  Vetor C \n");
    for(i=0;i<=4;i++)
    printf("  %d    %d    %d\n", A[i], B[i], C[i]);
}
```
https://onlinegdb.com/oMkANbIfcI