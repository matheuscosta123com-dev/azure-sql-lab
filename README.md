# Laboratório Azure SQL – Resumo e Documentação

Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do laboratório de criação e configuração de uma instância de Banco de Dados SQL no Microsoft Azure, realizado como parte do bootcamp da DIO.

---

## Objetivo do Laboratório

O propósito deste laboratório foi praticar a criação, configuração e proteção de uma instância SQL no Azure, aplicando conceitos como:

- Criação de um Azure SQL Server  
- Criação de um Banco de Dados SQL  
- Configuração de regras de rede (firewall, VNet e acessos públicos/privados)  
- Conexão com o banco via SQL Server Management Studio (SSMS) ou Azure Data Studio  
- Entendimento de boas práticas de segurança no Azure  

---

## Passo a Passo Realizado

### 1. Criação do Servidor SQL
- Acesso ao portal do Azure  
- Criação do *SQL logical server*  
- Definição de nome, região e credenciais de administrador  

### 2. Criação do Banco de Dados
- Seleção do modelo de serviço (DTU/Serverless/Provisionado)  
- Definição do tamanho e nível de desempenho  
- Associação ao servidor SQL criado anteriormente  

### 3. Configuração de Rede
- Configuração do acesso público  
- Ajuste das regras de firewall  
- Liberação do IP do cliente  
- Entendimento das opções de segurança:

  - Redes Privadas  
  - Pontos de extremidade privados  
  - Desabilitar acesso público  

### 4. Conexão ao Banco
- Abertura do SSMS/Azure Data Studio  
- Inserção do host, usuário e senha  
- Teste de conexão  

### 5. Execução de Consultas SQL
- Criação de tabelas  
- Inserção de dados  
- Testes de leitura e escrita  

---

## Estrutura do Repositório


/
├── README.md # Documentação principal
└── /images # Capturas de tela (opcional)


---

## Observações Importantes
- Sempre proteger o servidor SQL com regras de firewall ou endpoints privados.  
- Evitar deixar o acesso público habilitado permanentemente.  
- Nunca compartilhar usuário e senha do administrador.  
- Usar grupos de recursos para melhor organização.  

---

## Tecnologias Utilizadas
- Microsoft Azure  
- Azure SQL Database  
- SQL Server Management Studio / Azure Data Studio  
- GitHub para documentação  

---

## Autor
Matheus Costa  
Bootcamp DIO – Azure Database

