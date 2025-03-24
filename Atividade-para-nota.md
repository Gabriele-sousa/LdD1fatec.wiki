__Atividade para nota__

Desenvolva um programa que seja capaz de descobrir, por meio de perguntas cuja resposta seja 1-SIM ou 0-Não, sobre características de um veículo que o usuário tenha pensando. Considere: Avião, helicóptero, carro, caminhão, bicicleta, patinete como únicas opões de veículos.
Ao final das perguntas o programa deve indicar qual o veículo pensado.

```ruby
#include <stdio.h>

int main()
{
    int resp;
    printf("O seu veiculo voa? \n0[não] 1[sim]\n \n");
    scanf("%d", &resp);
    
    if(resp == 1){
        printf("O seu veiculo tem asas? \n0[não] 1[sim]\n \n");
        scanf("%d", &resp);
        
        if(resp == 1){
            printf("Seu veiculo é um avião! ");
            return 0;
        } else{
            printf("Seu veiculo é um helicóptero! ");
            return 0;
        }
        
    }
    
        printf("O seu veiculo tem motor? \n0[não] 1[sim]\n \n");
        scanf("%d", &resp);
    
    if(resp == 0){
        printf("O seu veiculo possui pedal? \n0[não] 1[sim]\n \n");
        scanf("%d", &resp);
    
        if(resp == 1){
            printf("Seu veiculo é uma bicicleta! ");
            return 0;
        } else{
            printf("Seu veiculo é um patinete! ");
            return 0;
        }
    }
    
    if(resp == 1){
        printf("Seu veiculo é normalmente usado para transporte de carga?  \n0[não] 1[sim]\n \n");
        scanf("%d", &resp);
    
        if(resp == 1){
            printf("Seu Veiculo é um caminhão! ");
            return 0;
        } else{
            printf("Seu veiculo é um carro! ");
            return 0;
        }
    }

}
```

https://onlinegdb.com/BSHlJbOd8z