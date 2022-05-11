|                   |                                               CSU004 - Realiza Pagamento                                            |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Cliente                                                         |
| Sumário           |                                Realiza o pagamento do serviço solicitado.                                           |
| Pré-Condições     | O cliente deve estar logado no sistema e ter confirmado um agendamento.                                             |
| Pós-Condições     | A plataforma valida e arquiva os detalhes do pagamento, notifica o cliente e a lavanderia escolhida.                |
| Ponto de Inclusão |                                        CSU002 - Autentica o Usuário; CSU006 - Gerencia o Pagamento                  |                   
| Ponto de Extensão |                                              Não há ponto de extensão.                                              |

***

### Fluxo Principal:
    1.  O cliente é direcionado à tela de pagamento.
    2.  A plataforma exibe as opções de pagamento.
    3.  O cliente seleciona a opção desejada.
    4.  O cliente tem a opção de escolher usar informações bancárias anteriores ou adicionar novas.
    5.  O cliente confirma a forma de pagamento desejada.
    6.  A plataforma confirma as informações.
    7.  A plataforma efetiva o pagamento.
    8.  A plataforma arquiva o pagamento(histórico).
    9. A plataforma informa o cliente e o prestador de serviço(Lavanderia) de que o pagamento foi realizado com sucesso.
    10. A plataforma envia o comprovante ao cliente.

***

### Fluxo Alternativo:  
    4.1.1 - Os dados foram inseridos incorretamente.
    4.1.2 - A plataforma informa o(s) dado(s) que foram inseridos incorretamente ao cliente.
    4.1.3 - Retorna ao passo 2 do Fluxo Principal.
    
    3.1.1 - O cliente escolhe realizar o pagamento em dinheiro na entrega do produto.
    3.1.2 - A plataforma informa ao cliente que o cliente realizar o pagamento no ato da retirada do objeto.
    3.1.3 - A plataforma notifica a lavanderia de que o pagamento será realizado na retirada do objeto.
    3.1.4 - Retorna ao passo 8 do Fluxo Principal.


***

### Fluxo de Exceção:
    4.1.1 - O cliente não finaliza o preenchimento das informações requisitadas.
    4.1.2 - A plataforma informa ao Cliente que os dados não foram completamente preenchidos.
    4.1.3 - Retorna ao passo 2 do Fluxo Principal.
    
    6.1.1 - A plataforma não consegue validar os dados bancários informados pelo cliente.
    6.1.2 - A plataforma notifica o cliente da não aprovação do pagamento e o seu motivo.
    6.1.3 - Retorna ao passo 2 do fluxo principal.



### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
