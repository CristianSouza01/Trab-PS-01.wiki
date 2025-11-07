erDiagram
    VOLUNTARIO {
      int id PK
      varchar nome
      varchar email
      varchar cpf
      date dataNascimento
      varchar nacionalidade
      varchar profissao
    }

    SOLICITACAO_AFILIACAO {
      int id PK
      date dataEnvio
      varchar status  "pendente|validandoEmail|aguardandoAprovacao|aprovado|rejeitado|bloqueado"
      int voluntario_id FK
    }

    TERMO_COMPROMISSO {
      int id PK
      varchar versao
      date dataPublicacao
    }

    ITEM_TERMO {
      int id PK
      varchar descricao
      int ordem
      int termo_id FK
    }

    ACEITE_TERMO {
      int id PK
      timestamp dataAceite
      int voluntario_id FK
      int termo_id FK
    }

    ACEITE_ITEM_TERMO {
      int id PK
      boolean aceito
      int aceite_termo_id FK
      int item_termo_id FK
    }

    ADMINISTRADOR {
      int id PK
      varchar nome
      varchar email
    }

    CANDIDATO {
      int id PK
      date dataSolicitacao
      varchar statusAtual  "pendente|validandoEmail|aguardandoAprovacao|aprovado|rejeitado|bloqueado"
      int voluntario_id FK
      int solicitacao_id FK
    }

    CANDIDATOS_PENDENTES {
      int id PK
      int totalPendentes
      timestamp dataAtualizacao
    }

    CREDENCIAL_ACESSO {
      int id PK
      varchar login
      timestamp dataGeracao
      int candidato_id FK
    }

    ONG {
      int id PK
      varchar nome
      varchar areaAtuacao
    }

    RECOMENDACAO {
      int id PK
      timestamp dataGeracao
      varchar observacao
      int candidato_id FK
      int ong_id FK
    }

    %% Relações
    VOLUNTARIO ||--o{ SOLICITACAO_AFILIACAO : envia
    SOLICITACAO_AFILIACAO }o--|| TERMO_COMPROMISSO : "termo vigente"
    TERMO_COMPROMISSO ||--o{ ITEM_TERMO : contem
    VOLUNTARIO ||--o{ ACEITE_TERMO : realiza
    ACEITE_TERMO ||--|| TERMO_COMPROMISSO : "refere-se a"
    ACEITE_TERMO ||--o{ ACEITE_ITEM_TERMO : registra
    ACEITE_ITEM_TERMO }o--|| ITEM_TERMO : "de"

    ADMINISTRADOR ||--o{ CANDIDATO : "aprova/reprova"
    CANDIDATO }o--|| VOLUNTARIO : "refere-se a"
    CANDIDATO }o--|| SOLICITACAO_AFILIACAO : "baseado em"
    CANDIDATO ||--o{ CREDENCIAL_ACESSO : "gera"
    ONG ||--o{ RECOMENDACAO : "recebe"
    CANDIDATO ||--o{ RECOMENDACAO : "para"
