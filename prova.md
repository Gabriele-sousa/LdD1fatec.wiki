__Avaliação exercicio2__

```ruby
#include <stdio.h>

int main()
{
    int idade, sexo, peso, data, soma;
    printf("Digite a sua idade: ");
    scanf("%d", &idade);
    printf("Digite o numero correspondente ao seu sexo: \n1-[Feminino] \n2-[Masculino]\n");
    scanf("%d", &sexo);
    printf("Digite a seu peso: ");
    scanf("%d", &peso);
    printf("Digite há quantos meses ocorreu a sua ultima doação: ");
    scanf("%d", &data);
    
    if(idade>=18 && idade<=67 && peso>49 && data>3){
        printf("Você está apto a doar sangue.");
    }
    else{
        printf("Você não está apto a doar sangue.");
    }

    return 0;
}
```

https://onlinegdb.com/N0xsNLVON