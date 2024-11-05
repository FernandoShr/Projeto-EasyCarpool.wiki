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