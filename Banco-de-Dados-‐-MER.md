

##  **Modelo Entidade-Relacionamento (MER)**

![print](https://github.com/user-attachments/assets/898edc49-f95f-4132-8c85-e7945a04f97e)



##  **Script SQL**



CREATE TABLE voluntario (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) NOT NULL,
    data_nascimento DATE,
    nacionalidade VARCHAR(50),
    profissao VARCHAR(50)
);

CREATE TABLE status_afiliacao (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(40) UNIQUE NOT NULL
);

CREATE TABLE solicitacao_afiliacao (
    id SERIAL PRIMARY KEY,
    data_envio DATE,
    status_id INT REFERENCES status_afiliacao(id),
    voluntario_id INT REFERENCES voluntario(id)
);

CREATE TABLE termo_compromisso (
    id SERIAL PRIMARY KEY,
    versao VARCHAR(10),
    data_publicacao DATE
);

CREATE TABLE item_termo (
    id SERIAL PRIMARY KEY,
    descricao VARCHAR(255),
    ordem INT,
    termo_id INT REFERENCES termo_compromisso(id)
);

CREATE TABLE aceite_termo (
    id SERIAL PRIMARY KEY,
    data_aceite TIMESTAMP,
    voluntario_id INT REFERENCES voluntario(id),
    termo_id INT REFERENCES termo_compromisso(id)
);

CREATE TABLE aceite_item_termo (
    id SERIAL PRIMARY KEY,
    aceite_termo_id INT REFERENCES aceite_termo(id),
    item_termo_id INT REFERENCES item_termo(id),
    aceito BOOLEAN
);

CREATE TABLE administrador (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE candidato (
    id SERIAL PRIMARY KEY,
    data_solicitacao DATE,
    status_atual VARCHAR(40),
    voluntario_id INT REFERENCES voluntario(id),
    solicitacao_id INT REFERENCES solicitacao_afiliacao(id)
);

CREATE TABLE candidatos_pendentes (
    id SERIAL PRIMARY KEY,
    total_pendentes INT,
    data_atualizacao TIMESTAMP
);

CREATE TABLE credencial_acesso (
    id SERIAL PRIMARY KEY,
    login VARCHAR(60) NOT NULL,
    data_geracao TIMESTAMP NOT NULL,
    candidato_id INT REFERENCES candidato(id)
);

CREATE TABLE ong (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(120),
    area_atuacao VARCHAR(120)
);

CREATE TABLE recomendacao (
    id SERIAL PRIMARY KEY,
    data_geracao TIMESTAMP,
    observacao VARCHAR(255),
    candidato_id INT REFERENCES candidato(id),
    ong_id INT REFERENCES ong(id)
);
