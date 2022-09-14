***

|                   |                                                CSU002 - Solicita Agendamento                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Cliente                                                                                        |
| Sumário           | Realiza a solicitação de agendamento de um novo serviço.                                                                                   |
| Pré-Condições     | A A&SClean exibe a página inicial contendo os objetos que podem ser escolhidos pelo usuário, as lavanderias próximas e os respectivos horários disponíveis. O Cliente já deve estar logado no sistema para desencadear esta situação.       |
| Pós-Condições     | A A&SClean armazena os detalhes do agendamento, notifica o cliente e o lavanderia escolhida. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                        |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                                                |

***

### Fluxo Principal:
    1. O cliente realiza o login no sistema com sucesso.
    2. A A&SClean exibe a página Inicial contendo os objetos que podem ser escolhidos para a lavagem.
    3. O cliente escolhe o objeto que deseja lavar.
    4. A A&SClean apresenta as lavanderia mais próximas ao cliente em que o serviço pode ser executado.
    5. O cliente seleciona a lavanderia desejada.
    6. A A&SClean exibe os horários e datas disponíveis para execução do serviço na lavanderia escolhida.
    7. O cliente seleciona a data e o horário desejado.
    8. A A&SClean armazena os dados do agendamento realizado
    9. O cliente confirma os dados do agendamento.
    10. A A&SClean notifica a lavanderia escolhida e o cliente.


***

### Fluxo Alternativo:
    4.1 - A A&SClean informa que não existem lavanderias disponíveis na região do cliente
    4.1.2 - Retorna ao passo 2 do Fluxo Principal.

    7.1 - O cliente escolhe uma data não disponível na lavanderia desejada.
    7.1.2 - A A&SClean alerta que o serviço desejado não está disponível no horário escolhido na lavanderia requisitada.
    7.1.3 - Retorna ao passo 5 do Fluxo Principal.

***

### Fluxo de Exceção:
    9.1 - O cliente não confirma o agendamento por completo.
    9.1.2 - Retorna ao passo 2 do Fluxo Principal.

### Feito por: [João Pedro Rosa Cezarino](https://github.com/akajhon)