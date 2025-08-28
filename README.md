# API Livros Node

## Descrição

API RESTful desenvolvida em Node.js com Express e MongoDB para gerenciamento de livros e autores.

---

## Sobre o Projeto e Desafios

Este projeto representa minha primeira experiência prática desenvolvendo uma API do zero. Durante o desenvolvimento, enfrentei diversos desafios, como:

- Aprender a estruturar um projeto Node.js seguindo boas práticas;
- Compreender e implementar o padrão MVC (Model-View-Controller);
- Realizar integrações com o MongoDB usando o Mongoose;
- Criar e aplicar validações de dados;
- Implementar paginação e filtros nas rotas;
- Lidar com diferentes tipos de erros e criar respostas padronizadas para cada situação.

Esse projeto foi um grande aprendizado e me proporcionou uma base sólida para evoluir em back-end com Node.js.

---

## Principais Funcionalidades

- Cadastro, listagem, atualização e remoção de livros
- Cadastro, listagem, atualização e remoção de autores
- Paginação de resultados
- Busca de livros por filtros
- Validações de campos obrigatórios e regras de negócio
- Tratamento de erros customizados (404, validação, etc.)

---

## Estrutura de Pastas

- `src/models/` — Modelos Mongoose de Livro e Autor
- `src/controllers/` — Lógica dos endpoints de livros e autores
- `src/routes/` — Rotas da API
- `src/middlewares/` — Middlewares de paginação, erros e 404
- `src/config/dbConnect.js` — Conexão com o banco de dados MongoDB
- `src/erros/` — Classes de tratamento de erros customizados

---

## Tratamento de Erros

Toda a lógica de tratamento de erros foi feita de forma customizada, utilizando classes específicas para cada tipo de erro (como `ErroBase`, `NaoEncontrado`, `RequisicaoIncorreta` e `ErroValidacao`), todas localizadas na pasta `src/erros/`. Isso garante que a API retorne mensagens claras e status HTTP adequados para cada situação, facilitando o uso e o debug por outros desenvolvedores.

---

## Variáveis de Ambiente (.env)

O projeto utiliza variáveis de ambiente para configurar a conexão com o banco de dados MongoDB. É necessário criar um arquivo `.env` na raiz do projeto com a seguinte variável:

```
DB_CONNECTION_STRING=mongodb://<usuario>:<senha>@<host>:<porta>/<nome_do_banco>
```

> **Importante:**
>
> - Para testar o projeto, você deve criar um banco de dados MongoDB (local ou na nuvem).
> - Substitua a string de conexão no arquivo `.env` pela sua própria.
> - Caso prefira, você pode editar diretamente a string de conexão no arquivo `src/config/dbConnect.js`, mas o recomendado é usar o `.env`.

---

## Como Rodar o Projeto

1. **Clone o repositório:**
   ```
   git clone <url-do-repo>
   cd api-livros-node
   ```
2. **Instale as dependências:**
   ```
   npm install
   ```
3. **Configure o arquivo `.env`:**
   - Crie um arquivo `.env` na raiz do projeto e adicione sua string de conexão MongoDB conforme o exemplo acima.
4. **Inicie o servidor:**
   ```
   npm run dev
   ```
   O servidor estará disponível em `http://localhost:3000` (ou na porta definida na variável `PORT` do seu `.env`).

---

## Observações

- Para acessar os endpoints, utilize ferramentas como Postman ou Insomnia.
- Certifique-se de que o MongoDB está rodando e acessível pela string de conexão informada.
- O projeto utiliza o Nodemon para recarregar automaticamente em modo desenvolvimento.

---

Desenvolvido por Kelvin Charles
