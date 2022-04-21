|                   |                                               CSU005 - Realiza Pagamento                                            |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Cliente                                                         |
| Sumário           |                                Realiza o pagamento do serviço solicitado.                                           |
| Pré-Condições     | O cliente necessita selecionar os itens que deseja receber o serviço e realizar o agendamento.                      |
| Pós-Condições     | A plataforma valida e arquiva os detalhes do agendamento, notifica o cliente e a lavanderia escolhida.              |
| Ponto de Inclusão |                                              Não há ponto de inclusão.                                              |
| Ponto de Extensão |                                              Não há ponto de extensão.                                              |

***

### Fluxo Principal:
    1.  O cliente é direcionado à tela de pagamento.
    3.  A plataforma exibe as opções de pagamento.
    4.  O cliente seleciona a opção desejada.
    5.  O cliente tem a opção de escolher usar informações bancárias anteriores ou adicionar novas.
    6.  O cliente confirma a forma de pagamento desejada.
    7.  A plataforma confirma as informações.
    8.  A plataforma efetiva o pagamento.
    9.  A plataforma arquiva o pagamento.
    10. A plataforma informa o cliente e o prestador de serviço(Lavanderia) de que o pagamento foi realizado com sucesso.
    11. A plataforma envia o comprovante ao cliente.

***

### Fluxo Alternativo:  
    2b.  O cliente decide mudar a forma do pagamento Após a realização do serviço. 
    2b1. O cliente  decidindo pagar em dinheiro informa o valor que irá pagar para que seja calculado o troco.
    2b2. O sistema notifica o cliente de que o pagamento foi selecionado com sucesso. 
    2b3. O sistema envia o comprovante para o cliente ao final do serviço.


***

### Fluxo de Exceção:
    8b.  O sistema nega o pagamento por informações bancárias erradas.
    8b1. O sistema informa o cliente o motivo do pagamento não ter sido efetivado.
    8b2. O cliente seleciona novo modo de pagamento.



### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
