# API

A API possui dois tipos de endpoints, os endpoints REST, que fornecem acesso aos CRUDs, e os websockets, que fornecem acesso a recepção de eventos provenientes dos artefatos, com a URL base para ambos sendo:

- https://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/

## Endpoints REST

Os endpoints da API são documentados usando uma interface [Swagger](https://swagger.io/) gerada automaticamente pelo [Fast API](https://fastapi.tiangolo.com/), framework utilizado para a construção do backend, e podem ser encontrados em [Swagger da aplicação](https://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/docs#/Eventos/obtem_evento_evento__id__get)


## Websocket

Além dos endpoints REST a API também conta com endpoints de websocket, que não estão presentes no Swagger da aplicação, sendo definidos por:

- `WS {URL BASE}/evento/ws/{ID MOBILE}`: Websocket que recebe os eventos enviados pelos artefatos, com cada evento possuindo o schema `EventoSchema`, definido pelo Swagger da aplicação.
