![](https://github.com/MuriloGomesMunhoz/A-SClean/blob/main/image/Diagrama_de_%20Domínio.png)

***

# Dicionário de Dados

### 1) Classe A&S Clean

A Classe A&S Clean é responsável por armazenar os ID's de Lavagem e de Pagamento referentes à cada usuário.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Lavagem      | ID único atrelado à cada lavagem realizada              |
| ID_Pagamento    | ID único atrelado à cada pagamento do sistema           |

### 2) Classe Agendamento

A Classe Agendamento é responsável por armazenar as informações referentes à cada lavagem registrada no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Lavagem      | ID único atrelado à cada lavagem realizada              |
| Hora            | Hora de agendamento da lavagem em questão               |
| Data            | Data da lavagem em questão                              |

### 3) Classe Pagamento

A Classe Pagamento é responsável por armazenar as informações referentes à cada pagamento registrado no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Lavagem      | ID único atrelado à cada lavagem realizada              |
| ID_Pagamento    | ID único atrelado à cada pagamento do sistema           |
| Nota Fiscal     | Nota fiscal referente ao pagamento em questão           |

### 4) Classe Cliente

A Classe Cliente armazena as informações cadastradas pelo usuário ao entrar no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| Nome do Cartão  | Nome igual ao gravado no cartão do usuário              |
| Número do Cartão| Número do cartão do usuário                             |
| Validade        | Validade do cartão utilizado                            |
| CVV             | Código de segurança do cartão em questão                |
| ID_Cadastro     | ID único atrelado à cada cadastro realizado no sistema  |

### 5) Classe Lavagem

A Classe Lavagem armazena as informações referentes à cada lavagem requisitada.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| Valor           | Valor total da lavagem                                  |
| Objetos         | Objetos que serão lavados                               |
| Lavanderia      | Lavanderia que executará a lavagem                      |
| Status          | Status da lavagem em geral                              |
| ID_Lavagem      | ID único atrelado à cada lavagem realizada              |

### 6) Classe Cadastro_Usuário

A Classe Cadastro_Usuário armazena as informações referentes ao cadastro inicial de cada usuário no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| RG          | Registro Geral do usuário                                   |
| Nome        | Nome Completo do usuário                                    |
| Email       | Email do usuário                                            |
| Telefone    | Número de Telefone do usuário                               |
| CPF         | Número do cadastro de pessoa física do usuário              |
| ID_Cadastro_Cliente | ID único atrelado à cada cliente cadastrado no sistema |
| ID_Endereço | ID único atrelado à cada endereço registrado no sistema     |

### 7) Classe Cadastro_Lavanderia

A Classe Cadastro_Lavanderia armazena as informações referentes ao cadastro inicial de cada lavanderia no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| CNPJ        | Cadastro Nacional de Pessoas Jurídicas                      |
| Nome        | Nome Completo da Lavanderia                                 |
| Email       | Email do estabelecimento                                    |
| Telefone    | Número de Telefone da Lavanderia                            |
| Horário de Funcionamento | Horário de funcionamento da lavanderia         |
| Especialidades | Especialidades da lavanderia(Bolsas, tênis, mochila)     |
| Opção de Entrega | Opções de entrega disponíveis                          |
| ID_Cadastro_Lavanderia | ID único atrelado à cada lavanderia cadastrada no sistema |
| ID_Endereço | ID único atrelado à cada endereço registrado no sistema     |

### 8) Classe Endereço

A Classe Endereço armazena as informações referentes ao cadastro dos endereços no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| CEP             | Código de endereçamento postal                          |
| Rua             | Rua em que o usuário se localiza                        |
| Número          | Número da residência do usuário                         |
| Complemento     | Complemento da residência                               |
| Cidade          | Cidade do usuário                                       |
| Estado          | Estado do usuário                                       |
| Bairro          | Bairro do usuário                                       |
| ID_Cadastro     | ID único atrelado à cada cadastro realizado no sistema  |

### 8) Classe Lavanderia

A Classe Lavanderia armazena as informações referentes ao cadastro das lavanderias no sistema.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| Banco           | Banco do usuário                                        |
| Agência         | Agência bancária do usuário                             |
| Conta           | Número da conta bancária do usuário                     |
| ID_Cadastro_Lavanderia | ID único atrelado à cada lavanderia cadastrada no sistema |

***