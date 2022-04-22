|                   |                                              CSU007 - Avalia Prestador.                                             |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Cliente                                                         |
| Sumário           |                                         Realizar a avaliação do serviço prestado.                                   |
| Pré-Condições     |              O cliente precisa ter um histórico de serviços contratados e com avaliações pendentes.                 |
| Pós-Condições     |               	A plataforma armazena as avaliações dos clientes e repassa para os prestadores.                   |                   
| Ponto de Inclusão |                                              CSU004 - Realiza serviço.                                               |
| Ponto de Extensão |                                              Não há ponto de extensão.                                              |

***

### Fluxo Principal:
    1. Cliente retira o produto após a finalização do serviço.
    2. A plataforma notifica o cliente de que a avaliação do serviço está disponível.
    3. O cliente opta por deixar uma avaliação ou não.
    4. A plataforma exibe a página de avaliação ao cliente.
    5. O cliente informa a qualidade do serviço prestado(através de estrelas).
    6. A plataforma armazena as informações da avaliação.
    7. A plataforma repassa a avaliação recebida do cliente para o prestador que foi responsável pelo serviço em questão.

***

### Fluxo Alternativo:
    5.1.1 - O cliente opta por avaliar o serviço prestado.
    5.1.2 - O cliente não preenche a página de avaliação totalmente
    5.1.3 - O sistema notifica o cliente de que a avaliação não está completa.
    5.1.4 - Retorna ao passo 4 do fluxo principal.

***

### Fluxo de Exceção:
    3.1.1 - O cliente opta por não deixar uma avaliação acerca do serviço prestado.
    3.1.2 - Retorna à página inicial da plataforma
    3.1.3 - A plataforma notifica o prestador de que o serviço não foi avaliado.


### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
