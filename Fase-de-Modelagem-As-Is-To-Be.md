# Modelos de Processos
## Modelo de Processo As Is
![](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Modelo%20As%20IS.png)

## Modelo To Be
### Agendar Carona
![](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Modelo%20To-Be%20Agendar%20carona.png)

### Solicitar Carona
![](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Modelo%20To-Be%20Solicitar%20Carona.png)

# Detalhamento das Tarefas do processo
**Nome da Tarefa:** Realizar login. 

**Dados de entrada:**  E-mail e senha.

**Detalhamento do passo a passo da tarefa:** O motorista ou passageiro insere seu e-mail e senha; 

**Dados de Saída:** Status do login 

***

**Nome da Tarefa:** Validar dados. 

**Dados de entrada:** E-mail e senha. 

**Detalhamento do passo a passo da tarefa:** O sistema verifica a existência da conta e devolve o status do login:
* Login realizado;
* E-mail ou senha incorretos.

**Dados de Saída:** Status do login.

***

**Nome da Tarefa:** Disponibilizar carona.

**Dados de entrada:** Data, horário e local.

**Detalhamento do passo a passo da tarefa:** Motorista informa ao sistema sua disponibilidade para oferecer caronas com a data, horário e local.

**Dados de Saída:** Status do agendamento.

***

**Nome da Tarefa:** Inserir carona.

**Dados de entrada:** Data, horário e local.

**Detalhamento do passo a passo da tarefa:** O sistema verifica se data, horário e local são informações válidas. O sistema devolve o status da disponibilização da carona:
* Carona cadastrada com sucesso;
* Data, horário e local com informações inválidas.

**Dados de Saída:** Status do agendamento.

***

**Nome da Tarefa:** Obter caronas disponíveis.

**Dados de entrada:** Data, horário e local.

**Detalhamento do passo a passo da tarefa:** O sistema obtém e devolve as caronas disponíveis ou status de: 
* Não possui carona disponível para esses dados de entrada.

**Dados de Saída:** Status do agendamento.

***

**Nome da Tarefa:** Atualizar informações de carona.

**Dados de entrada:** Requisição para atualizar as informações da carona.

**Detalhamento do passo a passo da tarefa:** O sistema atualiza as informações da carona e devolve o status dessa requisição:
* Requisição realizada com sucesso;
* Erro na requisição.
**Dados de Saída:** Status da requisição.

***

**Nome da Tarefa:** Verificar caronas disponíveis.

**Dados de entrada:** Data, horário e local.

**Detalhamento do passo a passo da tarefa:** O passageiro informa data, horário e local ao sistema para verificar as caronas disponíveis.

**Dados de Saída:** Caronas disponíveis.

***

**Nome da Tarefa:** Aceitar carona.

**Dados de entrada:** Requisição de uma carona.

**Detalhamento do passo a passo da tarefa:** O passageiro envia uma requisição ao sistema informando se aceita a carona ou não.
**Dados de Saída:** Status da requisição.

***

**Nome da Tarefa:** Inserir dados da viagem.

**Dados de entrada:** Origem e destino.

**Detalhamento do passo a passo da tarefa:** O passageiro informa ao sistema a origem e o destino da carona desejada.

**Dados de Saída:** Status da inserção dos dados da viagem.

***

**Nome da Tarefa:** Registrar solicitação.

**Dados de entrada:** Origem e destino.

**Detalhamento do passo a passo da tarefa:** O sistema registra as informações de entrada.

**Dados de Saída:** Status do registro.

***

**Nome da Tarefa:** Criar chat

**Dados de entrada:** Informações do motorista e passageiros da carona correspondente

**Detalhamento do passo a passo da tarefa:** O sistema gera o chat e devolve o status da criação do chat.

**Dados de Saída:** Status da criação do chat.

***

## Requisitos não funcionais

**RNF01 - Segurança:**

* O sistema deve garantir que o usuário visualize apenas as funcionalidades que correspondem ao seu perfil, exemplo: o passageiro não pode sugerir uma corrida (pois ele não é um motorista)

* Os dados do usuário devem ser protegidos por criptografia e pertencem apenas a ele

***

**RNF02 - Desempenho:**

* O tempo de resposta para consultar corridas disponíveis deve ser inferir a 2 segundos para 95% dos usuários

* O cancelamento de uma corrida deve notificar todos os participante em tempo inferior a 1 segundo para 95% dos usuários

* O sistema deve escalar de forma consistente de forma com que mesmo em períodos de alta demanda (mais de 10 mil alunos por universidade) em períodos de pico (das 7:00 as 9:00 – período chegada as universidades) e das (17:00 as 19:00h – período de saída das universidades) o usuário consiga utilizar o sistema sem falhas ou travamentos

***

**RNF03 - Confiabilidade:**

* Utilizar técnicas de replicação de dados e failover automático para garantir que, mesmo em caso de falha de componentes, o sistema continue operacional

***

**RNF04 - Interoperabilidade:**

* O sistema deve ser compatível com diferentes formatos de dados (JSON, XML) para facilitar a troca de informações com sistemas externos

* O sistema deve ser capaz de se comunicar com o banco de dados dos alunos na universidade, para que assim possamos consumir os dados de forma eficiente

***

**RNF05 - Portabilidade:**

* Nosso software deve ser capaz de funcionar tanto em celulares que utilizem o sistema operacional IOS quanto Android

***

**RNF06 - Técnicas de Desenvolvimento:**

* Metodologia Ágil

* Uso de boas práticas de revisão de código e ferramentas para garantir a manutenção de um código limpo e eficiente