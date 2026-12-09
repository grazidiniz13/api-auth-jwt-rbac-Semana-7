# API Auth JWT e RBAC

API REST desenvolvida em **Node.js (ES Modules)** e **Express** com cadastro de usuários, hash de senha irreversível com **bcryptjs**, autenticação via **JWT (`jsonwebtoken`)**, controle de acesso baseado em papéis (**RBAC**: `comum` e `admin`) e documentação interativa com **Swagger UI** (`/api-docs`).

## Tecnologias Utilizadas

- **Node.js** (ES Modules) e **Express**
- **bcryptjs** para hash e comparação segura de senhas
- **jsonwebtoken** para emissão e verificação de tokens Bearer JWT
- **dotenv** para gerenciamento de variáveis de ambiente
- **swagger-ui-express** para documentação da API em `/api-docs`
- **nodemon** para desenvolvimento local

## Estrutura do Projeto

```text
api-auth-jwt-rbac/
├── src/
│   ├── data/
│   │   └── usuariosStore.js
│   ├── docs/
│   │   └── swagger.js
│   ├── middlewares/
│   │   ├── authMiddleware.js
│   │   └── roleMiddleware.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── usuarioRoutes.js
│   ├── app.js
│   └── server.js
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Como Executar Localmente

1. Instale as dependências:
   ```bash
   npm install
   ```
2. Crie o arquivo `.env` a partir do `.env.example` e configure suas variáveis:
   ```env
   PORT=3000
   JWT_SECRET=troque_por_uma_chave_secreta_forte
   JWT_EXPIRES_IN=1h
   ```
3. Inicie o servidor em modo de desenvolvimento:
   ```bash
   npm run dev
   ```
   Ou em modo padrão:
   ```bash
   npm start
   ```
4. Acesse a documentação interativa em `http://localhost:3000/api-docs`.

## Endpoints e Controle de Acesso

| Método | Rota | Acesso / Regra | Status HTTP Comuns |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | Pública (cadastra usuário com `perfil` `comum` ou `admin` e hash de senha) | `201`, `400`, `409` |
| `POST` | `/login` | Pública (valida credenciais com `bcrypt.compare` e retorna `token` JWT) | `200`, `400`, `401` |
| `GET` | `/perfil` | Requer `Authorization: Bearer <token>` válido | `200`, `401`, `404` |
| `DELETE` | `/usuarios/:id` | Requer `Bearer <token>` e perfil `admin` (RBAC) | `200`, `400`, `401`, `403`, `404` |

## Reflexão

Desenvolver esta API deixou evidente a diferença prática entre **autenticação** (confirmar a identidade do usuário via credenciais e validar a assinatura/validade do token JWT no middleware de autenticação) e **autorização** (verificar se o perfil autenticado possui permissão para a ação, retornando `403 Forbidden` quando um usuário `comum` tenta acessar uma rota restrita a `admin`). Também reforçou boas práticas fundamentais de segurança, como armazenar apenas o hash da senha sem devolvê-lo nas respostas, manter segredos como `JWT_SECRET` fora do controle de versão via `.env` e `.gitignore`, e reconhecer que o armazenamento em memória (`usuariosStore.js`) atende aos testes locais, mas deve evoluir para um banco de dados persistente em produção.
