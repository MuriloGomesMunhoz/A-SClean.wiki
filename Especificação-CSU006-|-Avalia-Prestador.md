|                   |                                              CSU006 - Avalia Prestador.                                             |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                         Cliente                                                                     |
| Sumário           |                                         Realizar a avaliação do serviço prestado.                                   |
| Pré-Condições     |              O cliente deverá ter uma avaliação pendente de um serviço realizado.                 |
| Pós-Condições     |               	A A&S Clean armazena as avaliações dos clientes e repassa para os prestadores.                   |                   
| Ponto de Inclusão |                                              CSU004 - Realiza serviço.                                               |
| Ponto de Extensão |                                              Não há ponto de extensão.                                              |

***

### Fluxo Principal:
    1. Cliente retira o produto após a finalização do serviço.
    2. A A&S Clean notifica o cliente de que a avaliação do serviço está disponível.
    3. A A&S Clean exibe a página de avaliação ao cliente.
    4. A A&S Clean informa a qualidade do serviço prestado(através de estrelas).
    5. A A&S Clean armazena as informações da avaliação.
    6. A A&S Clean repassa a avaliação recebida do cliente para o prestador que foi responsável pelo serviço em questão.

***

### Fluxo Alternativo:
    Não há fluxo alternativo.

***

### Fluxo de Exceção:
    3.1 - O cliente não preenche a página de avaliação totalmente
    3.1.1 - A A&S Clean registra a avaliação como pendente.
    3.1.2 - Ao realizar uma nova solicitação de serviço o cliente é obrigado a retornar ao passo 3 do Fluxo Principal.


### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
