## Especificar os Esquemas de Mensagens de Serviços

| Mensagem Dados Autenticar |
|------------------|
| - usuario: string |
| - senha: string   |

| Mensagem Dados Carona        |
|---------------------|
| - motorista: Motorista |
| - passageiros: Passageiros [] |
| - origem: string     |
| - destino: string    |
| - vagas_disponiveis: int |
| - horario: datetime  |
| - status: int        |

| Mensagem Dados Passageiro    |
|---------------------|
| - autenticacao: Autenticar |
| - nome: string      |
| - cpf: string       |
| - agenda: Agenda    |

| Mensagem Dados Motorista     |
|---------------------|
| - autenticacao: Autenticar |
| - cpf: string       |
| - nome: string      |
| - agenda: Agenda    |
| - modelo_veiculo: string |
| - placa_veiculo: string |

| Mensagem Dados Agenda        |
|---------------------|
| - caronas: Carona[] |

## Especificar Interfaces dos Serviços

| Interface Serviço Autenticar  |
|------------------------|
| + Validar dados        |
| INPUT: autenticacao: Dados Autenticar |
| OUTPUT: sucesso: bool  |

| Interface Serviço Carona |
|------------------------|
| + Consultar Carona, INPUT: carona: Dados Carona, OUTPUT: resultados: Dados Carona[] |
| + Atualizar Carona, INPUT: carona: Dados Carona, OUTPUT: sucesso: bool  |
| + Cancelar Carona,  INPUT: carona: Dados Carona, OUTPUT: sucesso: bool  |

| << Interface Serviço>> Passageiro   |
|-------------------------|
| + Consultar Passageiro, INPUT: cpf: string, OUTPUT: passageiro: Dados Passageiro |
| + Atualizar Passageiro, INPUT: passageiro: Dados Passageiro, OUTPUT: sucesso: bool |
| + Inserir Passageiro, INPUT: passageiro: Dados Passageiro, OUTPUT: sucesso: bool |

## Diagrama de realização de Serviços

![gr1](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr1.png)
![gr2](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr2.png)
![gr3](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr3.png)
![gr4](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr4.png)