# Histórias de Usuário
| ID | Descrição de Histórias |
|---|---|
| H1 | Como passageiro eu posso solicitar corridas para chegar ao destino |
| H2 | Como motorista ou passageiro eu posso cancelar corrida |
| H3 | Como passageiro eu posso visualizar a avaliação do motorista a fim de ter uma prévia confiança |
| H4 | Como motorista eu posso agendar uma corrida a fim de conseguir passageiros com uma data pré-determinada |
| H5 | Como motorista ou passageiro eu posso me comunicar com o destinatário a fim de trocar mensagens e informações |
| H6 | Eu como universidade posso cadastrar meu alunos e funcionários a fim de que possam acessar a plataforma |
| H7 | Como passageiro desejo editar o perfil para poder atuar como motorista |
| H8 | Como passageiro posso aceitar as corridas agendadas para reservar a corrida |
| H9 | Como motorista posso aceitar as solicitações do passageiro para iniciar a corrida |
| H10 | Como passageiro posso consultar viagens agendadas |
| H11 | Como passageiro ou motorista posso visualizar o histórico de viagens |
| H12 | Como passageiro ou motorista eu preciso realizar o login para acessar o sistema. |
| H13 | Como motorista eu posso avaliar um passageiro que dei carona |
| H14 | Como passageiro eu posso avaliar um motorista que me deu carona |

# Critérios de Aceite Histórias
| ID | Dado | Quando | Então |
|---|---|---|---|
| H1 | Que o passageiro inseriu o endereço de origem e destino | Clicar em solicitar viagem | O sistema deve encontrar um motorista disponível. Caso não encontre motoristas disponíveis, deve informar o passageiro sobre a indisponibilidade. |
| H2 | Que o motorista ou passageiro deseje cancelar a corrida | Clicar em cancelar | O sistema deve cancelar a corrida e notificar o cancelamento para ambos |
| H3 | Que o passageiro solicite uma viagem ou consulte uma agendada pelo motorista | Acessar o menu prévia da viagem | O sistema deve fornecer detalhes de avaliação do motorista. |
| H4 | Que o motorista deseje agendar/disponibilizar uma futura corrida | Inserir os dados da corrida na tela correspondente | O sistema deve registrá-la e disponibilizá-la para consulta de outros usuários. |
| H5 | Que o passageiro e o motorista estejam procurando uma corrida | Ambos aceitarem a corrida | O sistema deve fornecer um ambiente para a interação entre passageiro e motorista. |
| H6 | Que os alunos desejem participar da plataforma Easy Carpool | A universidade for registrá-los | O sistema deve fornecer um ambiente de cadastro, para informar o CPF, Nome e a Data de Nascimento |
| H7 | Que o passageiro queira atuar como motorista. | Clicar em editar o perfil. | O sistema deve fornecer um ambiente de cadastro adicional com as informações necessárias para atuação como motorista. |
| H8 | Que o passageiro queira uma corrida agendada | O passageiro clicar em consultar corridas | O sistema deve fornecer uma lista de corridas com as informações detalhadas, horário e informações do motorista. |
| H9 | Que o motorista deseje iniciar uma corrida | O motorista aceitar uma solicitação de corrida | O sistema deve fornecer as coordenadas do passageiro, informações horários e detalhes do passageiro e do destino. |
| H10 | Que o passageiro queira consultar viagens agendadas | O passageiro inserir as informações de localização da viagem | O sistema deve informar as caronas disponíveis e seus respectivos detalhes, como perfil do motorista e horário de viagem e destino. |
| H11 | Que o passageiro ou motorista queira visualizar seu histórico de corridas | Clicar em visualizar histórico | O sistema deve fornecer os detalhes das últimas corridas. |
| H12 | Que o passageiro ou motorista deseje acessar a aplicação | Inserir as seus dados de login | O sistema deve validar suas informações. Caso sejam válidas, encaminhá-las para a tela principal da aplicação. Caso não sejam válidos, recusar acesso. |
| H13 | Que a carona foi realizada | O motorista quiser avaliar um dos passageiros | O sistema deve fornecer um ambiente de avaliação |
| H14 | Que a carona foi realizada | Um passageiro quiser avaliar o motorista |O sistema deve fornecer um ambiente de avaliação |

# Requisitos não funcionais
| ID | Descrição |
|---|---|
| RNF1 | O sistema deve garantir que a viagem não seja cancelada quando for solicitada. |
| RNF2 | O sistema deve garantir que os dados de usuário estejam corretos. |
| RNF3 | O sistema deve garantir a segurança das informações dos usuários. |
| RNF4 | O sistema deve manter o agendamento de viagem mesmo quando o aplicativo não estiver funcionando corretamente. |
| RNF5 | O sistema deve fornecer uma validação prévia dos documentos e dados bancários. |

# Escopo do Projeto
## Backlog Inicial do Produto

| ID | Descrição de Histórias | Funcionalidades | Priorização |
|---|---|---|---|
| H1 | Como passageiro eu posso solicitar corridas para chegar ao destino | Solicitar carona | Alta |
| H2 | Como motorista ou passageiro eu posso cancelar corrida | Cancelar carona | Alta |
| H3 | Como passageiro eu posso visualizar a avaliação do motorista a fim de ter uma prévia confiança | Visualizar avaliação | Baixa |
| H4 | Como motorista eu posso agendar uma corrida a fim de conseguir passageiros com uma data pré-determinada | Agendar carona | Alta |
| H5 | Como motorista ou passageiro eu posso me comunicar com o destinatário a fim de trocar mensagens e informações | Comunicar | Baixa |
| H6 | Eu como universidade posso cadastrar meu alunos a fim de que possam acessar a plataforma | Cadastrar usuário | Alta |
| H7 | Como passageiro desejo editar o perfil para poder atuar como motorista | Editar perfil da conta | Alta |
| H8 | Como passageiro posso aceitar as corridas agendadas para reservar a corrida | Aceitar carona | Alta |
| H9 | Como motorista posso aceitar as solicitações do passageiro para iniciar a corrida | Oferecer carona | Alta |
| H10 | Como passageiro posso consultar viagens agendadas | Consultar carona | Alta |
| H11 | Como passageiro ou motorista posso visualizar o histórico de viagens | Visualizar histórico | Média |
| H12 | Como passageiro ou motorista eu preciso me autenticar no sistema | Realizar login | Alta |
| H13 | Como motorista eu posso avaliar um passageiro que dei carona | Avaliar passageiro | Baixa |
| H14 | Como passageiro eu posso avaliar um motorista que me deu carona | Avaliar motorista | Baixa |
