### _Feito por: [João Pedro Rosa Cezarino](https://github.com/akajhon)_

***

|                   |                                                CSU001 - Realiza Cadastro                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Cliente/ Prestador de Serviço                                                                                           |
| Sumário           | Realizar o cadastro na plataforma A                                                                                     |
| Pré-Condições     | A plataforma exibe a página de cadastro requisitando os dados pessoais através das caixas de entrada de texto.          |
| Pós-Condições     | O sistema deve armazenar as informações pessoais dos usuários e autenticar o usuário na plataforma, liberando o acesso. |
| Ponto de Inclusão | CSU002 - Autentica o Usuário; CSU003 - Solicita o Agendamento                                                           |
| Ponto de Extensão | Não há                                                                                                                  |

***

### Fluxo Principal:
    1. O cliente acessa a plataforma.
    2. O sistema exibe a página de cadastro.
    3. O cliente preenche as caixas de entrada com as informações requisitadas.
    4. O sistema realiza a validação dos dados.
    5. O sistema armazena os dados recebidos do cliente.
    6. O cliente tem o acesso à plataforma liberado.

***

### Fluxo Alternativo:
    4.1 - Os dados foram inseridos incorretamente.
    4.1.2 - O Sistema informa o(s) dado(s) que foram inseridos incorretamente ao cliente.
    4.1.3 - Retorna ao passo 3 do Fluxo Principal.

***

### Fluxo de Exceção:
    3.1 - O Cliente não finaliza o preenchimento das caixas de texto de acordo com o requisitado.
    3.1.2 - O Sistema informa ao Cliente que os dados não foram completamente preenchidos.
    3.1.3 - Retorna ao passo 2 do Fluxo Principal.
