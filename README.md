# Task Manager API

Repositório: [https://github.com/Binotto/task-manager-api](https://github.com/Binotto/task-manager-api)

Aplicativo e API backend de gerenciamento de tarefas multiusuário **criado em 2019** (com primeiro commit em 27 de abril de 2019), organizado em camadas (`src/`), com separação entre configuração HTTP (`app.js`) e inicialização do servidor (`index.js`), persistência via Mongoose/MongoDB, envio de e-mails de conta, testes automatizados com mocks/fixtures e suporte a upload de avatar.

> **Nota de documentação:** Este `README.md` foi elaborado a partir do mapeamento das 29 entradas do pacote (`task-manager-api-master.zip`) e da estrutura de diretórios do projeto. Confirme os nomes exatos de scripts (`package.json`), variáveis de ambiente e rotas diretamente nos arquivos-fonte.

## Contexto Histórico e Relevância Atual

* **Origem em 2019:** O aplicativo foi desenvolvido em 2019 com construção incremental — passando pela base de dados e CRUD, autenticação/JWT/middleware, relacionamento entre usuários e tarefas, upload de avatar, envio de e-mails e suíte de testes — com registros posteriores de `README.md` em 2019 e 2021.
* **Estrutura ainda funcional, mas o ecossistema evoluiu:** A organização em camadas (`db`, `emails`, `middleware`, `models` e `routers`), a separação entre `app.js` e `index.js` e o uso de fixtures/mocks nos testes continuam sendo uma base válida para estudar e rodar um CRUD funcional. Para aplicações maiores ou atuais, o desenvolvimento de APIs avançou em pontos como camadas de serviço mais claras, validação explícita de schemas, TypeScript/contratos, segurança reforçada, observabilidade e contêineres.

## Estrutura do Projeto

```
task-manager-api-master/
├── .gitignore
├── README.md
├── package.json
├── package-lock.json
├── src/
│   ├── index.js
│   ├── app.js
│   ├── db/
│   │   └── mongoose.js
│   ├── emails/
│   │   └── account.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   ├── task.js
│   │   └── user.js
│   └── routers/
│       ├── task.js
│       └── user.js
└── tests/
    ├── __mocks__/
    │   └── @sendgrid/
    │       └── mail.js
    ├── fixtures/
    │   ├── db.js
    │   └── profile-pic.jpg
    ├── task.test.js
    └── user.test.js
```

### Responsabilidade dos Diretórios e Módulos

* **`src/index.js`**: Ponto de entrada que importa a aplicação e inicia a escuta do servidor.

* **`src/app.js`**: Configura a instância da aplicação HTTP, middlewares e roteadores.

* **`src/db/mongoose.js`**: Gerencia a conexão com o MongoDB via Mongoose.

* **`src/emails/account.js`**: Centraliza o envio de e-mails relacionados ao ciclo de vida da conta de usuário.

* **`src/middleware/auth.js`**: Middleware de autenticação para proteger rotas e identificar o usuário da requisição.

* **`src/models/user.js` e `src/models/task.js`**: Schemas, validações, métodos e relações entre usuários e tarefas.

* **`src/routers/user.js` e `src/routers/task.js`**: Endpoints HTTP para operações de usuários (incluindo conta/avatar) e tarefas.

* **`tests/__mocks__/@sendgrid/mail.js`**: Mock do cliente SendGrid para evitar chamadas externas reais durante os testes.

* **`tests/fixtures/db.js` e `tests/fixtures/profile-pic.jpg`**: Preparação/limpeza de dados de teste no banco e imagem de exemplo para testes de avatar.

* **`tests/user.test.js` e `tests/task.test.js`**: Suíte de testes automatizados dos fluxos de usuários e tarefas.

## Instalação e Execução Local

1. **Clone o repositório e instale as dependências:**

   ```
   git clone https://github.com/Binotto/task-manager-api.git
   cd task-manager-api
   npm install
   ```

2. **Configure o ambiente:**

   * Garanta uma instância do **MongoDB** disponível.

   * Revise as variáveis de ambiente exigidas em `src/db/mongoose.js`, `src/middleware/auth.js` e `src/emails/account.js` (como porta HTTP, string de conexão do banco, segredo de token e chave de API de e-mail, conforme implementado no código).

3. **Execute os testes e inicie a API:**

   ```
   npm test
   ```

   Para subir o servidor em desenvolvimento ou produção, confira os scripts definidos em `package.json` (por exemplo, `npm start` ou `npm run dev`).

## Documentação Visual Interativa

Este repositório também conta com uma documentação visual em arquivo único (`index.html`), reunindo visão geral, diagrama de arquitetura, inventário das 29 entradas, catálogo de funcionalidades, histórico dos 53 commits, referência de endpoints inferidos e raio-x técnico.