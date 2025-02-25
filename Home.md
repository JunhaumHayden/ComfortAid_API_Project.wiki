Welcome to the ComfortAid_API_Project wiki!


```mermaid
erDiagram
    usuario {
        INT id PK "Chave primária"
        VARCHAR nome "Nome do usuário"
        VARCHAR email "E-mail único"
        VARCHAR senha "Senha criptografada"
        VARCHAR telefone "Telefone do usuário"
        VARCHAR cep "CEP do endereço"
        VARCHAR numero_endereco "Número do endereço"
        VARCHAR complemento_endereco "Complemento do endereço"
        VARCHAR tipo "Tipo de usuário"
    }

    cliente {
        INT id_usuario PK, FK "Referência para tabela usuario"
        VARCHAR cpf "CPF único do cliente"
        TIMESTAMP nascimento "Data de nascimento"
    }

    profissional {
        INT id_usuario PK, FK "Referência para tabela usuario"
        VARCHAR especialidade "Especialidade do profissional"
        VARCHAR registro_profissional "Registro profissional único"
    }

    servico {
        INT id PK "Chave primária"
        VARCHAR nome "Nome do serviço"
        TEXT descricao "Descrição do serviço"
        DECIMAL preco "Preço do serviço"
        INT duracao "Duração em minutos"
        DATE data_disponivel "Data disponível"
        ENUM situacao "Situação: ATIVO, INATIVO, BLOQUEADO"
        INT profissional_id FK "Referência para tabela profissional"
    }

    agendamento {
        INT id PK "Chave primária"
        INT cliente_id FK "Referência para tabela cliente"
        INT servico_id FK "Referência para tabela servico"
        TIMESTAMP data_hora "Data e hora do agendamento"
        ENUM status "Status: CONFIRMADO, PENDENTE, CANCELADO, ATENDIDO"
    }

    avaliacao {
        INT id PK "Chave primária"
        INT cliente_id FK "Referência para tabela cliente"
        INT servico_id FK "Referência para tabela servico"
        TIMESTAMP data_hora "Data e hora da avaliação"
        TEXT comentario "Comentário do cliente"
        INT nota "Nota da avaliação"
    }

    foto_usuario {
        INT id PK "Chave primária"
        INT usuario_id FK "Referência para tabela usuario"
        BLOB foto "Foto armazenada como binário"
    }

    foto_servico {
        INT id PK "Chave primária"
        INT servico_id FK "Referência para tabela servico"
        BLOB foto "Foto armazenada como binário"
    }

    login {
        INT id_usuario PK, FK "Referência para tabela usuario"
        VARCHAR login "Login do usuário"
        VARCHAR senha "Senha do login"
    }

    %% Relacionamentos
    usuario ||--o| cliente : "1 para 1"
    usuario ||--o| profissional : "1 para 1"
    profissional ||--o{ servico : "1 para N"
    cliente ||--o{ agendamento : "1 para N"
    servico ||--o{ agendamento : "1 para N"
    cliente ||--o{ avaliacao : "1 para N"
    servico ||--o{ avaliacao : "1 para N"
    usuario ||--o{ foto_usuario : "1 para N"
    servico ||--o{ foto_servico : "1 para N"
    usuario ||--o| login : "1 para 1"
```
