 
# 🏥 Sistema de Agendamento de Consultas Online

Sistema web desenvolvido para permitir que funcionários reservem horários em uma sala privada destinada à realização de consultas médicas online, garantindo organização, privacidade e evitando conflitos de agendamento.

## 📌 Sobre o Projeto

O sistema foi desenvolvido com o objetivo de facilitar o gerenciamento de horários para consultas médicas online dentro do ambiente corporativo.

Por meio de uma interface simples e intuitiva, os funcionários podem consultar os horários disponíveis e realizar reservas, evitando agendamentos duplicados e garantindo a disponibilidade da sala no período selecionado.

A aplicação conta com um sistema de autenticação e gerenciamento de sessões, permitindo o controle de acesso às funcionalidades.

## 🚀 Funcionalidades

- **Agendamento de horários:** permite que funcionários reservem horários para consultas médicas online.
- **Controle de disponibilidade:** impede conflitos e reservas duplicadas.
- **Privacidade:** disponibiliza uma sala exclusiva para consultas individuais.
- **Autenticação de usuários:** controle de acesso por meio de credenciais.
- **Gerenciamento de sessões:** mantém o usuário autenticado durante a navegação.
- **Painel administrativo:** permite o gerenciamento das reservas.
- **Organização de horários:** disponibiliza horários dentro do período de funcionamento estabelecido.

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização e layout |
| JavaScript | Interatividade e funcionalidades |
| Node.js | Ambiente de execução do servidor |
| Express.js | Criação e gerenciamento das rotas |
| SQLite | Armazenamento dos dados |
| better-sqlite3 | Integração com o banco de dados |
| bcrypt | Criptografia de senhas |
| express-session | Gerenciamento de sessões |

## ⚙️ Regras de Agendamento

O sistema segue algumas regras para garantir a organização das reservas:

- Funcionamento em dias úteis, das **08h às 17h**.
- Agendamentos divididos em intervalos de **30 minutos**.
- Apenas uma sala disponível para reservas.
- Agendamentos devem ser realizados com pelo menos **1 dia de antecedência**.
- Identificação do funcionário por nome e CPF.
- Não são permitidos horários já reservados.

## 💻 Instalação e Execução

Para executar o projeto localmente, siga os passos abaixo.

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

### 2. Acesse a pasta do projeto

```bash
cd NOME-DO-REPOSITORIO
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Inicie o servidor

```bash
npm start
```

Caso o projeto utilize outro comando de inicialização, consulte o arquivo `package.json`.

### 5. Acesse a aplicação

Abra o navegador e acesse:

```text
http://localhost:3000
```

## 📂 Estrutura do Projeto

```text
projeto/
│
├── public/
│   ├── css/
│   ├── js/
│   └── imagens/
│
├── views/
│
├── database/
│
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

*Observação: a estrutura acima representa uma organização de referência. Ajuste os diretórios conforme a estrutura real do repositório.*

## 🔒 Segurança

O projeto utiliza mecanismos para proteger o acesso e os dados dos usuários:

- Senhas armazenadas com hash utilizando bcrypt.
- Controle de autenticação por sessões.
- Rotas protegidas para funcionalidades administrativas.
- Validação das informações utilizadas nos agendamentos.

## 🎯 Objetivo do Projeto

Desenvolver uma solução simples e funcional para otimizar a organização de consultas médicas online no ambiente corporativo, proporcionando praticidade aos funcionários e facilitando o gerenciamento dos horários disponíveis.

## 👨‍💻 Desenvolvimento

Projeto desenvolvido utilizando tecnologias web, com integração entre front-end, back-end e banco de dados.

---

**Status:** Concluído

