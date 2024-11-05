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