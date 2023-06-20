# API

A [API](Glossário_e_Bibliografia) desenvolvida possui dois tipos de [endpoints](Glossário_e_Bibliografia), os REST, os quais fornecem acesso aos CRUDs, e os [websockets](Glossário_e_Bibliografia), que fornecem acesso a recepção de [eventos](Glossário_e_Bibliografia) provenientes dos [artefatos](Glossário_e_Bibliografia), com a URL base para ambos, sendo ela:

- https://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/

## [Endpoints](Glossário_e_Bibliografia) REST

Os [endpoints](Glossário_e_Bibliografia) da [API](Glossário_e_Bibliografia) são documentados através de uma interface [Swagger](https://swagger.io/) gerada automaticamente pelo [Fast API](https://fastapi.tiangolo.com/), framework utilizado para a construção do backend, a qual pode ser encontrada em [Swagger](https://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/docs#/Eventos/obtem_evento_evento__id__get) da aplicação.


## [Websocket](Glossário_e_Bibliografia)

A [API](Glossário_e_Bibliografia) também conta com [endpoints](Glossário_e_Bibliografia) de [websocket](Glossário_e_Bibliografia), os quais não se encontram no [Swagger](https://swagger.io/) da aplicação. São definidos por:

- `wss://guiame-api.3far1ivu8btka.us-east-1.cs.amazonlightsail.com/evento/ws/{ID MOBILE}`: Websocket que recebe os eventos enviados pelos artefatos, com cada evento possuindo o schema `EventoSchema`, definido pelo [Swagger](https://swagger.io/) da aplicação.