|                   |                                               CSU006 - Gerencia o Pagamento.                                        |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Principal: Plataforma(A&SClean)                                            |
| Sumário           |                                          Gerenciamento de pagamentos.                                               |
| Pré-Condições     |               O cliente realiza o pagamento e a plataforma valida as informações.                                   |
| Pós-Condições     |               A plataforma armazena o pagamento e repassa para o prestador de serviço(lavanderia).                  |
| Ponto de Inclusão |                                              Não há ponto de inclusão.                                              |
| Ponto de Extensão |                                              Não há ponto de extensão.                                              |

***

### Fluxo Principal:
    1. O cliente realiza o pagamento.
    2. A plataforma recebe os dados do cliente e processa o pagamento
    3. A plataforma aprova o pagamento, envia o comprovante para o cliente e repassa o valor para o prestador de serviço.

***

### Fluxo Alternativo:
    3b. A plataforma não efetiva o pagamento devido a dados incorretos ou cartão sem saldo. 
    4b. A plataforma informa o erro para o cliente e pede para inserir novamente os dados.

***

### Fluxo de Exceção:
    Não há fluxo de exceção.



### Feito por: [Murilo Gomes Munhoz](https://github.com/MuriloGomesMunhoz)
