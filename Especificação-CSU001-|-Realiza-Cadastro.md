
|                   |                                                CSU001 - Realiza Cadastro                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Atores            | Cliente/ Prestador de Serviço                                                                                           |
| Sumário           | Realizar o cadastro no Sistema                                                                                     |
| Pré-Condições     | A A&SClean exibe a página de cadastro requisitando os dados pessoais através das caixas de entrada de texto.          |
| Pós-Condições     | A A&SClean deve armazenar as informações pessoais dos usuários e autenticar o usuário, liberando o acesso. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão                                                            |
| Ponto de Extensão | Não há nenhum Ponto de Extensão                                                                                                                 |

***

### Fluxo Principal:
    1. O cliente acessa o sistema.
    2. A A&SClean exibe a página de cadastro.
    3. O cliente preenche as caixas de entrada com as informações requisitadas.
    4. A A&SClean realiza a validação dos dados.
    5. A A&SClean armazena os dados recebidos do cliente.
    6. O cliente tem o acesso ao sistema liberado.

***

### Fluxo Alternativo:
    4.1 - Os dados foram inseridos incorretamente.
    4.1.2 - A A&SClean informa o(s) dado(s) que foram inseridos incorretamente ao cliente.
    4.1.3 - Retorna ao passo 3 do Fluxo Principal.

***

### Fluxo de Exceção:
    3.1 - O Cliente não finaliza o preenchimento das caixas de texto de acordo com o requisitado.
    3.1.2 - A A&SClean informa ao Cliente que os dados não foram completamente preenchidos.
    3.1.3 - Retorna ao passo 2 do Fluxo Principal.


### _Feito por: [João Pedro Rosa Cezarino](https://github.com/akajhon)_

