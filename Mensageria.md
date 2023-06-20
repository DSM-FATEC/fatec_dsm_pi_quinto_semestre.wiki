[Mensageria](Glossário_e_Bibliografia) se trata de um serviço de troca de mensagens entre serviços de um mesmo sistema, ela visa permitir que diferentes serviços possam se comunicar de forma assíncrona e facilmente escalável.

No projeto utilizamos o [RabbitMQ](https://rabbitmq.com/) a partir da plataforma [Cloud AMQP](https://www.cloudamqp.com/) como serviço de [mensageria](Glossário_e_Bibliografia) que conecta os [artefatos](Glossário_e_Bibliografia) de [IoT](Glossário_e_Bibliografia) à [API](Glossário_e_Bibliografia), seguindo uma arquitetura de `Fan-Out`, onde cada mensagem enviada para a [mensageria](Glossário_e_Bibliografia) é propagada para todos os seus consumidores, produzindo assim um fluxo de dados segundo a imagem:

```mermaid 
flowchart LR
    art1(Artefato Produtor 1)
    art2(Artefato Produtor 2)
    art3(Artefato Produtor 3)
    app1(Aplicativo 1)
    app2(Aplicativo 2)
    app3(Aplicativo 3)
    msg(Mensageria - RabbitMQ)
    api(API)
    bd[(Banco de dados)]

    art1 --> msg
    art2 --> msg
    art3 --> msg

    msg --> api <--> bd

    api <== websocket ==> app1
    api <== websocket ==> app2
    api <== websocket ==> app3
```