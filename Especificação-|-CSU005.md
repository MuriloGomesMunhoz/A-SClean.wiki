|                   |                                               CSU005 - Gerencia o Pagamento.                                            |
|-------------------|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Sistema(A&SClean)                                                              |
| Sumário           |                                          Gerenciamento de pagamento.                                                    |
| Pré-Condições     |               O cliente realiza o pagamento e o sistema valida as informações.                                          |
| Pós-Condições     |O sistema armazena o pagamento e repassa para o prestador de serviço(lavanderia) após a finalização dos procedimentos.   |               
| Ponto de Inclusão |                                              Não há ponto de inclusão.                                                  |
| Ponto de Extensão |                                              Não há ponto de extensão.                                                  |

***

### Fluxo Principal:
      1. O cliente informa os dados bancários.
    2. O sistema valida as informações inseridas
    3. O sistema notifica o cliente de que as informações foram validadas com sucesso.
    4. A plataforma processa o pagamento.
    5. A plataforma notifica o cliente de que o pagamento foi aprovado.
    6. A plataforma arquiva um comprovante da transação(histórico).
    7. A plataforma envia o comprovante da transação para o cliente.
    8. A plataforma aguarda a notificação de finalização do serviço por parte do prestador, para repassar o valor pago pelo cliente para a lavanderia escolhida.

***

### Fluxo Alternativo:
    2.1.1 - A plataforma não valida as informações inseridas pelo cliente.
    2.1.2 - A plataforma notifica o cliente de que os dados inseridos não foram validados com sucesso e o motivo.
    2.1.3 - Retorna ao passo 1 do Fluxo Principal.
    
    3.1.1 - A plataforma não finaliza o processamento do pagamento.
    3.1.2 -  A plataforma notifica o cliente da não finalização do processamento do pagamento e o motivo.
    3.1.3 - Retorna ao passo 1 do Fluxo Principal.

***

### Fluxo de Exceção:
    Não há fluxo de exceção.



### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
