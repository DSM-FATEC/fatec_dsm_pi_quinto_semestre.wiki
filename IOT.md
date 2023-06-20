No projeto os desenvolvimentos de [IoT](Glossário_e_Bibliografia) são marcados pelo desenvolvimento dos [artefatos](Glossário_e_Bibliografia), que atuam como [beacons](Glossário_e_Bibliografia), permitindo que o aplicativo possa detectar sua presença e notifique o usuário quando ele estiver próximo a algum [artefato](Glossário_e_Bibliografia), segundo a imagem abaixo:

```mermaid
flowchart LR
    b1(Beacon 1)
    b2(Beacon 2)
    b3(Beacon 3)
    app1(Aplicativo 1)
    app2(Aplicativo 2)
    app3(Aplicativo 3)
    api(API)
    bd[(Banco de dados)]

    app1 <--> api
    app2 <--> api
    app3 <--> api
    api <--> bd

    b1 -..-> app1
    b2 -..-> app2
    b3 -..-> app3

```

Além dos [artefatos](Glossário_e_Bibliografia) atuarem apenas como [beacons](Glossário_e_Bibliografia), eles também podem trabalhar de forma mais ativa, enviando [eventos](Glossário_e_Bibliografia) para a [mensageria](Glossário_e_Bibliografia), de forma que seu [estado](Glossário_e_Bibliografia) seja notificado para todos os aplicativos conectados, segundo a imagem abaixo:

```mermaid
flowchart LR
    art1(Artefato Produtor 1)
    art2(Artefato Produtor 2)
    art3(Artefato Produtor 3)
    app1(Aplicativo 1)
    app2(Aplicativo 2)
    app3(Aplicativo 3)
    msg(Mensageria)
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