***

|                   |                                                CSU003 - Solicita Agendamento                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Cliente                                                                                        |
| Sumário           | Realiza a solicitação de agendamento de um novo serviço.                                                                                   |
| Pré-Condições     | A plataforma exibe a página inicial contendo os objetos que podem ser escolhidos pelo usuário, as lavanderias próximas e os respectivos horários disponíveis. O Cliente já deve estar logado na plataforma para desencadear esta situação.       |
| Pós-Condições     | O sistema armazena os detalhes do agendamento, notifica o cliente e o lavanderia escolhida. |
| Ponto de Inclusão | CSU001 - Realiza Cadastro; CSU002 - Autentica o Usuário                                                        |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                                                |

***

### Fluxo Principal:
    1. O cliente realiza o login na plataforma com sucesso.
    2. O sistema exibe a página Inicial contendo os objetos que podem ser escolhidos para a lavagem.
    3. O cliente escolhe o objeto que deseja lavar.
    4. O sistema apresenta as lavanderia mais próximas ao cliente em que o serviço pode ser executado.
    5. O cliente seleciona a lavanderia desejada.
    6. O sistema exibe os horários e datas disponíveis para execução do serviço na lavanderia escolhida.
    7. O cliente seleciona a data e o horário desejado.
    8. O sistema armazena os dados do agendamento realizado
    9. O cliente confirma os dados do agendamento.
    10. O sistema notifica a lavanderia escolhida e o cliente.


***

### Fluxo Alternativo:
    4.1 - O sistema informa que não existem lavanderias disponíveis na região do cliente
    4.1.2 - Retorna ao passo 2 do Fluxo Principal.

    7.1 - O cliente escolhe uma data não disponível na lavanderia desejada.
    7.1.2 - O sistema alerta que o serviço desejado não está disponível no horário escolhido na lavanderia requisitada.
    7.1.3 - Retorna ao passo 5 do Fluxo Principal.

***

### Fluxo de Exceção:
    9.1 - O cliente não confirma o agendamento por completo.
    9.1.2 - Retorna ao passo 2 do Fluxo Principal.

### Feito por: [João Pedro Rosa Cezarino](https://github.com/akajhon)