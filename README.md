# App Petshop 🐾

Este projeto é um sistema de gerenciamento de Petshop.  A aplicação utiliza o ecossistema Laravel para o backend e ferramentas modernas de frontend como Vite e Tailwind CSS.

## 🚀 Tecnologias Utilizadas

- **Framework PHP:** [Laravel 11+](https://laravel.com)
- **Frontend Tooling:** [Vite](https://vitejs.dev/)
- **Estilização:** [Tailwind CSS](https://tailwindcss.com/)
- **Gerenciamento de Dependências:** Composer (PHP) e NPM (Node.js)
- **Banco de Dados:** MySQL (Recomendado)

## 📋 Pré-requisitos

Antes de começar, você precisará ter instalado em sua máquina:
- PHP >= 8.2
- Composer
- Node.js & NPM
- Um servidor de banco de dados (MySQL/MariaDB)

## 🔧 Instalação e Configuração

Siga os passos abaixo para rodar o projeto localmente:

1. **Clone o repositório e entre na pasta:**
   ```bash
   cd app-petshop
   ```

2. **Instale as dependências do PHP:**
   ```bash
   composer install
   ```

3. **Instale as dependências do Frontend:**
   ```bash
   npm install
   ```

4. **Configure o ambiente:**
   Copie o arquivo de exemplo e configure suas credenciais de banco de dados:
   ```bash
   cp .env.example .env
   ```
   *Não esqueça de criar o banco de dados e atualizar as variáveis `DB_DATABASE`, `DB_USERNAME` e `DB_PASSWORD` no arquivo `.env`.*

5. **Gere a chave da aplicação:**
   ```bash
   php artisan key:generate
   ```

6. **Rode as migrações:**
   ```bash
   php artisan migrate
   ```

## 💻 Executando o Projeto

Para visualizar o projeto, você precisará de dois terminais rodando:

*   **Terminal 1 (Servidor PHP):**
    ```bash
    php artisan serve
    ```

*   **Terminal 2 (Compilação Vite):**
    ```bash
    npm run dev
    ```

O sistema estará disponível em: `http://127.0.0.1:8000`

## 🛠 Scripts Disponíveis

- `npm run dev`: Inicia o servidor de desenvolvimento do Vite.
- `npm run build`: Compila os assets para produção.
- `php artisan migrate`: Sincroniza a estrutura do banco de dados.

---

