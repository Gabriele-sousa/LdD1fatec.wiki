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

__Exercício 6__

Elaborar um programa que efetue a apresentação do valor da conversão em real de um valor lido em dólar. O programa deve solicitar o valor da cotação do dólar e também a quantidade de dólares disponível com o usuário, para que seja apresentado o valor em moeda brasileira.

```ruby
#include <stdio.h>

int main()
{
    float real, dolar, cotacao;
    printf("insira o valor de dolares: ");
    scanf("%f", &dolar);
    printf("insira a cotação do dolar atualmente: ");
    scanf("%f", &cotacao);
    real=dolar*cotacao;
    printf("O valor em real será de: %.2f", real);
}

```
https://onlinegdb.com/jzDmny-HY

__Exercício 7__

```ruby
#include <stdio.h>

int main()
{
    float tempo, rendimento, velocidade,distancia, litros;
    printf("Informe quanto durou a viagem: ");
    scanf("%f", &tempo);
    printf("Informe o rendimento do seu carro: ");
    scanf("%f", &rendimento);
    printf("Informe a média da velocidade durante a viagem: ");
    scanf("%f", &velocidade);
    distancia=tempo*velocidade;
    litros=distancia/rendimento;
    printf("A quantidade de combustivel gasto na viagem foi de: %.2f\n", litros);
    printf("E a distancia percorrida foi de: %.2f", distancia);
}
```

https://onlinegdb.com/vpEfEQBr6h

__Exercício 8__

```ruby
#include <stdio.h>

int main()
{
    float custo, raio, altura, tampas, lateral, resultado;
    printf("Informe a altura do tanque cilíndrico: ");
    scanf("%f", &altura);
    printf("Informe o raio do tanque: ");
    scanf("%f", &raio);
    printf("Informe o preço da mão de obra: ");
    scanf("%f", &custo);
    tampas=2*3.14159*raio;
    lateral=altura*2*3.14159*raio;
    resultado=custo*(tampas+lateral);
    printf("O custo da mão de obra será de %.2f", resultado);

}

```

https://onlinegdb.com/K75DQMJLy

__Exercício 9__

Desenvolva um programa que leia um valor inteiro, verifique e informe se o valor é positivo.

```ruby
#include <stdio.h>

int main()
{
    float num;
    printf("Digite um número: ");
    scanf("%f", &num);
    if(num>=0)
    printf("O número digitado é positivo");
    if(num<0)
    printf("O número digitado não é positivo");
    
}
```

https://onlinegdb.com/lv65loBOi

__Exercício 10__

Complemente o exercício 9 informando se é negativo ou se é nulo/positivo.

```ruby
#include <stdio.h>

int main()
{
    float num;
    printf("Digite um número: ");
    scanf("%f", &num);
    if(num>0)
    printf("O número digitado é positivo");
    if(num=0)
    printf("O número digitado é nulo");
    
}
```

https://onlinegdb.com/yFNFPIC3h

__Exercício 11__

Complemente o exercício 9 para testar e informar se o valor é positivo, negativo ou nulo.

```ruby
#include <stdio.h>

int main()
{
    float num;
    printf("Digite um número: ");
    scanf("%f", &num);
    if(num>0)
    printf("O número digitado é positivo");
    if(num<0)
    printf("O número digitado não é positivo");
    if(num=0)
    printf("O número digitado é nulo");
    

}
```

https://onlinegdb.com/wEXybLNWZ
