|                   |                                               CSU003 - Realiza Serviço                                              |
|-------------------|:-------------------------------------------------------------------------------------------------------------------:|
| Atores            |                                          Prestador (Lavanderia)                                          |
| Sumário           |                                Realiza o processo de lavagem solicitado pelo cliente.                               |
| Pré-Condições     | O cliente deve ter realizado um agendamento, selecionado os itens que deseja receber o serviço e feito o pagamento. |
| Pós-Condições     |               A lavanderia deverá terminar o processo de lavagem para entregar os objetos ao cliente.               |
| Ponto de Inclusão |                                Não há nenhum Ponto de Inclusão.                              |
| Ponto de Extensão |                                              Não há nenhum Ponto de extensão.                                              |

***

### Fluxo Principal:
    1. Lavanderia recebe os itens.
    2. Lavanderia verifica na plataforma se os itens estão de acordo com os solicitados.
    3. Lavanderia confirma que iniciará o serviço.
    4. A A&SClean notifica cliente do inicio do serviço.
    5. Lavanderia finaliza o serviço.
    6. A A&SClean notifica cliente da finalização do serviço.
    7. Lavanderia prepara objetos do cliente para entrega.
    8. A A&SClean notifica cliente que seu pedido está pronto.

***

### Fluxo Alternativo:
    Não há fluxo alternativo.

***

### Fluxo de Exceção:
    2.1 - Lavanderia verifica que os itens não condizem com os selecionados pelo cliente.
    2.1.1 - A A&SClean notifica o cliente do erro.
    2.1.2 - Cliente recebe o reembolso com uma leve taxa de multa.
    2.1.3 - Pula para o passo 6 do Fluxo Principal.



### Feito por: [Vítor Martins Oliveira](https://github.com/vihmar)
