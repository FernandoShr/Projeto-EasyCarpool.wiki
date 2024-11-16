## Serviços Candidatos

### Nome do Processo: Agendar Carona
| Agendar Carona                  |
|----------------------------------|
| Validar dados                   |
| Inserir carona                  |
| Obter caronas disponíveis       |
| Atualizar informações de carona |
### Nome do Processo: Solicitar Carona

| Solicitar Carona        |
|-------------------------|
| Validar dados           |
| Registrar Solicitação   |
| Criar chat              |



## Identificação de Operações candidatas
| Agendar Carona – Fluxo Principal e Alternativo|
|-------------------------------|
| Consultar agenda |

| Solicitar Carona – Fluxo Principal e Alternativo |
|-------------------------------|
| Consultar agenda             |
| Consultar passageiro         |
| Consultar motorista          |


## Operações Candidatas 
| Operação Candidata     |
|-------------------------|
| Validar dados           |
| Consultar carona        |
| Atualizar carona        |
| Inserir carona          |
| Consultar agenda        |
| Cancelar carona         |
| Consultar passageiro    |
| Consultar motorista     |


## Serviços Candidatos Identificados

| <<Serviço Passageiro>> |
|--------------------|
| + Consultar passageiro |

| <<Serviço Motorista>> |
|--------------------|
| + Consultar motorista |

| <<Serviço Agendar Carona>> |
|--------------------|
| + Gerar Carona |

| <<Serviço Autenticar>> |
|--------------------|
| + Validar dados |


| <<Serviço Carona>> |
|--------------------|
| + Consultar carona |
| + Atualizar carona | 
| + Inserir carona   | 
| + Cancelar carona  | 


## Camada de Serviços

![Camadas](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/ModeloEmCamadas.png)

## Análise de Gaps

| Serviço candidato        | Operação candidata     | Cenário de reuso                                 |
|--------------------------|------------------------|-------------------------------------------------|
| Serviço Passageiro       | Consultar passageiro   | Operação não existente                          |
| Serviço Motorista        | Consultar motorista    | Operação não existente                          |
| Serviço Autenticar       | Validar dados          | Operação realizada por um serviço:  - Google Authenticator|
| Serviço Carona           | Consultar carona       | Operação não existente                          |
| Serviço Carona           | Atualizar carona       | Operação não existente                          |
| Serviço Carona           | Cancelar carona        | Operação não existente                          |
| Serviço Carona           | Inserir carona         | Operação não existente                          |
| Serviço Agendar carona   | Gerar carona           | Operação não existente                          |
