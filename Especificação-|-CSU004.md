|                   |                                               CSU004 - Realiza Pagamento                                            |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Cliente                                                         |
| Sumário           |                                Realiza o pagamento do serviço solicitado.                                           |
| Pré-Condições     | O cliente deve estar logado no sistema e ter confirmado um agendamento.                                             |
| Pós-Condições     | O sistema valida e arquiva os detalhes do pagamento, notifica o cliente e a lavanderia escolhida.                |
| Ponto de Inclusão |                                        Não há nenhum ponto de extensão                 |                   
| Ponto de Extensão |                                              Não há nenhum ponto de extensão.                                              |

***

### Fluxo Principal:
    1.  O cliente é direcionado à tela de pagamento.
    2.  O sistema exibe as opções de pagamento.
    3.  O cliente seleciona a opção desejada.
    4.  O cliente tem a opção de escolher usar informações bancárias anteriores ou adicionar novas.
    5.  O cliente confirma a forma de pagamento desejada.
    6.  O sistema confirma as informações.
    7.  O sistema registra o pagamento.
    8.  O sistema arquiva o pagamento(histórico).
    9. O sistema informa o cliente e o prestador de serviço(Lavanderia) de que o pagamento foi realizado com sucesso.
    10. O sistema envia o comprovante ao cliente.

***

### Fluxo Alternativo:  
    4.1.1 - Os dados foram inseridos incorretamente.
    4.1.2 - O sistema informa o(s) dado(s) que foram inseridos incorretamente ao cliente.
    4.1.3 - Retorna ao passo 2 do Fluxo Principal.
    
    3.1.1 - O cliente escolhe realizar o pagamento em dinheiro na entrega do produto.
    3.1.2 - O sistema informa ao cliente que o cliente realizar o pagamento no ato da retirada do objeto.
    3.1.3 - O sistema notifica a lavanderia de que o pagamento será realizado na retirada do objeto.
    3.1.4 - Retorna ao passo 8 do Fluxo Principal.


***

### Fluxo de Exceção:
    4.1.1 - O cliente não finaliza o preenchimento das informações requisitadas.
    4.1.2 - O sistema informa ao Cliente que os dados não foram completamente preenchidos.
    4.1.3 - Retorna ao passo 2 do Fluxo Principal.
    
    6.1.1 - O sistema não consegue validar os dados bancários informados pelo cliente.
    6.1.2 - O sistema notifica o cliente da não aprovação do pagamento e o seu motivo.
    6.1.3 - Retorna ao passo 2 do fluxo principal.



### Feito por: [Vítor Martins Oliveira](https://github.com/vihmar)
