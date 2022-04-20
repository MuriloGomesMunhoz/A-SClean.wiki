|                   |                             CSU002 - Autentica o Usuário                             |
|-------------------|:------------------------------------------------------------------------------------:|
| Atores            | Principal: A&S Clean                                                                 |
| Sumário           | Autentica o usuário dentro da plataforma.                                            |
| Pré-Condições     | O cliente deve estar realizado o cadastro ou estar realizando um login.              |
| Pós-Condições     | O sistema valida as credenciais do usuário para que ele possa utilizar a plataforma. |
| Ponto de Inclusão |             CSU003 - Solicita o Agendamento ; CSU005 - Realiza Pagamento             |
| Ponto de Extensão | Não há                                                                               |

***

### Fluxo Principal:
    1. O cliente acessa a plataforma.
    2. O cliente realiza o login ou o cadastro.
    3. O sistema realiza a autenticação se os dados do cliente foram inseridos corretamente.
    4. O sistema permite o uso da plataforma pelo cliente.

***

### Fluxo Alternativo:
    3.1 - O sistema verifica que os dados foram inseridos incorretamente ou são inexistentes.
    3.1.2 - O sistema solicita novamente a inserção dos dados de maneira correta através de um alerta.
    3.1.3 - Retorna ao passo 2 do Fluxo Principal.


***

### Fluxo de Exceção:
    Não há nenhum Fluxo de Exceção.


### Feito por: [Vítor Martins Oliveira](https://github.com/vihmar)
