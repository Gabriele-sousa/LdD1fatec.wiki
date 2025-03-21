__Exercício 18__

Imagine um país que tenha a política de tributar cidadãos entre 21 e 65 anos de idade. Desenvolva um programa que leia a idade do cidadão e, com operador E, teste e informe se está em idade de contribuição ou não.  

```ruby
#include <stdio.h>

int main()
{
    int idade;
    printf("digite a sua idade: ");
    scanf("%d", &idade);
    if(idade>=21 && idade<=65)
    printf("Você com a idade apta para a contribuição");
    else 
    printf("Você não tem idade para contribuição");
}
```

https://onlinegdb.com/laJqVxIgAi

__Exercício 19__

Imagine um país que tenha a política de entregar uma cesta básica a cidadãos menores que 21 ou maiores que 65 anos de idade. Desenvolva um programa que leia a idade do cidadão e, com operador OU, teste e informe se receberá ou não a cesta básica. 

```ruby
#include <stdio.h>

int main()
{
    int idade;
    printf("Digite a sua idade: ");
    scanf("%d", &idade);
    if(idade<21 || idade>65)
    printf("Você esta apto a receber a cesta básica.");
    else
    printf("Você não esta apto a receber a cesta básica");

}
```

https://onlinegdb.com/KmambeTykL

__Exercicio 20__

```ruby
#include <stdio.h>

int main()
{
    int idade;
    printf("Digite a sua idade: ");
    scanf("%d", &idade);
    if(!(idade>21))
    printf("Você esta apto a frequentar universidade.");
    else
    printf("Você não esta apto a frequentar universidade");

}
```

https://onlinegdb.com/XF1EHCDq-

