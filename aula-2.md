__Exercício 1__

Esse programa faz a soma de dois valores e após isso mostra o valor para o usuário

```ruby
#include <stdio.h>
int main()
{
    int V1, V2, SOMA; // desclaração de variáveis 
    printf("Informe o primeiro valor: ");
    scanf("%d", &V1); // Lê do teclado o primeiro valor
    printf("Informe o segundo valor: ");
    scanf("%d", &V2); // Lê do teclado o segundo valor
    SOMA=V1+V2;       // Soma os valores das variáveis V1 com V2    
    printf("Resultado = %d", SOMA);
}
```

__Exercício 2__

Esse programa faz o calculo do volume de uma caixa

```ruby
#include <stdio.h>
int main()
{
    int vh, va, vb, vol; 
	printf("Informe a altura da caixa: ");
	 scanf("%d", &vh);
	printf("Informe a largura da frente da caixa: ");
	 scanf("%d", &va);
	printf("Informe a largura do lado da caixa: ");
	 scanf("%d", &vb);
	vol=vh*va*vb;
	printf("O volume da caixa C) = %d", vol);
}
```

__Exercício 3__

Esse programa faz o calculo do salario bruto, salario liquido, e o desconto a partido do valor por hora e quantidade de horas trabalhadas 

```ruby
#include <stdio.h>
int main()
{
    float vph, nht, pd, desc, sb, sl;
    printf("informe o valor pago por hora: ");
    scanf("%f", &vph);
    printf("informe o total de horas trabalhadas: ");
    scanf("%f", &nht);
    printf("informe o percentual de desconto: ");
    scanf("%f", &pd);
    sb=vph*nht;
    desc=sb*pd/100;
    sl=sb-desc;
    printf("Resultado Salário bruto= %.2f\n", sb);
    printf("Resultado Salário liquido= %.2f", sl);
}
```