|                   |                                               CSU006 - Gerencia o Pagamento.                                            |
|-------------------|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Plataforma(A&SClean)                                                |
| Sumário           |                                          Gerenciamento de pagamento.                                                    |
| Pré-Condições     |               O cliente realiza o pagamento e a plataforma valida as informações.                                       |
| Pós-Condições     |A plataforma armazena o pagamento e repassa para o prestador de serviço(lavanderia) após a finalização dos procedimentos.|               
| Ponto de Inclusão |                                              Não há ponto de inclusão.                                                  |
| Ponto de Extensão |                                              Não há ponto de extensão.                                                  |

***

### Fluxo Principal:
    1. O cliente realiza o pagamento.
    2. A plataforma recebe os dados do cliente e processa o pagamento
    3. A plataforma aprova o pagamento, envia o comprovante para o cliente e repassa o valor para o prestador de serviço.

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
