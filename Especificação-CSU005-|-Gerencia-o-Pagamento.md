|                   |                                               CSU005 - Gerencia o Pagamento.                                            |
|-------------------|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          A&SClean                                                             |
| Sumário           |                                          Gerenciamento de pagamento.                                                    |
| Pré-Condições     |               O cliente realiza o pagamento e o sistema valida as informações.                                          |
| Pós-Condições     |A A&SClean armazena o pagamento e repassa para o prestador de serviço(lavanderia) após a finalização dos procedimentos.   |               
| Ponto de Inclusão |                                              Não há ponto de inclusão.                                                  |
| Ponto de Extensão |                                              Não há ponto de extensão.                                                  |

***

### Fluxo Principal:
    1. O cliente informa os dados bancários.
    2. A A&SClean valida as informações inseridas
    3. A A&SClean notifica o cliente de que as informações foram validadas com sucesso.
    4. A A&SClean processa o pagamento.
    5. A A&SClean notifica o cliente de que o pagamento foi aprovado.
    6. A A&SClean arquiva um comprovante da transação(histórico).
    7. A A&SClean envia o comprovante da transação para o cliente.
    8. A A&SClean aguarda a notificação de finalização do serviço por parte do prestador, para repassar o valor pago pelo cliente para a lavanderia escolhida.

***

### Fluxo Alternativo:
    2.1.1 - A A&SClean não valida as informações inseridas pelo cliente.
    2.1.2 - A A&SClean notifica o cliente de que os dados inseridos não foram validados com sucesso e o motivo.
    2.1.3 - Retorna ao passo 1 do Fluxo Principal.
    
    3.1.1 - A A&SClean não finaliza o processamento do pagamento.
    3.1.2 - A A&SClean notifica o cliente da não finalização do processamento do pagamento e o motivo.
    3.1.3 - Retorna ao passo 1 do Fluxo Principal.

***

### Fluxo de Exceção:
    Não há fluxo de exceção.



### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
