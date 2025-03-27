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

__Atividade 12__
Desenvolva um programa que leia as notas dessa disciplina, prova 1 (P1), média de atividades (ATV1), prova 2 (P2), média de atividades (ATV2). O programa deverá calcular a média e informar se o aluno foi aprovado ou precisa de recuperação. Lembrando que as atividades correspondem a 30% e as provas a 70% da nota. 

```ruby
#include <stdio.h>

int main()
{
    float P1, ATV1, P2, ATV2, MEDIA;
    printf("Digite a nota da sua P1: ");
    scanf("%f", &P1);
    printf("Digite a nota da sua Atividade 1: ");
    scanf("%f", &ATV1);
    printf("Digite a nota da sua P2: ");
    scanf("%f", &P2);
    printf("Digite a nota da sua atividade 2: ");
    scanf("%f", &ATV2);
    
    MEDIA = (0.3*((ATV1+ATV2)/2)) + (0.7*((P1+P2)/2));
    
    if(MEDIA>=6)
    printf("aprovado com a media de %.1f", MEDIA);
    else
    printf("reprovado com a media de %.1f", MEDIA);
    
    return 0;
}
```

https://onlinegdb.com/RPFk9bHG8v

__Exercício 13__

 Desenvolva um programa que apresente um menu com 4 opções, 
1- Azul
2- Amarelo
3- Verde
4- Vermelho.
O programa deverá ler a opção escolhida e informar a cor correspondente.
Caso seja digitado um valor diferente, informe “branco”.

```ruby
#include <stdio.h>

int main()
{
    int cor;
    printf("Escolha uma entre essas quatro cores: \n[1- Azul] \n[2- Amarelo]\n[3- Verde] \n[4- Vermelho]\n");
    scanf("%d", &cor);
    
    if(cor==1)
    printf("A cor escolhida foi Azul! ");
    else
    if(cor==2)
    printf("A cor escolhida foi Amarelo! ");
    else
    if(cor==3)
    printf("A cor escolhida foi verde! ");
    else 
    if(cor==4)
    printf("A cor escolhida foi vermelho! ");
    
    return 0;
}
```

https://onlinegdb.com/VLx1Zb0cAk