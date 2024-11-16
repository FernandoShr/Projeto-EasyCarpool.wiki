## 1 Especificar os Esquemas de Mensagens de Serviços

| << Mensagem >> Dados Autenticar |
|------------------|
| - usuario: string |
| - senha: string   |

| << Mensagem >> Dados Carona        |
|---------------------|
| - motorista: Motorista |
| - passageiros: Passageiros [] |
| - origem: string     |
| - destino: string    |
| - vagas_disponiveis: int |
| - horario: datetime  |
| - status: int        |

| << Mensagem >> Dados Passageiro    |
|---------------------|
| - autenticacao: Autenticar |
| - nome: string      |
| - cpf: string       |
| - agenda: Agenda    |

| << Mensagem >> Dados Motorista     |
|---------------------|
| - autenticacao: Autenticar |
| - cpf: string       |
| - nome: string      |
| - agenda: Agenda    |
| - modelo_veiculo: string |
| - placa_veiculo: string |

| << Mensagem >> Dados Agenda        |
|---------------------|
| - caronas: Carona[] |

## 2 Especificar Interfaces dos Serviços

| << Interface Serviço >> Autenticar  |
|------------------------|
| + Validar dados        |
| INPUT: autenticacao: Dados Autenticar |
| OUTPUT: sucesso: bool  |

| << Interface Serviço >> Carona |
|------------------------|
| + Consultar Carona, INPUT: carona: Dados Carona, OUTPUT: resultados: Dados Carona[] |
| + Atualizar Carona, INPUT: carona: Dados Carona, OUTPUT: sucesso: bool  |
| + Cancelar Carona,  INPUT: carona: Dados Carona, OUTPUT: sucesso: bool  |

| << Interface Serviço>> Passageiro   |
|-------------------------|
| + Consultar Passageiro, INPUT: cpf: string, OUTPUT: passageiro: Dados Passageiro |
| + Atualizar Passageiro, INPUT: passageiro: Dados Passageiro, OUTPUT: sucesso: bool |
| + Inserir Passageiro, INPUT: passageiro: Dados Passageiro, OUTPUT: sucesso: bool |

| <<Interface Serviço>> Motorista |
|-----------------------|
| + Consultar Motorista, INPUT: cpf: string, OUTPUT: motorista: Dados Motorista |
| + Atualizar Carona, INPUT: motorista: Dados Motorista, OUTPUT: sucesso: bool |
| + Inserir Motorista, INPUT: motorista: Dados Motorista, OUTPUT: sucesso: bool |

## 3 Especificar Políticas e SLA’s das Operações dos Serviços
### Autenticar
- **Segurança**: autorização
- **Performance**: tempo de resposta médio para autenticação deve ser inferior a 2 segundos.
- **Confiabilidade**: 99,9% de taxa de sucesso nas tentativas de autenticação.
- **Escalabilidade**: capacidade de suportar até 2.000 autenticações simultâneas sem degradação de desempenho.
- **Disponibilidade**: 24/7.

### Carona
- **Segurança**: autorização e autenticação
- **Performance**: processo de validação de motoristas e passageiros, incluindo verificação de documentos.
- **Confiabilidade**: 98% de precisão na correspondência de caronas.
- **Escalabilidade**: suporte para até 2.000 solicitações simultâneas.
- **Disponibilidade**: 24/7.

### Passageiro
- **Segurança**: processo de registro e login seguro, com uso de criptografia para dados sensíveis.
- **Performance**: O tempo médio de carregamento do aplicativo deve ser inferior a 2 segundos.
- **Confiabilidade**: 99% de taxa de sucesso na experiência do usuário (login e requisições).
- **Escalabilidade**: capacidade para suportar até 2.000 passageiros simultâneos.
- **Disponibilidade**: 24/7.

### Motorista
- **Segurança**: validação rigorosa de motoristas, com verificação de antecedentes e documentação.
- **Performance**: o tempo de resposta para aprovação de motoristas deve ser inferior a 24 horas.
- **Confiabilidade**: 97% de taxa de aceitação em tentativas de registro.
- **Escalabilidade**: capacidade para adicionar até 2.000 motoristas simultaneamente ao sistema.
- **Disponibilidade**: 24/7.

### Agenda
- **Segurança**: controle de acesso às funcionalidades de agenda, assegurando que apenas usuários autorizados possam visualizar ou editar.
- **Performance**: o tempo de resposta para carregamento de agendamentos deve ser inferior a 1,5 segundos.
- **Confiabilidade**: 99,8% de precisão nas informações exibidas na agenda.
- **Escalabilidade**: capacidade para gerenciar até 2.000 agendamentos simultâneos.
- **Disponibilidade**: 24/7.

## 4 Diagrama de realização de Serviços

![gr1](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr1.png)
![gr2](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr2.png)
![gr3](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr3.png)
![gr4](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/Gr4.png)