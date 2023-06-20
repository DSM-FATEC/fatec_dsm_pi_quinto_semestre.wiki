# API

A API desenvolvida possui dois tipos de endpoints, os REST, os quais fornecem acesso aos CRUDs, e os websockets, que fornecem acesso a recepção de eventos provenientes dos artefatos, com a URL base para ambos, sendo ela:

- https://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/

## Endpoints REST

Os endpoints da API são documentados através de uma interface [Swagger](https://swagger.io/) gerada automaticamente pelo [Fast API](https://fastapi.tiangolo.com/), framework utilizado para a construção do backend, a qual pode ser encontrada em [Swagger da aplicação](https://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/docs#/Eventos/obtem_evento_evento__id__get)


## Websocket

A API também conta com endpoints de websocket, os quais não se encontram no Swagger da aplicação. São definidos por:

- `WS wss://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/evento/ws/{ID MOBILE}`: Websocket que recebe os eventos enviados pelos artefatos, com cada evento possuindo o schema `EventoSchema`, definido pelo Swagger da aplicação.