## Dicionário de Dados:

***

### Atores do sistema:
	1. Cliente: Usuários finais que usarão o sistema para agendamento de serviços de lavagem.
	2. Prestador: Usuários intermediários que farão uso da plataforma para disponibilizar seus serviços de mão de obra.
	3. A&SClean: Plataforma que irá gerenciar o pagamento, a logística e o agendamento dos serviços prestados da lavanderia.
 
***

### Casos de uso:
	1. CSU001 - Realiza cadastro: Funcionalidade em que o cliente e a lavanderia irão solicitar a adesão à plataforma.
	2. CSU002 - Autentica o Usuário: Funcionalidade que terá a função de autenticar o usuário à plataforma utilizando as credencias previamente cadastradas.
    4. CSU003 - Solicita Agendamento: Funcionalidade em que o cliente irá agendar o serviço desejado de acordo com as datas disponíveis informadas pela lavanderia escolhida.
	3. CSU004 - Realiza Serviço: Funcionalidade em que a lavanderia executará o serviço escolhido pelo cliente.
	4. CSU005 - Realiza Pagamento: Funcionalidade na qual o cliente irá fazer o pagamento do serviço escolhido.
	5. CSU006 - Gerencia o Pagamento: Funcionalidade que faz com que o meio de pagamento seja responsabilidade da A&SClean.
	6. CSU007 - Avalia Prestador: Funcionalidade onde o cliente irá avaliar o serviço prestado pela Lavanderia.

***
## Lista de Processos que cada ator participa:


|               |                                                           Processo 001                                                          |
|---------------|:------------------------------------------------------------------------------------------------------------------------------:|
| Ator:         | Cliente/Prestador de Serviço                                                                                                   |
| Casos de Uso: | Cadastro                                                                                                                       |
| Descrição:    | Ambos os atores realizam a adesão à plataforma través deste Processo, informando dados importantes para o cadastro no sistema. |

***

|               |                                                                                                                        Processo 002                                                                                                                       |
|---------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Ator:         | Cliente                                                                                                                                                                                                                                                  |
| Casos de Uso: | Agendamento                                                                                                                                                                                                                                              |
| Descrição:    | Utiliza a plataforma para agendar uma nova lavagem. Aqui ele informa os objetos que serão lavados, escolhe a forma de retirada e o pagamento e por fim opta por uma das datas disponíveis na lavanderia mais próxima para execução do serviço escolhido. |

***

|               |                                                                               Processo 003                                                                               |
|---------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Ator:         | Cliente                                                                                                                                                                 |
| Casos de Uso: | Pagamento                                                                                                                                                               |
| Descrição:    | Neste Processo o Cliente seleciona a forma de pagamento mais conveniente.  Lembrando que o cartão do usuário fica cadastrado na plataforma, visando maior Conveniência. |

***

|               |                                       Processo 004                                      |
|---------------|:--------------------------------------------------------------------------------------:|
| Ator:         | Cliente                                                                                |
| Casos de Uso: | Avaliação                                                                              |
| Descrição:    | O Cliente deve avaliar o serviço prestado pela lavanderia após a finalização do mesmo. |

***

|               |                                  Processo 005                                  |
|---------------|:-----------------------------------------------------------------------------:|
| Ator:         | Prestador de Serviço                                                          |
| Casos de Uso: | Serviço/Lavagem                                                               |
| Descrição:    | Processo no qual as lavanderias executam os serviços escolhidos pelo cliente. |