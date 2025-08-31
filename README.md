📊 Estudos em MySQL – Operações Básicas

Este repositório contém meus estudos sobre as operações fundamentais em MySQL, que fazem parte do meu aprendizado em bancos de dados relacionais.
O foco é entender e praticar as quatro operações principais: criar tabelas, inserir registros, consultar dados, atualizar e excluir registros.

📚 Conteúdo Estudado
🔹 1. Criar Tabelas

CREATE DATABASE cadastro;

USE cadastro;

CREATE TABLE pessoas (
    id INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    nascimento DATE,
    sexo ENUM('M','F'),
    peso DECIMAL(5,2),
    altura DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasil',
    PRIMARY KEY (id)
);

-------------------------------------------------------------------------------------------------------

🔹 2. Inserir Registros
INSERT INTO pessoas (nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES ('Maria Silva', '1990-05-12', 'F', 62.5, 1.65, 'Brasil');
-------------------------------------------------------------------------------------------------------
🔹 3. Consultar Dados
SELECT nome, nascimento 
FROM pessoas 
WHERE sexo = 'F';
-------------------------------------------------------------------------------------------------------
🔹 4. Atualizar Registros
UPDATE pessoas 
SET peso = 63.0 
WHERE nome = 'Maria Silva';
-----------------------------------------------------------------------------------------------------
🔹 5. Excluir Registros
DELETE FROM pessoas 
WHERE id = 1;
--------------------------------------------------------------------------------------------------------
🚀 Objetivo

Consolidar meu aprendizado em MySQL com exemplos práticos.

Documentar minhas práticas e evolução no uso de SQL.

Criar uma base sólida para avançar em consultas avançadas, joins e normalização.


