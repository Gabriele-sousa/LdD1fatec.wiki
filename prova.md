
```ruby
#include <stdio.h>

int main()
{
    float valor, pagamento, soma;
    printf("Digite o valor da sua compra: ");
    scanf("%f", &valor);
    printf("Digite o tipo de pagamento: \n1-[Parcelado] \n2-[À vista]\n");
    scanf("%f", &pagamento);
    
    if(pagamento == 1){
        soma=(valor/6);
    printf("Com o pagamento parcelado cada parcela terá o vlor de: %.2f", soma);
    }
    
    if(pagamento == 2){
        soma=(valor-(valor*0.06));
    printf("Com o pagamento à vista o valor a ser pago será de: %.2f", soma);
    }

    return 0;
}
```

https://onlinegdb.com/7cgJ9Ajtu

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