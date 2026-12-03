# Leilões TDSat

Sistema desktop para cadastro e consulta de produtos de uma casa de leilões. A aplicação foi desenvolvida em Java com interface gráfica Swing e utiliza MySQL para persistência dos dados.

## Funcionalidades

- Cadastro de produtos com nome e valor
- Definição automática do status como `A Venda`
- Listagem dos produtos armazenados no banco de dados
- Visualização de ID, nome, valor e status em uma tabela
- Interface gráfica desenvolvida com Java Swing

## Tecnologias

- Java
- Java Swing
- JDBC
- MySQL
- MySQL Connector/J
- NetBeans IDE
- Apache Ant

## Estrutura do projeto

```text
LeiloesTDSat/
├── lib/
│   ├── mysql-connector-java-5.1.47.jar
│   └── mysql-connector-java-8.0.21.jar
├── nbproject/
├── src/
│   ├── cadastroVIEW.java
│   ├── cadastroVIEW.form
│   ├── listagemVIEW.java
│   ├── listagemVIEW.form
│   ├── ProdutosDAO.java
│   ├── ProdutosDTO.java
│   └── conectaDAO.java
├── build.xml
└── manifest.mf
```

## Organização das classes

- `cadastroVIEW`: tela para cadastrar novos produtos.
- `listagemVIEW`: tela que lista os produtos cadastrados.
- `ProdutosDTO`: objeto responsável pelos dados de um produto.
- `ProdutosDAO`: operações de acesso aos dados no banco.
- `conectaDAO`: configuração e criação da conexão JDBC com MySQL.

## Pré-requisitos

- JDK 8 ou superior
- NetBeans IDE
- MySQL Server
- MySQL Workbench ou outro cliente MySQL
- Conector MySQL/J localizado na pasta `lib`

## Configuração do banco de dados

Crie o banco `uc11` e a tabela `produtos` no MySQL:

```sql
CREATE DATABASE uc11;

USE uc11;

CREATE TABLE produtos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    valor INT NOT NULL,
    status VARCHAR(20) NOT NULL
);
```

A conexão padrão configurada em `src/conectaDAO.java` utiliza:

- **Host:** `localhost`
- **Porta:** `3306`
- **Banco:** `uc11`
- **Usuário:** `root`

Antes de executar, ajuste o usuário e a senha no método `conectaDAO` conforme a configuração do seu MySQL:

```java
private static final String USUARIO = "root";
private static final String SENHA = "sua_senha";
```

## Como executar

1. Clone o repositório:

```bash
git clone https://github.com/danilins0/LeiloesTDSat.git
```

2. Abra o NetBeans.
3. Selecione **File > Open Project**.
4. Escolha a pasta `LeiloesTDSat`.
5. Confirme que o arquivo JAR do MySQL Connector está disponível nas bibliotecas do projeto.
6. Configure o banco de dados conforme a seção anterior.
7. Execute o projeto ou abra `cadastroVIEW.java` e execute a classe.

O NetBeans também pode gerar e executar o projeto por meio do Apache Ant e do arquivo `build.xml`.

## Uso

Na tela inicial, informe o nome e o valor inteiro do produto e clique em **Cadastrar**. O produto será armazenado com o status `A Venda`.

Clique em **Consultar Produtos** para abrir a tela com a lista dos itens cadastrados.

## Observações

- Não utilize credenciais reais diretamente no código em projetos públicos.
- Recomenda-se remover ou proteger a senha do arquivo `conectaDAO.java` e utilizar configurações externas ou variáveis de ambiente.
- A tela de vendas possui ações preparadas, mas alguns recursos ainda não estão implementados.
