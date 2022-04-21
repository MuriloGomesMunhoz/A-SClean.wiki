|                   |                                               CSU006 - Gerencia o Pagamento.                                        |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Cliente                                                         |
| Sumário           |                                         Realizar a avaliação do serviço prestado.                                   |
| Pré-Condições     |              O cliente precisa ter um histórico de serviços prestado com avaliações pendentes.                      |
| Pós-Condições     |               	A plataforma armazena as avaliações dos prestadores de serviços.                                  |
| Ponto de Inclusão |                                              Não há ponto de inclusão.                                              |
| Ponto de Extensão |                                              Não há ponto de extensão.                                              |

***

### Fluxo Principal:
    1. Após um serviço prestado.
    2. A plataforma exibe a tela para avaliação.
    3. A plataforma requisita as informações da avaliação.
    4. O cliente informa a avaliação em estrelas.
    5. A plataforma armazena as informações da avaliação.

***

### Fluxo Alternativo:
    3b. Cliente pede reembolso.
    3b1. O cliente avalia negativamente um serviço.
    3b2. A plataforma exibe as informações do serviço.
    3b3. O cliente requisita o reembolso do pagamento.
    3b4. A plataforma valida a solicitação e confirma o reembolso.
    3b5. O cliente recebe o reembolso.

***

### Fluxo de Exceção:
   2b. Cliente nunca agendou serviços.
   2b1. Ir para CSU003 - Agendamento.

   3c. Cliente avaliou todos os serviços prestados.
   3c1. A plataforma não exibe tela de avaliação.

   3b4b. Reembolso não autorizado.
   3b4b1. A plataforma exibe uma mensagem informando o porque o reembolso não foi autorizado.
   3b4b2. Retorna ao passo 1 do fluxo alternativo 3b.


### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
