# Requisitos Funcionais

Os requisitos funcionais ditam como os componentes ([API](Glossário_e_Bibliografia), [artefatos](Glossário_e_Bibliografia) e aplicativo) se comportam em conjunto, cobrindo desde a sua comunicação até a seus processos e regras de negócio, definidos pelos seguintes diagramas:

<p align="center">

## Casos de uso do aplicativo

```mermaid
flowchart LR
    u[Aplicativo]

    u --> a([Notificar sobre eventos em tempo real])
    u --> b([Notificar sobre novos artefatos no raio do wi-fi])
    u --> c([Detectar novos artefatos])
    u --> d([Obter dados detalhados sobre os artefatos encontrados])
    u --> e([Exibir informações detalhadas sobre um evento])
    u --> f([Exibir histórico de eventos detectados pelo aparelho])
    u --> g([Cadastrar novo usuário])
    u --> h([Fazer login do usuário])
```

## Casos de uso em [artefatos](Glossário_e_Bibliografia)

```mermaid
flowchart LR
    a[Artefato]

    a --> c([Obter comportamentos])
    a --> d([Executar comportamentos])
    a --> e([Se conectar a uma rede wi-fi])
    a --> f([Expor um access point com o seu id])
    a --> g([Se conectar a um tópico MQTT])
    a --> b([Disparar eventos para o tópico MQTT])
```

## Casos de uso da [API](Glossário_e_Bibliografia)

```mermaid
flowchart LR
    a[API]
    crud([CRUD])

    a --> c([Eventos]) -. "extends" .-> crud
    a --> d([Artefatos]) -. "extends" .-> crud
    a --> e([Tipos de artefato]) -. "extends" .-> crud
    a --> f([Entidades]) -. "extends" .-> crud
    a --> g([Tipos de entidade]) -. "extends" .-> crud
    a --> l([Usuarios]) -. "extends" .-> crud
    a --> m([Se conectar a um banco de dados])
    a --> h([Se conectar a mensageria])
    a --> j([Receber eventos pela mensageria])
    a --> k([Replicar eventos para o websocket])
```

## Comunicação em [artefatos](Glossário_e_Bibliografia)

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

## Comunicação em [Beacons](Glossário_e_Bibliografia)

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

## Descoberta de [artefatos](Glossário_e_Bibliografia) pelo aplicativo

```mermaid
sequenceDiagram
    autonumber

    actor Usuario
    participant Aplicativo
    participant API
    participant Banco de dados

    Usuario->>Aplicativo: Abre aplicativo

    activate Usuario
    activate Aplicativo

    loop 5 Segundos
        Aplicativo-->Aplicativo: Busca por um novo artefato

        alt Novo wi-fi de artefato encontrado
            Aplicativo-->Aplicativo: Obtém id do artefato
            Aplicativo->>API: Obtém dados do artefato pelo id

            activate API

            API->>Banco de dados: Busca artefato pelo id

            activate Banco de dados

            alt artefato encontrado
                Banco de dados-->>API: Dados do artefato
                API-->>Aplicativo: Dados do artefato

                Aplicativo-->Aplicativo: Valida se o artefato está ativo

                alt artefato ativo
                    Aplicativo-->Aplicativo: Adiciona id do artefato na lista de conectados
                    Aplicativo--)Usuario: Emite notificação sobre o artefato
                    deactivate Usuario
                end
            else artefato não encontrado
                Banco de dados-->>API: Objeto vazio
                deactivate Banco de dados

                API-->>Aplicativo: Objeto vazio
                deactivate API

                Aplicativo-->Aplicativo: Ignora artefato não encontrado
            end
        end
    end

    deactivate Aplicativo
```

## Envio de eventos pelos [artefatos](Glossário_e_Bibliografia) produtores

```mermaid
sequenceDiagram
    autonumber

    participant Artefato
    participant Mensageria
    participant API
    participant Banco de dados
    participant Aplicativo
    actor Usuario

    activate Artefato

    Artefato-)Mensageria: Envia mensagem com evento

    deactivate Artefato
    activate Mensageria

    API-)Mensageria: Consome evento

    deactivate Mensageria
    activate API

    API-->API: Obém evento da mensagem
    API->>Banco de dados: Salva evento no banco de dados

    activate Banco de dados

    Banco de dados-->>API: Evento com relacionamentos

    deactivate Banco de dados

    alt Artefato está ativo
        API-)Aplicativo: [Websocket] Dados do evento com relacionamentos

        activate Aplicativo

        Aplicativo-->Aplicativo: Valida se artefato do evento está na lista de conectados

        alt Artefato está na lista de conectados
            Aplicativo-->Aplicativo: Renderiza card do evento

            activate Usuario

            Aplicativo--)Usuario: Emite notificação sobre o evento
            
            deactivate Usuario
            deactivate Aplicativo
        end
    end

    API --> API: Marca mensagem como lida

    deactivate API
```

Os serviços que compõem o backend da aplicação são compostos por uma [API](Glossário_e_Bibliografia), uma [mensageria](Glossário_e_Bibliografia) e os [artefatos](Glossário_e_Bibliografia) de [IoT](Glossário_e_Bibliografia), cujas documentações específicas podem ser encontradas em:

- [Endpoints da API](Endpoints)
- [Mensageria](Mensageria)
- [Artefatos de IoT](IoT)
