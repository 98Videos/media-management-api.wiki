Para o projeto foi utilizado um banco de dados relacional (PostgreSQL) para persistir o nome dos vídeos, usuários a quem pertencem e o status de processamento. As queries para geração do banco estão abaixo.

```sql
-- Criação do banco de dados
CREATE DATABASE MediaManagementApi;

-- Conectando ao banco de dados
\c MediaManagementApi;

-- Adicionando extensão para suporte a UUIDs, caso ainda não esteja ativada
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Criação da tabela Videos
CREATE TABLE Videos (
    ID UUID PRIMARY KEY DEFAULT gen_random_uuid(), -- GUID para o ID
    EMAIL_USER VARCHAR(255) NOT NULL, -- E-mail do usuário
    FILENAME VARCHAR(255) NOT NULL, -- Nome do arquivo
    STATUS INT NOT NULL DEFAULT 0 -- Status com valor padrão 0 (não processado)
);
```