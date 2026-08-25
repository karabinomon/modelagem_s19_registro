# Registro da Semana 19 - DDL x DML

**Escola Manoel Ignácio** - Desenvolvimento de Sistemas - 3ª série B - 2026  
**Banco de Dados** - 3º Bimestre - Semana 19 - Aula 4  
`nome@dev:~$_`

---

## 🎯 Contexto e Objetivo

Nesta aula prática, você aprenderá na prática os conceitos fundamentais de **Controle Transacional (ACID)** e manipulação de dados utilizando comandos **DML (Data Manipulation Language)** no SGBD **MySQL**.

O objetivo é estruturar o banco de dados de um comércio eletrônico (produtos físicos e digitais), implementar transações seguras envolvendo múltiplas tabelas (`Clientes`, `Pedidos` e `Itens_Pedido`), compreender a importância da **Atomicidade** e praticar a reversão de alterações parciais com `ROLLBACK` e a confirmação com `COMMIT`.

---

## ⏳ Prazos e Pontuação

* **Entrega na 1ª semana (até 28 de agosto):** 10 pontos de semana AVA.
* **Entrega na 2ª semana (até 4 de setembro):** 5 pontos de semana AVA.
* **Entrega após 4 de setembro:** 1 ponto de semana AVA.

---

## ✈️ Envio e Comprovação

* **Identificação Obrigatória:** Insira seu **nome completo** e **turma** no cabeçalho do arquivo de script `transacoes_ecommerce.sql` (no comentário no topo) e identifique-se no cliente MySQL antes de executar os scripts.
* **Comprovação de Atividade:** Tire uma **captura de tela (screenshot)** nítida do terminal ou do MySQL Workbench ou DataGrip exibindo a execução da transação com sucesso (`COMMIT`), as consultas `SELECT` comprovando a persistência dos dados e o seu nome visível no cabeçalho do script.
* **Opções de envio no AVA:** Envie a captura de tela acompanhada do arquivo `.sql` ou o relatório para a plataforma AVA.

---

## 🛠️ 1. Configuração Rápida no Ambiente de Banco de Dados

### Passo 1: Arquivos do Projeto
Crie um arquivo .sql dentro do seu projeto no DataGrip (não precisa criar um novo projeto), ou uso a ferramenta de sua preferência:

### Passo 2: Conexão com o MySQL
Verifique se sua ferramenta de gerenciamento de banco da dados se conectou ao seu container.

### Passo 3: Criação da Base de Dados
Crie um novo database para realizar a atividade, um boa prática é usar os comandos:
* ``CREATE DATABASE nome_do_database;``.
* ``USE nome_do_database;``.

---

## 🔄 2. O que são Transações e o Princípio ACID?

Uma **transação** é uma sequência de operações executadas como uma única unidade lógica de trabalho. No MySQL (utilizando a engine padrão **InnoDB**), as transações garantem a integridade dos dados através dos comandos:

| Comando | Sintaxe | Descrição |
| :--- | :--- | :--- |
| **Início** | `START TRANSACTION` (ou `BEGIN`) | Inicia um bloco transacional explícito. |
| **Confirmação** | `COMMIT` | Confirma e grava definitivamente as alterações no disco. |
| **Reversão** | `ROLLBACK` | Desfaz todas as alterações realizadas desde o início da transação. |

### Propriedades Essenciais:
- **Atomicidade:** Todas as operações da transação são executadas com sucesso ou nenhuma é aplicada ("tudo ou nada").
- **Consistência:** O banco transita de um estado válido para outro estado válido, respeitando chaves primárias, estrangeiras e restrições.
- **Isolamento:** Uma transação em andamento não interfere nem é afetada por outras transações concorrentes.
- **Durabilidade:** Uma vez realizado o `COMMIT`, os dados persistem no banco mesmo em caso de falha de energia ou reinicialização do sistema.

---

## 💻 3. Estrutura do Banco de Dados e Script Inicial

Copie as instruções DDL abaixo para criar o esquema relacional antes de manipular as transações.

### 📄 `transacoes_ecommerce.sql` (Estrutura e Transação)

```sql
-- ==========================================================
-- Identificação do Estudante:
-- Nome Completo: [SEU NOME COMPLETO AQUI]
-- Turma: 2ª Série B - DS - 2026
-- Disciplina: Banco de Dados (Semana 19 - Aula 4)
-- ==========================================================

USE ecommerce_transacoes;

-- 1. Criação das tabelas relacionais (DDL)
CREATE TABLE IF NOT EXISTS Clientes (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    endereco VARCHAR(255) NOT NULL
);

CREATE TABLE IF NOT EXISTS Pedidos (
    id_pedido INT AUTO_INCREMENT PRIMARY KEY,
    id_cliente INT NOT NULL,
    data_pedido DATE NOT NULL,
    status VARCHAR(20) NOT NULL,
    FOREIGN KEY (id_cliente) REFERENCES Clientes(id_cliente)
);

CREATE TABLE IF NOT EXISTS Itens_Pedido (
    id_item INT AUTO_INCREMENT PRIMARY KEY,
    id_pedido INT NOT NULL,
    id_produto INT NOT NULL,
    quantidade INT NOT NULL,
    preco DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (id_pedido) REFERENCES Pedidos(id_pedido)
);
```

---

## 🔍 4. Passo a Passo: Executando uma Transação com DML

### 1. Cenário: Novo Pedido de Carlos Mendes
Vamos processar o cadastro do cliente, criação do pedido e inserção dos itens em um único bloco atômico.

```sql
-- Iniciar a transação explícita
START TRANSACTION;

-- 1. Inserir o cliente
INSERT INTO Clientes (nome, email, endereco) 
VALUES ('Carlos Mendes', 'carlos@email.com', 'Rua das Flores, 789');

-- 2. Inserir o pedido vinculando ao cliente recém-inserido
INSERT INTO Pedidos (id_cliente, data_pedido, status) 
VALUES (LAST_INSERT_ID(), '2024-11-10', 'Em Processamento');

-- 3. Inserir itens no pedido vinculando ao pedido recém-criado
INSERT INTO Itens_Pedido (id_pedido, id_produto, quantidade, preco) 
VALUES (LAST_INSERT_ID(), 101, 2, 299.90);

-- 4. Confirmar e persistir as alterações
COMMIT;
```

> 🤔 **Momento de Reflexão:** *O que aconteceria se o comando INSERT em `Itens_Pedido` falhasse sem uma transação ativa? O cliente e o pedido teriam sido gravados sem itens, gerando inconsistência no sistema!*

---

### 2. Simulando um Erro e Testando o `ROLLBACK`
Agora, observe o comportamento quando ocorre uma falha intencional (por exemplo, tentativa de violar a restrição `UNIQUE` do e-mail ou uma chave estrangeira inválida):

```sql
-- Início de uma transação sujeita a falha
START TRANSACTION;

-- Inserção de cliente duplicado (vai gerar erro de duplicidade se repetido)
INSERT INTO Clientes (nome, email, endereco) 
VALUES ('Carlos Mendes', 'carlos@email.com', 'Outro Endereço, 100');

-- 🛑 Em caso de erro em qualquer instrução anterior, execute o ROLLBACK:
ROLLBACK;
```

**Diagnóstico:** Ao executar `ROLLBACK`, o MySQL desfaz instantaneamente todas as inserções parciais, restaurando a integridade prévia da base de dados.

---

## 🎯 5. Mão na Massa do Estudante: Desafio de Transação

### Missão do Estudante:
1. Abra seu arquivo `transacoes_ecommerce.sql`.
2. Escreva um novo bloco transacional (`START TRANSACTION`) para registrar a cliente **"Mariana Souza"** (`mariana@email.com`, `Av. Paulista, 1000`).
3. Registre um pedido com a data atual e status `'Finalizado'`.
4. Adicione dois itens para esse pedido:
   - Produto `201` com `1` unidade a `R$ 150.00`.
   - Produto `202` com `3` unidades a `R$ 49.90`.
5. Execute o comando `COMMIT` para consolidar os registros.
6. Execute consultas de verificação (`SELECT`) unindo as tabelas para comprovar a gravação:
   ```sql
   SELECT c.nome, p.id_pedido, p.status, ip.id_produto, ip.quantidade, ip.preco
   FROM Clientes c
   JOIN Pedidos p ON c.id_cliente = p.id_cliente
   JOIN Itens_Pedido ip ON p.id_pedido = ip.id_pedido
   WHERE c.email = 'mariana@email.com';
   ```

---

## 📸 6. Comprovante para Envio no AVA

Para validar sua entrega:
1. Certifique-se de que preencheu seu **Nome Completo** e **Turma** no topo de `transacoes_ecommerce.sql`.
2. Execute o script completo no MySQL.
3. Tire uma captura de tela nítida mostrando a consulta `SELECT` com os dados inseridos e o seu identificador/cabeçalho visível.
4. Envie a imagem e o script `.sql` no AVA dentro do prazo estipulado!

---

## 📌 7. Resumo dos Comandos Úteis (Cheat Sheet)

### Comandos de Transação (TCL / DML no MySQL):
| Comando | Função | Explicação |
| :--- | :--- | :--- |
| `START TRANSACTION` / `BEGIN` | **Iniciar Transação** | Desativa temporariamente o autocommit para o bloco atual. |
| `COMMIT` | **Confirmar** | Salva permanentemente todas as alterações realizadas no banco. |
| `ROLLBACK` | **Reverter** | Cancela todas as operações pendentes desde o início da transação. |
| `LAST_INSERT_ID()` | **Último ID Gerado** | Retorna o ID auto-incremental gerado pela última inserção. |

### DMLs Utilizados na Transação:
| Comando | Função | Exemplo |
| :--- | :--- | :--- |
| `INSERT INTO` | Inserir novos registros | `INSERT INTO Clientes (nome, email) VALUES (...);` |
| `UPDATE` | Atualizar dados existentes | `UPDATE Pedidos SET status = 'Cancelado' WHERE id_pedido = 1;` |
| `DELETE` | Excluir registros | `DELETE FROM Itens_Pedido WHERE id_item = 5;` |
| `SELECT` | Consultar e auditar dados | `SELECT * FROM Pedidos WHERE id_cliente = 1;` |
