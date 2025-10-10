'''
# React Node E-commerce

Este é um projeto completo de e-commerce desenvolvido com React, Node.js, Express e PostgreSQL. O projeto inclui um frontend moderno e responsivo, um backend robusto com autenticação JWT e um banco de dados relacional para gerenciar produtos, categorias e usuários.

## Funcionalidades

- **Frontend:**
  - Interface moderna construída com React, Tailwind CSS e Shadcn/UI.
  - Navegação intuitiva e responsiva.
  - Visualização de produtos em grade e individualmente.
  - Carrinho de compras funcional com adição, remoção e atualização de quantidade.
  - Integração com a API do Stripe para um checkout seguro.

- **Backend:**
  - API RESTful construída com Node.js e Express.
  - Autenticação de usuário com JSON Web Tokens (JWT).
  - Operações CRUD (Create, Read, Update, Delete) para produtos e categorias.
  - Conexão com banco de dados PostgreSQL.
  - Rota para criar sessões de checkout do Stripe.

## Instalação

Siga os passos abaixo para configurar e executar o projeto em seu ambiente local.

### Pré-requisitos

- Node.js (v14 ou superior)
- npm ou pnpm
- PostgreSQL

### Backend

1. **Navegue até a pasta do backend:**
   ```bash
   cd backend
   ```

2. **Instale as dependências:**
   ```bash
   npm install
   ```

3. **Configure as variáveis de ambiente:**
   - Crie um arquivo `.env` na raiz da pasta `backend`.
   - Adicione as seguintes variáveis, substituindo pelos seus próprios valores:
     ```
     PORT=3001
     DB_USER=seu_usuario_postgres
     DB_HOST=localhost
     DB_DATABASE=ecommerce
     DB_PASSWORD=sua_senha_postgres
     DB_PORT=5432
     JWT_SECRET=seu_segredo_jwt_super_secreto
     STRIPE_SECRET_KEY=sua_chave_secreta_stripe
     CLIENT_URL=http://localhost:3000
     ```

4. **Configure o banco de dados:**
   - Certifique-se de que o PostgreSQL está em execução.
   - Crie um usuário e um banco de dados com os mesmos nomes definidos no arquivo `.env`.
   - Execute o script SQL para criar as tabelas:
     ```bash
     psql -U seu_usuario_postgres -d ecommerce -f database.sql
     ```

5. **Inicie o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```
   O servidor backend estará rodando em `http://localhost:3001`.

### Frontend

1. **Navegue até a pasta do frontend:**
   ```bash
   cd frontend
   ```

2. **Instale as dependências:**
   ```bash
   pnpm install
   ```

3. **Configure as variáveis de ambiente:**
   - Crie um arquivo `.env.local` na raiz da pasta `frontend`.
   - Adicione a sua chave publicável do Stripe:
     ```
     VITE_STRIPE_PUBLISHABLE_KEY=sua_chave_publicavel_stripe
     ```

4. **Inicie o servidor de desenvolvimento:**
   ```bash
   pnpm run dev
   ```
   A aplicação frontend estará disponível em `http://localhost:3000` (ou outra porta, se a 3000 estiver ocupada).

## Prints do Funcionamento

**Página Inicial**

![Página Inicial](public/images/home-page.png)

**Página do Produto**

![Página do Produto](public/images/product-page.png)

**Carrinho de Compras**

![Carrinho de Compras](public/images/cart-page.png)

**Checkout com Stripe**

![Checkout com Stripe](public/images/checkout-page.png)

## Exemplos de Requisições da API

### Autenticação

- **Registrar um novo usuário:** `POST /api/auth/register`
  ```json
  {
    "email": "usuario@exemplo.com",
    "password": "senha123"
  }
  ```

- **Login:** `POST /api/auth/login`
  ```json
  {
    "email": "usuario@exemplo.com",
    "password": "senha123"
  }
  ```

### Produtos

- **Listar todos os produtos:** `GET /api/products`
- **Obter um produto:** `GET /api/products/:id`
- **Criar um produto (requer autenticação):** `POST /api/products`
  ```json
  {
    "name": "Novo Produto",
    "description": "Descrição do novo produto.",
    "price": 99.99,
    "category_id": 1,
    "image_url": "http://exemplo.com/imagem.png"
  }
  ```

### Categorias

- **Listar todas as categorias:** `GET /api/categories`
- **Criar uma categoria (requer autenticação):** `POST /api/categories`
  ```json
  {
    "name": "Nova Categoria"
  }
  ```

## Créditos

Desenvolvido por **Rodrigo Marchi Gonella**.
'''
