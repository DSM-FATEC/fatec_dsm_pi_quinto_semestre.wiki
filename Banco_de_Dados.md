No guia-me utilizamos uma base de dados relacional [PostgreSQL](https://www.postgresql.org/), modelada a partir do seguinte diagrama:

```mermaid
erDiagram
    logs {
        serial id PK "unique, not null"
        varchar(10) nivel "not null"
        text mensagem "not null"
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    } 

    usuarios {
        serial id PK "unique, not null"
        varchar(100) id_google "unique"
        varchar(100) nome "not null"
        varchar(100) email "unique, not null"
        varchar(255) senha "not null"
        text foto
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    }

    tipos_de_artefato {
        serial id PK "unique, not null"
        varchar(100) descricao "unique, not null"
        boolean produtor "not null, default false"
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    }

    artefatos {
        serial id PK "unique, not null"
        bigint tipo FK "not null"
        bigint entidade FK "not null"
        boolean ativo "default false"
        varchar(255) descricao
        jsonb comportamentos
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    }

    eventos {
        serial id PK "unique, not null"
        bigint artefato_id FK "not null"
        jsonb corpo
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    }

    tipos_de_entidade {
        serial id PK "unique, not null"
        varchar(100) descricao "unique, not null"
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    }

    entidades {
        serial id PK "unique, not null"
        bigint tipo FK "unique, not null"
        varchar(100) descricao "unique, not null"
        char(9) cep "not null"
        varchar(255) complemento
        varchar(255) endereco "not null"
        varchar(255) bairro "not null"
        varchar(255) cidade "not null"
        varchar(255) estado "not null"
        timestamp criado_em "default now()"
        timestamp atualizado_em "default now()"
    }

    artefatos }o--|| tipos_de_artefato : "N:1"
    entidades }o--|| tipos_de_entidade : "N:1"
    artefatos }o--|| entidades : "N:1"
    eventos }o--|{ artefatos : "N:N"
```