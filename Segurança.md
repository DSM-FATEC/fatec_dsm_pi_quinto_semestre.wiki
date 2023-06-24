Para garantir a integridade dos serviços que compõem o backend do projeto foram implementadas técnicas que visam reforçar a segurança dos mesmos contra eventuais ataques cibernéticos, tais técnicas podem ser classificadas em dois tipos, a segurança de aplicação e a segurança de infraestrutura.

## Segurança de aplicação

Os serviços que compõem a camada de aplicação do projeto (backend e artefatos) possuem técnicas que garantem que seus dados e suas credenciais sejam mantidas em segurança, como o uso de configurações salvas em variáveis de ambiente que permanecem apenas nesse ambiente de execução, portanto são indisponíveis para acesso externo, garantindo que elas não sejam expostas.

Especificamente no backend do projeto também há a ofuscação dos dados sensíveis, como senhas de usuário, criptografadas pelo algorítimo `Bcrypt` antes de serem salvas no banco, esse processo ocorre da seguinte forma:

<p align="center">
    <img src="https://github.com/DSM-FATEC/fatec_dsm_pi_quinto_semestre/assets/51335343/7e25aafc-c78d-4acb-9f77-e2a2560fbc85" >
</p>

Já no caso dos artefatos suas credenciais de acesso, [endpoints](Glossário_e_Bibliografia) e dados são compilados com o executável implementado no [NodeMCU](https://www.nodemcu.com/index_en.html) antes de serem instalados, impedindo, portanto, que essas informações sejam expostas. 

## Segurança de infraestrutura

Com o projeto hospedado exclusivamente em serviços de [cloud](https://aws.amazon.com/pt/lightsail/) serverless garantimos que os invasores permaneçam fora da aplicação, visto que para o ataque ser realizado contra a mesma o hacker necessitaria passar por toda a camadas de segurança dos serviços [Amazon AWS](https://aws.amazon.com/pt/), que possui excelência global no ramo. Esses serviços realizam a hospedagem do backend, do banco de dados e do serviço de [mensageria](Glossário_e_Bibliografia) (intermediado pelo [Cloud AMQP](https://www.cloudamqp.com/)), permitindo então a integridade de toda a estrutura.

Além das camadas de segurança trazidas pelo uso dos serviços AWS também aplicamos medidas adicionais que garantem um maior isolamento, observabilidade e resiliência da aplicação, como:

1. Isolamento de portas
2. Registro de log para qualquer chamada da API
3. Isolamento do banco de dados para acesso externo

### Isolamento de portas

Os contêineres que hospedam os microsserviços da aplicação tem todas as suas portas TCP/IP não essenciais fechadas, impedindo que endereços que possam levar a brechas de segurança, como, por exemplo, as portas 22 e 21 sejam expostos na internet, essa camada de proteção também se aplica ao banco de dados, que possuí apenas a porta 5432 aberta.

### Registro de log para qualquer chamada de API

Fazemos o registro permanente de todas as chamadas feitas contra a API, para que quaisquer tentativas de ataques exploratórios (em que há uma abundância de chamadas visando vulnerabilidades conhecidas) possam ser identificados, permitindo que futuros ataques que visem vulnerabilidades conhecidas sejam evitadas. 

<p align="center">
    <img src="https://github.com/DSM-FATEC/fatec_dsm_pi_quinto_semestre/assets/51335343/7c94d0ab-0936-4024-8189-817ffc4924a3">
</p>


### Isolamento do banco de dados para acesso externo

O banco de dados de produção da aplicação possui acesso fechado para quaisquer consultas externas, sendo aberto apenas para os serviços que rodam dentro da sua mesma instância do Amazon Lightsail, ou seja, seu acesso fica limitado a API. 