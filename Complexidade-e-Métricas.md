# Estimar Complexidade: Métrica Pontos por Casos de Uso - PUC
![](https://github.com/FernandoShr/Projeto-EasyCarpool/blob/main/Misc/EasyCarpool_UCD_v1.0.0-UC.png)


| UC | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC |
|---|---|---|---|---|---|---|---|---|---|
| UC 1: Solicitar carona | 5 | 2 | 1 | 2 | 10 | 1 | 10 | 20 | 5,56 |
| UC 2: Cancelar carona | 5 | 2 | 1 | 3 | 11 | 1 | 11 | 20 | 6,11 |
| UC 3: Aceitar carona | 5 | 2 | 1 | 3 | 11 | 1 | 11 | 20 | 6,11 |
| UC 4: Editar perfil da conta | 5 | 1 | 1 | 3 | 10 | 1 | 10 | 20 | 5,56 |
| UC 5: Agendar carona | 5 | 2 | 1 | 2 | 10 | 1 | 10 | 20 | 5,56 |
| UC 6: Consultar carona | 6 | 2 | 1 | 1 | 10 | 1 | 10 | 20 | 5,56 |
| UC 7: Comunicar | 5 | 1 | 1 | 3 | 10 | 1 | 10 | 20 | 5,56 |
| UC 8: Visualizar histórico |5 | 1 | 1 | 1 | 8 | 1 | 8 | 20 | 4,44 |
| UC 9: Cadastrar usuário | 5 | 1 | 1 | 2 | 9 | 1 | 9 | 20 | 5,00 |
| UC 10: Realizar login | 5 | 1 | 1 | 1 | 8 | 1 | 8 | 20 | 4,44 |
| UC 11: Avaliar passageiro | 5 | 1 | 1 | 2 | 9 | 1 | 9 | 20 | 5,00 |
| UC 12: Avaliar motorista | 5 | 1 | 1 | 2 | 9 | 1 | 9 | 20 | 5,00 |

**Esforço:** 1277,78 horas

**Custo:** R$ 102.222,22

**Prazo:** 40 dias

# Complexidade
**UC 1: Solicitar carona**

Tipo de interação: Complexa e média

Regras de Negócio: Deve ter carona disponível e notificações.

Entidades: Carona

Tipo de manipulação: Criar

***

**UC 2: Cancelar carona**

Tipo de interação: Complexa e média

Regras de Negócio: Política de Cancelamento e notificações.

Entidades: Carona

Tipo de manipulação: Atualizar

***

**UC 3: Aceitar carona**

Tipo de interação: Complexa e média

Regras de Negócio: Carona disponível e notificações.

Entidades: Carona

Tipo de manipulação: Atualizar

***

**UC 4: Editar perfil da conta**

Tipo de interação: Complexa e média

Regras de Negócio: Validação de Identidade (Registrado na universidade)

Entidades: Usuario

Tipo de manipulação: Atualizar

***

**UC 5: Agendar carona**

Tipo de interação: Complexa e média

Regras de Negócio: Carona disponível e notificações.

Entidades: Carona

Tipo de manipulação: Criar

***

**UC 6: Consultar carona**

Tipo de interação: Complexa, simples e média

Regras de Negócio: Carona disponível, Recomendações de Carona

Entidades: Carona

Tipo de manipulação: Ler

***

**UC 7: Comunicar**

Tipo de interação: Complexa e média

Regras de Negócio: Notificações.

Entidades: Conversa

Tipo de manipulação: Atualizar

***

**UC 8: Visualizar histórico**

Tipo de interação: Complexa e média

Regras de Negócio: Validação de Identidade (Registrado na universidade)

Entidades: Carona

Tipo de manipulação: Ler

***

**UC 9: Cadastrar usuário**

Tipo de interação: Complexa e média

Regras de Negócio: Validação de Identidade (Registrado na universidade)

Entidades: Usuário

Tipo de manipulação: Criar

***

**UC 10: Realizar login**

Tipo de interação: Complexa e média

Regras de Negócio: Validação de Identidade

Entidades: Usuário

Tipo de manipulação: Ler

***

**UC 11: Avaliar passageiro**

Tipo de interação: Complexa e média

Regras de Negócio: Recomendações de Carona

Entidades: Avaliação

Tipo de manipulação: Criar

***

**UC 12: Avaliar motorista**

Tipo de interação: Complexa e média

Regras de Negócio: Recomendações de Carona

Entidades: Avaliação

Tipo de manipulação: Criar
